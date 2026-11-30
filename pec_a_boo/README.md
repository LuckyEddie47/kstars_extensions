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
- KStars 3.7.3 or later, on Linux. Ekos mode was tested with KStars 3.8.4.
- PEC-a-Boo with Ekos mode (`--ekos`) installed.
- An OnStepX mount that PEC-a-Boo can reach on a command channel the INDI
  driver isn't using. With an OnStep mount on TCP in Ekos's INDI setup this
  is found for you: PEC-a-Boo uses the same address on a port the driver
  isn't using (9998, 9997, 9996, then 9999). Otherwise, e.g. a mount on USB
  serial only, name the channel with `--mount` in `pec_a_boo_args` (a second
  serial port, or one of OnStepX's IP ports).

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
  after `--ekos`:
  - `--mount tcp:HOST:PORT` or `--mount serial:DEVICE[@BAUD]` - the mount's
    command channel, when Ekos mode can't find one.
  - `--passes N` - how many LEARN passes to run.
  - `--on-finish review|save|upload` - leave the learned curve for review
    (the default), make it the result, or back up the mount and upload it.
  - `--guider phd2[:HOST[:PORT]] | log[:FOLDER] | none` - use this guider
    feed instead of the one Ekos is set up with.

  An option PEC-a-Boo doesn't know stops it (exit code 2) with its usage in
  the Ekos log, which usually means a PEC-a-Boo too old for Ekos mode.
  `--control` can't be used with `--ekos`.

Don't add `runDetached=true` to the `.conf`: it would cut PEC-a-Boo off from
the Stop button and the Ekos log. Ekos matches that text anywhere in a line
of the `.conf`, and then starts the extension detached, so the script's
refusal goes to KStars's own output instead of the Ekos log. What you see
is only "Extension 'PEC-a-Boo' failed to start, aborting" in the Ekos log,
and the extension list stays greyed out until Ekos is restarted. If you
see that, check the `.conf` for that text, remove it and restart Ekos.

Extension actions
-----------------
When launched this extension will:

1. Check that its configuration file exists and is valid.
2. Find PEC-a-Boo and replace itself with it, run as
   `pec-a-boo --ekos <pec_a_boo_args>`.

Because the script `exec`s PEC-a-Boo, Ekos's Stop button and the Ekos log
reach PEC-a-Boo directly, and PEC-a-Boo is running within the 1 second Ekos
allows an extension to start. Anything PEC-a-Boo prints, on stdout or
stderr, appears in the Ekos log. From there PEC-a-Boo:

3. Reads from Ekos which guider is in use (PHD2 or the internal guider) and,
   for an OnStep mount on TCP, the mount's address.
4. Connects to the mount on a command channel the INDI driver isn't using.
5. Waits for steady guiding, then learns the periodic error over the worm
   turns that follow, leaving out dithers and other breaks.
6. Runs one LEARN for the whole session. It holds learning from 2 minutes
   before a meridian flip Ekos will make, and carries on once the guiding
   has settled after the flip.
7. Reports its progress in the Ekos log.

When Stop is clicked, or the Scheduler shuts down, PEC-a-Boo saves any curve
it has learned and quits. An upload asked for with `--on-finish upload`
becomes a plain save, so nothing is written to the mount at Stop. If it
hasn't quit 10 seconds after Stop, Ekos turns the button into an abort
button that kills it.

A note on the KStars version
----------------------------
The KStars handbook says Ekos passes its version to an extension as the
first argument. KStars 3.7 and 3.8 start extensions with no arguments
(`extensions::run` in `kstars/ekos/extensions.cpp`), and check
`minimum_kstars_version` themselves before listing an extension. The script
checks and passes on a version (`--kstars-version`) only if it is given one.
