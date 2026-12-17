# Drycc Common — Agent Instructions

> Component of the Drycc Workflow platform. `../workflow/AGENTS.md` defines
> the platform-wide rules — Language, commit format, design and test
> discipline, the Controller API contract, CI-injected build variables
> (DEV_REGISTRY/CODENAME), and the integration architecture — and they
> apply in full here. This file adds only the rules specific to this
> repository; update it in the same commit that changes them.

## Project

A shared Helm library chart, forked from Bitnami, that groups common logic
between drycc charts. It requires Kubernetes 1.19+ and Helm 3.2.0+.
