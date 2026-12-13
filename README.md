<p align="center">
  <img src="assets/banner.svg" alt="Adwait Kokate | Mechanical Engineer" width="100%">
</p>

<p align="center">
  <a href="https://adwaitkokate.github.io">Interactive Portfolio &amp; CV</a> &nbsp;✦&nbsp;
  <a href="mailto:adwait.kokate24@pccoepune.org">Email</a> &nbsp;✦&nbsp;
  <a href="https://github.com/Adwaitkokate">GitHub</a>
</p>

<p align="center"><img src="assets/h-ignition.svg" alt="Ignition" width="100%"></p>

Hey, I'm **Adwait Kokate**, a third-year Mechanical Engineering student at **PCCOE, Pune** (`CGPA 8.48`). Most of my projects start with pulling parts apart on a real car or bike, wiring off-the-shelf controllers into something practical, or laying up carbon fibre in the workshop.

I enjoy bridging mechanical builds (`CATIA V5`, `AutoCAD`, vacuum-bagged carbon fibre, steel fabrication) with electronics (`ESP32`, `Arduino`, `CAN Bus`, `ESP-NOW`) and software (`Kotlin`, `Android`, `Python`), from reverse-engineering the TVS Connect BLE protocol on my bike's tail lights to filing a patent for **EDIS**.

<p align="center"><img src="assets/h-garage.svg" alt="In the Garage" width="100%"></p>

✦ **Apache RTR 310 Smart RGB Tail Lights:** Dual 17-LED (`34 px`, silicone-sleeved black-PCB WS2812B strips mounted under the RTR 310 tail cowl, wired via `GPIO 18/19`, `330 Ω` resistors, and taped NodeMCU ESP32). Reverse-engineered the **TVS Connect app BLE protocol (`TVSMVGSASBENTORQ`, 20-byte `0xEA` XOR frames, `AES-CTR` auth, no CAN tapped)** paired with a 5-tab Jetpack Compose app featuring live `Brake`, `Brake + Hazard`, `Hazard`, `Studio Rainbow (56% speed)`, `Street safe / Track F1 / Show mode` presets, `36` effects, `16` palettes, and wireless **BLE OTA (`GATT 0x0005`)**.

✦ **Creta Lights (Adaptive &amp; Wireless Retrofit):** Concealed behind-bumper steel brackets carrying twin 3-lens bi-LED projectors behind aluminum cutoff shutters on `MG-995` servos (`EEPROM` angle presets, `MPU6050` pitch auto-leveling, `BH1750` day/night relays, progressive `Weepy` wink, alternating Trick modes), controlled from a Kotlin Bluetooth (`HC-05`) app and a dual-ESP32 **ESP-NOW V2** OLED handheld panel *(ongoing)*.

✦ **Filed Indian Patent (`202521134646`):** **EDIS (Eco Drive Intelligence System)** ("A Real-Time Vehicle Telematics System, Apparatus and Method for Event-Based Fuel Cost and Emission Analytics"). Pulls live OBD-II CAN telemetry for rupee-per-minute fuel feedback and Eco-Score coaching across an **Android app** (`Firebase`), the standalone **MK1** `ESP32` + `4" ILI9488` unit (`3D-printed` in `CATIA V5`), and an **MK2** capacitive touch/GPS upgrade *(ongoing)*.

✦ **Workshop &amp; campus builds:** Proposed **VOLTIWATT** 3D building energy model for PCCOE Classroom 9206CR (`ESP32` + `PZEM-004T` 50A CT, `GPIO 25/26` relays, wall rocker override, Mon-Sat timetable + `6 PM` cutoff), laid up vacuum-bagged **3K twill Carbon Fibre plates**, converted **Skoda Superb seats** with welded steel subframes and **swivel roller wheels**, built an **Arduino H4 glare dimmer** (`3x BH1750` + `PCA9548A` + 5s baseline), a **twin 2,000 mL bottle ESP32 Submarine** (`2 × 6` sets of `10 mL` syringes = `12` syringes / `120 mL` ballast + `450 g` dead-weight trim), an **AWD Hydraulic JCB** (`12V 200 RPM` syringe actuators + `DRV8833` + WebSocket), an **Expense Manager** Kotlin app (`3,771 HDFCBK SMS`, *work in progress with regex/duplicate bugs under active fixing*), and the **Carculator** CLI (`MATLAB` → `Python`).

