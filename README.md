# RFID Access Control System
> ESP32-C3 Super Mini + Discord Bot | Production-ready | Offline-first

---

## Architecture

```
[RFID Card] → [ESP32-C3]
                │  (LittleFS CSV — offline lookup)
                │  (HTTP polling when WiFi available)
                ▼
         [Express API Server]
                │
         [Discord Bot]
                │  (slash commands, button decisions, logs)
                ▼
         [Discord Channel]
```

**Offline-first guarantee:**
- President & ExclusiveBoard → always local, no WiFi needed
- Leader/Member → local time-check, no WiFi needed for access
- Unknown cards → require WiFi to escalate to Discord

---

## File Structure

```
bot/
├── index.js        # Entry point — Discord client, Express server, event routing
├── commands.js     # All 14 slash command definitions and handlers
├── api.js          # REST API routes for ESP32 communication
├── storage.js      # CSV member DB, log system, update queue
├── .env            # Secret config (NOT committed to git)
├── data/           # Auto-created at runtime
│   ├── members.csv
│   ├── members_bak.csv
│   ├── logs.csv
│   └── update_queue.json
└── README.md
```

---

## Prerequisites

- Node.js v18 or newer
- A Discord bot with **applications.commands** and **bot** scopes
- Bot invited to your server with **Send Messages** + **Read Message History** permissions
- A server/VPS reachable by the ESP32 (or local network)

---

## Installation

```bash
# 1. Clone or copy the bot/ folder to your server
cd bot/

# 2. Install dependencies
npm install discord.js express dotenv

# 3. Create .env (see below)
cp .env.example .env
nano .env

# 4. Start
node index.js

# (Production — use PM2)
npm install -g pm2
pm2 start index.js --name rfid-bot
pm2 save
pm2 startup
```

---
## ESP32 Setup

### Libraries (install via Arduino Library Manager)
| Library | Version |
|---|---|
| ArduinoJson | ≥ 7.x |
| LiquidCrystal I2C | any |
| LittleFS (built-in ESP32 core) | — |

### Board
- Board: **ESP32C3 Dev Module**
- USB CDC On Boot: **Enabled**
- Flash Size: **4MB**
- Partition Scheme: **Default 4MB with spiffs** (or minimal SPIFFS)

### Wiring

| Component | ESP32-C3 Pin |
|---|---|
| RDM6300 TX | GPIO 20 (RFID RX) |
| RDM6300 GND | GND |
| RDM6300 VCC | 5V |
| LCD SDA | GPIO 8 (default I2C SDA) |
| LCD SCL | GPIO 9 (default I2C SCL) |
| Green LED (Access) | GPIO 5 |
| Red LED (Access) | GPIO 6 |
| Yellow LED (Status) | GPIO 7 |
| Green LED (WiFi) | GPIO 8 |
| Red LED (Error) | GPIO 9 |
| Buzzer | GPIO 10 |

> **Note:** Check your specific ESP32-C3 Super Mini pinout — I2C pins vary.
> Adjust `Wire.begin(SDA, SCL)` in setup() if needed.

### Edit config in `.ino`

```cpp
#define WIFI_SSID        "YourWiFiName"
#define WIFI_PASSWORD    "YourWiFiPass"
#define SERVER_URL       "http://your-server-ip:3000"
#define API_KEY          "same-key-as-in-env-file"
#define TIMEZONE_STR     "CET-1CEST,M3.5.0,M10.5.0/3"
```

---

## Discord Bot Setup

1. Go to [Discord Developer Portal](https://discord.com/developers/applications)
2. **New Application** → give it a name
3. **Bot** tab → **Reset Token** → copy to `BOT_TOKEN`
4. Enable **Message Content Intent** (not strictly required but safe)
5. **OAuth2** → URL Generator → scopes: `bot`, `applications.commands`
6. Permissions: `Send Messages`, `Embed Links`, `Read Message History`
7. Copy invite URL → add bot to your server
8. Copy your logging channel ID → `CHANNEL_ID`

---

## Roles Reference

| Role | Access | WiFi Required | Notes |
|---|---|---|---|
| `President` | 24/7 | No | Always local |
| `ExclusiveBoard` | 24/7 | No | Always local |
| `Leader` | 10:00–16:00 | No (logging only) | Day grant eligible |
| `Member` | 10:00–16:00 | No (logging only) | Day grant eligible |
| `Pending` | Never | — | Treated as unknown |
| `Banned` | Never | — | Silent log |

---

## Slash Commands

| Command | Description |
|---|---|
| `/add <name> <uid> <role>` | Add a new member |
| `/ban <uid>` | Permanently ban |
| `/unban <uid>` | Unban |
| `/grant_day <uid>` | Grant today-only access |
| `/revoke_day <uid>` | Revoke day grant |
| `/open_door` | Remote door open |
| `/setrole <uid> <role>` | Change role |
| `/rename <uid> <name>` | Rename member |
| `/list [role]` | List members |
| `/pending` | Active pending request |
| `/log [n]` | Recent access logs |
| `/report` | Full summary report |
| `/status` | Bot + system status |
| `/help` | Command reference |

---

## Unknown Card Flow

1. Card scanned → not in DB (or Pending role)
2. ESP sends `POST /api/scan` with UID + `request_id`
3. Bot posts embed to Discord with 5 buttons:
   - **✅ Grant 1 Day** — access today, stored locally, resets at midnight
   - **🔓 Access Once** — single door open, expires in 60s
   - **➕ Add Member** — opens modal for name + role, grants access
   - **❌ Deny** — log and deny
   - **🔨 Ban** — permanent ban, all buttons disabled
4. ESP polls `GET /api/pending/:request_id` every 3s
5. Timeout after 60s → auto-deny

---

## Security Notes

- All ESP32 requests authenticated via `x-api-key` header
- `request_id` validated on every button click — expired requests rejected
- CSV uses atomic writes (tmp → backup → replace) to prevent corruption
- Member database survives bot restarts via persistent CSV
- Never commit `.env` or `data/` to version control

---

## Troubleshooting

| Problem | Fix |
|---|---|
| ESP can't connect to server | Check `SERVER_URL` includes `http://` and correct port |
| LCD shows garbage | Check I2C address (0x27 or 0x3F), scan with I2C scanner sketch |
| Cards not reading | Confirm RDM6300 TX → GPIO 20, power on 5V not 3.3V |
| Bot commands not appearing | Wait 1 hour for Discord global command propagation |
| `CHANNEL_ID not found` | Enable Developer Mode in Discord, right-click channel → Copy ID |
| Time always shows `??:??` | NTP blocked on network — check firewall/DNS |
