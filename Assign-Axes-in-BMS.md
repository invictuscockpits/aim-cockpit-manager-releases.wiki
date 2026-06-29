# Assign Axes in BMS

Volume knobs, trim wheels, and other continuously-variable controls appear as **axes** on the AIM Ghost Joystick devices. Unlike buttons, BMS doesn't automatically bind axes from the keyfile — you assign each one once in BMS's controller setup.

## Before you begin

- The keyfile is loaded and BMS is running. See [[Load the Keyfile]].
- You have the **control map export** open for reference — it lists every analog control, which AIM Ghost Joystick device it's on, and which axis number it uses. To generate it, open **Setup BMS keyfile** in the manager and click **Export control map**.

## Steps

1. In BMS, go to **Setup → Controllers**.
2. Select the AIM Ghost Joystick device from the device list.
3. Locate the BMS function you want to bind (e.g., "AUDIO ICS Volume").
4. Move the physical control on your cockpit panel — the axis column highlights the active axis.
5. Click the BMS function and confirm the binding.
6. Repeat for each analog control.

Once assigned, axis bindings are saved as part of your BMS setup. You only need to redo this if you re-export the keyfile with a different axis allocation, or if your setup files are reset.

> [!NOTE]
> The control map export includes an "Axis" column for every analog control. Print it and keep it at your bench — it saves time hunting for axes in BMS's controller list.

---

**See also:** [[Load the Keyfile]], [[Set Up Falcon BMS]]
