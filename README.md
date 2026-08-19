# CUCM 14 + Unity Connection 12.5 Homelab

Cisco call control, a SIP-integrated voicemail platform, and a class-of-service
dial plan, built from the installer up on Proxmox rather than VMware.

**Call control:** Cisco Unified Communications Manager 14 | **Messaging:** Cisco Unity Connection 12.5 | **Platform:** Proxmox VE

## Overview

This repository documents a working Cisco UC stack I built and run in my homelab.
It is a writeup, not a code project. The goal was to get past reading about CUCM:
stand up call control, integrate a voicemail platform over SIP, design a dial plan
with real calling restrictions, and then live with the problems that only appear
when you build it end to end.

Two virtual appliances run the lab. CUCM 14 handles call processing and
registration. Unity Connection 12.5 handles voicemail. A SIP trunk joins them.
Softphones register to CUCM, internal extensions call each other, and calls to the
voicemail pilot route across the trunk into Unity Connection.

**What this lab demonstrates**

- **SIP trunk integration to Unity Connection**, built as trunk to route group to
  route list rather than pointing the voicemail pilot straight at the trunk, so the
  voicemail path follows the same structure as PSTN egress and leaves room for
  redundancy.
- **A dial plan that enforces privilege structurally.** Long distance is reachable
  only through a partition that only one calling search space contains. There is no
  per-phone toggle to forget.
- **Diagnosing one-way audio to its actual cause** (RTP crossing a firewalled
  segment) and fixing it at the trunk with MTP rather than by opening the firewall.
- **Installing Cisco appliances on a hypervisor they are not built for**, including
  the failures that were slowest to understand, such as an installer error that
  pointed at the wrong subsystem entirely.

Framed as CCNP Collaboration preparation. Roadmap is at the bottom.

> **Licensing:** Cisco software images are not included in or distributed with this
> repository. Running CUCM and Unity Connection requires your own valid Cisco
> entitlement.

## Architecture

CUCM is the call agent. Softphones register to it and the SIP trunk to Unity
Connection terminates on it. Voicemail is reached through a pilot number that
routes across the trunk, and message-waiting indication returns the same way.

```mermaid
flowchart TD
    SP["Softphones<br/>MicroSIP over TCP<br/>198.51.100.0/24"]
    CUCM["CUCM 14<br/>192.0.2.10<br/>Call processing and registration"]
    CUC["Unity Connection 12.5<br/>192.0.2.20<br/>Answers pilot 8000"]

    SP -->|"SIP register and call setup"| CUCM

    subgraph VMPATH[" "]
        direction TB
        RP["Route Pattern<br/>pilot 8000 in PT_Internal"]
        RL["Route List RL_CUC"]
        RG["Route Group RG_CUC"]
        TRK["SIP Trunk ST_CUC<br/>MTP Required"]
        RP --> RL --> RG --> TRK
    end

    subgraph PSTNPATH[" "]
        direction TB
        RPP["Route Patterns<br/>9.XXXXXXXXXX in PT_Local<br/>9.1XXXXXXXXXX in PT_LongDistance"]
        RLP["Route List RL_PSTN (placeholder, no members)"]
        RPP --> RLP
    end

    CUCM -->|"dial 8000"| RP
    CUCM -->|"PSTN dialing"| RPP
    TRK -->|"SIP to 192.0.2.20 port 5060"| CUC
    RLP -.-> GW["Voice gateway or CUBE<br/>(roadmap)"]

    SP -. "RTP media" .-> CUCM
    CUCM -. "RTP (via MTP)" .-> CUC
```

Note the dotted media path. `MTP Required` on `ST_CUC` anchors RTP at CUCM, which
keeps media off the firewalled softphone-to-CUC path.

All addresses in this repository are RFC 5737 documentation ranges. They are not
the lab's real addressing.

## Voicemail integration

Voicemail is a SIP integration, not a checkbox. The path from CUCM to Unity
Connection is layered so call control stays in one place:

```
Voicemail pilot 8000  (partition PT_Internal)
        |
   Route List  RL_CUC
        |
   Route Group RG_CUC
        |
   SIP Trunk   ST_CUC  -->  Unity Connection (192.0.2.20:5060)
```

A call to pilot `8000` matches in partition `PT_Internal`, hits route list
`RL_CUC`, which points at route group `RG_CUC`, which contains SIP trunk `ST_CUC`.
The trunk terminates on Unity Connection.

Pointing the pilot directly at the trunk would also have worked and would have been
two fewer objects to build. The layered version is deliberate: PSTN egress is
already trunk, group, list, so voicemail matching that shape means one pattern to
reason about instead of two, and adding a second Unity Connection node later is a
route group edit rather than a redesign.

One trunk setting mattered more than any other:

```
SIP Trunk: ST_CUC
  Destination Address:  192.0.2.20
  Destination Port:     5060
  SIP Trunk Security Profile:  Non Secure SIP Trunk Profile
  SIP Profile:          Standard SIP Profile
  MTP Required:         checked
```

`MTP Required` anchors the RTP stream at CUCM instead of letting the softphone and
Unity Connection negotiate media directly. That fixed a one-way-audio problem
across a firewalled segment, covered below.

## Dial plan: partitions and class of service

The dial plan models a small clinical site. Extensions are in the 1000 range,
outbound calls use a `9` prefix, and calling privileges are enforced with
partitions and calling search spaces rather than by trusting the endpoint.

```
Internal DNs   1XXX             partition PT_Internal
Voicemail      pilot 8000       partition PT_Internal       -> RL_CUC
Local          9.XXXXXXXXXX     partition PT_Local          -> RL_PSTN
Long distance  9.1XXXXXXXXXX    partition PT_LongDistance   -> RL_PSTN
```

