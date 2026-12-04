# README – Script `Joplin_server_daily_diag.sh`

## 1. Objective

This script runs **a complete diagnosis of the Joplin server** every day and sends a **report to Discord** with:

- ✅ Status of the Joplin API (`/api/ping`)
- ✅ Global disk space (`df -hT`)
- ✅ System resources (CPU / RAM / top processes)
- ✅ Major system events of the last 24 hours (`journalctl -p 0..3`)
- ✅ Disk space used by each **Linux** user (`/home/*` folders)
- ✅ Disk space used by each **Joplin** user (through PostgreSQL, field `total_item_size`)
- ✅ **Discord** sending:
  - summary message (under the limit of **2000 characters**)
  - **complete log file as an attachment**

It is designed to run automatically through **cron** every day at **06:00**.

---

## 2. Location and files

- Main script:
  `/home/scripts/server_daily_diag.sh`

- Logs folder:
  `/var/log/server-daily-diag/`

- Example of a generated log file:
  `/var/log/server-daily-diag/server_daily_diag_YYYY-MM-DD_HH-MM-SS.log`

---

## 3. Detailed features

### 3.1. Ping of the Joplin Server

The script queries:

```bash
http://127.0.0.1:22300/api/ping
```

with the headers:

- `Host: joplIn.server.me`
- `Origin: https://joplIn.server.me`
- `X-Forwarded-Proto: https`

If the response is `HTTP 200` and `{ "status": "ok" }`, the status is:

```text
API Joplin : OK (200, <message>)
```

Otherwise, the status is marked as **KO** and the raw response is logged in the file.

---

### 3.2. Global disk space

Command used:

```bash
df -hT
```

The Discord summary notably shows the usage of `/`:

```text
Disque racine : 32% used on /
```

---

### 3.3. Disk space per Linux user

For each directory in `/home/*`:

```bash
du -sb /home/<user>
```

The script logs a line of this type:

```text
User Linux: USER$ -> 12GB (~ 12884901888 B) [/home/ersyl]
```

---

### 3.4. System resources

- **Uptime & load average**: `uptime` + reading of `/proc/loadavg`
- **Memory**: `free -h`
- **Top 5 CPU processes**:

  ```bash
  ps -eo pid,user,pcpu,pmem,comm --sort=-pcpu | head -n 6
  ```

- **Top 5 RAM processes**:

  ```bash
  ps -eo pid,user,pcpu,pmem,comm --sort=-pmem | head -n 6
  ```

All this information is written in the attached log, and a summary is included in the Discord message:

```text
Charge (1/5/15min): 0.00,0.01,0.05
Mémoire           : 247Mi / 979Mi used
```

---

### 3.5. System events (24 hours)

The critical events are retrieved through:

```bash
journalctl -p 0..3 --since "24 hours ago" --no-pager | tail -n 300
```

> Levels 0..3 = `emerg`, `alert`, `crit`, `err`.

Only the **last 300 lines** are kept to avoid a huge log.

---

### 3.6. Disk space per Joplin user (PostgreSQL)

The script queries the Joplin database to retrieve, **per user**:

- `email`
- `full_name`
- `total_item_size` (in bytes)

The query used is:

```sql
SELECT email, full_name, COALESCE(total_item_size,0) AS total_item_size
FROM users
ORDER BY total_item_size DESC;
```

Each line is logged as follows:

```text
Joplin user: USER_0001@gmail.com (admin) -> 0B (~ 0 B)
Joplin user: USER_0002@gmail.com (syleric) -> 0B (~ 0 B)
```

And **an extract** is added to the Discord summary, just after the "Memory" line:

```text
Mémoire           : 247Mi / 979Mi used

Joplin users:
Joplin user: USER_0001@gmail.com (admin) -> 0B (~ 0 B)
Joplin user: USER_0002@gmail.com (syleric) -> 0B (~ 0 B)
```

If no data is available, the message contains:

```text
Joplin users:
(Aucune donnée Joplin ou stats désactivées)
```

---

## 4. Prerequisites

### 4.1. Tools

- `bash`
- `curl`
- `jq` (mandatory for Discord)
- `ps`, `df`, `free`, `du`, `uptime`
- `journalctl` (si systemd)
- `psql` (client PostgreSQL)

Minimal installation on Debian/Ubuntu:

```bash
apt update
apt install -y jq postgresql-client
```

