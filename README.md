# Electromagnetic-Spectrum-And-Communications

# The Electromagnetic Spectrum & Communications
### A Complete End-to-End Technical Reference

---

## Fundamentals

The electromagnetic (EM) spectrum is the complete range of electromagnetic radiation, ordered by **frequency (Hz)** or equivalently **wavelength (λ)**. The two are inversely related by the speed of light:

```
c = f × λ        (c ≈ 3 × 10⁸ m/s)
E = h × f        (photon energy = Planck's constant × frequency)
```

Higher frequency → shorter wavelength → more energy per photon → different propagation and absorption behaviour — which dictates every communication system ever built.

> **Key principle — Bandwidth ∝ Frequency:** A 1% slice of 60 GHz gives 600 MHz of bandwidth. A 1% slice of 1 MHz gives only 10 kHz. Higher bands carry far more data, but suffer greater path loss and atmospheric absorption.

> **Shannon's Channel Capacity:** C = B × log₂(1 + S/N). To increase data rate you must increase bandwidth (B) or signal-to-noise ratio. Radio spectrum below 6 GHz is nearly fully allocated — spectrum is the most valuable resource in wireless communications.

---

## Part 1 — Radio Frequency Bands (3 Hz – 300 GHz)

Radio waves span from 3 Hz to 300 GHz. The ITU divides this into named bands. Every wireless communication technology — from power-line signalling to satellite internet — lives here.

---

### 1.1 Extremely Low Frequency (ELF)

| Parameter | Value |
|-----------|-------|
| Frequency | 3–30 Hz |
| Wavelength | 10,000–100,000 km |
| Propagation | Earth-ionosphere waveguide; seawater penetration to hundreds of metres |

**Description:** Penetrates seawater to several hundred metres. Used exclusively for one-way communication with submerged submarines. Data rates: a few characters per minute. Natural sources include lightning (Schumann resonances near 7.8 Hz) and geomagnetic activity.

**Communication Uses:**
- Submarine communication — US Navy Sanguine/Project ELF (76 Hz, Wisconsin/Michigan), Russian ZEVS (82 Hz, Kola Peninsula)
- Natural Schumann resonances — global EM background used in geophysics
- Earthquake precursor monitoring and space weather research

---

### 1.2 Super Low Frequency (SLF)

| Parameter | Value |
|-----------|-------|
| Frequency | 30–300 Hz |
| Wavelength | 1,000–10,000 km |
| Propagation | Waveguide; ground and rock penetration |

**Description:** Overlaps AC power line frequencies (50/60 Hz). Very low data rates — only a few characters per minute achievable.

**Communication Uses:**
- Military submarine communication
- Underground mine radio communication
- AC power distribution signalling (50/60 Hz mains carrier)

---

### 1.3 Ultra Low Frequency (ULF)

| Parameter | Value |
|-----------|-------|
| Frequency | 300–3,000 Hz |
| Wavelength | 100–1,000 km |
| Propagation | Earth/rock penetration |

**Description:** Penetrates earth and rock effectively. Used in mines, underground facilities, and geomagnetic pulsation research.

**Communication Uses:**
- Underground mine communication systems
- Communication through the Earth for geophysics
- Seismic electromagnetic monitoring

---

### 1.4 Very Low Frequency (VLF)

| Parameter | Value |
|-----------|-------|
| Frequency | 3–30 kHz |
| Wavelength | 10–100 km |
| Propagation | Earth-ionosphere waveguide, global; seawater penetration ~20 m |

**Description:** Propagates via Earth-ionosphere waveguide covering global distances with very low attenuation. Excellent timing stability — used as frequency and time standards.

**Communication Uses:**
- Submarine communication — NATO stations (NAA, NWC, NML, GBR), Russian stations
- Navigation: Omega (decommissioned 1997), Russian RSDN-20 Alpha navigation system
- Standard time and frequency broadcasts — US Navy NAA (24 kHz), NWC (21.4 kHz)
- Avalanche beacon transceivers (457 kHz uses this adjacent range)
- Whistler and sferic atmospheric research

---

### 1.5 Low Frequency (LF)

| Parameter | Value |
|-----------|-------|
| Frequency | 30–300 kHz |
| Wavelength | 1–10 km |
| Propagation | Ground wave reliable to ~2,000 km; sky wave global at night |

**Description:** Propagates globally via sky wave at night. Extremely stable signal quality. Historically the backbone of maritime navigation and long-distance time signals.

**Communication Uses:**
- AM Longwave broadcast radio — Europe, North Africa, Asia (153–279 kHz band)
- Navigation: LORAN-C (100 kHz, decommissioned US/Europe; active South Korea, Russia), Decca Navigator (decommissioned)
- DGPS (Differential GPS) correction signals
- Non-Directional Beacons (NDB) for aviation direction-finding
- Time signals: DCF77 (77.5 kHz, Germany — 1,500 km range), MSF (60 kHz, UK Anthorn), WWVB (60 kHz, USA — drives radio-controlled clocks), JJY (40/60 kHz, Japan)
- Low-frequency RFID (125–134.2 kHz) — livestock/animal ID (ISO 11784/11785), building access control
- Inductive near-field power and data transfer

---

### 1.6 Medium Frequency (MF)

| Parameter | Value |
|-----------|-------|
| Frequency | 300 kHz–3 MHz |
| Wavelength | 100–1,000 m |
| Propagation | Ground wave ~500 km; sky wave transoceanic at night |

