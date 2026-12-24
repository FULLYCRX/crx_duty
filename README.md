# `crx_duty` — Universal Duty & Staff Logging System

**`crx_duty`** is a lightweight, plug-and-play FiveM duty management and Discord webhook logging system built for **QBCore**, **QBox (`qbx_core`)**, and **ESX**. It provides universal `/onduty` and `/offduty` commands for all jobs, a restricted `/staffduty` command for server staff, automatic shift-duration tracking, and seamless integration with external duty points such as `ps-mdt` and `wasabi_police`.

---

## ✨ Features

- **Multi-Framework Support:** Auto-detects or configures directly for **QBCore**, **QBox (`qbx_core`)**, and **ESX** (including ESX `offpolice` / `offambulance` job-swap setups).
- **Universal Job Duty Commands:** Players can use `/onduty` and `/offduty` for any non-blacklisted job.
- **Staff Duty Mode (`/staffduty`):** Restricted exclusively to QBCore/QBox permission groups (`admin`, `god`, etc.) and txAdmin ACE permissions (`txadmin.operator`, `txadmin.admin`, `command.tx`).
- **Dual Discord Webhooks:**
  - **Staff Webhook:** Logs **only** `/staffduty` clock-ins, clock-outs, shift duration, and disconnects.
  - **LEO / Emergency Services Webhook:** Logs detailed clock-in/out embeds for configured departments (`Config.PoliceJobs`) including **Character Name**, **Citizen ID**, **Discord**, **Job**, **Rank**, **Time On**, **Time Off**, **Total Duration**, and **Extra Info**.
- **External Duty & Job Update Detection:** Automatically detects and logs duty changes triggered outside of commands (e.g., `ps-mdt`, `wasabi_police`, `qb-policejob` duty zones, or admin `/setjob`).
- **Auto Off-Duty on Character Switch / Disconnect:** Automatically ends active LEO and Staff shifts and logs total shift duration if a player switches characters (`qb-multicharacter`) or disconnects from the server.
- **Developer Exports & Statebags:** Includes server exports and player statebags so other scripts can check staff duty status in real time.

---

## 📦 Folder Structure

```text
crx_duty/
├── fxmanifest.lua
├── config.lua
├── client.lua
├── server.lua
└── README.md
```

---

## 🛠️ Installation

1. **Download / Create the Resource**
   Place the `crx_duty` folder inside your server's `resources` directory.

2. **Configure `config.lua`**
   - Set `Config.Framework` (`'auto'`, `'qb'`, `'qbox'`, or `'esx'`).
   - Add your Discord webhook URLs under `Config.Webhooks.Staff` and `Config.Webhooks.Police`.
   - Customize `Config.PoliceJobs`, `Config.StaffGroups`, and `Config.StaffAcePermissions` to match your server setup.

3. **Add to `server.cfg`**
   Ensure `crx_duty` starts **after** your core framework:
   ```cfg
   ensure qb-core # or qbx_core / es_extended
   ensure crx_duty
   ```

4. **Restart Your Server**
   Restart the server or run `refresh` followed by `ensure crx_duty` in the live console.

---

## ⚙️ Configuration (`config.lua`)

```lua
Config = {}

-- Framework: 'auto' | 'qb' | 'qbox' | 'esx'
Config.Framework = 'auto'

-- Notification system: 'auto' | 'ox' | 'qb' | 'esx' | 'chat'
Config.Notify = 'auto'

-- Command names
Config.Commands = {
    OnDuty = 'onduty',
    OffDuty = 'offduty',
    StaffDuty = 'staffduty'
}

-- Jobs excluded from using /onduty and /offduty
Config.BlacklistedJobs = {
    ['unemployed'] = true,
}

-- ESX ONLY: Map on-duty jobs to off-duty job names if your server uses separate job entries
Config.ESXOffDutyMap = {
    -- ['police'] = 'offpolice',
    -- ['ambulance'] = 'offambulance',
}

-- Emergency Services / LEO jobs that trigger the Police Webhook
Config.PoliceJobs = {
    ['police'] = true,
    ['bcso'] = true,
    ['lssd'] = true,
    ['sasp'] = true,
    ['sahp'] = true,
    ['sast'] = true,
    ['fib'] = true,
    ['noose'] = true,
    ['lsfd'] = true,
    ['ambulance'] = true,
}

-- Staff Permissions (QBCore/QBox groups + txAdmin ACE permissions)
Config.StaffGroups = {
    'admin',
    'god',
}

Config.StaffAcePermissions = {
    'command.tx',
    'txadmin.operator',
    'txadmin.admin',
}

-- Discord Webhooks
Config.Webhooks = {
    Staff = 'YOUR_STAFF_WEBHOOK_HERE',   -- Logs ONLY /staffduty toggles
    Police = 'YOUR_POLICE_WEBHOOK_HERE', -- Logs ONLY Config.PoliceJobs duty changes
    BotName = 'crx_duty Logs',
    Avatar = '',                         -- Direct image URL (.png, .jpg, .webp)
}
```

---

## 💬 Commands

| Command | Permission | Description |
| :--- | :--- | :--- |
| `/onduty` | All non-blacklisted jobs | Clocks the player **on duty** for their current job and logs LEO/EMS shifts. |
| `/offduty` | All non-blacklisted jobs | Clocks the player **off duty** for their current job and logs total shift duration. |
| `/staffduty` | QBCore/QBox Staff or txAdmin | Toggles **Staff Duty** on/off and logs exclusively to the Staff Discord webhook. |

---

## 📋 Discord Webhook Format (LEO / Emergency Services)

When an officer or medic clocks off duty (or switches characters / disconnects), `crx_duty` posts a formatted shift summary:

```text
Character Name: Christian Chase
Citizen ID: BCD81444
Discord: @A-01 | I_AM_FULLYCRX (ID: 1354656934590156834)
Job: LSFD
Rank: Paramedic

Time On: 03:15:54
Time Off: 03:59:49
Total Duration: 0h 43m 55s
Extra Info: Job updated/Changed status
```

---

## 🔌 Exports & Statebags

### Server Export
Check whether a player is currently on Staff Duty from any server-side script:

```lua
local onStaffDuty = exports.crx_duty:IsStaffOnDuty(source)
if onStaffDuty then
    -- Player is currently clocked in as staff
end
```

### Shared Statebag (Client & Server)
Check staff duty status using FiveM statebags:

```lua
-- Server-side
local isStaff = Player(source).state.crx_staffduty

-- Client-side
local isStaff = LocalPlayer.state.crx_staffduty
```

---

## 📝 Credits

- **Author:** `I_AM_FULLYCRX`
- **Resource:** `crx_duty` (`v1.0.0`)
