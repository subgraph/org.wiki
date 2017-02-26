# This page isn't yet complete

## Application firewall

* The application firewall needs to support UDP as we transition to supporting non-Tor Subgraph OS

* Firewall seeking of executables could be more intelligent. Paths are currently parsed for certain interpreters, but a better mechanism could be put in place. Ex: Allowing selecting the parent process in some cases may prove to be useful.

## UI for sandbox configuration

* It would be great to have a UI for displaying and editing application sandbox configuration parameters.

## Supporting devices in sandboxes

* Dynamic support for certain USB peripherals in application sandboxes might be a worthwhile project for a GSoC student. Project would cover adding support for cgroups to OZ; using udev and/or listening for uevent events, dynamically bind mounting 'subscribed to' device nodes into sandbox environments.

## And related: defend against malicious USB devices

See https://github.com/subgraph/subgraph-os-issues/issues/76.

## Porting to ARM

* Seccomp needs porting to ARM platforms.