**Description:** AM broadcast band (535–1,705 kHz) sits here. Sky wave enables transoceanic propagation at night via D and E ionospheric layer reflection.

**Communication Uses:**
- AM Mediumwave (MW) broadcast radio — internationally 530–1,710 kHz
- Maritime distress: 500 kHz (Morse code, now superseded by GMDSS)
- Maritime Digital Selective Calling (DSC) on 2,187.5 kHz
- Maritime direction-finding (RDF)
- Emergency Position-Indicating Radio Beacons (EPIRBs) — some bands
- Coast Guard and commercial maritime voice communication
- NAVTEX (navigational telex, 518 kHz)

---

### 1.7 High Frequency (HF)

| Parameter | Value |
|-----------|-------|
| Frequency | 3–30 MHz |
| Wavelength | 10–100 m |
| Propagation | Ionospheric F-layer sky wave, multiple hops, global; propagation varies with solar activity |

**Description:** The "shortwave" band. A single station can be heard worldwide via multiple ionospheric hops. Still the backbone of long-range military, emergency, and international broadcast communication.

**Communication Uses:**
- International shortwave AM broadcast — BBC World Service, Voice of America, RFI, Deutsche Welle, CRI and dozens of others
- Amateur (Ham) radio — SSB voice, CW Morse, digital modes (FT8, PSK31, WSPR), SSTV
- Aviation HF — oceanic routes: SELCAL alerting, HF ACARS, ADS-C over HF
- Military: NVIS (Near Vertical Incidence Skywave), ALE (Automatic Link Establishment), STANAG 4285 waveform
- Over-the-Horizon (OTH) radar — US OTH-B, Australian Jindalee OTHR, Chinese Sky Wave OTH radar
- Maritime HF SSB voice and data communication
- WEFAX (weather facsimile) broadcasts — 4–22 MHz
- Pirate radio and clandestine broadcasting
- Time signals: WWV/WWVH (2.5/5/10/15/20 MHz, USA), CHU (Canada)
- High-frequency trading (HFT) microwave + HF hybrid relay circuits

---

### 1.8 Very High Frequency (VHF)

| Parameter | Value |
|-----------|-------|
| Frequency | 30–300 MHz |
| Wavelength | 1–10 m |
| Propagation | Primarily line-of-sight; sporadic-E, troposcatter for extended range |

**Description:** Compact antennas. FM radio, TV broadcasting, aviation voice, marine VHF, land mobile radio. Troposcatter and sporadic-E propagation can extend range considerably beyond line-of-sight.

**Communication Uses:**
- FM broadcast radio — 87.5–108 MHz (worldwide standard)
- VHF television broadcast — Band I (47–68 MHz), Band III (174–230 MHz); largely replaced by digital
- Aviation communications — 118–137 MHz (VHF AM voice, mandatory for all aircraft)
- Marine VHF radio — 156–174 MHz; Channel 16 (156.8 MHz) international distress and calling
- Land mobile radio / PMR — police, fire, ambulance, utilities
- NOAA Weather Radio — 162.400–162.550 MHz
- Amateur radio — 6 m (50–54 MHz), 2 m (144–148 MHz), 1.25 m (222–225 MHz)
- DAB/DAB+ digital audio broadcast — Band III: 174–240 MHz (Europe, Asia-Pacific)
- AIS (Automatic Identification System) for ships — 161.975 & 162.025 MHz
- APRS (Automatic Packet Reporting System) — 144.390 MHz (NA)
- Air Traffic Control radar beacons — ATCRBS secondary surveillance radar
- Meteor scatter communication (EME-adjacent — 144 MHz amateur)
- TV white space (TVWS) broadband — 54–790 MHz unused TV channels

---

### 1.9 Ultra High Frequency (UHF)

| Parameter | Value |
|-----------|-------|
| Frequency | 300 MHz–3 GHz |
| Wavelength | 10 cm–1 m |
| Propagation | Line-of-sight; good building penetration at lower frequencies |

**Description:** The most commercially valuable spectrum. Cellular mobile (1G–4G core), Wi-Fi 2.4 GHz, GPS, Bluetooth, DVB-T television, and hundreds of other systems. Compact antennas, good urban propagation.

**Communication Uses:**

*Cellular:*
- 1G AMPS — 824–894 MHz (US)
- 2G GSM — 850, 900, 1,800, 1,900 MHz; CDMA IS-95 same bands
- 3G UMTS/WCDMA — 850, 1,700, 1,900, 2,100 MHz; CDMA2000 (1× and EV-DO)
- 4G LTE — over 70 band numbers; key bands: 700, 800, 850, 1,700, 1,800, 1,900, 2,100, 2,300, 2,600 MHz

*GNSS/Navigation:*
- GPS L1 (1,575.42 MHz), L2 (1,227.60 MHz), L5 (1,176.45 MHz)
- GLONASS L1/L2 (~1,602/1,246 MHz)
- Galileo E1/E5/E6
- BeiDou B1/B2/B3
- NavIC (1,176.45 / 2,492.028 MHz)

*Wireless LAN:*
- Wi-Fi 2.4 GHz — 802.11b/g/n/ax (13 channels, 22 MHz wide, overlapping)
- Bluetooth Classic and BLE — 2.4–2.485 GHz (79/40 channels)
- Zigbee / Thread / Matter / IEEE 802.15.4 — 2.4 GHz

