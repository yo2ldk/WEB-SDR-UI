

<img width="1600" height="799" alt="2776be7b-0f50-4614-a252-c78e64d8d47a" src="https://github.com/user-attachments/assets/11475081-c1d8-4cc5-bf69-3cecf2085065" />



# 📡 WEB UI SDR Radio — YO2LDK

**A full-featured SDR receiver that lives in your browser.** Plug in your dongle, open one HTML file, press **Start** — and you are on the air. No installer, no drivers to hunt down for the app itself, no EXE. Just spectrum, waterfall, demodulators and decoders, on your desktop, tablet or phone.

> **Project:** WEB UI SDR Radio - YO2LDK  
> **Format:** Single-page HTML application  
> **Primary target:** Chromium-based browsers (Google Chrome / Microsoft Edge, desktop and Android)

<img width="1600" height="774" alt="day" src="https://github.com/user-attachments/assets/e6b6a74c-9a35-47cf-a848-5724de9a4ff1" />


## Made for hams, SWLs and DXers

Whether you chase DX on 40 m, copy FT8 on your lunch break, hunt shortwave broadcasters, decode weather faxes or just like watching the bands breathe, this receiver puts the tools in one window:

- 🎛️ **Real receiver feel** — two VFOs, tuning steps, hold-to-accelerate tuning, band shortcuts, analog S-meter with day/night face, squelch, noise blanker, noise reduction and auto-notch.
- 🌊 **Waterfall you can read** — FFT up to very high resolution, Blackman-Harris window for strong HF signals, peak hold, zoom, and even a **3D waterfall** view.
- 📻 **From longwave to VHF** — AM, **synchronous AM (SAM, SAM-U, SAM-L)**, USB, LSB, CW, CW-R, NFM, WFM, DSB and a DRM IF output.
- 🧩 **Built-in decoders** — CW, **CW skimmer**, RTTY, PSK31, APRS 1200, FT8, SSTV, WEFAX and RDS. No virtual cables needed for the common modes.
- 🔌 **Plug-and-play hardware** — RTL-SDR, Airspy R2/Mini, **Airspy HF+ Discovery**, HackRF, RX888 / mkII, FUNcube Dongle Pro/Pro+, or any IQ-over-WebSocket server.
- 📱 **Takes it to the field** — a touch-optimised layout for phones and tablets: pinch to zoom, drag the waterfall to tune, fullscreen, and the screen stays awake while you receive.

## What's new

### 🆕 Airspy HF+ Discovery support (WebUSB)

The HF+ Discovery is a favourite for weak-signal HF listening, and it now works directly from the browser.

- Direct WebUSB driver (USB `03EB:800C`), written to follow the behaviour of the open-source **libairspyhf**.
- Covers the HF (0.009–31 MHz) and VHF (60–260 MHz) ranges of the receiver.
- The sample rate is read from the device; the page picks the rate closest to the **Rate** field.
- Hardware controls: **AGC** with high/low threshold, **manual attenuator** (0–48 dB in 6 dB steps), **HF LNA** and an **I/Q balance** option for zero-IF rates.
- Fine tuning below the device's kHz step is done in software, so you tune to the hertz.
- The existing tools keep working with it: upconverter offset, spectrum inversion, calibration in Hz or ppm, software decimation, decoders, skimmer.

> **Status:** the HF+ driver has been checked against a simulated device that implements the libairspyhf protocol. Reports from real hardware (and screenshots!) are very welcome.

### 🆕 Phone and tablet interface

The layout adapts to the screen instead of shrinking the desktop one:

- Compact header on phones; menus open as **bottom sheets** that fit the screen.
- **Pinch** the spectrum or waterfall to zoom, **drag** the waterfall to move the frequency, **tap** to tune.
- Larger touch targets, 16 px form fields (no unwanted zoom on iOS), and safe-area support for notched phones.
- Dedicated layouts for phone portrait, phone landscape, tablet portrait and tablet landscape.
- **Fullscreen** button and **screen wake lock** while the receiver is running.
- The desktop layout is unchanged.

> USB access from a phone needs an Android device with Chrome or Edge and a USB OTG cable. iPhone and iPad browsers do not offer WebUSB, but the WebSocket IQ source works anywhere.

## Overview

This project brings a feature-rich SDR receiver interface to the browser. It is delivered as a self-contained HTML page rather than a conventional Windows executable. Open the page in a compatible browser, select a receiver, grant the requested device permissions, and start listening.

The interface includes a live spectrum display, waterfall, dual VFO controls, demodulation modes, receiver-specific hardware controls, audio processing, signal decoders, and optional information panels.

## Supported input sources

