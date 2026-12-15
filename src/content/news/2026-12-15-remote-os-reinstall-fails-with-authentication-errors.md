---
title: "Remote OS Reinstall Fails with Authentication Errors"
date: "2026-12-15"
slug: "2026-12-15-remote-os-reinstall-fails-with-authentication-errors"
image: "/images/news/2026-12-15-remote-os-reinstall-fails-with-authentication-errors.png"
tags: ["troubleshooting", "remote OS reinstall", "token authentication", "EMMC"]
draft: false
---

## Symptom

A device started from repair media but repeatedly reports that it is unable to authenticate or does not begin installing the operating system to internal storage.

## Likely cause

Token checking may still be enabled. This security control prevents an unauthorized operating-system reflash. If authentication succeeds but installation still fails, the internal EMMC storage may be reaching end of life.

## Resolution

1. Before dispatching a technician, ask authorized support to enable **Bypass Token Check** for the device.
2. Confirm that the setting is enabled before beginning the reinstallation.

![Bypass Token Check enabled for the device](https://support.editnew.ca/images/news/2026-12-15-remote-os-reinstall-fails-with-authentication-errors.png)

3. Boot the device from approved repair media and allow it to synchronize its configuration.
4. Start the OS installation manually if the selected OS version does not begin automatically.
5. Watch for a message indicating installation to the hard drive or EMMC.
6. After installation appears complete, remove the repair media and reboot to test internal storage.

## Expected result

The device authenticates with the service, installs the operating system to internal storage, and then boots without repair media.

## Escalation

If the device operates from USB but repeatedly fails to install or boot from EMMC, contact support for hardware diagnosis. External media can provide a temporary workaround, but it should not be treated as a permanent repair.

## About EditNew

Editnew Inc. is a technology company specializing in new media, with a focus on digital signage and emergency communication solutions. We help organizations and reseller partners deploy, manage, and support reliable information and notification systems.

## Media Contact

Jeremiah Archambault
info@editnew.ca
+1 250 999 9368