*Broadcasting:*
- UHF television — DVB-T/T2 (Europe, Africa, Asia), ATSC (North America), ISDB-T (Japan, Latin America): 470–790 MHz

*Land Mobile / PMR:*
- TETRA — 380–400 MHz (emergency services), 410–430, 450–470 MHz
- P25 / APCO-25 — 136–174, 380–512, 764–869, 896–941 MHz
- DMR (Digital Mobile Radio) — various bands

*LPWAN / IoT:*
- LoRaWAN — 433 MHz (Asia), 868 MHz (Europe), 915 MHz (Americas)
- Sigfox — 868 MHz (EU), 902 MHz (US)
- NB-IoT — deployed on existing LTE bands (700, 800, 850, 900, 1,800 MHz)
- LTE-M (Cat-M1) — same LTE bands
- Z-Wave home automation — 868.42 MHz (EU), 908.42 MHz (US)

*Other:*
- DECT cordless telephones — 1,880–1,900 MHz (Europe)
- FRS/GMRS walkie-talkies — 462–467.75 MHz (US)
- PMR446 — 446.0–446.2 MHz (Europe)
- Remote keyless entry / garage openers — 315 MHz (US), 433.92 MHz (EU)
- Military tactical: SINCGARS (30–88 MHz VHF/UHF), Link-16/JTIDS (960–1,215 MHz)
- L-band satellite services — Iridium (1,616–1,626.5 MHz), Globalstar (1,610–1,626 MHz)
- Inmarsat L-band (1,525–1,660 MHz) — voice, BGAN
- Radar altimeters — 4,200–4,400 MHz

---

### 1.10 Super High Frequency (SHF) — Microwave

| Parameter | Value |
|-----------|-------|
| Frequency | 3–30 GHz |
| Wavelength | 1–10 cm |
| Propagation | Line-of-sight; rain fade significant above 10 GHz |

**Description:** Microwave communications. Point-to-point backhaul, satellite communication, Wi-Fi 5/6 GHz, 5G NR sub-6 GHz, and radar systems. Requires directional antennas for long-distance links.

**Communication Uses:**

*5G NR (Sub-6 GHz):*
- n77/n78 — 3,300–3,800 MHz (primary 5G band globally)
- n79 — 4,400–5,000 MHz (China dominant)
- n48 CBRS — 3,550–3,700 MHz (US shared access)
- n41 — 2,496–2,690 MHz (mid-band 5G, T-Mobile US)

*Wi-Fi:*
- 802.11a/n/ac/ax — 5.15–5.85 GHz (channels 36–165, 20/40/80/160 MHz)
- 802.11ax Wi-Fi 6E — 5.925–7.125 GHz (6 GHz band, 59 new 20-MHz channels)
- 802.11be Wi-Fi 7 — 2.4/5/6 GHz, 320 MHz channels

*Fixed Microwave Backhaul:*
- Licensed point-to-point links: 6, 7, 8, 10, 11, 13, 15, 18, 23, 26, 28 GHz
- Unlicensed 5.8 GHz (ISM) — enterprise WISP and CCTV backhaul

*Satellite (SHF):*
- C-band: downlink 3.7–4.2 GHz, uplink 5.925–6.425 GHz — broadcast distribution, VSAT
- X-band: downlink 7.25–7.745 GHz, uplink 7.9–8.395 GHz — military (WGS, XTAR)
- Ku-band: downlink 10.7–12.75 GHz, uplink 13.75–14.5 GHz — DTH TV (Sky, Astra), VSAT
- Ka-band: downlink 17.7–20.2 GHz, uplink 27.5–30 GHz — Starlink, Viasat, HughesNet, O3b

*Radar:*
- S-band (2.7–3.7 GHz) — long-range weather radar, ATC surveillance
- C-band (5.3–5.7 GHz) — Doppler weather radar (WSR-88D/NEXRAD)
- X-band (8.0–12.5 GHz) — ship radar, weather, airborne weather radar
- Ku-band (12–18 GHz) — airborne synthetic aperture radar

*Other:*
- WiMAX — 2.3–2.5, 2.5–2.69, 3.4–3.6 GHz
- Direct-to-Home satellite TV — Ku-band (primarily)
- VSAT enterprise networks — C/Ku/Ka-band
- Automotive radar — 24 GHz (legacy short-range), 77–79 GHz (modern FMCW, see EHF)

---

### 1.11 Extremely High Frequency (EHF) — Millimetre Wave (mmWave)

| Parameter | Value |
|-----------|-------|
| Frequency | 30–300 GHz |
| Wavelength | 1 mm–1 cm |
| Propagation | Short line-of-sight; O₂ absorption peak at 60 GHz; severe rain fade |

**Description:** Millimetre wave. Massive bandwidth available but high path loss. Key for 5G mmWave, high-capacity backhaul, and future 6G. Requires phased-array antennas and active beam steering.

**Communication Uses:**

*5G mmWave NR:*
- n257 — 26.5–29.5 GHz (26/28 GHz band — Europe, South Korea)
- n258 — 24.25–27.5 GHz (24 GHz band — US, Europe)
- n260 — 37–40 GHz (US)
- n261 — 27.5–28.35 GHz (28 GHz band — US: AT&T, Verizon)