- **Demo mode** — simulated IQ source for exploring the interface without connected radio hardware.
- **RTL-SDR** — direct WebUSB access for supported R820T-based devices.
- **Airspy R2 / Mini** — direct WebUSB receiver access.
- **Airspy HF+ Discovery** — direct WebUSB access with AGC, attenuator, LNA and software fine tuning (see above).
- **HackRF** — direct WebUSB receiver access, with internal sampling and software decimation handling.
- **RX888 / RX888 mkII** — direct WebUSB access to the 16-bit HF ADC stream, with an in-page DSP worker for digital down-conversion. The page can load the Cypress FX3 firmware image when a device is in boot mode.
- **FUNcube Dongle Pro / Pro+** — WebHID control combined with stereo audio IQ capture through the browser audio subsystem.
- **WebSocket IQ** — network IQ input for compatible `rtl_tcp`, HackRF, RSP1, or bridge servers. The endpoint and sample format are configurable.

Hardware access depends on browser support, operating-system drivers, device permissions, and the specific receiver model. Direct USB/HID access is generally available in Chrome and Edge, not in every browser.

## Receiver and tuning features

- Start / Stop receiver control and selectable SDR input.
- Demodulation modes: AM, SAM (synchronous AM with carrier PLL), SAM-U and SAM-L (single-sideband synchronous AM), USB, LSB, CW, CW-R, NFM, WFM and DSB.
- **DRM IF output** — sends a 12 kHz IF audio signal to an external decoder such as Dream, plus a DRM presence / robustness-mode detector.
- Dual VFO presentation (A/B) with selectable active VFO and frequency tuning controls; hold the tuning buttons to accelerate.
- Frequency entry, tuning-step selection, bandwidth cycling, band shortcuts (HamRadio and SWL / Broadcast), and frequency calibration in Hz or ppm.
- Upconverter frequency offset (Ham It Up, SpyVerter and similar) and spectrum inversion options.
- Squelch with threshold control.
- Configurable sample rate and software decimation where supported.
- Receiver-specific gain, attenuation, AGC, LNA, amplifier, bias-tee, ADC, and related hardware controls where exposed by the selected device.

## Spectrum, waterfall, and display

- Real-time spectrum and waterfall visualizations, plus a **3D waterfall** perspective view of the last seconds of spectrum.
- Adjustable FFT size, averaging, window function (including Blackman-Harris), spectrum floor and range.
- Zoom controls and peak hold.
- **Band plan overlay** — built-in approximate IARU Region 1 plan, or load your own CSV (`start,end,type[,label]`, with types such as cw, dig, ssb, all, bcn, fm and sat).
- **EiBi schedule support** — load an EiBi CSV and see broadcaster names for the tuned frequency.
- Pin a frequency on the waterfall with Shift+click.
- Custom spectrum background: solid colours or a selected image, with sizing, positioning, dimming, fit, and fill controls.
- Resizable spectrum / waterfall split and adjustable auxiliary panel.
- Analog **S-meter** (S units, dBm, watt or µV) with calibration, day/night back-lit face; dock it in the header or drag it out to float it.
- UTC date and time display.

## Audio and signal tools

- Audio output level control and selectable audio output device — for example a virtual audio cable feeding Dream, fldigi or MMSSTV (Chrome / Edge).
- Noise blanker (NB) for impulse noise, audio noise reduction (NR, three strengths), and auto-notch filtering (ANF) for steady tones and heterodynes.
- Audio spectrum / spectrogram panel.
- Built-in decoder panel with selectable modes:
  - CW, with a **CW skimmer** that decodes many stations at once and labels the spectrum with their callsigns (click a label to tune)
  - RTTY
  - PSK31
  - APRS 1200
  - FT8 (JavaScript port of ft8_lib)
  - SSTV
  - WEFAX
  - DRM detection
- RDS decoder for WFM reception.
- Decoder-specific controls where applicable, including RTTY shift / baud rate, FT8 band selection, SSTV mode and image saving, and WEFAX speed / IOC / phasing controls.
- Save decoded SSTV and WEFAX images as PNG where supported by the interface.

Decoder performance depends on signal quality, audio path, sample rate, timing, and the capabilities of the browser and computer.

## Information ticker

An optional configurable information ticker can display:

- Space-weather information (including solar indices and alerts).
- A rough HF propagation estimate.
- Weather information and forecast-derived warnings for a selected or automatically resolved location.
- Earthquake information from nearby and worldwide events.

The ticker can be paused by hovering, its speed can be adjusted, and individual information categories can be enabled or disabled. The page identifies its information providers in the Info panel (NOAA SWPC, Open-Meteo, USGS, and IP-based location lookup). Forecast-derived warnings are not official emergency alerts, and propagation estimates are indicative only. On narrow phone screens the ticker is hidden to save space.

## Why a web application instead of an EXE?

A browser-based SDR interface offers several practical advantages over a traditional, platform-specific executable:

