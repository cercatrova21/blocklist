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
    x-axis ["12-10 03:00", "12-10 04:00", "12-10 05:00", "12-10 06:00", "12-10 07:00", "12-10 08:00", "12-10 09:00", "12-10 10:00", "12-10 11:00", "12-10 12:00", "12-10 13:00", "12-10 14:00", "12-10 15:00", "12-10 16:00", "12-10 17:00", "12-10 18:00", "12-10 19:00", "12-10 20:00", "12-10 21:00", "12-10 22:00", "12-10 23:00", "12-11 00:00", "12-11 01:00", "12-11 02:00", "12-11 03:00", "12-11 04:00", "12-11 05:00", "12-11 06:00", "12-11 07:00", "12-11 08:00", "12-11 09:00", "12-11 09:20", "12-11 09:21", "12-11 10:00", "12-11 11:00", "12-11 12:00", "12-11 13:00", "12-11 14:00", "12-11 15:00", "12-11 16:00", "12-11 17:00", "12-11 18:00", "12-11 19:00", "12-11 20:00", "12-11 21:00", "12-11 22:00", "12-11 23:00", "12-12 00:00"]
    y-axis "IP Count" 0 --> 30000
    line [10041, 10129, 10224, 10286, 10342, 10406, 10473, 10558, 10628, 10705, 10775, 10829, 10896, 10959, 11009, 11058, 11125, 11178, 11222, 11277, 11331, 11376, 11384, 11443, 11495, 11557, 11613, 11666, 11726, 11767, 11829, 11841, 11844, 11870, 11923, 11968, 12042, 12083, 12118, 12180, 12225, 12268, 12317, 12409, 12447, 12473, 12515, 12548]
```

> **Current count:** 12548 IPs &nbsp;|&nbsp; **Tracking since:** 2026-12-10 03:00 &nbsp;|&nbsp; **Change (period):** +2507