*Wi-Fi / WiGig:*
- IEEE 802.11ad (WiGig 1) — 57–66 GHz, 2.16 GHz channel, up to 7 Gbps
- IEEE 802.11ay (WiGig 2) — 57–71 GHz, bonded channels, up to 100 Gbps

*Fixed Wireless Backhaul:*
- E-band — 71–76 GHz (71–76) and 81–86 GHz (80 GHz): up to 10 Gbps per link, point-to-point
- W-band — 92–95 GHz (emerging)
- D-band — 130–175 GHz (6G research backhaul)

*Military Satellite (EHF):*
- MILSTAR — 44 GHz uplink, 20 GHz downlink
- Advanced EHF (AEHF) — jam-resistant nuclear command
- WGS (Wideband Global SATCOM) — Ka-band

*Sensing & Imaging:*
- Airport body scanners — passive mmWave imaging (70–100 GHz)
- Automotive FMCW radar — 77–79 GHz (modern standard: ACC, AEB, BSD, cross-traffic)
- Active Denial System (non-lethal crowd control) — 95 GHz
- Radar cross-section measurement ranges

*Science:*
- Radio astronomy — CMB polarisation measurement (BICEP, SPT), molecular spectroscopy
- Atmospheric science (MLS, Aura satellite)

*Future:*
- 6G research links — 100–300 GHz
- Inter-satellite optical/RF hybrid links (LEO constellations)

---

### 1.12 Terahertz / Sub-millimetre Wave (THz)

| Parameter | Value |
|-----------|-------|
| Frequency | 0.3–10 THz |
| Wavelength | 0.03 mm–1 mm |
| Propagation | Very short range; heavy atmospheric water vapour absorption |

**Description:** Long called the "THz gap" — difficult to generate and detect. Now emerging with solid-state THz sources. Range limited to metres to tens of metres outdoors; hundreds of metres in dry conditions.

**Communication Uses:**
- 6G ultra-high-speed links (100 Gbps+ target at 1–10 m range)
- THz security imaging (non-ionising — reveals concealed objects under clothing)
- Industrial non-destructive testing — package, composite, pharmaceutical inspection
- Medical imaging — skin cancer detection, dental imaging (no ionising radiation)
- Chemical spectroscopy — explosive and narcotics detection (THz fingerprinting)
- Astronomy: submillimetre observatories — ALMA (84–950 GHz), Herschel Space Observatory, JCMT
- Chip-to-chip interconnect research for data centre rack communications

---

## Part 2 — Optical Spectrum

### 2.1 Infrared (IR)

#### 2.1.1 Near Infrared (NIR)

| Parameter | Value |
|-----------|-------|
| Wavelength | 750 nm – 2.5 µm |
| Frequency | 120–400 THz |

**Description:** The telecom windows fall here — 850 nm, 1,310 nm, and 1,550 nm are the three most critical wavelengths in global fibre-optic networks. The 1,550 nm C-band has the lowest attenuation in silica glass (~0.2 dB/km).

**Communication & Sensing Uses:**
- **Fibre-optic communication (dominant global infrastructure):**
  - 850 nm O-band — multimode fibre, data centre short-reach (SFP, VCSEL)
  - 1,310 nm O-band — single-mode fibre, access networks (GPON)
  - 1,550 nm C-band — single-mode, lowest loss, long-haul and submarine cables
  - 1,625 nm L-band — extended capacity on existing fibre (DWDM add-on)
- **DWDM (Dense Wavelength Division Multiplexing)** — 80+ channels on a single fibre strand (C+L band combined), each channel 100 GHz apart, enabling Tbps capacity per fibre
- **IrDA (Infrared Data Association)** — 115 kbps to 16 Mbps, device-to-device (largely superseded by Bluetooth/Wi-Fi)
- **TV/AV remote controls** — 36–38 kHz modulated 940 nm LED (NEC, RC-5, RC-6 protocols)
- **Free-Space Optical (FSO) links** — building-to-building, last-mile, 1,550 nm laser: 1–10 Gbps; weather-dependent
- **LiDAR** — 905 nm (ToF, automotive, robotics) and 1,550 nm (eye-safe, long-range)
- **Optical coherence tomography (OCT)** — medical retinal and coronary imaging
- **Structured light 3D sensing** — facial recognition (iPhone Face ID, 940 nm dot projector)

#### 2.1.2 Mid Infrared (MIR)

| Parameter | Value |
|-----------|-------|
| Wavelength | 2.5–10 µm |
| Frequency | 30–120 THz |

**Communication & Sensing Uses:**
- Thermal imaging / FLIR cameras — 3–5 µm and 8–14 µm atmospheric windows
- Heat-seeking missile guidance systems (AIM-9 Sidewinder: 3–5 µm)
- MIR spectroscopy — chemical analysis, gas concentration monitoring
- Passive infrared (PIR) motion detectors — 8–14 µm human thermal emission
- Countermeasure jamming: DIRCM (Directed Infrared Countermeasures) against heat-seekers
- Astronomical observation: James Webb Space Telescope (0.6–28 µm full range)

#### 2.1.3 Far Infrared (FIR)

| Parameter | Value |
|-----------|-------|
| Wavelength | 10 µm – 1 mm |
| Frequency | 0.3–30 THz |

Bridges into the THz regime. Used primarily in astronomy (Herschel, Spitzer), thermal measurement, and submillimetre spectroscopy. Heavy atmospheric absorption limits terrestrial communication use.

---

### 2.2 Visible Light (VIS)

