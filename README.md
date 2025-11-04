# Roundcube Webmail (Docker) — VPS tanpa Domain

Webmail sederhana untuk kirim/terima email **antar-akun lokal** di satu VPS, memakai:
- **docker-mailserver** (Postfix + Dovecot)
- **Roundcube** (UI Webmail)
- **MariaDB** (database untuk Roundcube)

> Tanpa domain publik, email hanya untuk **internal** (contoh: `maw1@lab.local` ⇄ `maw2@lab.local`). Kirim ke Internet butuh domain + DNS MX (di luar cakupan README ini).

---

## Arsitektur

```
[ Browser ] -- HTTP --> [ Roundcube (port :WEB_PORT) ]
                         | 
                         +-- IMAP/SMTP (internal Docker network) --> [ docker-mailserver ]
                         |
                         +-- MySQL (internal) ---------------------> [ MariaDB ]
```

---

## Prasyarat

- VPS Ubuntu 22.04/24.04 (root/sudo)
- Docker & Docker Compose terpasang
- Port publik untuk webmail (default: **8090**) diizinkan firewall/VPS panel

Install Docker cepat:
```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo $VERSION_CODENAME) stable" \
| sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

---

## 1) Siapkan Proyek

```bash
sudo mkdir -p /opt/mailstack && sudo chown $USER:$USER /opt/mailstack
cd /opt/mailstack
```

### 1.1. Buat file `.env`

> Kamu bisa ubah `WEB_PORT` kalau 8090 bentrok.

```env
# Identitas lokal (cukup untuk email internal)
DOMAIN=lab.local
HOSTNAME=mail

# DB Roundcube
DB_NAME=roundcube
DB_USER=roundcube
DB_PASS=rcpass123!
DB_ROOT_PASS=superrootpass

# Roundcube
RC_DES_KEY=ChangeThisSecretKey1234567890
WEB_PORT=8090
```

### 1.2. Buat `docker-compose.yml`

> IMAP/SMTP **tidak diexpose** ke publik (cukup internal antar-container). Yang dibuka hanya webmail pada port `WEB_PORT`.

```yaml
services:
  mail:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mail
    hostname: ${HOSTNAME}
    domainname: ${DOMAIN}
    env_file: .env
    volumes:
      - maildata:/var/mail
      - mailstate:/var/mail-state
      - maillogs:/var/log/mail
      - ./config/:/tmp/docker-mailserver/
    environment:
      - LOG_LEVEL=info
      - ENABLE_SPAMASSASSIN=0
      - ENABLE_CLAMAV=0
      - ENABLE_FAIL2BAN=0
      - ENABLE_POP3=0
      - SMTP_ONLY=0
      - PERMIT_DOCKER=connected-networks
    cap_add:
      - NET_ADMIN
    restart: unless-stopped

  db:
    image: mariadb:11
    container_name: rc-db
    env_file: .env
    environment:
      - MARIADB_DATABASE=${DB_NAME}
      - MARIADB_USER=${DB_USER}
      - MARIADB_PASSWORD=${DB_PASS}
      - MARIADB_ROOT_PASSWORD=${DB_ROOT_PASS}
    volumes:
      - dbdata:/var/lib/mysql
    restart: unless-stopped

  roundcube:
    image: roundcube/roundcubemail:latest
    container_name: roundcube
    depends_on:
      - db
      - mail
    ports:
      - "${WEB_PORT}:80"
    env_file: .env
    environment:
      - ROUNDCUBEMAIL_DB_TYPE=mysql
      - ROUNDCUBEMAIL_DB_HOST=db
      - ROUNDCUBEMAIL_DB_PORT=3306
      - ROUNDCUBEMAIL_DB_USER=${DB_USER}
      - ROUNDCUBEMAIL_DB_PASSWORD=${DB_PASS}
      - ROUNDCUBEMAIL_DB_NAME=${DB_NAME}
      - ROUNDCUBEMAIL_DEFAULT_HOST=mail
      - ROUNDCUBEMAIL_DEFAULT_PORT=143
      - ROUNDCUBEMAIL_SMTP_SERVER=mail
      - ROUNDCUBEMAIL_SMTP_PORT=587
      - ROUNDCUBEMAIL_DES_KEY=${RC_DES_KEY}
      - ROUNDCUBEMAIL_DEFAULT_LOCALE=id_ID
      - ROUNDCUBEMAIL_PLUGINS=archive,zipdownload
      - ROUNDCUBEMAIL_UPLOAD_MAX_FILESIZE=25M
      - ROUNDCUBEMAIL_MEMORY_LIMIT=256M
    volumes:
      - rcdata:/var/roundcube
    restart: unless-stopped

