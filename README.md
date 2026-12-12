# 5gCore_eBPF

An isolated research lab for studying threat detection and mitigation on
traffic reaching the free5GC AMF, using Linux eBPF/XDP and an ML-assisted
userspace policy component.

## Lab components

- **5G core:** free5GC provides the 5G Core Network Functions, including the
  AMF and UPF.
- **RAN and UE simulation:** UERANSIM provides a simulated gNB and UE for
  exercising registration and session procedures without radio hardware.
- **Datapath:** an XDP program on the ingress interface carrying gNB-to-AMF
  signaling can apply bounded, deterministic packet and rate policies.
- **Detection:** a userspace component can consume flow/counter features and
  ML scores, then publish narrowly scoped, expiring decisions through a BPF
  map. The model must not load or replace kernel programs.

The AMF is reached by NGAP over SCTP (commonly port 38412); UE user-plane
traffic follows a separate path through the UPF. Keep these paths distinct
when collecting data or evaluating mitigation.

## Getting started

See [docs/lab-setup.md](docs/lab-setup.md) for prerequisites, network
boundaries, setup order, validation, and the proposed XDP/ML integration.
Use upstream installation instructions for the chosen free5GC and UERANSIM
releases, and record exact versions and configuration in any experiment.

## Safety and scope

Run the core, simulator, captures, and any traffic experiments only in a
private, isolated lab that you own or are authorized to test. This repository
is intended for defensive measurement and mitigation; it does not provide
attack tooling. Validate the datapath with normal UERANSIM procedures and
offline synthetic or labeled test data. Do not expose lab control-plane
interfaces to public or production networks.

## Current status

This repository currently documents the lab and component design. It does
not yet contain free5GC/UERANSIM deployment manifests, an XDP program, model
artifacts, or an inference service.
