<p align="center">
  <img src="docs/images/banner.webp" width="100%" alt="Smart Pot: tells you when your plant needs water.">
</p>

<h1 align="center">Smart Pot</h1>

<p align="center">
  <strong>A plant pot that tells you what is wrong.</strong><br>
  An ESP32 project you can try online, with no hardware.
</p>

<p align="center">
  <a href="https://wokwi.com/projects/439905054035220481"><img src="https://img.shields.io/badge/Try_the_simulation-0f7f9e?style=for-the-badge&logo=espressif&logoColor=white" alt="Try the simulation"></a>
  <a href="https://santiwari07.github.io/projects/smart-pot/"><img src="https://img.shields.io/badge/Project_page-0F172A?style=for-the-badge&logo=github&logoColor=white" alt="Project page"></a>
</p>

Plants do not complain. They just droop. This pot checks the air and the soil every two seconds, and beeps when something is off.

<p align="center">
  <img src="docs/images/circuit.webp" width="58%" alt="Wokwi circuit: ESP32 with a soil moisture sensor, a DHT22, a buzzer and a 16x2 screen">
</p>

## What it watches

| | Happy | Warns you |
|---|---|---|
| **Temperature** | 20 to 35 °C | below 18 or above 37 °C |
| **Humidity** | 40 to 70% | below 35 or above 75% |
| **Soil** | 44 to 68% | below 40 or above 72% |

When all three are happy, the screen says so:

```text
All Good!
Plant is Happy :)
```

When the soil is dry, it beeps and tells you what to do:

```text
Low Moisture!
Water Needed
```

If all three are bad at once, it says "All Critical! Check Plant!".

## Good to know

- **This is a simulation.** It runs on Wokwi, not on a real plant.
- **Two problems at once?** It shows most pairs together, like "High Temp & Low Moisture!".
- **In between happy and warning it only beeps.** At 36 °C, for example, you hear it but the screen does not say why.
- Wokwi has no soil sensor, so I wrote one: [`soil-moisture-sensor.chip.c`](soil-moisture-sensor.chip.c).

<details>
<summary><strong>Wiring</strong></summary>

<br>

| Part | ESP32 pin |
|---|---|
| Screen data (SDA) | 32 |
| Screen clock (SCL) | 33 |
| DHT22 data | 4 |
| Soil sensor | 35 |
| Buzzer | 5 |

</details>

This project is finished and archived. Thank you for stopping by.

## Licence

© 2026 Sanskar Tiwari. All rights reserved. You may view this project, but you need my written permission to use any part of it. See [LICENSE](LICENSE).

<p align="center"><sub><b>Smart Pot</b> · <a href="https://santiwari07.github.io">More projects by Sanskar Tiwari</a></sub></p>
