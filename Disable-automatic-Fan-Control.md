# Overview

On some machines, the BIOS prevents manual fan control unless a special SMM command is send first.
Since sending this SMM command causes issues on many machines (broken suspend, ...), the kernel driver
contains a whitelist for exposing this control.

## Disable automatic fan control

On supported machines, the fan control mode can be changed using `i8kctl`:

    i8kctl mode1 <mode>

Where `mode` can be either `manual` or `automatic`.

## Adding a machine to the whitelist

If your machine requires this functionality but is not whitelisted yet, please submit a bug report
so it can be added to the whitelist.