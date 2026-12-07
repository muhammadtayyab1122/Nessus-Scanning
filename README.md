# 🛡️ NESSUS ESSENTIALS

### Vulnerability Assessment & Network Security Scanning

**UNIVERSITY PROJECT • KALI LINUX • TENABLE**

![Platform](https://img.shields.io/badge/Platform-Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white) ![Scanner](https://img.shields.io/badge/Scanner-Nessus%20Essentials-00A3E0?style=for-the-badge) ![Project](https://img.shields.io/badge/Project-Vulnerability%20Assessment-222222?style=for-the-badge)

---

**A practical project demonstrating the installation, configuration and use of Nessus Essentials to identify and review security-related information about a target host.**

## 📌 1. Project Overview

Nessus Essentials is a vulnerability assessment scanner from Tenable. It checks systems and services for known security weaknesses, exposed services, configuration issues and other security-related findings.

In this project, Nessus Essentials was installed and configured on **Kali Linux**. A scan was created through the Nessus web interface, and the results were reviewed under the **Hosts**, **Vulnerabilities** and **History** sections.

### Project Objectives

* Install Nessus Essentials on Kali Linux.
* Start and verify the Nessus service.
* Open and configure the Nessus web interface.
* Allow the scanner to initialize and compile its plugins.
* Create a network vulnerability scan.
* Review discovered hosts and vulnerability information.
* Understand scan status, severity and reporting sections.

## 🧰 2. Tools & Technologies

|Tool / Technology|Purpose|
|---|---|
|Kali Linux|Operating system used for the project|
|Tenable Nessus Essentials|Vulnerability assessment scanner|
|Terminal|Installation and service management|
|Web browser|Nessus configuration and scan dashboard|
|TCP port `8834`|Local Nessus web interface|

## ⚙️ 3. Nessus Installation on Kali Linux

> **Note:** Download the Kali/Debian-compatible `.deb` package from Tenable's official website. The exact package filename and version may change.

### Step 1 — Download Nessus

1. Open the official Tenable Nessus download page.
1. Select **Nessus Essentials** and the Debian/Kali-compatible Linux package.
1. Download the `.deb` installer.
1. Open a terminal and move to the directory containing the downloaded file (usually `Downloads`).

Official download: [https://www.tenable.com/downloads/nessus](https://www.tenable.com/downloads/nessus)

### Step 2 — Install the package

Use the following commands. Replace the package filename with the exact filename you downloaded:

```bash
cd ~/Downloads
sudo dpkg -i Nessus-*.deb
```

If the package reports missing dependencies, run:

```bash
sudo apt --fix-broken install
```

Then retry the package installation if required.

### Step 3 — Start Nessus

Enable Nessus to start automatically and start the service:

```bash
sudo systemctl enable nessusd
sudo systemctl start nessusd
```

Check its status:

```bash
sudo systemctl status nessusd
```

The service should show as **active (running)**. If it is not running, review the terminal output before continuing.

## 🌐 4. Initial Setup & Configuration

### Step 1 — Open the Nessus dashboard

Open a browser in Kali Linux and visit:

```text
https://localhost:8834
```

The browser may display a local/self-signed certificate warning during first access. Confirm that you are opening your own local Nessus installation before proceeding.

### Step 2 — Complete the setup wizard

1. Select **Nessus Essentials** when prompted.
1. Complete the requested registration/activation process using your own Tenable details and activation code.
1. Create the Nessus administrator account.
1. Allow Nessus to download and initialize its plugins.

### Step 3 — Wait for plugin compilation

The first initialization can take time. Nessus may display a message similar to:

> Plugins are compiling. Nessus functionality will be limited until compilation is complete.

Wait until plugin compilation and initialization finish. Avoid repeatedly restarting the service while compilation is in progress.

Useful status and maintenance commands:

```bash
sudo systemctl status nessusd
sudo /opt/nessus/sbin/nessuscli update --all
sudo systemctl restart nessusd
```

Use the update command when an update is needed and an internet connection is available. After an update, allow Nessus time to process the plugins.

## 🔍 5. Creating a Vulnerability Scan

1. Sign in to the Nessus dashboard.
1. Open **Scans**.
1. Select **New Scan**.
1. Choose **Basic Network Scan**.
1. Enter a meaningful scan name, for example:

   ```text
   Scan1
   ```1. In the **Targets** field, enter the IP address or hostname of a system you own or are explicitly authorized to assess.
1. Review the scan settings and save the scan.
1. Open the saved scan and select **Launch**.

### Important authorization requirement

Only scan systems for which you have explicit permission. The screenshots supplied with this project show the hostname `www.shahzal.org`; this README records it only as the hostname visible in the supplied demonstration screenshots. Do not repeat or launch a scan against that domain unless you own it or have written authorization from its owner. For a university lab demonstration, use your own lab machine or an instructor-approved target.

## 📊 6. Reviewing Scan Results

Nessus organizes scan information into several sections:

|Section|What it shows|
|---|---|
|**Hosts**|Systems identified during the scan|
|**Vulnerabilities**|Findings reported for discovered hosts|
|**History**|Current and previous scan executions|
|**Scan Details**|Scan policy, status, scanner and other scan metadata|

### Understanding severity

Nessus commonly groups findings by severity, such as **Critical, High, Medium, Low and Info**. An informational finding is not automatically a confirmed exploitable vulnerability. Review each finding's description, evidence, affected service and recommended remediation before drawing conclusions.

## 🖼️ 7. Project Screenshots

The following screenshots were supplied as evidence of the Nessus interface and scan workflow.

### Screenshot 1 — Scan History

The History tab shows the scan entry and its status as **Running** in the captured view.

![Nessus scan history](assets/01-scan-history-running.png)

### Screenshot 2 — Discovered Host

The Hosts tab shows one discovered host. The hostname visible in the screenshot is `www.shahzal.org`.

![Nessus host discovery](assets/02-host-discovery.png)

### Screenshot 3 — Vulnerability Overview

The Vulnerabilities tab displays informational findings, including service detection, port-scanner and web-server-related categories in the captured view.

![Nessus vulnerability overview](assets/03-vulnerability-overview.png)

> **Screenshot interpretation:** These are snapshots captured while the scan status was still shown as **Running**. They demonstrate the scan interface and findings visible at that moment; they should not be presented as a completed final report. The screenshots show informational (`INFO`) entries. They do not, by themselves, establish that a critical or exploitable vulnerability was found.

## 🧪 8. Basic Troubleshooting

|Issue|Suggested action|
|---|---|
|Nessus page does not open|Check `sudo systemctl status nessusd` and confirm the service is running.|
|Browser cannot connect to `localhost:8834`|Confirm the address is exactly `https://localhost:8834` and check the service status.|
|Plugins are compiling|Wait for initialization to finish; first-time compilation can take a while.|
|Nessus needs an update|Ensure internet connectivity, then use the Nessus CLI update command shown above.|
|Scan remains in Running state|Give it time; check the History tab and scan details for status changes.|

## 🔐 9. Security Notes & Best Practices

* Obtain written permission before scanning any third-party system.
* Start with a small, approved lab target.
* Keep Nessus and its plugins updated.
* Do not treat every informational result as a vulnerability.
* Validate findings and document evidence before recommending remediation.
* Do not publish scan reports containing private IPs, usernames, host details or other sensitive information.

## ✅ 10. Conclusion

This project demonstrates the basic workflow of using Nessus Essentials on Kali Linux: installation, service management, initial configuration, plugin initialization, scan creation and review of scan results.

It provides practical exposure to vulnerability assessment and helps develop an understanding of how security scanners identify hosts, enumerate services and present security-related findings. The screenshots document the Nessus dashboard and the scan information visible during the captured session.

---

## PROJECT PREPARED BY

# Muhammad Tayyab

**Nessus Essentials — Vulnerability Assessment Project**

*Kali Linux • Tenable Nessus Essentials • Network Security*
