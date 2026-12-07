---
title: "Linux For All M4 Class Macs with Vulkan 1.4; Significant M5 Progress; Gravity Linux Release/Progress Update"
date: 2026-12-06
draft: false
summary: "Alpha release for all M4-class Macs and MacBook Neo with Vulkan 1.4 AAA gaming, beatdropd audio, a new Swift GUI installer, and M5 progress."
---

Since the last Gravity Linux progress update, we have made a comical amount of
progress:

- Support for all M4 class devices and MacBook Neo with multiple desktop environments
- Vulkan 1.4 with AAA gaming support
- Completely overhauled audio stack
- New GUI installer
- M5 RE is complete with imminent Alpha support for M5 Macbook Air

## M4 Release

We are proud to announce the Alpha release of Gravity Linux for all M4 Class
Macs and the MacBook Neo. There are some limitations (listed below). Notably,
all devices not tested by a member of our core team are temporarily gated
behind a togglable Developer Mode flag in our installer. That said, on the
devices we do own, all major features, including display out and Thunderbolt,
work and have been tested.

Additionally, we now ship with the option to choose between KDE (our most well
tested DE), GNOME, and Sway.

You can install this release by running the following command from macOS:

```
curl -fsSL https://install.gravitylinux.org | sh
```

### Known Limitations

- The fingerprint reader does not work.
- Power consumption is slightly higher than macOS currently.
- On the MacBook Neo, the 6GHz wifi band can be flaky.

Additionally, due to lack of hardware, many devices have not been tested and
the support we provide is based on extrapolating what should exist based off
what we can tell from data alone. The devices we have tested are:

- 16in M4 Max MacBook Pro
- 13in M4 MacBook Air
- M4 Mac Mini
- MacBook Neo

Every other device is untested by our core team, including any M4 Pro class
device, any iMac, and any 14in MacBook Pro. These devices may have bugs that
are not present in devices we have tested. Accordingly, they are gated behind
a developer mode flag in our installer; once they have undergone community
testing, this flag will be removed.

## AAA Gaming on Gravity Linux

This is the result of extensive work, notably, adding support
for Vulkan 1.4 and D3D12 to our GPU driver. Here it is running Elden Ring on
the M4 MacBook Air:

![Elden Ring running at 1080p on an M4 MacBook Air under Gravity Linux](/images/elden-ring.png)

In our testing, we found that most modern AAA games run with more than
acceptable speeds. For example, Elden Ring consistently runs at 30FPS at 1080p
on the 13in M4 Air (a passively cooled iGPU). Additionally, while we expect
that more bugs will be found by various games we have not tested, the driver
itself has been remarkably stable across our testing.

Here it is running Skyrim on the MacBook Neo:

![Skyrim running on the MacBook Neo under Gravity Linux](/images/skyrim.png)

And Terraria (also on the MacBook Neo):

![Terraria running on the MacBook Neo under Gravity Linux](/images/terraria.png)

Users on our Alpha release can simply run `dnf update` and `dnf install steam`
to start gaming!

### Technical Challenges

Running a game built for Windows + x86 on Gravity Linux requires a
*substantial* amount of translation. Thankfully, most of it is already done for
us by other projects[^1]:

