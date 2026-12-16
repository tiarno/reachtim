---
title: "Airwitness: A Proposal for an Open RF Awareness Sensor"
slug: rf-awareness-sensor
date: 2026-12-16
category: Security
tags: [ESP32, BLE, WiFi, surveillance, ALPR, proposal]
summary: "Phones can't reliably tell you what's broadcasting around you, and the tools that try are closed, Android-only, or both. Airwitness is a plan for a cheap, open ESP32 sensor that can. This post covers who it's for, what it would and wouldn't do, and how it might pay for its own parts."
---

Everything around you is talking. Body cameras, dash-cam routers, license
plate readers, drones, Bluetooth trackers, the Wi-Fi camera somebody tucked
into a smoke detector. Most of it announces itself constantly over Wi-Fi or
Bluetooth so it can pair with other gear. Almost none of it is secret. You
just can't easily hear it.

This post is a proposal, not a release. It describes a small open-source
device my hacking partner and I are thinking about building, called
**Airwitness**: what it's for, why a phone alone can't do the job, and how it
might cover its costs without becoming one more closed box that asks for your
trust. I'm publishing it before
writing the firmware so people can tell me what I've got wrong.

*Written 2026-12-16. Prices and project names are as of that date.*

---

# What started this

In early December an Android app called
[SØPHIA](https://detecxceo.gumroad.com/) made the rounds, first on Instagram,
then on [The Drive](https://thedrive.com/news/your-phone-can-spot-undercover-cop-cars-for-you-using-wifi-and-bluetooth)
and [Bruce Schneier's blog](https://www.schneier.com/blog/archives/2026/12/detecting-police-cars-using-wi-fi-and-bluetooth.html).
The headline was that it can spot unmarked police cars.

It costs $39, runs on Android 8 or newer, and uses only the radios already in
your phone. It watches nearby Wi-Fi networks and Bluetooth devices, matches
what it sees against a list of manufacturers and network-name patterns, and
alerts you when something on that list shows up. The developer is careful to
say a match is context, not proof.

None of that is new research. What it shows is that a lot of people want this.

# Why it works at all

Every network card and Bluetooth radio has a hardware address, and the first
half of that address, the OUI, identifies the manufacturer. Many devices also
broadcast a network name or a Bluetooth device name that gives away what they
are.

Police vehicles happen to carry a lot of identifiable gear:

- **Axon equipment.** Body cameras, Tasers and in-car systems use Bluetooth Low
  Energy, and they share one manufacturer OUI. Null Agent's RFParty work showed
  you can pick them out of the air by that alone
  ([Engadget's write-up](https://www.engadget.com/how-hackers-are-using-bluetooth-to-track-police-activity-140012717.html)).
- **In-car routers.** Axon's Fleet 3 dash-cam system ships with a Cradlepoint
  router that runs a Wi-Fi network inside and around the car. That network has
  a name and a vendor address.

An unmarked car can look like any other sedan. Its electronics can't hide as
easily.

The same approach finds things that matter to a lot more people than drivers
looking for cops. Colonel Panic's open-source
[Flock You](https://github.com/colonelpanichacks/flock-you) firmware does this
on an ESP32 to detect Flock license plate cameras and Raven gunshot sensors.
US drones broadcast Remote ID over Wi-Fi and Bluetooth by law. Bluetooth
trackers advertise constantly. Cheap Wi-Fi cameras stream over networks with
very recognizable names.

And it works the other way. Leonardo sells a product called
[SignalTrace](https://www.leonardocompany-us.com/lpr/elsag-signaltrace) to
police, which picks up Bluetooth, Wi-Fi and RFID from the devices inside passing
cars. Passive RF fingerprinting is already being used on the public. This is
about the public being able to do it too.

# Why a phone isn't enough

I wanted to start by just porting the idea to iPhone. That turns out to be
almost impossible, and Android isn't much better.

**iOS.** Apps can't list nearby Wi-Fi networks at all, only the one you're
connected to. Bluetooth is BLE only, and iOS hands apps a made-up identifier in
place of the real hardware address, so the manufacturer lookup the whole idea
depends on is gone. Background scanning is heavily restricted.

**Android.** Since Android 9, a foreground app can trigger only four Wi-Fi
scans every two minutes, and background apps get far fewer. In a moving car,
that's long enough to drive past whatever you were hoping to see. You can turn
throttling off in developer options, but most people won't.

So a phone-only tool is either missing on iPhone or half-blind on Android.

# The proposal

Move the listening off the phone and onto a ten-dollar microcontroller.

An ESP32-S3 or C6 can put its Wi-Fi radio in promiscuous mode and scan BLE at
the same time, with no throttling and with real hardware addresses. It sees
beacons, probe requests and deauthentication floods that a phone never shows
you. It runs from a USB battery, lives in a bag or on a dashboard, and talks to
your phone over Bluetooth, which iOS allows. The phone becomes the screen, and
iPhone owners are no longer left out.

Four pieces:

1. **Firmware.** Passive Wi-Fi and BLE capture, matching against signatures, and
   a learned baseline for each place so it can tell you what's *new* instead of
   listing everything.
2. **A small BLE protocol** between the sensor and any client.
3. **Clients.** An iPhone app first, then Android and a plain web page.
4. **An open signature database.** Versioned, documented, with each entry saying
   what it matches, why, and how confident we are. This is the hard part and
   most of the real work.

The firmware, the protocol and the signature format will all be open source.

The name is the job description. Airwitness doesn't do anything to the
devices around it. It notices them, keeps a record, and tells you what it saw.

# Who it's for

In rough order of how much good it does:

- **People who think they're being tracked.** An AirTag or Tile hidden on a car
  is a real problem for people leaving abusive relationships. The useful signal
  is persistence: *this unknown device has been near you at three places over
  forty minutes.* A sensor that stays in the car and remembers is better at
  that than a phone that checks occasionally.
- **Travelers.** Walk a rental with the sensor in sweep mode and it flags Wi-Fi
  that isn't the host's router, especially names and vendors that belong to
  cheap cameras.
- **Researchers and surveillance mappers.** People documenting where license
  plate readers sit want GPS-tagged logs they can export, not alerts. Drive a
  route, get a dataset.
- **Legal observers.** What's overhead, what's parked nearby. Drone Remote ID
  includes an aircraft identifier and often the operator's location.
- **Pentesters.** A quick inventory of a site's wireless gear before an
  engagement. Not a replacement for proper sweep equipment, but a free first
  look.

Drivers who just want a cop detector are on this list too, but further down
than you'd expect. More on that below.

# What it won't do

Being clear about this matters as much as the features.

- **Airwitness doesn't transmit, jam or connect to anything.** It listens to
  what's already being broadcast into public space.
- **It doesn't decrypt anything** or read anyone's traffic.
- **It doesn't track people.** It notices devices near *you*. The one
  persistence feature exists to protect the person carrying the sensor.
- **It won't map live police positions.** A shared map of *fixed* infrastructure
  such as ALPR cameras is useful public information. A live map of where
  officers are right now is a different thing with different consequences, and
  I don't plan to build it.

# Where it falls short

- **Range.** Bluetooth carries roughly a hundred metres in good conditions,
  usually less. You learn that something is close, not where it is.
- **False positives.** Cradlepoint routers are also in ambulances, fire
  trucks, transit buses and utility vans. Axon sells to prisons and private
  security. A manufacturer match is a hint. The app has to say how strong a
  hint, in plain words: *Axon address, Bluetooth, strong signal: probably police
  equipment within about fifty metres.*
- **Vendors can respond.** Randomized addresses and renamed networks would break
  a lot of signatures overnight. That's partly why the database has to be easy
  to update without reflashing.
- **Most people don't want a list of two hundred devices.** If the tool can't
  tell you what *changed* and why it matters, it's useless to anyone but us.
  That's the reason for the per-place baseline and the separate modes: car,
  room sweep, stationary, survey.

# Making a few dollars

I'd like the project to pay for its own parts and maybe a bit more. I don't
expect it to be a business, and I don't want it to become one at the expense of
the people it's meant to help.

The evidence that people will pay is already out there. SØPHIA is $39 for a
phone app. Resellers take the free Flock You firmware, flash it onto an M5Stack
board that costs under ten dollars, and sell it for $40 to $90. Plenty of
people would rather pay than install a toolchain, and that's fine.

The plan:

1. **Everything open.** Firmware, protocol, signature format. Anyone can build
   one. If someone sells copies, they're still putting the tool in more hands.
2. **Sell the convenience.** A flashed, cased, tested unit for somewhere around
   $49 to $79, with the iPhone app free alongside it.
3. **Keep the community signatures free.** If there's ever a paid tier, it would
   be for a curated, fast-updating feed, priced to cover the time it takes to
   validate entries, and nothing that's free now becomes paid.

Two risks I can see coming. Interest in this kind of thing comes in spikes
with the news cycle, then fades. And app stores have pulled apps about law
enforcement before, Apple's removal of ICEBlock in 2025 being the obvious one,
so the iPhone app has to lead with tracker and hidden-camera detection, which
is also where most of the good is.

# What happens next

The first milestone is small: firmware on an off-the-shelf ESP32-S3 that
detects Bluetooth trackers, Remote ID drones and a starter set of documented
signatures, with a bare-bones web client. No phone app yet, no hardware for
sale. If that's useful in real use, the rest follows.

If you've built something similar to Airwitness, maintain a signature list,
work with people who'd use this, or think a part of this plan is a bad idea, I'd like to hear
from you before I write any code.

---

*This is a proposal and will change. If Airwitness goes ahead, the
repository and a follow-up post will be linked here.*