| Parameter | Value |
|-----------|-------|
| Wavelength | 380–750 nm (violet → red) |
| Frequency | 400–790 THz |
| Bandwidth | ~400 THz usable spectrum |

**Description:** The only portion of the EM spectrum detected by the human eye. Enormous bandwidth — orders of magnitude more than all of radio combined. Communication via modulated light sources.

**Communication Uses:**
- **LiFi (IEEE 802.11bb, 2023 standard)** — LED luminaire modulation for indoor wireless broadband; downlink ~9.6 Gbps per standard, 224 Gbps demonstrated in lab; immune to RF interference (hospitals, aircraft, submarines)
- **Free-Space Optical (FSO)** — 1.25–10 Gbps building-to-building laser links; no spectrum licence
- **Visible Light Positioning (VLP)** — indoor localisation to cm accuracy using LED fixtures
- **Optical fibre** — light (NIR/visible laser) carries data through glass
- **NASA Laser Communications Relay Demonstration (LCRD)** — 1.2 Gbps GEO relay
- **Deep-space optical communication** — Psyche mission DSOC (Deep Space Optical Comm): 267 Mbps at 16 million km
- **Underwater blue-green laser communication** — 400–530 nm penetrates seawater; submarine-to-submarine or AUV links
- **Optical wireless for EMC-sensitive environments** — aircraft cabins, MRI suites, classified facilities

Visible spectrum breakdown:

| Colour | Wavelength |
|--------|-----------|
| Violet | 380–450 nm |
| Blue | 450–495 nm |
| Green | 495–570 nm |
| Yellow | 570–590 nm |
| Orange | 590–620 nm |
| Red | 620–750 nm |

---

### 2.3 Ultraviolet (UV)

| Parameter | Value |
|-----------|-------|
| Wavelength | 10–380 nm |
| Frequency | 0.79–30 PHz |
| Sub-bands | UVA (315–380 nm), UVB (280–315 nm), UVC (100–280 nm) |

**Description:** Ionising above ~150 nm. UVC (200–280 nm) is "solar-blind" — completely absorbed by ozone; Earth's surface has near-zero solar UVC background, enabling low-noise detection.

**Communication Uses:**
- **UV-C Non-Line-of-Sight (NLOS) scatter communication** — 200–280 nm: atmospheric Mie/Rayleigh scattering enables around-corner links without direct LOS; 100 m to ~1 km; covert military use
- **UV-C optical wireless** — immune to sunlight interference due to solar-blind window
- Fluorescence-based fibre sensing — structural health monitoring
- **Astronomical UV observation** — Hubble UV/Optical channel, GALEX, Swift UVOT
- UV LED sterilisation (254 nm UVC) — hospitals, water treatment, surface disinfection
- UV fluorescence authentication — banknote, document security features

---

## Part 3 — Ionising Radiation (X-Ray & Gamma Ray)

### 3.1 X-Ray

| Parameter | Value |
|-----------|-------|
| Wavelength | 0.01–10 nm |
| Frequency | 30 PHz–30 EHz |
| Sub-bands | Soft X-ray (0.1–2 keV), Hard X-ray (2–100 keV) |

**Description:** Penetrates soft tissue; absorbed by dense matter. Generating and modulating X-rays for communication is technically extremely challenging and power-hungry. Most applications are imaging and sensing.

**Communication & Navigation Uses:**
- **XNAV** — X-ray pulsar navigation for deep-space spacecraft; NASA SEXTANT experiment on ISS demonstrated position knowledge to ~5 km using X-ray pulsar timing
- **XCOM** — NASA theoretical framework for X-ray communication at Gbps over interplanetary distances using compact sources
- Medical imaging: radiography, CT, fluoroscopy, mammography, cone-beam CT
- Industrial NDT — pipeline weld inspection, composite material testing, aerospace part inspection
- Airport and cargo security scanning
- X-ray astronomy — Chandra X-ray Observatory, XMM-Newton, eROSITA
- X-ray diffraction (XRD) crystallography — pharmaceutical and material research
- Synchrotron radiation sources — advanced material characterisation

---

### 3.2 Gamma Ray (γ-Ray)

| Parameter | Value |
|-----------|-------|
| Wavelength | < 0.01 nm (< 10 pm) |
| Frequency | > 30 EHz (> 300 keV photon energy) |

**Description:** Highest energy photons. Emitted by nuclear reactions, radioactive decay, cosmic ray interactions, and astrophysical processes (neutron stars, black holes). No practical gamma-ray communication system currently exists — generating modulated gamma radiation at useful power levels is not feasible with current technology.

**Applications:**
- **Nuclear medicine** — PET (Positron Emission Tomography, 511 keV annihilation photons), SPECT imaging
- **Industrial radiography** — gamma scanning of pipelines, oil & gas infrastructure, cargo containers (Ir-192, Co-60 sources)
- **Gamma-ray astronomy** — Fermi LAT (20 MeV–300 GeV), INTEGRAL, Compton GRO; gamma-ray burst (GRB) timing used as cosmic synchronisation pulses for navigation research
- Mössbauer spectroscopy — material science, mineralogy
- Nuclear power plant monitoring — criticality safety, flux measurement
- **Research** — nuclear Maser / graser (gamma-ray laser) concepts remain theoretical

---

## Part 4 — Mobile Cellular Communication Generations

### 0G — Pre-Cellular Mobile Radio (1940s–1970s)

