# Isolated free5GC and UERANSIM lab

This guide establishes the topology and integration contract for this
repository. Install procedures and configuration formats change between
upstream releases, so use the documentation for the exact release you select
and record immutable tags/versions with each experiment.

## Upstream references

- [free5GC documentation](https://free5gc.org/guide/)
- [free5GC source](https://github.com/free5gc/free5gc)
- [free5GC Compose deployment](https://github.com/free5gc/free5gc-compose)
- [UERANSIM source and setup instructions](https://github.com/aligungr/UERANSIM)

## Topology and boundaries

Use a private host-only network, isolated virtual machines, or separate
network namespaces. Do not bridge the lab to a public or production network.

```text
UERANSIM UE(s) -- simulated radio -- UERANSIM gNB
                                        |
                              NGAP over SCTP (38412)
                                        |
                      XDP ingress interface -> free5GC AMF
                                        |
                              session control
                                        |
                        free5GC UPF -- UE data network
```

The XDP hook must be attached to the ingress interface that actually receives
the gNB-to-AMF traffic. If the gNB and AMF communicate over loopback or a
container bridge, confirm that the selected attachment mode sees those
packets; a physical-interface XDP hook will not inspect traffic that never
crosses that interface. Keep NGAP/SCTP control-plane traffic separate from
GTP-U/UDP user-plane traffic (commonly port 2152). Do not apply AMF policies
to UPF traffic by mistake.

## Prerequisites

- A Linux host or VM supported by the selected free5GC and UERANSIM releases.
- The runtime and build dependencies listed by those releases. For the
  Compose deployment, follow its documented container-runtime requirements.
- A kernel and network driver that support the XDP attachment mode being
  evaluated. Generic/SKB mode can be useful for a functional lab check;
  native/driver mode depends on the selected interface and driver.
- A private subnet plan with non-overlapping addresses for the gNB, AMF,
  UPF, and UE data network.

Record the host OS, kernel, interface/driver, XDP mode, free5GC tag, UERANSIM
tag, and deployment configuration before comparing results.

## Setup sequence

1. **Prepare the isolated network.** Create the private network and confirm
   that only the lab hosts/namespaces can reach its control-plane addresses.
2. **Deploy free5GC.** Follow the selected upstream installation path.
   Configure the core functions, subscriber data, and network addresses
   consistently with the lab subnet plan. Confirm that the AMF and UPF are
   healthy before adding the simulator.
3. **Configure UERANSIM.** Set the simulated gNB's PLMN, TAC, and AMF address
   to match free5GC. Configure a test subscriber whose SUPI and authentication
   data match the core subscriber record. Keep the UE data network private.
4. **Start gNB and UE.** Start the gNB first, verify NGAP association with the
   AMF, then start the UE and verify registration and (if needed) a data
   session through the UPF.
5. **Capture a baseline.** Record normal registration/session behavior,
   interface counters, and packet/flow metadata before attaching mitigation.
   Capture only traffic generated inside the authorized lab.
6. **Add XDP in stages.** Begin in a non-dropping observation mode. Confirm
   counters on the correct ingress interface, then test explicit,
   deterministic policy decisions before enabling any drop action.
7. **Connect ML last.** Train and evaluate against labeled, representative
   lab data. Start with shadow scoring; only publish a bounded policy after
   checking its false-positive rate and behavior on held-out data.

## XDP and ML integration contract

The datapath should remain a small, auditable packet gate. It can parse
Ethernet and IPv4/IPv6 safely, recognize the configured AMF signaling
traffic, and consult a BPF map for a bounded decision such as allow or drop.
Validate header lengths and fragmentation before reading transport fields;
packets that cannot be parsed should follow a documented conservative
default. Keep packet parsing and deterministic safety limits in XDP rather
than trying to run a large model in the kernel.

A separate userspace process should:

1. Read only the counters/metadata needed for detection, with sampling and
   bounded retention.
2. Compute model features and scores outside the kernel.
3. Apply a policy threshold plus deterministic safeguards (for example,
   maximum entries and a short expiry) before publishing a decision.
4. Update a pinned/configured BPF map through a narrow schema; never accept
   arbitrary map keys, kernel code, or policy from untrusted network input.
5. Expose a way to disable ML decisions and return to the known baseline
   policy.

Treat ML output as a signal, not as the sole authority for blocking. Measure
precision, recall, false-positive rate, and mitigation latency. Keep model
versions and feature definitions alongside experiment results.

## Validation checklist

- [ ] free5GC functions start and report healthy.
- [ ] UERANSIM gNB establishes NGAP association and the test UE registers.
- [ ] A test data session uses the expected UPF path, separate from AMF
      signaling.
- [ ] XDP counters change on the intended ingress interface in observation
      mode, without changing normal registration behavior.
- [ ] Known-good UERANSIM procedures remain allowed with deterministic policy
      enabled.
- [ ] Offline labeled test data produces repeatable ML metrics; shadow mode
      causes no packet drops.
- [ ] Any enabled ML-assisted policy is bounded, expires, and can be disabled
      without restarting the 5G core.

## Scope

Use only authorized, isolated lab traffic and offline synthetic/labeled test
data. The project is for defensive measurement; it does not include attack
programs or instructions for directing traffic at third-party systems.