<p align="center"><img src="assets/h-fleet.svg" alt="Build Log" width="100%"></p>

| Project | Key Features &amp; Specs | Built with |
| :-- | :-- | :-- |
| **Apache RTR 310 Smart RGB Tail Lights** | Mounted silicone-sleeved `17L/17R` black-PCB WS2812B tail strips synced via reverse-engineered TVS Connect BLE (`20-byte XOR 0xEA`, zero harness cut), 60 FPS rainbow/crimson-fade/turn sweep demo &amp; 5-tab Compose app (`Brake`, `Brake+Hazard`, `Rainbow Studio`, BLE OTA `0x0005`). | NodeMCU ESP32 · NimBLE · WS2812B · Kotlin |
| **Creta Lights *(Adaptive + V2)*** | Concealed behind-bumper cradles, `MG-995` shutters (`EEPROM`), `MPU6050` pitch leveling, `BH1750` lux relay, Kotlin `HC-05` app &amp; dual-ESP32 `ESP-NOW` OLED dial controller. | Arduino · ESP32 · MPU6050 · Kotlin · ESP-NOW |
| **EDIS *(Patent #202521134646 · MK1+MK2)*** | Live OBD-II PIDs → INR/min burn &amp; CO2 analytics, Android + Firebase app, standalone MK1 `ESP32` + `4" ILI9488 480x320` enclosure, MK2 touch/GPS upgrade *(ongoing)*. | OBD-II · CAN · ESP32 · Android App · CATIA V5 |
| **VOLTIWATT *(PCCOE IoT)*** | 3D campus navigator (`Drone` &amp; `Walk`) into Room 9206CR (`9` fans, `12` lights), `PZEM-004T` `50A` CT live metering, `GPIO 25/26` relays w/ wall override &amp; `6 PM` matrix cut. | ESP32 · PZEM-004T · Relays · 3D Web UI |
| **Carbon Fibre Plate Mfg.** | Wet-layup `3K` twill carbon plies under peel ply, breather stack &amp; perimeter gum-seal vacuum bag consolidated via mechanical pump into glossy structural plates. | 3K Carbon Twill · Vacuum Bagging · Epoxy |
| **Skoda Superb Study Chairs** | Salvaged OEM beige leather front seats on custom welded square-tube steel frames, retaining factory sliding rails/bolsters plus **swivel roller wheels** on all legs. | OEM Seats · Welded Frame · Roller Wheels |
| **H4 Headlight Glare Reduction** | `Arduino Nano` + `3x BH1750` on `PCA9548A` mux with `5s` ambient baseline calibration, `2-3s` recovery timer, `4-relay` (`LH/LL/RH/RL`) H4 sockets &amp; hard kill switch. | Arduino Nano · 3× BH1750 · PCA9548A · H4 |
| **ESP32 Buoyancy Submarine** | Twin `2,000 mL` bottle hull (`110 mm` PVC coupler), **120 mL** ballast (`2 × 6` sets of `10 mL` syringes), **450 g** dead-weight trim, 4× side + stern thrusters (`MX1508`), `MPU6050` &amp; cutoff failsafe. | ESP32 · 120 mL (12×10mL) · 450 g Trim · MX1508 |
| **ESP32 Wireless JCB &amp; AWD** | 4-motor AWD chassis (`DRV8833`, XT60 LiPo, `12V→5V 5A`), 3D-printed Boom/Dipper/Bucket driven by `12V 200 RPM` water-syringe hydraulics over live ESP32 WebSocket UI. | ESP32 · DRV8833 · WebSocket · 3D Print |
| **Expense Manager App *(WIP)*** | Kotlin `Room DB` SMS ledger tested on `3,771 HDFCBK` alerts with Credit/Debit filters &amp; Excel export *(still in progress with SMS regex &amp; duplicate bugs being fixed)*. | Android Studio · Kotlin · Room DB |
| **Carculator** | MATLAB switch-case prototype ported to Python CLI for `km/L` mileage, final-drive torque, wet/dry braking stopping distances &amp; dissipated kinetic energy (`kJ`). | Python · MATLAB |

<p align="center"><img src="assets/h-cluster.svg" alt="Instrument Cluster" width="100%"></p>

<table>
  <tr>
    <td><b>Embedded &amp; CAN</b></td>
    <td>
      <img alt="ESP32" src="https://img.shields.io/badge/ESP32-121419?style=flat-square&logo=espressif&logoColor=white">
      <img alt="Arduino" src="https://img.shields.io/badge/Arduino-121419?style=flat-square&logo=arduino&logoColor=white">
      <img alt="CAN Bus" src="https://img.shields.io/badge/CAN%20Bus%20%2F%20OBD--II-121419?style=flat-square">
      <img alt="MCP2515" src="https://img.shields.io/badge/MCP2515-121419?style=flat-square">
      <img alt="PZEM-004T" src="https://img.shields.io/badge/PZEM--004T%20AC-121419?style=flat-square">
      <img alt="MPU6050" src="https://img.shields.io/badge/MPU6050%20IMU-121419?style=flat-square">
      <img alt="BH1750" src="https://img.shields.io/badge/BH1750%20Lux-121419?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Protocols</b></td>
    <td>
      <img alt="ESP-NOW" src="https://img.shields.io/badge/ESP--NOW-121419?style=flat-square">
      <img alt="WebSocket" src="https://img.shields.io/badge/WebSocket-121419?style=flat-square">
      <img alt="Bluetooth" src="https://img.shields.io/badge/Bluetooth-121419?style=flat-square&logo=bluetooth&logoColor=white">
      <img alt="SPI" src="https://img.shields.io/badge/SPI%20%2F%20I2C-121419?style=flat-square">
      <img alt="RS485" src="https://img.shields.io/badge/RS485-121419?style=flat-square">
    </td>
  </tr>
  <tr>
    <td><b>Software, CAD &amp; Fab</b></td>
    <td>
      <img alt="Android" src="https://img.shields.io/badge/Android%20Apps-121419?style=flat-square&logo=android&logoColor=white">
      <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-121419?style=flat-square&logo=kotlin&logoColor=white">
      <img alt="Python" src="https://img.shields.io/badge/Python-121419?style=flat-square&logo=python&logoColor=white">
      <img alt="Firebase" src="https://img.shields.io/badge/Firebase-121419?style=flat-square&logo=firebase&logoColor=white">
      <img alt="CATIA V5" src="https://img.shields.io/badge/CATIA%20V5-121419?style=flat-square">
      <img alt="AutoCAD" src="https://img.shields.io/badge/AutoCAD-121419?style=flat-square">
      <img alt="Composites" src="https://img.shields.io/badge/Carbon%20Composites-121419?style=flat-square">
    </td>
  </tr>
</table>

<p align="center"><img src="assets/telemetry.svg" alt="Engineering Telemetry Log" width="100%"></p>

<p align="center"><img src="assets/h-channel.svg" alt="Open Channel" width="100%"></p>

Open to automotive electronics, embedded prototyping, retrofitting builds, and engineering internships:
**[adwaitkokate.github.io](https://adwaitkokate.github.io)** &nbsp;✦&nbsp; **[adwait.kokate24@pccoepune.org](mailto:adwait.kokate24@pccoepune.org)**
