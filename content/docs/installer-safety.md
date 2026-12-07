---
title: "How We Keep Your Mac Safe"
subtitle: "How Gravity Linux installs alongside macOS without compromising your system or data."
weight: 5
---

Apple deliberately added a mode that allows the installation of alternative
operating systems while *not* compromising the security of macOS. This forms
part of an unspoken contract between us and Apple: that they allow us to
install alternative operating systems without a jailbreak in exchange for us
not trying to compromise macOS.

Accordingly, we *do not touch the macOS install* at all other than to shrink
its disk size using the `diskutil` tool provided by macOS. This preserves your
data and allows you to switch to your original macOS install at any time. The
overwhelming majority of functionality is scoped *per OS*, not to the whole
system. Thus, it is essentially impossible for Gravity Linux to break your
macOS install.

The primary exception to this rule is the Secure Enclave Processor responsible
for TouchID, disk decryption in macOS, and a number of other cryptographic
functions. A mistake with the SEP could potentially require a full DFU restore,
which unavoidably destroys all data on the device. This risk is why we do not
yet support fingerprint unlock, and if we do ever decide to support fingerprint
unlock, we will be extremely careful.

This DFU restore functionality is also why it is essentially impossible to
truly brick an Apple Silicon Mac. It is built into the lowest layers of the
device that allows the whole device to be reflashed and brought back to a
factory setting at the cost of all data.

## Hardware Damage

The overwhelming majority of our functionality does not carry a risk of
hardware damage due to the design of Apple Silicon. Namely, we usually do not
interact directly with the hardware but rather with firmware running on various
coprocessors.

There are some exceptions to this, speakers being the most notable example. In
these cases, we take significant care to ensure hardware remains protected. For
example, for the speaker issue, we reverse engineered the macOS audio stack to
understand exactly how it works, then implemented a more conservative model
based on what macOS actually does.

## Legal Disclaimer

No warranty is provided with Gravity Linux. You use this code at your own risk.
We make our best effort to ensure that no harm occurs to your hardware, data,
or personal information.