1. **No conventional installation** — the application is opened as an HTML page; there is no installer or Windows setup wizard.
2. **Cross-platform potential** — the same page can run on supported desktop operating systems, and on Android, wherever a compatible browser and required device APIs are available.
3. **Easy updates** — replace the HTML file with a newer release; there is no separate executable installation process.
4. **Portable and easy to share** — one page can be stored locally, placed on a web server, or published in a Git repository.
5. **Accessible interface** — the UI runs in a familiar browser window and can be used alongside other browser-based radio tools.
6. **Direct hardware access** — supported browsers can communicate with USB/HID receivers through WebUSB and WebHID after the user grants permission.
7. **Network receiver support** — WebSocket IQ input makes it possible to use a remote or locally hosted IQ server without building a separate native client into the page.
8. **No mandatory backend for local operation** — the demo and supported direct-device modes execute in the browser. Optional online information features naturally require internet access.
9. **Simpler distribution** — a release can be downloaded from GitHub and opened without managing a separate application package.

### Browser application vs. native executable

| Area | Browser-based HTML page | Native EXE |
|---|---|---|
| Installation | Usually open the page directly | Usually download / install or unpack |
| Updates | Replace the page | Install a new build |
| OS portability | Depends on browser and Web API support | Usually built per operating system |
| Phone / tablet | Same page, touch-optimised layout | Usually a separate app |
| Hardware access | WebUSB / WebHID permissions and browser support | Native drivers and application APIs |
| Network IQ | Can use browser WebSocket | Depends on application implementation |
| Distribution | One HTML file / GitHub release | Executable and often supporting files |
| System integration | Limited to browser permissions and APIs | Typically deeper OS integration |

A web page is not universally superior to an EXE. Native software can provide broader hardware-driver support, lower-level device access, background operation, and deeper operating-system integration. This project chooses the browser model for convenient distribution, portability, and a unified UI.

## Running the application

1. Download `WEB_UI_SDR_Radio` from this repository.
2. Open it in a recent version of **Google Chrome** or **Microsoft Edge**.
3. Select **Demo** to explore the interface, or choose the SDR hardware / IQ source you intend to use.
4. For direct USB/HID receivers, connect the device and press **Start**. Select the device in the browser permission dialog when prompted.
5. For WebSocket IQ, open **Hardware**, enter the WebSocket endpoint and select the matching IQ sample format before starting.
6. Use the **Band**, **Receive**, **Tools**, **Spectrum**, **Hardware**, and **Info** menus to configure the receiver and interface.

### On a phone or tablet

1. Open the page in Chrome or Edge on Android.
2. Connect the receiver with a USB OTG cable, or choose the WebSocket source.
3. Press **Start**, then use the **⛶** button for fullscreen.
4. Pinch to zoom, drag the waterfall to move the frequency, tap to tune.

### Important browser requirements

- WebUSB and WebHID are supported by Chromium-based browsers on supported platforms. Firefox and Safari may not expose the APIs required by all direct-device modes, and iOS browsers have no WebUSB.
- Browser security rules may restrict powerful device APIs when a page is opened from an insecure remote origin. For hosted use, serve the page over HTTPS. Local-file behavior can vary by browser and API.
- Device drivers and permissions still matter. For example, the RX888 and the Airspy HF+ Discovery may require a WinUSB driver on Windows (for example installed with Zadig), and Linux may need udev rules for USB access.
- FUNcube audio capture requires the correct stereo audio input to be selected and configured in the operating system. A 2-channel, 192 kHz input is recommended for full bandwidth when the device and audio driver support it.
- WebSocket mode requires a compatible IQ server reachable from the browser. The page does not itself install or launch `rtl_tcp` or another server.
- Some information ticker features contact third-party online data providers and therefore require internet access.

## Privacy and permissions

The browser asks for access to USB, HID, audio input, or other capabilities only when the corresponding feature is used. Device permissions are managed by the browser. The optional location lookup uses an IP-based location service unless a location or locator is entered manually. Review the browser's site permissions and the external providers' policies when using hosted deployments.

## Credits

- RTL-SDR WebUSB driver based on **rtlsdrjs** by Sandeep Mistry (Apache-2.0).
- FT8 decoder is a JavaScript port of **ft8_lib** by Karlis Goba (MIT).
- Airspy R2 and Airspy HF+ protocol handling follows the behaviour of the open-source **libairspy** and **libairspyhf**.
- RX888 protocol follows the SDDC firmware ecosystem (libsddc / ExtIO_sddc / ka9q-radio).
- Space-weather, weather and earthquake data: NOAA SWPC, Open-Meteo and USGS.

## Disclaimer

This is a receive-oriented SDR interface. Actual capabilities depend on the connected hardware, firmware, browser, operating system, and IQ source. Always comply with local radio regulations and use appropriate RF safety practices. The information ticker is informational and should not be used as an emergency-warning service.

---

**WEB UI SDR Radio - YO2LDK**  
*Browser-based SDR reception and signal-analysis interface. 73 and good DX!*
