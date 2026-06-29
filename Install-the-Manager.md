# Install the Manager

**What you'll do:** download the installer, run it, and get the manager open for the first time.

## Before you begin

- Windows 10 (21H2+) or Windows 11. See [[What You Need]] for the full checklist.

## Steps

### 1. Download the installer

Go to the [Releases](../../releases) page and download the latest `AIM-Cockpit-Manager-vX.X.X-Setup.exe`. Pick the most recent version at the top of the list.

### 2. Run the installer

Double-click the downloaded file. The installer is EV code-signed by **Invictus Machine LLC** (the company behind Invictus Cockpit Systems), so Windows opens it without an "Unknown publisher" warning.

First it asks how to install. Choose **Install for me only (recommended)** — this installs just for your account and needs no administrator rights, so you won't see a User Account Control prompt. (Install for all users requires admin and isn't needed.)

![The Select install mode dialog with Install for me only recommended](images/install-mode.png)

> [!TIP]
> To confirm the file is genuine before running it, right-click it → **Properties** → **Digital Signatures** — the signer should be listed as **Invictus Machine LLC**. If it isn't signed, re-download it from the [Releases](../../releases) page.

### 3. Complete the installer

Click through the wizard — the default options are fine. It installs to your user profile (`%LocalAppData%\Programs\AIM Cockpit Manager`, no admin needed) and adds a Start Menu entry and an optional desktop shortcut.

![Setup wizard Select Destination Location page showing the per-user install path](images/install-wizard.png)

### 4. Launch the manager

Open **AIM Cockpit Manager** from the Start Menu or desktop shortcut.

On the very first launch, Windows Defender Firewall may ask whether to allow the app on your network. Click **Allow access** and make sure the **Private networks** box is checked. The manager needs to listen for boards on your cockpit network; if you dismiss or block this prompt, boards won't appear — see [[Troubleshooting]] if that happens.

![Windows Defender Firewall prompt asking whether to allow AIM Cockpit Manager](images/install-firewall-prompt.png)

### 5. Check for updates

The manager checks for a newer version each time it launches. If an update is available, a banner appears across the top of the window. You can install updates from there — no need to re-download the installer from the releases page.

## Check it worked

The manager should open to the **Network** page and show a status bar at the bottom. It's normal to see "No boards connected" at this point — you haven't set up the network yet.

## If something's wrong

| Problem | Fix |
|---|---|
| Windows SmartScreen says the app is unrecognized | Re-download from the [Releases](../../releases) page, then check **Properties → Digital Signatures** shows **Invictus Machine LLC**. If it does, click **More info → Run anyway**. |
| Installer won't run / Windows blocks it | Right-click the installer → **Properties** → **Unblock** → try again. |
| Manager won't open after install | Check Start Menu for "AIM Cockpit Manager." If it's not there, re-run the installer. |
| Boards not appearing after launch | Continue to [[Set Up the Cockpit Network]] — discovery needs the network configured first. |

---

**Next:** [[Set Up the Cockpit Network]]
