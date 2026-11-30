# KStars extensions
## PEC-a-Boo

Extension summary
-----------------
PEC-a-Boo reads, learns, edits and writes Periodic Error Correction (PEC)
curves for OnStep/OnStepX mounts. Its best curves come from LEARN while the
mount is guided by PHD2 or Ekos's internal guider. This extension starts
PEC-a-Boo from the Ekos extension button so that LEARN runs alongside a
normal guided imaging session, with its settings and timing taken from Ekos.

Unlike the other extensions in this repository this one is not a Qt program.
The extension is a small shell script; the Ekos integration itself is part of
PEC-a-Boo (its `--ekos` mode), so it shares PEC-a-Boo's mount connection,
history and settings and ships in PEC-a-Boo's own packages.

Requirements
------------
- KStars 3.7.3 or later, on Linux.
- PEC-a-Boo with Ekos mode (`--ekos`) installed.
- An OnStepX mount that PEC-a-Boo can reach on a command channel the INDI
  driver isn't using: one of OnStepX's IP command server ports (9996-9999)
  or a second serial port.

Installing
----------
Copy these three files into the KStars extensions folder, e.g.
`~/.local/share/kstars/extensions`, and make the script executable:

```
mkdir -p ~/.local/share/kstars/extensions
cp PEC-a-Boo PEC-a-Boo.conf PEC-a-Boo.png ~/.local/share/kstars/extensions/
chmod +x ~/.local/share/kstars/extensions/PEC-a-Boo
```

Restart Ekos and choose PEC-a-Boo in the extension list. There is nothing to
build.

Configuration
-------------
`PEC-a-Boo.conf` holds:

- `minimum_kstars_version` - mandatory, do not change.
- `tooltip` - the Ekos button's tooltip.
- `pec_a_boo_path` - optional; the PEC-a-Boo program to run. Empty uses the
  installed one (`/usr/bin/pec-a-boo`, `/usr/lib/pec-a-boo/pec_a_boo`,
  `/snap/bin/pec-a-boo` or `pec-a-boo` on the `PATH`).
- `pec_a_boo_args` - optional; extra PEC-a-Boo command line arguments, added
  after `--ekos`.

Extension actions
-----------------
When launched this extension will:

1. Check that its configuration file exists and is valid.
2. Find PEC-a-Boo and replace itself with it, run as
   `pec-a-boo --ekos --kstars-version <version> <pec_a_boo_args>`.

Because the script `exec`s PEC-a-Boo, Ekos's Stop button, its 10 second
abort and the Ekos log all reach PEC-a-Boo directly. From there PEC-a-Boo:

3. Reads from Ekos which guider is in use and where the mount is.
4. Connects to the mount on a command channel the INDI driver isn't using.
5. Waits for steady guiding, then learns the periodic error over the worm
   turns that follow, leaving out dithers and other breaks.
6. Ends a pass before a meridian flip and starts another once guiding has
   settled after it.
7. Reports its progress in the Ekos log.

When Stop is clicked, PEC-a-Boo ends the pass cleanly and keeps what it
learned for review and upload.
