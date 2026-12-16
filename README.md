# UefiVmxAppPkg

A lightweight UEFI-based hypervisor using Intel VT-x, written in C and x86-64 assembly with EDK II.

## Features

- Intel VT-x (VMX)
- Multi-core virtualization (BSP & APs)
- Extended Page Tables (EPT)
- Nested virtualization (L0 / L1 / L2)
- VM-exit handling
- Resident hypervisor after ExitBootServices
- Windows Boot Manager chainloading

## Requirements

- Intel x86-64 CPU with VT-x and EPT
- UEFI firmware
- EDK II

## Status

**v0.8.0 — Experimental**

Hyper-V and VBS compatibility is not guaranteed.

## License

MIT


## Repository screenshot

![UefiVmxAppPkg GitHub repository](https://opengraph.githubassets.com/1/Guacantaloupe/UefiVmxAppPkg)

[View UefiVmxAppPkg on GitHub](https://github.com/Guacantaloupe/UefiVmxAppPkg)

## Repository screenshot

![UefiVmxAppPkg private repository screenshot](docs/uefivmxapppkg-repo.png)

