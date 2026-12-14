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
    x-axis ["12-13 01:00", "12-13 02:00", "12-13 03:00", "12-13 04:00", "12-13 05:00", "12-13 06:00", "12-13 07:00", "12-13 08:00", "12-13 09:00", "12-13 10:00", "12-13 11:00", "12-13 12:00", "12-13 13:00", "12-13 14:00", "12-13 15:00", "12-13 16:00", "12-13 17:00", "12-13 18:00", "12-13 19:00", "12-13 20:00", "12-13 21:00", "12-13 22:00", "12-13 23:00", "12-14 00:00", "12-14 01:00", "12-14 02:00", "12-14 03:00", "12-14 04:00", "12-14 05:00", "12-14 06:00", "12-14 07:00", "12-14 08:00", "12-14 09:00", "12-14 10:00", "12-14 11:00", "12-14 12:00", "12-14 13:00", "12-14 14:00", "12-14 15:00", "12-14 16:00", "12-14 17:00", "12-14 18:00", "12-14 19:00", "12-14 20:00", "12-14 21:00", "12-14 22:00", "12-14 23:00", "12-15 00:00"]
    y-axis "IP Count" 0 --> 30000
    line [11117, 11173, 11217, 11277, 11329, 11401, 11469, 11544, 11621, 11688, 11777, 11831, 11889, 11940, 12008, 12068, 12123, 12178, 12239, 12334, 12394, 12448, 12503, 12559, 10876, 10930, 11035, 11122, 11212, 11300, 11388, 11447, 11513, 11555, 11621, 11687, 11736, 11822, 11882, 11941, 11998, 12048, 12101, 12142, 12200, 12258, 12334, 12382]
```

> **Current count:** 12382 IPs &nbsp;|&nbsp; **Tracking since:** 2026-12-13 01:00 &nbsp;|&nbsp; **Change (period):** +1265
