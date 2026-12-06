[![Back to Homelab](https://img.shields.io/badge/%E2%86%90%20Back%20to%20Homelab-0969da?style=for-the-badge)](../README.md)

<div align="center">

# 🎬 Jellyfin Media Server

**JBTech Studios: a private, self-hosted media server for family and friends.**

![Active](https://img.shields.io/badge/-Active-2ea44f?style=flat-square)
![Jellyfin](https://img.shields.io/badge/Jellyfin-00A4DC?style=flat-square&logo=jellyfin&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)
![Twingate](https://img.shields.io/badge/Twingate-000000?style=flat-square)

</div>

---

## 📖 Overview

JBTech Studios is a Jellyfin server running on a repurposed PC with Ubuntu Desktop. It's used by people who aren't tech-savvy, so the design goal is simple: **it should work without manual steps on anyone's end.**

- **Private by default:** the server is not exposed to the internet. Remote users, including some abroad, connect through Twingate.
- **Power-aware:** the machine reduces power use when idle while Jellyfin stays reachable.

## 🧭 Contents

- [Architecture](#-architecture)
- [Server Setup](#-server-setup)
- [Remote Access with Twingate](#-remote-access-with-twingate)
- [Power Management](#-power-management)
- [How Users Connect](#-how-users-connect)

## 🗺️ Architecture

```
 User device ──► Twingate client ──► Twingate network ──► Connector ──► Jellyfin (JBTech Studios)
```

| Component     | Details                               |
| ------------- | ------------------------------------- |
| Host          | Old PC running Ubuntu Desktop         |
| Media server  | Jellyfin                              |
| Remote access | Twingate (connect, watch, disconnect) |

## 🛠️ Server Setup

1. Install Ubuntu Desktop on the host PC and apply updates.
2. Install Jellyfin using the official install script:
    ```bash
    curl https://repo.jellyfin.org/install-debuntu.sh | sudo bash
    ```
3. Confirm the service is running:
    ```bash
    sudo systemctl status jellyfin
    ```
4. Open `http://<server-ip>:8096` from a device on the local network and finish the setup wizard.
5. Add your media libraries and create a user account for each person.
6. Set the server name to **JBTech Studios**:
    - Open **Dashboard → General** and enter **JBTech Studios** as the server name.
    - Optional: add a short login message under the branding settings (for example, "Welcome to JBTech Studios") so users know they're in the right place.
    - Save, then confirm the new name appears on the sign-in screen.

## 🔐 Remote Access with Twingate

Remote users reach the server through Twingate instead of port forwarding.

1. Create a Twingate network and add the Jellyfin server as a **Resource**.
2. Install a Twingate **Connector** on the local network.
3. Assign each user access to the Jellyfin resource.
4. Twingate sends each new user a sign-in email about 24 hours after they're added.

## ⚡ Power Management

The PC suspends after inactivity, which makes Jellyfin unreachable until someone wakes it manually. The goal is to keep the server available while still saving power where possible.

### 1. Stop the machine from suspending

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Confirm with `systemctl status sleep.target`, which should say **masked**. To undo it, run the same command with `unmask`.

### 2. Spin down the hard drive when idle

1. **Find your spinning drives.**

    ```bash
    lsblk -d -o NAME,ROTA,MODEL
    ```

    A `ROTA` value of `1` is a spinning hard drive and `0` is an SSD. Note the device name (for example `sda`) of the drive that holds your media.

2. **Install hdparm and test a spin-down timeout.**

    ```bash
    sudo apt install hdparm
    sudo hdparm -S 120 /dev/sdX
    ```

    The `-S` option sets how long the drive sits idle before the motor shuts off. A value of `120` is 10 minutes. Replace `sdX` with your drive.

3. **Check that it works.**

    ```bash
    sudo hdparm -C /dev/sdX
    ```

    After 10 idle minutes the drive should report **standby**.

4. **Make it survive reboots.** Create `/etc/udev/rules.d/69-hdparm.rules`:
    ```
    ACTION=="add|change", SUBSYSTEM=="block", KERNEL=="sdX", RUN+="/usr/bin/hdparm -S 120 /dev/sdX"
    ```
    Then reload the rules:
    ```bash
    sudo udevadm control --reload
    ```

## 👥 How Users Connect

1. Open **Twingate** and click **Connect**.
2. Open **Jellyfin** and sign in to JBTech Studios.
3. When finished watching, open Twingate and click **Disconnect** so the VPN isn't running all the time.

---

[![Back to Homelab](https://img.shields.io/badge/%E2%86%90%20Back%20to%20Homelab-0969da?style=for-the-badge)](../README.md)