- **Frequency:** 150–450 MHz
- **Access method:** FDMA, manual
- **No handoff between cells**

A single powerful base station covered a city. Operator-connected calls. Systems:
- MTS (Mobile Telephone System) — Bell Labs, 1946, 35–44 MHz, 6 channels
- IMTS (Improved MTS) — 1964, 152/454 MHz, direct dialling
- Autotel — Canada
- ARP (Autoradiopuhelin) — Finland 1971; world's first public mobile network (150 MHz, 80 base stations)

---

### 1G — First Generation Analog Cellular (1979–1992)

- **Frequency:** 450, 800, 850, 900 MHz
- **Access method:** FDMA (Frequency Division Multiple Access)
- **Modulation:** Analog FM voice
- **Data:** 2.4 kbps modem-over-voice
- **Handoff:** Automatic

First true cellular architecture with frequency reuse and automatic handoff. Voice only; no encryption; easily scanned.

| System | Region | Frequency | Year |
|--------|---------|-----------|------|
| NTT (Japan) | Japan | 800 MHz | 1979 |
| NMT-450/900 | Nordic countries | 450/900 MHz | 1981 |
| AMPS | USA | 824–894 MHz | 1983 |
| TACS | UK | 900 MHz | 1985 |
| C-Netz | Germany | 450 MHz | 1985 |
| RTMS | Italy | 450 MHz | 1985 |
| JTACS | Japan | 800/900 MHz | 1988 |

---

### 2G — Second Generation Digital Cellular (1991–present, legacy)

- **Frequency:** 850, 900, 1,800, 1,900 MHz
- **Access method:** TDMA (GSM) / CDMA (IS-95)
- **Modulation:** GMSK (GSM), QPSK (CDMA)
- **Data:** 9.6 kbps (circuit-switched) → 115 kbps (GPRS) → 384 kbps (EDGE)

First digital cellular. SIM cards (GSM). SMS text messaging. Encrypted air interface. Two global families:

**GSM family (3GPP):**
- GSM (1991) — TDMA, 8 users per 200 kHz channel
- GPRS (2.5G, 2000) — packet data overlay: 56–115 kbps, always-on IP
- EDGE (2.75G, 2003) — 8-PSK modulation: up to 384 kbps

**CDMA family (3GPP2):**
- cdmaOne / IS-95 (1995) — 1.25 MHz channel, spread spectrum
- IS-95B — 64 kbps data

---

### 3G — Third Generation Mobile Broadband (2001–present, legacy)

- **Frequency:** 850, 1,700, 1,900, 2,100 MHz
- **Channel width:** 5 MHz (WCDMA) / 1.25 MHz (CDMA2000)
- **Access method:** W-CDMA / CDMA2000 / TD-SCDMA
- **Peak data:** 2 Mbps (Release 99) → 14.4 Mbps (HSDPA) → 42 Mbps (HSPA+) → 672 Mbps (DC-HSPA+)
- **Standard:** IMT-2000

True mobile internet. Enabled smartphones, video calling, mobile email.

| Standard | Region | Year | Peak DL |
|----------|---------|------|---------|
| WCDMA/UMTS | Global (GSM evolution) | 2001 | 2 Mbps |
| CDMA2000 1×RTT | Americas, Korea | 2000 | 307 kbps |
| CDMA2000 EV-DO Rev 0 | Americas, Korea | 2002 | 2.4 Mbps |
| CDMA2000 EV-DO Rev A | Americas, Korea | 2006 | 3.1 Mbps |
| TD-SCDMA | China | 2009 | 2.8 Mbps |
| HSDPA (3.5G) | Global | 2005 | 14.4 Mbps |
| HSUPA | Global | 2007 | 5.76 Mbps UL |
| HSPA+ (3.75G) | Global | 2008 | 42 Mbps (DC: 84 Mbps) |

---

### 4G — Fourth Generation LTE / LTE-Advanced (2009–present)

- **Frequency:** Over 70 band numbers; key: 700, 800, 850, 1,700, 1,800, 1,900, 2,100, 2,300, 2,600 MHz
- **Channel width:** 1.4–20 MHz (LTE); up to 100 MHz aggregated (LTE-A)
- **Access method:** DL: OFDMA; UL: SC-FDMA
- **Peak data:** 150 Mbps (Cat 4) → 300 Mbps (Cat 6) → 1 Gbps (LTE-A Cat 15) → 3 Gbps (LTE-A Pro)
- **Standard:** IMT-Advanced (Release 10+)

All-IP network — VoLTE (Voice over LTE) replaces circuit-switched voice. MIMO standard.

Key technologies by release:

| Release | Year | Key Feature |
|---------|------|-------------|
| Rel. 8 (LTE) | 2009 | Baseline: OFDMA, 2×2 MIMO, 150 Mbps |
| Rel. 9 | 2010 | eMBMS, MIMO improvements |
| Rel. 10 (LTE-A) | 2011 | Carrier aggregation (2 carriers), 4×4 MIMO, 1 Gbps |
| Rel. 11 | 2012 | CoMP, eICIC, 8 carriers CA |
| Rel. 12 | 2015 | Small cells, D2D (Device-to-Device), 256-QAM DL |
| Rel. 13 (LTE-A Pro) | 2016 | LAA (LBT in 5 GHz), eMTC/NB-IoT, 32 carriers |
| Rel. 14 | 2017 | V2X (Vehicle-to-Everything), eLAA |
| Rel. 15 | 2018 | Last major LTE release before 5G focus |

