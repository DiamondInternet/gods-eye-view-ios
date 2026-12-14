<p align="center">
  <img src="assets/banner.jpg" alt="PlanetEar: God's Eye View for iPhone — a living 3D Earth with live aircraft, ships, satellites and cameras" width="100%">
</p>

<h1 align="center">PlanetEar: God's Eye View for iPhone, iPad and Mac</h1>

<p align="center">
  <b>A finished, working God's Eye View for your pocket. On the App Store today.</b><br>
  No API keys, no setup, no server. Install it and it works.<br>
  Live aircraft, ships, satellites, the ISS, earthquakes, wildfires, weather and 80,000+ public cameras on a cinematic 3D Earth, plus the whole Solar System.<br>
  Free on the App Store. No account. No sign-in. No tracking.
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id6806842539"><img src="https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=250x83" alt="Download on the App Store" height="60"></a>
</p>

<p align="center">
  ⭐ <b>Help others find this page: star this repo.</b><br>
  GitHub ranks search results by stars, so every star puts PlanetEar in front of the next person searching for a God's Eye View they can carry in their pocket. It takes one click and it's the best way to support an independent app.
</p>

<p align="center">
  <a href="https://planetear.app">Website</a> ·
  <a href="https://planetear.app/gods-eye-view/">How it compares to God's Eye View</a> ·
  <a href="https://planetear.app/live-cameras/">Live cameras</a> ·
  <a href="https://planetear.app/pro/">Pro</a> ·
  <a href="https://planetear.app/support/">Support</a>
</p>

---

## What this is

[God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) by Bilawal Sidhu is a spy-satellite simulator in your browser, fed by real open data. It runs on a desktop with a terminal and a handful of API keys.

**PlanetEar is the same idea rebuilt from scratch for your pocket.** It is a native Swift app for iPhone, iPad and Apple Silicon Macs. You install it from the App Store and it works, with no keys, no server and no setup. It was inspired by Bilawal's project and is not affiliated with it.

This repository is the app's home on GitHub. The source code is not published; the app is closed source and free to download.

## What's on the globe

- **Aircraft** — live ADS-B traffic worldwide, including military. Tap a plane to follow it, or ride along in a cockpit view as it takes off and lands.
- **Ships** — live AIS vessels, from container ships to superyachts.
- **Satellites and the ISS** — thousands of orbital objects from CelesTrak, ISS passes over your location, and a point-at-the-sky view.
- **Cameras** — 80,000+ public and traffic cameras. Build a video wall of the nearest live feeds with one tap or a voice command.
- **Earthquakes, wildfires, floods and storms** — USGS, NASA FIRMS and GDACS feeds as they happen.
- **Weather** — live radar and conditions.
- **Radio** — LoRaWAN gateways, Meshtastic and MeshCore nodes, and APRS ham radio.
- **Infrastructure** — airports, ports, submarine cables and more.
- **Last mile** — bike docks, scooters and dockless hire.
- **Safe Travel** — official travel advice and disaster alerts for any destination.
- **Solar System** — leave Earth and fly the planets.
- **Voice** — say what you want to see. "Show me the nearest live cameras."

## Screenshots

<table>
  <tr>
    <td><img src="assets/Aircraft.png" width="180" alt="Live aircraft over a 3D Earth"></td>
    <td><img src="assets/Cameras-10k.png" width="180" alt="Public cameras layer"></td>
    <td><img src="assets/Video-Wall.png" width="180" alt="Video wall of live cameras"></td>
    <td><img src="assets/ISS-Satellites.png" width="180" alt="ISS and satellites"></td>
  </tr>
  <tr>
    <td><img src="assets/Marine-Vessels-Maersk-Cadiz.png" width="180" alt="Live ships"></td>
    <td><img src="assets/Earthquakes-Wildfires.png" width="180" alt="Earthquakes and wildfires"></td>
    <td><img src="assets/Voice-Commands.png" width="180" alt="Voice commands"></td>
    <td><img src="assets/Travel-Intelligence.png" width="180" alt="Safe Travel briefing"></td>
  </tr>
</table>

## How it works

- **Native Swift and SwiftUI**, with Apple's 3D flyover maps, SceneKit for space and Metal for the optics modes (thermal, night vision, CRT).
- **Keyless by design.** Every layer uses public, open data feeds (ADS-B, AIS, CelesTrak, USGS, NASA, GDACS, FCDO, Windy, state DOT cameras and many more) fetched straight from your device. There is nothing to configure.
- **Private by design.** No account, no sign-in, no ads, no personal data collected. Location stays on the device.
- **Runs on** iPhone, iPad and Apple Silicon Macs. iOS 17 or later.

## PlanetEar Pro

The app is free. Pro adds alerts and watch lists: ISS passes over your home, aircraft and ships you care about, watched places with Safe Travel updates, and Lock Screen cards. Details at [planetear.app/pro](https://planetear.app/pro/).

## Feedback and support

Ideas, bug reports and data-source suggestions are welcome through [planetear.app/support](https://planetear.app/support/). Issues on this repository are open too.

## Credits

Inspired by [God's Eye View](https://github.com/bilawalsidhu/gods-eye-view) by [Bilawal Sidhu](https://github.com/bilawalsidhu). Data from the open feeds listed above, each used under its own terms. PlanetEar is made by Diamond Internet in the United Kingdom.
