# Intel Wireless-AC 8265 AWDL / AirDrop experiment

This 8265-only derivative includes the experimental `iwm` AWDL backend from the
provided upstream source archive. The backend is **opt-in**; ordinary Wi-Fi remains
the default unless the AWDL boot arguments are supplied.

## AC 8265 profile

The driver is restricted to PCI device `8086:24fd` (Intel Wireless-AC 8265).
The AWDL eligibility profile expects:

- Firmware image: `iwm-8265-36`
- Firmware release: `36.ca7b901d.0`
- RX descriptor path: legacy 8000-family
- DQA support: required

The upstream experiment lists AC 8265 as an experimental eligibility addition,
not a hardware-qualified device. AC 8265 has not been validated by this build's
maintainer, so boot, Wi-Fi coexistence, AWDL discovery, and file transfer may fail.

## First attempt

Start with the shared-channel path only:

```text
-itlawdliwm -itlawdliwmtx
```

These flags enable the native iwm AWDL listener and dedicated transmit queue.
Do not add `-itlawdliwmforce` initially: the normal profile already recognizes
the exact 8265 firmware name/version and legacy RX path.

The auxiliary off-channel ROC experiments are separately gated and riskier.
Do not enable `-itlawdliwmroc`, `-itlawdliwmroctx`, or `-itlawdliwmrxdata`
for the first test. The upstream experiment documents their behaviour in
`IWM-AWDL-EXPERIMENT.md`.

## Diagnostics and limitations

The implementation is experimental. A visible `awdl0` interface alone does not
prove AirDrop works. Test discovery and file transfer in both directions, and
capture the iwm/AWDL diagnostic properties or kernel logs if it fails.

No Bluetooth source or Bluetooth 4.2 code was changed as part of this port.
No build or runtime tests were performed for this packaged source.