---

### 5G — Fifth Generation New Radio (2019–present)

- **Frequency:** Three tiers:
  - FR1 sub-1 GHz: 410–960 MHz (coverage layer — n28, n71, n5, n8)
  - FR1 sub-6 GHz: 1–6 GHz (capacity layer — n77/n78: 3.3–3.8 GHz; n79: 4.4–5 GHz; n41: 2.5 GHz)
  - FR2 mmWave: 24.25–52.6 GHz (speed layer — n257, n258, n260, n261)
- **Channel width:** 5–100 MHz (FR1); 50–400 MHz (FR2)
- **Access method:** OFDM + Massive MIMO
- **Peak data:** 1 Gbps (sub-6, typical); 4–20 Gbps (mmWave)
- **Latency:** 1 ms (URLLC); 4–8 ms (typical)
- **Standard:** IMT-2020 (3GPP Release 15–18+)

Three service categories:
- **eMBB** — enhanced Mobile Broadband: extreme throughput for consumers
- **URLLC** — Ultra-Reliable Low-Latency Communication: autonomous vehicles, industrial automation, remote surgery
- **mMTC** — massive Machine-Type Communications: 1 million devices per km² (IoT)

Key 5G technologies:
- **Massive MIMO** — 64T64R, 128T128R, 256T256R antenna arrays; 3D beamforming
- **Network slicing** — virtualised private networks over shared physical infrastructure
- **NSA vs SA** — Non-Standalone (5G NR + 4G LTE core) vs Standalone (5G NR + 5G Core)
- **Dynamic Spectrum Sharing (DSS)** — simultaneous 4G/5G on same carrier
- **C-V2X** — cellular vehicle-to-everything sidelink
- **Private 5G networks** — enterprise campus, factory, port, mining deployments

3GPP 5G Release timeline:

| Release | Year | Key Features |
|---------|------|-------------|
| Rel. 15 | 2018 | 5G NR baseline; NSA and SA architectures |
| Rel. 16 | 2020 | URLLC, V2X, unlicensed NR (NR-U), IAB (backhaul) |
| Rel. 17 | 2022 | NTN (Non-Terrestrial Networks — satellite 5G), RedCap (reduced capability IoT), sidelink enhancements |
| Rel. 18 (5G-Advanced) | 2024 | AI/ML in air interface, XR optimisation, ambient IoT, uplink enhancements |

---

### 6G — Sixth Generation (Target: ~2030)

- **Frequency:** Sub-6 GHz (inherited) + mmWave (FR2) + THz (FR3: 100–300 GHz) + optical
- **Peak data target:** 1 Tbps
- **Latency target:** < 0.1 ms
- **Density target:** 10⁷ connections/km²
- **Standard:** IMT-2030 (3GPP Release 20+, ITU-R IMT-2030)

Key 6G research pillars:
- **THz communications** — 100–300 GHz and beyond for ultra-high-speed short links
- **Reconfigurable Intelligent Surfaces (RIS)** — programmable reflector panels reshape signal propagation
- **AI-native air interface** — ML models embedded in physical layer for channel estimation, beam management
- **Integrated Sensing and Communication (ISAC)** — same waveform for both radar sensing and data transfer
- **Non-Terrestrial Networks (NTN)** — seamless integration of LEO/MEO/GEO satellite, HAPS (stratospheric), and UAV layers with terrestrial
- **Holographic communication** — multi-view 3D holographic video requiring Tbps+ sustained throughput
- **Extended Reality (XR)** — fully immersive AR/VR/MR requiring <1 ms latency
- **Energy efficiency** — 100× improvement over 5G per bit
- **Distributed MIMO / Cell-free networks** — no cell boundaries; user-centric connectivity

Key research programmes: 3GPP Rel-20+, EU Hexa-X / Hexa-X-II, Samsung Research 6G, Nokia Bell Labs, Ericsson Research, NTT Docomo 6G White Paper, China IMT-2030 Promotion Group.

---

## Part 5 — Satellite Communication Bands Reference

| Band | Downlink | Uplink | Primary Use | Key Systems |
|------|----------|--------|-------------|-------------|
| L-band | 1.525–1.559 GHz | 1.626–1.660 GHz | Mobile satphone, IoT, GNSS | Inmarsat, Iridium, Globalstar |
| S-band | 2.5–2.535 GHz | 2.655–2.690 GHz | Mobile SATCOM, weather, TT&C | METOP, NASA DSN, Sirius XM |
| C-band | 3.7–4.2 GHz | 5.925–6.425 GHz | TV distribution, VSAT enterprise | Intelsat, SES, AsiaSat |
| X-band | 7.25–7.745 GHz | 7.9–8.395 GHz | Military SATCOM | WGS, XTAR, Skynet (UK) |
| Ku-band | 10.7–12.75 GHz | 13.75–14.5 GHz | DTH TV, VSAT, maritime | Sky, Eutelsat, SES |
| Ka-band | 17.7–21.2 GHz | 27.5–31.0 GHz | Broadband HTS | Starlink, Viasat, O3b mPOWER |
| Q/V-band | 37.5–42.5 GHz | 47.2–51.4 GHz | Gateway feeders, future HTS | Telesat Lightspeed |
| EHF (mil) | 20.2–21.2 GHz | 43.5–45.5 GHz | Nuclear survivable comms | MILSTAR, AEHF |
| Optical | ~1,550 nm | ~1,550 nm | ISLs, relay | Starlink ISLs, LCRD, SDA |

