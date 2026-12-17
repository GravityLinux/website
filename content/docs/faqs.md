---
title: "FAQs"
subtitle: "Frequently Asked Questions"
weight: 3
---

## My installer finished, but how do I boot Gravity?

Follow the installer's last instructions - turn the machine entirely off, wait 20 seconds, and then press and hold the power button (which is the same as the Touch ID button if you have it) for 10 seconds. You should see the screen go from "Continue holding for startup options..." to "Loading startup options...", and then finally go to the actual startup options screen.

Once you are in the startup options screen, select the Gravity option and then select Continue.

If you don't see Gravity, go back to macOS (it is probably called "Macintosh HD") and re-run the installer.

## How do I get back to macOS?

With the Mac turned off, hold down the power button for ten seconds to see startup options (as you did during installation), and then select macOS (likely called "Macintosh HD") from there.

## Can I remove macOS entirely?

No. Right now, Gravity only supports dual-booting with macOS.

## How do I switch back to macOS booting by default?

Go into the startup options screen, select "Options", and provide your (macOS) password to get into the recovery environment. From there, select the Apple icon in the menu bar and then Startup Disk, and pick your macOS entry (usually "Macintosh HD"). It will boot into macOS and will now do so by default.

You can still boot into Gravity on demand using the startup options menu, and if you want to switch back to booting Gravity by default, repeat the process above but select Gravity in the Startup Disk menu.

## How do I install Steam?

Gravity ships a customized Steam that already has binary translation (from x86 to Apple Silicon) configured; you can install it with:

```
sudo dnf install -y steam
```

Once it has installed, launch it and give it some time to download and configure the Steam client. Binary translation isn't perfect; many games will run but some may not.

## How do I set up Touch ID under Gravity?

We do not support Touch ID yet; we have to be very careful implementing support for it as it's one of the few elements we have to share with macOS. Testing and work is ongoing but there is no target date.

## Will Gravity ever support M1 - M3 Apple devices?

Never say never, but we are currently focusing on M4 and later as other projects already exist that handle M1 - M3, and focusing on more modern generations reduces the amount of hardware we need to test for each release.

## When will you support my hardware?

When we can. Testing on real hardware takes time and actually having the hardware; if you want to speed things up, consider donating to our [GitHub Sponsors](https://github.com/sponsors/ADevWithAnIdea) - or, if you have a device you would like to donate to us, please contact us on [Discord](https://discord.gg/jcmqxjZzyR).
