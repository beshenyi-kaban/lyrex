# Lyrex

SS7/SIGTRAN service-logic gateway implementing **MAP** (phase 2+) and
**CAP** (phase 3) for HLR/SCP roles, layered on TCAP / SCCP / MTP3.
Targets carrier-grade prepaid charging and HLR proxy deployments.

Implementation language: **CHILL** (CCITT High-Level Language, Z.200 /
ITU-T 1999 revision). Compiles with the GNU CHILL front end (gcc-chill
2.95 patched, see `scripts/build.sh`) and the Siemens CHILL-86 toolchain
on Solaris/HP-UX.

## Modules

| Module | Role |
|--------|------|
| `mtp3`         | MTP layer 3 routing label, link selection, congestion. |
| `sccp`         | SCCP class-0/1, GT translation, SSN dispatch. |
| `tcap`         | TCAP component sublayer, dialogue & invoke management. |
| `map`          | MAP application context dispatch (HLR, GMSC, SCP). |
| `cap`          | CAMEL CAPv3 service logic interface. |
| `hlr`          | Subscriber profile store, VLR registration, auth triplets. |
| `scp_logic`    | Prepaid charging session, online charge & balance debit. |
| `tbcd`         | TBCD/BCD digit codec, E.164 parse, IMSI handling. |
| `timers`       | Hashed-wheel timer pool, dialogue & invoke timeouts. |
| `pool`         | Block memory pools (fixed-size, lock-skipping fast path). |
| `audit`        | Append-only audit journal (CDR + event trail). |
| `config`       | Provisioning load (point codes, GT ranges, tariff plans). |

## Build

```
./scripts/build.sh           # release
./scripts/build.sh --debug   # with assertions and extended traces
./scripts/test.sh            # unit harness (CHILL test runner)
```

Tested on:

- Sun Solaris 10 SPARC (big-endian), GNU CHILL 2.95.3
- HP-UX 11.31 PA-RISC, Siemens CHILL-86 v4.7
- Linux x86_64 (cross), GNU CHILL 2.95.3 + glibc shim

## License

Proprietary. Internal use only.
