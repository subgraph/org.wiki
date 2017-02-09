# This page isn't yet complete

## Application firewall

* The application firewall needs to support UDP as we transition to supporting non-Tor Subgraph OS

* More intelligent about interpreters and JVM when applying policy. Should be able to enforce two different policies for two different Python scripts, rather than just for the python process.

## UI for sandbox configuration

* It would be great to have a UI for displaying and (possibly) editing application sandbox configuration parameters.

## Supporting devices in sandboxes

* Dynamic support for certain USB peripherals in application sandboxes might be a worthwhile project for a GSoC student. Project would cover using udev and/or listening for uevent events, dynamically bind mounting 'subscribed to' device nodes into sandbox environments.