| Area | Translation | Solution |
|---|---|---|
| Operating system / ABI | Windows → Linux | [Wine](https://github.com/wine-mirror/wine) |
| Graphics API | DirectX → Vulkan | [DXVK](https://github.com/doitsujin/dxvk) and [vkd3d-proton](https://github.com/HansKristian-Work/vkd3d-proton) |
| CPU architecture (ISA) | x86-64 → ARM64 | [FEX](https://github.com/FEX-Emu/FEX) |
| Page size | 4 KB → 16 KB | [P3S](https://lpc.events/event/20/contributions/2630/) |

Unfortunately, there is one major issue with all of this: performance. All the
translation adds overhead, which is further complicated by Apple disabling some
of the x86 compatibility features of their silicon.[^2]

That said, we have some things working in our favor. Namely, Apple Silicon is
very fast, and we have put significant effort into profiling our drivers and
optimizing their power and performance characteristics. Our own engineering
ability combined with modern LLMs have allowed us to thoroughly understand the
GPU to remove performance bottlenecks, ultimately resulting in a driver
that is well tailored to the exact hardware characteristics of Apple Silicon.
This includes a fully rewritten GPU kernel driver that is substantially faster
(we've seen double the performance) of the one we originally shipped.

## All New Audio Stack

This release ships with `beatdropd`, our userspace audio daemon built by
blackbox reverse engineering the macOS audio stack, along with a redesigned
kernel driver and supporting bootloader changes. It leverages per board and per
unit calibration with a sophisticated DSP pipeline and fail-closed safety
model. We believe this is *the best audio stack on any Linux laptop, period.*
It sounds incredible and we can't wait for you to try it out. For an idea, this
was my reaction on our Discord the first time I tried it:

![Discord reaction to hearing beatdropd for the first time](/images/audio.png)

## Gravity Installer

Our installer was rewritten from scratch in Swift with a focus on simplicity
and reliability.

![Gravity Linux Swift GUI installer review screen](/images/installer.png)

Both GUI and TUI options are available. Additionally, this installer features
significantly better error handling than the previous installer, with far more
validated up front to maximize the probability of a successful install.

## The Future

### M5 and M6

All M5 RE work is done including the GPU driver with full Vulkan 1.4 support
with raytracing and mesh shading. However, our release is currently blocked on
lack of hardware. No member of our team owns a laptop with a M5 Pro or Max, and
thus we cannot reasonably support these machines. We do not feel comfortable
shipping a release with no hardware testing. An alpha release for the 13in M5
Macbook Air should come once macOS 27.3 releases, possibly in under a week.

*We believe that with as little as $10,000, we can provide an amazing
experience for all M4, M5, and M6 class devices.* We further expect that we
could add support for all M5 class Macs in 1-2 weeks if we had access to the
necessary hardware.

If you would be interested in sponsoring our project, we
now have a [Github Sponsors](https://github.com/sponsors/ADevWithAnIdea/).
Thank you for your support!

We also do not believe M6 would take long. It appears that Apple has changed
many platform fundamentals, but we have significant collective experience and
have gotten *very* good at putting Linux on Macs. My preliminary estimate would
be that RE would take around one week with perhaps a one to two more weeks
required for integration. This is all moot until we get our hands on an M6
device.

### Beta Release

Our beta release imposes higher standards for testing and long-term stability
guarantees than our Alpha, and we want to ensure that we achieve a high bar for
the quality of the user experience. For this release we have made significant
strides in reviewing most of the Linux driver code and all of the bootloader
code. The beta release will require us to finish this progress and generally
act as a more professional project. We do not believe this will take too long.

### Upstreaming

A core goal of our project is to upstream all this support; a goal which we
have so far fallen short on. We have recently made strides in writing good,
upstreamable code with LLMs and look forward to sharing more progress on this
front soon.

## Join Us

Since our Alpha release, a number of new contributors have joined our project
and contributed code ranging from hypervisor improvements to new M4 laptop
drivers to a M4 Pro GPU driver to preliminary M5 support to Debian packaging.
This work by such talented and passionate people is what makes our project
possible. If this sounds like something you would be interested in, please join
our [Discord](https://discord.gg/jcmqxjZzyR) to help build, learn, or just hang
out and chat!

I would also like to thank our existing sponsors: Isaac, sll00, and Jose Angel,
and all those who have reported bugs, spread the word, or even just stopped by
to offer support! We hope we can continue to provide value for you all!

--Cody

[^1]: Asahi Linux were the first to validate AAA gaming on Apple Silicon on the
    M1/M2 using this stack. We extend this support to M4 and A18 Pro (and we
    believe that the exact same stack would work on M3 with a suitable kernel
    driver).

[^2]: Specifically, Apple disabled the system register that allows us to turn
    on TSO, which makes load and store translation significantly more costly.
    The wizards over at FEX have solutions, and the translation still works,
    but it slows things down more than we would prefer.

    As for why Apple did this, we believe (with no concrete evidence) that it
    is due to contractual requirements with ARM. In brief, ARM has a business
    interest in ensuring the cohesiveness of the ARM ecosystem and preventing
    fragmentation. Thus, it makes sense why Apple would disable the parts of
    their SoC that are not fully compliant with the ARM spec.
