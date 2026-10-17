# RailSpotting receiver

The RailSpotting receiver listens to railroad radio and reports what it hears to
[RailSpotting](https://railspotting.com), where trains appear on the live map and in alerts. It
runs on small Linux machines (and as a macOS menu bar app) with one to three **RTL-SDR dongles**
and, optionally, a **Uniden SR30C** scanner.

It recognises:

- **Voice calls** on the railroad's road, dispatcher and yard channels.
- **End-of-train (EOT) devices**, decoded: unit number, brake pipe pressure, motion and more.
- **Head-of-train (HOT) transmissions**, detected and timed.
- **Defect detector announcements**: which detector, and whether it reported "no defects".

## Pages

**How it works**
- [[Railroad radio basics|Railroad-radio-basics]]: how trains use radio, and what EOT, HOT and detectors are
- [[How the receiver identifies signals|How-the-receiver-identifies-signals]]
- [[How reports reach RailSpotting|How-reports-reach-RailSpotting]]
- [[SDR and receiver capabilities|SDR-and-receiver-capabilities]]

**Setting one up**
- [[Installing|Installing]]: Linux, Proxmox container, macOS
- [[Antennas and RF|Antennas-and-RF]]: antennas, diplexers, splitters, FM filters
- [[Tested hardware|Tested-hardware]]

The phone version is the [Android app](https://github.com/railspotting/Railspotting-Android/wiki),
which runs this receiver's code with one dongle.

## Good to know

- A receiver reports to RailSpotting, a service that is **not open source**. You link a receiver
  to your RailSpotting account with a code it shows; see [[Installing|Installing]].
- Everything on the radio side is in this repository and can be tried without hardware:
  `railspotting-receiver run --simulate` feeds it synthetic radio traffic.
