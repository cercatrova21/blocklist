# 🍯 Blocklist – Fresh From the Honeypot

---

## What is this?

An automatically updated list of IP addresses that apparently have nothing better to do than attack my honeypot.

These addresses have voluntarily – and with impressive consistency – decided to attack a server that **exists solely to be attacked**. Congratulations. 🎉

---

## How does it work?

```
Attacker:   "I'm gonna hack this server!"
Honeypot:   *notes down IP address*
Attacker:   *feels like a hacker*
Honeypot:   "Thank you for your submission. Have a lovely day."
```

This list is automatically updated every 60 minutes. The entries come from an Elasticsearch server that diligently logs all connection attempts from the past 7 days. Somewhere out there, a Russian port scanner is unknowingly contributing to an open-source project.

---

## What do I do with this list?

I block all these IPs on my production servers via nginx. But the list is also perfect for use in firewall solutions like **pfSense** or **OPNsense** – see below.

---

## Files

| File | Contents |
|---|---|
| `attacker_ips.txt` | The Hall of Shame – updated fresh daily |

---

## Using this list in pfSense

pfSense can automatically fetch and block IP lists using the **pfBlockerNG** package.

**1. Install pfBlockerNG**
Navigate to `System → Package Manager → Available Packages`, search for `pfBlockerNG` and install it.

**2. Add a new IP feed**
Go to `Firewall → pfBlockerNG → IP → IPv4` and click **Add**.

**3. Configure the feed**

| Field | Value |
|---|---|
| Name | `HoneypotBlocklist` |
| Description | `Fresh honeypot attacker IPs` |
| Source URL | `https://raw.githubusercontent.com/cercatrova21/blocklist/main/attacker_ips.txt` |
| Format | `Auto` |
| Action | `Deny Both` (or `Deny Inbound`) |

**4. Apply**
Go to `Firewall → pfBlockerNG → Update` and run a forced update. The IPs will now be blocked automatically and refreshed on your chosen schedule.

---

## Using this list in OPNsense

OPNsense handles IP blocklists natively through its built-in **Alias** and **Firewall Rule** system – no extra package needed.

**1. Create an Alias**
Go to `Firewall → Aliases` and click **+Add**.

| Field | Value |
|---|---|
| Name | `HoneypotBlocklist` |
| Type | `URL Table (IPs)` |
| URL | `https://raw.githubusercontent.com/cercatrova21/blocklist/main/attacker_ips.txt` |
| Refresh Interval | `1` (in days, or set to your preference) |
| Description | `Fresh honeypot attacker IPs` |

Click **Save** and then **Apply**.

**2. Create a Firewall Rule**
Go to `Firewall → Rules → WAN` and click **+Add**.

| Field | Value |
|---|---|
| Action | `Block` |
| Interface | `WAN` |
| Source | `HoneypotBlocklist` |
| Description | `Block honeypot attacker IPs` |

Click **Save** and **Apply Changes**. OPNsense will now automatically fetch the latest list and block all listed IPs at the firewall level.

---

## Frequently Asked Questions

**Is my IP in here?**
If you're asking, probably not. If you're *not* asking but still want to know: `grep "your.ip.here" attacker_ips.txt`

**Can I use this list?**
Please do. The more people block these IPs, the more frustrated the operators of these port scanners will be. That's the whole point.

**Are real humans being blocked?**
Possibly. But anyone with a legitimate reason to scan my honeypot is welcome to get in touch.

**How often is the list updated?**
Every 60 minutes. The attackers never sleep, so neither does the cronjob.

---

## IP Count Over Time

<!-- CHART_START -->
```mermaid
xychart-beta
    title "Blocklist IP Count Over Time"
    x-axis ["12-31 01:00", "12-31 02:00", "12-31 03:00", "12-31 04:00", "12-31 05:00", "12-31 06:00", "12-31 07:00", "12-31 08:00", "12-31 09:00", "12-31 10:00", "12-31 11:00", "12-31 12:00", "12-31 13:00", "12-31 14:00", "12-31 15:00", "12-31 15:13", "12-31 16:00", "12-31 17:00", "12-31 18:00", "12-31 19:00", "12-31 20:00", "12-31 21:00", "12-31 22:00", "12-31 23:00", "01-01 00:00", "01-01 01:00", "01-01 02:00", "01-01 03:00", "01-01 04:00", "01-01 05:00", "01-01 06:00", "01-01 07:00", "01-01 08:00", "01-01 09:00", "01-01 10:00", "01-01 11:00", "01-01 11:27", "01-01 12:00", "01-01 13:00", "01-01 14:00", "01-01 15:00", "01-01 16:00", "01-01 17:00", "01-01 18:00", "01-01 19:00", "01-01 20:00", "01-01 21:00", "01-01 22:00"]
    y-axis "IP Count" 0 --> 30000
    line [11147, 11228, 11302, 11387, 11475, 11550, 11627, 11723, 11788, 11859, 11914, 11995, 12050, 12123, 12191, 12201, 12303, 12388, 12439, 12498, 12568, 12623, 12682, 12734, 12792, 11342, 11411, 11529, 11607, 11667, 11740, 11803, 11878, 11944, 12007, 12064, 12086, 12117, 12161, 12226, 12275, 12337, 12399, 12454, 12499, 12543, 12592, 12656]
```

> **Current count:** 12656 IPs &nbsp;|&nbsp; **Tracking since:** 2026-12-31 01:00 &nbsp;|&nbsp; **Change (period):** +1509