*(adapt if some packages are already present)*

---

### 4.2. Joplin database access

The script assumes that Joplin Server uses PostgreSQL, with the following variables configured in the script:

```bash
ENABLE_JOPLIN_DB_STATS=1

JOPLIN_DB_HOST="127.0.0.1"
JOPLIN_DB_PORT="5432"
JOPLIN_DB_NAME="joplin"
JOPLIN_DB_USER="joplin"
JOPLIN_DB_PASSWORD="PASSWORDxxxXXX1233764"
```

The PostgreSQL user `joplin` must have **SELECT** rights on the `users` table.

---

### 4.3. Discord webhook

The script uses your webhook:

```bash
WEBHOOK="https://discord.com/api/webhooks/<WEBHOOK_ID>/<WEBHOOK_TOKEN>"
```

> ⚠️ If you change it, remember to adapt it in the script.

---

## 5. Installation

1. Create the scripts directory (if needed):

   ```bash
   mkdir -p /home/scripts
   ```

2. Create the file:

   ```bash
   nano /home/scripts/server_daily_diag.sh
   ```

3. Paste the complete version of the script.

4. Make the script executable:

   ```bash
   chmod +x /home/scripts/server_daily_diag.sh
   ```

5. Test manually:

   ```bash
   /home/scripts/server_daily_diag.sh
   ```

   Check:
   - that no critical error appears,
   - that you receive a message in Discord,
   - that there is an **attachment** with the complete log.

---

## 6. Scheduling through cron (every day at 6:00)

As **root** on the Joplin container / VM:

```bash
crontab -e
```

Add the line:

```cron
0 6 * * * /home/scripts/server_daily_diag.sh >/dev/null 2>&1
```

This runs the diagnosis every day at **06:00** and automatically sends the report to Discord.

---

## 7. Format of the Discord message

The message looks like:

```text
🧾 Rapport quotidien serveur

Host : joplin
Date : 2025-11-13 06:00:01

API Joplin        : OK (200, Joplin Server is running)
Disque racine     : 32% used on /
Charge (1/5/15min): 0.00,0.01,0.05
Mémoire           : 247Mi / 979Mi used

Joplin users:
Joplin user: USER_0001@gmail.com (admin) -> 0B (~ 0 B)
Joplin user: USER_0002@gmail.com (syleric) -> 0B (~ 0 B)
Détails complets (logs, stats Joplin & users) dans le fichier joint.
```

The attached file contains **all the complete sections** (df, free, ps, journalctl, etc.).

---

## 8. Compliance with the Discord rules (customized)

The script respects your Discord rules:

- Use of `jq -Rs` to correctly encode the multiline content:

  ```bash
  JSON_PAYLOAD="$(printf '%s' "${SUMMARY_TRIMMED}" | jq -Rs '{content: .}')"
  ```

- Strict limitation (< 2000 characters):

  ```bash
  SUMMARY_TRIMMED="$(printf '%s
' "${SUMMARY}" | cut -c1-1900)"
  ```

- Sending of the message **+ attached file**:

  ```bash
  curl -sS -X POST     -F "payload_json=${JSON_PAYLOAD}"     -F "file=@${LOG_FILE};type=text/plain"     "${WEBHOOK}"
  ```

---

## 9. Possible customization

- Change the time of the cron task (e.g.: 3:00 in the morning):

  ```cron
  0 3 * * * /home/scripts/server_daily_diag.sh >/dev/null 2>&1
  ```

- Temporarily disable the Joplin statistics (for example if the DB is unavailable):

  ```bash
  ENABLE_JOPLIN_DB_STATS=0
  ```

- Limit the Joplin users displayed in the summary (for example > 1 GB)
  → possible by adding a condition on `total_bytes` in the loop.

---

## 10. Quick troubleshooting

- **No Discord message:**
  - Check the installation of `jq` and `curl`.
  - Check the Discord webhook.
  - Look at the logs in `/var/log/server-daily-diag/`.

- **Joplin section empty or DB error:**
  - Check that `psql` is installed.
  - Test the connection to the DB manually:

    ```bash
  JOPLIN_DB_PASSWORD="PASSWORDxxxXXX1233764" psql -h 127.0.0.1 -p 5432 -U joplin -d joplin -c "SELECT 1;"
    ```

- **Journalctl empty or error:**
  - The container / system may not use `systemd`.

---

End of the README ✅