Two calling search spaces define who can reach what:

| CSS | PT_Internal | PT_Local | PT_Emergency | PT_LongDistance |
|-----|:---:|:---:|:---:|:---:|
| CSS_Clinical | yes | yes | yes | no |
| CSS_ITAdmin  | yes | yes | yes | yes |

Clinical staff carry `CSS_Clinical`: internal calling, local dialing, emergency, no
long distance. IT carries `CSS_ITAdmin`, which adds `PT_LongDistance`. Because the
long distance pattern lives only in `PT_LongDistance`, and only `CSS_ITAdmin`
includes that partition, the restriction is structural rather than a setting on
each phone.

`PT_Emergency` exists in the class-of-service design so it can be carried in every
CSS, but no emergency route pattern was built in this lab. A production dial plan
would add a `911`-class pattern in `PT_Emergency` reaching a gateway. Here the
partition is illustrative only.

Example users, all fictional lab entries:

| User | Extension | Department | CSS |
|------|-----------|------------|-----|
| jsmith  | 1001 | Cardiology | CSS_Clinical |
| mjohnson| 1002 | Nursing    | CSS_Clinical |
| mwebb   | 1003 | Laboratory | CSS_Clinical |
| schen   | 1004 | Radiology  | CSS_Clinical |
| rhall   | 1005 | IT         | CSS_ITAdmin  |

## Lessons learned

The build was less about following steps than about the failures between them.

**A misleading error cost more time than a hard problem.** Unity Connection failed
with "no deployments provided by this software." That reads like a hardware or image
detection problem, and I chased it as one. The actual cause was a disk too small to
support any deployment option. Growing it from 80 GB to 200 GB made the deployment
appear. The error named the wrong subsystem, and trusting it is what cost the time.

**Overlapping route patterns fail silently.** Voicemail would not route because an
overlapping `1XXX` pattern pointed at the PSTN route list and swallowed calls meant
for internal extensions and the `8000` pilot. Nothing logged an obvious conflict.
Deleting the pattern fixed both. A working dial plan is as much about what you
remove as what you add.

**Line-level CSS is what governs the call, and `None` is not a neutral default.**
Directory numbers were created with partition `None` and a line-level CSS of `None`,
and calls failed until they were set to `PT_Internal` and `CSS_Clinical`. This is
where the device-level versus line-level distinction stopped being a diagram and
started being the reason calls failed.

**One-way audio was a media path problem, not a signaling one.** Softphones on one
segment and Unity Connection on another had one-way or no audio because a firewall
between them blocked direct RTP. Signaling was fine throughout, which is what made
it confusing. Setting `MTP Required` on the SIP trunk anchored media at CUCM so RTP
no longer crossed that boundary directly. Making it work also meant activating the
Cisco IP Voice Media Streaming App so CUCM had a media termination point to
register.

**Check block I/O from the hypervisor before assuming an install is hung.** The CUC
installer sat on "Setting the hardware clock" long enough to look frozen. Rather
than guess, I checked from the host: in `qm monitor` for the VM, `info blockstats`
showed `idle_time_ns` near zero on `scsi0`, meaning the disk was actively working.
It was heavy I/O, not a hang. The transferable part is the method, not the fix.

**Cisco installers check for VMware and refuse anything else.** Proxmox can present
a VMware SMBIOS identity through the VM's `args` line, which satisfies the check
(config below). Two related traps: the CUCM OVA I first downloaded was a metadata
shell rather than a full appliance, so the real install had to come from the ISO,
and the ISO has to be removed from the boot order after the first reboot or the
installer loops back into itself.

**Time sync had to bypass DNS.** Install-time NTP validation failed against every
internal time source while name resolution was still unreliable, since CUC had come
up with the wrong DNS server. Pointing NTP at a public source by raw IP,
Cloudflare's anycast address `162.159.200.123`, skipped DNS entirely and let
validation pass.

**The softphone client mattered more than expected.** Zoiper Free paywalls
transport selection, so registration moved to MicroSIP over TCP.

## Platform notes

Both appliances are virtualized on a single Proxmox node.

| Guest | Role | Machine type | vCPU | Memory | Disk |
|-------|------|--------------|:----:|--------|------|
| CUCM 14 | Call processing | pc-i440fx-8.1 | 4 | 16 GB | 80 GB |
| Unity Connection 12.5 | Voicemail | q35 (virtio-scsi-pci, cpu host) | 4 | 4 GB | 200 GB |

The SMBIOS identity that gets the CUCM installer past its VMware check:

```ini
# /etc/pve/qemu-server/<vmid>.conf  (CUCM 14)
machine: pc-i440fx-8.1
args: -smbios type=1,manufacturer=VMware_Inc,product=VMware_Virtual_Platform,version=6.7
memory: 16384
```

Unity Connection ran on a `q35` machine with `virtio-scsi-pci` and `cpu host`. Its
disk started at 80 GB and had to grow to 200 GB before the installer would offer a
deployment.

## Known issues

Direct dial to extension `1001` from the softphone still fails, even with call
forwarding configured, while depositing to voicemail through pilot `8000` works.
Voicemail deposit and message-waiting indication both function; the
direct-to-DN forwarding case does not yet. Open and under troubleshooting.

## Roadmap

- Resolve the direct-dial-to-1001 forwarding issue.
- Add a voice gateway or CUBE so the `9.` PSTN patterns terminate somewhere real
  instead of a placeholder route list.
- Build an emergency dialing pattern in `PT_Emergency`, currently illustrative only.
- Layer in redundancy and secure SIP (TLS/SRTP) once the base call flow is solid.
- Continue toward CCNP Collaboration, starting with CLCOR then CLICA, using this lab
  as the practice ground for the dial-plan, media, and integration topics.