volumes:
  maildata:
  mailstate:
  maillogs:
  dbdata:
  rcdata:
```

---

## 2) Jalankan

```bash
# (opsional) pastikan tidak ada Postfix/Dovecot OS yang aktif
sudo systemctl stop postfix dovecot 2>/dev/null || true
sudo systemctl disable postfix dovecot 2>/dev/null || true

# buka firewall untuk webmail
sudo ufw allow 8090/tcp  # sesuaikan dgn WEB_PORT

# start stack
docker compose pull
docker compose up -d
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```

Akses webmail: **http://IP_VPS:8090**

---

## 3) Buat Akun Email

Format akun: `user@lab.local` (mengikuti `DOMAIN` di `.env`).

```bash
# tambah user + password
docker exec -it mail setup email add maw1@lab.local 'Sandi#M1Kuat'
docker exec -it mail setup email add maw2@lab.local 'Sandi#M2Kuat'

# lihat daftar akun
docker exec -it mail setup email list

# ubah password
docker exec -it mail setup email update maw1@lab.local -p 'PasswordBaru#M1'

# hapus akun (opsional)
docker exec -it mail setup email del user@lab.local
```

**Login Roundcube** dengan **username penuh** (contoh: `maw1@lab.local`) dan password yang baru dibuat.

---

## 4) Uji Kirim/ Terima

1. Login `maw1@lab.local` → **Compose** → kirim ke `maw2@lab.local`
2. Login `maw2@lab.local` → cek **Inbox** → Balas ke `maw1@lab.local`

---

## 5) Operasional Umum

- **Stop/Start**
  ```bash
  docker compose stop
  docker compose start
  ```
- **Recreate (tanpa hapus data)**
  ```bash
  docker compose up -d --force-recreate
  ```
- **Logs**
  ```bash
  docker compose logs -f roundcube
  docker compose logs -f mail
  docker compose logs -f db
  ```
- **Ganti port webmail (contoh ke 8091)**  
  Ubah `WEB_PORT` di `.env`, lalu:
  ```bash
  docker compose down
  docker compose up -d
  ```

> **Jangan** pakai `docker compose down -v` kecuali memang ingin **menghapus data** (volume MariaDB & data Roundcube).

---

## 6) Troubleshooting

- **Tidak bisa akses `IP:8090`**
  - Pastikan mapping terlihat di `docker ps` → `0.0.0.0:8090->80/tcp`
  - Buka firewall VPS/panel provider untuk port 8090
  - Tes dari VPS: `curl -I http://127.0.0.1:8090`

- **Login gagal di Roundcube**
  - Gunakan **email lengkap** (`user@lab.local`)
  - Cek log mailserver: `docker compose logs -f mail`
  - Pastikan env Roundcube ke `mail:143 / mail:587` (internal)

- **Port bentrok saat start**
  - Cek: `ss -tulpn | egrep ':143|:587|:8090'`
  - Ubah `WEB_PORT` (mis. 8091), atau hentikan proses yang bentrok

- **Email eksternal tidak jalan**
  - Ini desainnya **internal-only**. Untuk kirim/terima ke Internet kamu butuh domain, DNS MX, SPF, DKIM, DMARC, dan pembukaan port 25/587/993 dengan TLS valid.

---

## 7) (Opsional) Nginx Reverse Proxy + HTTPS

Kalau mau akses rapi di 80/443 (meski tanpa domain, bisa pakai IP/sertifikat self-signed), pasang Nginx di host dan proxy ke `roundcube:80`. Untuk Let’s Encrypt **butuh domain**.

---

## 8) Keamanan

- Karena tanpa TLS & domain, jangan expose IMAP/SMTP publik.
- Webmail dibuka ke publik **hanya** HTTP; gunakan VPS firewall (allow hanya port yang diperlukan).
- Ganti password default di `.env`, dan gunakan kata sandi kuat untuk akun email.

---

## Lisensi

Konfigurasi contoh ini bebas digunakan/diadaptasi.