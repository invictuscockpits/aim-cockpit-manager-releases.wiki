# Cockpit Displays in BMS

**What you'll do:** configure BMS to send your MFD, DED, RWR, EHSI, and HUD views to your secondary monitors.

## Before you begin

- BMS is installed. The RTTRemote package lives at `[BMS install]\Tools\RTTRemote\`. If that folder doesn't exist, it may not have been included in your BMS installation — check your BMS version.
- You have already assigned your monitors in the **Multi-Display Management** dialog. The role assignments (Left MFD, Right MFD, DED, etc.) are shared with DCS — you set them once and use them for both sims. See [[Cockpit Displays in DCS]] for how to set this up.

## How BMS display output works

BMS's cockpit displays reach your secondary monitors through two separate pieces:

**RTTRemote** is a BMS tool package included in your BMS installation at `[BMS install]\Tools\RTTRemote\`. It provides the configuration file (`RTTClient.ini`) that defines which cockpit displays to show and where on your desktop.

**RTTClient** (`RTTClient64.exe`, inside the RTTRemote folder) is an application you run separately alongside BMS. It reads the cockpit display textures that BMS exports in real time and renders them into positioned windows on your secondary monitors.

For this to work, three things must be in place:

1. BMS must export its cockpit display textures — controlled by `g_bExportRTTTextures 1` in `Falcon BMS User.cfg`.
2. `RTTClient.ini` must have entries for each display you want to show, with the correct pixel coordinates.
3. RTTClient (`RTTClient64.exe`) must be running.

The manager handles all three automatically when you click **APPLY BMS DISPLAYS** — no manual file editing required.

## Steps

### 1. Open the display setup

On the manager home page, find the **DISPLAY MANAGEMENT** card and click **Setup displays**.

In the **3. EXPORT** section at the bottom of the dialog, you'll see the **APPLY BMS DISPLAYS** button and a BMS status line.

### 2. Check the status

The status line shows:

- **BMS display helper not found** — RTTRemote isn't installed at the expected path. Check your BMS installation.
- **BMS displays: not applied yet** — RTTRemote is found but not yet configured.
- **BMS displays: update available** — configured but your role assignments have changed since the last apply.
- **BMS displays: installed** — configured and current.

The **APPLY BMS DISPLAYS** button is only enabled when RTTRemote is found.

### 3. Apply BMS displays

Click **APPLY BMS DISPLAYS**. The manager:

- Writes `[BMS install]\Tools\RTTRemote\RTTClient.ini` with a display entry for each assigned role at the pixel coordinates the dialog calculated.
- Enables RTT texture export by writing `g_bExportRTTTextures 1` to `Falcon BMS User.cfg`.

> [!NOTE]
> The export flag goes in `Falcon BMS User.cfg`, not the base `Falcon BMS.cfg`. This is intentional — the User.cfg takes precedence and is honored even when you launch BMS "without any Setup override."

The status line updates to **BMS displays: installed**.

> [!IMPORTANT]
> **Always launch BMS using "Launch without any Setup override."**
>
> Launching with a Setup override causes BMS to rewrite its cfg — which overwrites the texture export settings the manager just applied. Your displays go black and your keyfile gets clobbered at the same time. "Launch without any Setup override" is the only safe launch mode for cockpit builders.

### 4. Start RTTClient

RTTClient (`RTTClient64.exe`) must be running for the displays to appear. You can start it manually or have the manager launch it automatically.

**Manual:** Navigate to `[BMS install]\Tools\RTTRemote\` and run `RTTClient64.exe`. It appears in your system tray.

**Automatic:** In the manager, go to **Settings** and enable **Auto-launch BMS display tool**. The manager detects when BMS starts running and launches RTTClient automatically.

### 5. Launch BMS and fly

Start BMS using **"Launch without any Setup override."** Load into a mission. Your secondary monitors should show the assigned cockpit views once you're in the cockpit.

> [!NOTE]
> RTTClient only receives textures while BMS is actively rendering a cockpit. The display windows are present from when RTTClient starts, but they show the cockpit view only once you're loaded into a mission.

## Check it worked

Each assigned monitor should display its cockpit view — Left MFD, Right MFD, DED, and so on. RTTClient will be visible in the system tray.

The dialog's BMS status line reads **BMS displays: installed**.

## If something's wrong

| Problem | Fix |
|---|---|
| APPLY BMS DISPLAYS button is grayed out | RTTRemote not found. Check that `[BMS]\Tools\RTTRemote\RTTClient64.exe` exists. |
| Displays are black after launching BMS | BMS was likely launched with a Setup override, resetting User.cfg. Re-apply in the manager, then relaunch BMS without override. |
| RTTClient is in the tray but displays show nothing | Make sure you're loaded into a mission — BMS only exports cockpit textures once an aircraft is active. |
| Display is assigned but doesn't appear on that monitor | Check that RTTClient is running (system tray). If it's not there, start it manually or enable auto-launch in Settings. |
| Status shows "BMS displays: update available" | Monitor assignments changed since you last applied. Click APPLY BMS DISPLAYS again and relaunch BMS. |

---

**See also:** [[Cockpit Displays in DCS]], [[Set Up Falcon BMS]], [[Load the Keyfile]]