---

## Part 6 — Wi-Fi Standards Reference

| Standard | Wi-Fi Name | Band(s) | Max Throughput | Year | Key Technologies |
|----------|-----------|---------|---------------|------|-----------------|
| 802.11 | — | 2.4 GHz | 2 Mbps | 1997 | DSSS/FHSS |
| 802.11b | Wi-Fi 1 | 2.4 GHz | 11 Mbps | 1999 | DSSS, CCK |
| 802.11a | Wi-Fi 2 | 5 GHz | 54 Mbps | 1999 | OFDM |
| 802.11g | Wi-Fi 3 | 2.4 GHz | 54 Mbps | 2003 | OFDM on 2.4 GHz |
| 802.11n | Wi-Fi 4 | 2.4/5 GHz | 600 Mbps | 2009 | MIMO 4×4, 40 MHz channels |
| 802.11ac | Wi-Fi 5 | 5 GHz | 3.5 Gbps | 2013 | MU-MIMO, 160 MHz, 256-QAM |
| 802.11ax | Wi-Fi 6 | 2.4/5 GHz | 9.6 Gbps | 2019 | OFDMA, BSS Colouring, TWT |
| 802.11ax | Wi-Fi 6E | 2.4/5/6 GHz | 9.6 Gbps | 2021 | 6 GHz band (59 new channels) |
| 802.11be | Wi-Fi 7 | 2.4/5/6 GHz | 46 Gbps | 2024 | 320 MHz, 4096-QAM, MLO, 16×16 MIMO |
| 802.11ad | WiGig 1 | 60 GHz | 7 Gbps | 2012 | 2.16 GHz channel, short range |
| 802.11ay | WiGig 2 | 57–71 GHz | 100 Gbps | 2021 | Bonded channels, MU-MIMO |
| 802.11bb | LiFi | Visible/IR | 9.6 Gbps (std) | 2023 | LED/LD modulation |

---

## Part 7 — Complete Spectrum Reference Table

| Band | Frequency | Wavelength | Primary Communication Use | Propagation |
|------|-----------|-----------|--------------------------|-------------|
| ELF | 3–30 Hz | 10,000–100,000 km | Submarine comms | Earth-ionosphere waveguide |
| SLF | 30–300 Hz | 1,000–10,000 km | Submarine comms, mines | Waveguide, rock penetration |
| ULF | 300–3,000 Hz | 100–1,000 km | Mine comms, geophysics | Earth/rock penetration |
| VLF | 3–30 kHz | 10–100 km | Submarine, navigation, time signals | Global waveguide |
| LF | 30–300 kHz | 1–10 km | Longwave AM, LORAN, RFID, time | Ground wave 2,000 km; sky wave global at night |
| MF | 300 kHz–3 MHz | 100 m–1 km | AM broadcast, maritime | Ground wave 500 km; sky wave at night |
| HF | 3–30 MHz | 10–100 m | Shortwave, military, aviation oceanic | Ionospheric F-layer, global |
| VHF | 30–300 MHz | 1–10 m | FM, aviation, marine, DAB, TV | Line-of-sight; sporadic-E |
| UHF | 300 MHz–3 GHz | 10 cm–1 m | Cellular 1G–4G, Wi-Fi 2.4, GPS, BT | LOS; good building penetration |
| SHF | 3–30 GHz | 1–10 cm | 5G sub-6, Wi-Fi 5/6, satellite, radar | LOS; rain fade >10 GHz |
| EHF | 30–300 GHz | 1 mm–1 cm | 5G mmWave, WiGig, E-band backhaul | Short LOS; O₂ absorption 60 GHz |
| THz | 0.3–10 THz | 30 µm–1 mm | 6G research, security imaging, spectroscopy | Metres only; water vapour absorption |
| Far-IR | 0.3–30 THz | 10 µm–1 mm | Thermal sensing, astronomy | Atmospheric windows |
| Mid-IR | 30–120 THz | 2.5–10 µm | FLIR, heat-seeking, gas sensing | 3–5 µm and 8–14 µm windows |
| Near-IR | 120–400 THz | 750 nm–2.5 µm | Fibre optic, DWDM, IrDA, LiDAR | Glass fibre; FSO (fog-limited) |
| Visible | 400–790 THz | 380–750 nm | LiFi, FSO, deep-space laser comms | Straight-line; blocked by opaque materials |
| UV | 0.79–30 PHz | 10–380 nm | UV-C NLOS scatter links, astronomy | UVC solar-blind; ozone absorbs >280 nm |
| X-Ray | 30 PHz–30 EHz | 0.01–10 nm | XNAV, medical, NDT, security | Penetrates soft matter; absorbed by dense |
| Gamma | >30 EHz | <0.01 nm | PET, cancer therapy, gamma astronomy | Highly penetrating |

---

*End of Document — Electromagnetic Spectrum & Communications Reference*

> **Note:** Frequency allocations vary by ITU region (Region 1: Europe/Africa, Region 2: Americas, Region 3: Asia-Pacific) and by national regulator (FCC, Ofcom, BEREC, CCK, CA Kenya, etc.). This document presents internationally common allocations. Always consult national frequency allocation tables for regulatory compliance.
