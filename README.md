# PlabonGuard Pro — Zero-Network Disaster Telemetry & Survival System

## 1. Project Title & Selected Domains
**PlabonGuard Pro**
* **Primary Domains:** Sustainability & Environmental Innovation, Social Impact & Public Innovation, Software Engineering & Signal Processing.

## 2. The Problem Addressed
During catastrophic flash floods in coastal and delta regions such as Noakhali and Feni (Bangladesh), electrical grids and cellular towers fail simultaneously. Stranded families, solo elderly residents, and people with disabilities lose access to live maps, flood-rise calculations, and rescue hotlines right when water levels become life-threatening.

## 3. Motivation Behind Developing PlabonGuard Pro
Living in a flood-prone region and witnessing how rapidly rising water isolates vulnerable households without internet or cellular coverage motivated us to engineer an emergency system that requires **zero cloud connectivity, zero cellular signal, and minimal battery power**.

## 4. Intended Users & Target Audience
* **Solo Elderly & Disabled Residents:** People living alone who may become incapacitated or unable to reach their phone during nighttime flood blackouts.
* **Stranded Families & Students:** Households needing real-time flood evacuation window estimates, cached high-ground shelters, and offline rescue signaling.
* **First Responders & Volunteers:** Rescue boat teams needing rapid, offline visual and acoustic victim identification.

## 5. Proposed Solution & Key Objectives
PlabonGuard Pro is a lightweight (<25 KB), offline-first Progressive Web App (PWA) designed to transform any standard smartphone into an autonomous disaster telemetry and rescue beacon during total communication blackouts.

## 6. Major Features & Functionalities
* **Hydrostatic Flood Evacuation Window Estimator:** Computes remaining safe evacuation time based on real-time water depth and rise rate before ground-floor electrical hazards occur.
* **Solo Survivor Auto-SOS Watchdog (Dead-Man's Switch):** Periodically prompts isolated users to confirm safety; if unresponsive, it automatically triggers a 950 Hz acoustic Morse SOS alarm and optical strobe.
* **Real-Time FFT Acoustic Rescue Sonar:** Uses the Web Audio `AnalyserNode` (Fast Fourier Transform) to visualize ambient frequency spectra and detect high-decibel rescue whistles in total darkness.
* **Acoustic + Optical Morse Beacon (`... --- ...`):** Emits synchronized international Morse code via high-penetration audio tones and screen strobes.
* **Offline Visual Rescue Packet (Delay-Tolerant Relay):** Deterministically encodes victim status and medical priority into a scannable matrix code for passing rescue boats without internet.
* **OLED Battery-Saving Mode & Full Bilingual UI:** Switches to pure `#000000` black to conserve OLED display power and translates the entire interface between English and Bengali in one tap.

## 7. Technologies, Tools & Methodologies Used
* **Frontend & Offline Architecture:** HTML5, CSS3, Vanilla JavaScript, Service Workers (`sw.js`), LocalStorage API.
* **Signal Processing & Visualization:** Web Audio API (`OscillatorNode`, `AnalyserNode` for real-time FFT spectrum analysis) and HTML5 Canvas API.
* **Zero-Dependency Methodology:** Built without external libraries to guarantee instant loading and 100% offline cache reliability.

## 8. How PlabonGuard Pro Differs from Existing Approaches
Existing flood platforms rely on active internet connections and GPS servers, failing precisely when cellular infrastructure collapses. PlabonGuard Pro is engineered specifically for **zero-connectivity last-mile survival**, combining quantitative evacuation modeling, real-time FFT audio DSP, and automated dead-man's switch alerting entirely on-device.

## 9. Potential Applications & Real-World Relevance
Beyond coastal monsoons and flash floods, PlabonGuard Pro's zero-network telemetry architecture can be adapted for earthquakes, cyclones, remote hiking emergencies, and rural healthcare outreach where telecommunications infrastructure is fragile.

## 10. Current Development Status & Future Improvements
* **Current Status:** Fully functional, deployed offline-capable web prototype tested with synthetic emergency scenarios.
* **Privacy & Honest Limitations:** All audio FFT processing occurs strictly in local browser RAM with zero recording or GPS tracking. Because it is offline-first, users must load the application once while online to cache assets via the Service Worker prior to a disaster.
* **Future Roadmap:** Integrating peer-to-peer Web Bluetooth mesh messaging for 100-meter device-to-device text relay and partnering with local schools and youth volunteer groups for pre-monsoon community deployment.
