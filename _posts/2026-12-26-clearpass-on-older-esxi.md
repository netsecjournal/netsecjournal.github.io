---
title: Installing ClearPass 6.11 on an older ESXi host
summary: The OVA asks for virtual hardware version 19, which my lab host doesn't support.
topic: NAC
---

> **Lab setup:** ClearPass 6.11.0, appliance type CLABV (2 vCPU, 6 GB RAM), on vCenter with hosts from the ESXi 6.7 generation.

## The problem

The ClearPass OVA uses virtual hardware version 19 (`vmx-19`). My lab hosts are older and don't support it, so the OVA can't be deployed as it is.

## What I changed

1. Extract the OVA, which is a tar archive.
2. Change the hardware version in the OVF file to `vmx-15`.
3. Delete the `.mf` and `.cert` files, because the checksum no longer matches the edited OVF.
4. Deploy from the OVF and VMDK files.

```
tar -xf clearpass.ova
# edit the .ovf file:
# vmx-19 becomes vmx-15
rm *.mf *.cert
```

## Before you copy this

This is for a lab. Editing the OVF breaks the vendor's signature, so don't do it in production.
