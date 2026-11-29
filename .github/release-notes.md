# 🌡️ ThermalTwin 0.2.0

**The tropics update is stable: an AC planner, humidity, weather forecast, sun position and a bundled card – built and tested in a real home in southern Thailand.**

---

## ✨ Highlights

- ⏰ **Pre-cool planner** – set a *Ready by* time and a *ready temperature* and the twin finds the **latest moment the AC has to start**. If the target cannot be reached in time, the plan runs for the longest allowed lead (6 h) and tells you how close it gets (`reachable: false`).
- 💧 **Humidity** – **dew point**, **absolute humidity**, **feels like**, a **dry-mode advice** and ventilation advice that refuses to let humid air in.
- 🌦️ **Hourly weather forecast** – predictions are simulated step by step along the forecast (bias-corrected to your own outdoor sensor) instead of freezing the outdoor temperature.
- ☀️ **Sun position** as solar input when you have no solar sensor – only kept when it really improves the fit.
- 📡 **IR units** (Broadlink, SmartIR, ESPHome IR) – periods where the room already sits at the setpoint are skipped, so the twin learns the real pull-down capacity.
- ⚡ **Optional power meter** – exact compressor detection, **runtime**, **energy** and **efficiency** (°C of cooling per kWh).
- 🧭 **Status sensor** – one state per room for automations: `comfortable`, `too_warm`, `ventilate`, `dry`, `precondition`, `cooling`, …

---

## 🖼️ The card

The **ThermalTwin card** ships with the integration – no extra download, no resource to register. It finds all your rooms on its own and shows them as tabs: inside vs. outside with an animated heat flow, the current advice, a **12-hour forecast with and without AC** against your comfort band, the planned AC start and the learned AC capacity.

```yaml
type: custom:thermal-twin-card
# optional
title: THERMALTWIN
rooms:
  - Bedroom
  - Living Room
hours: 12
glow: true
```

<p align="center">
  <img src="https://raw.githubusercontent.com/mb26-dev/ha-thermal-twin/v0.2.0/images/card.png" alt="ThermalTwin card on a phone" width="390">
</p>

New entities per room (example: a bedroom with an IR air conditioner):

| Entity | What it tells you |
|---|---|
| `sensor.bedroom_status` | 🧭 One state for the room – e.g. `dry`, `too_warm`, `precondition` |
| `sensor.bedroom_start_for_ready_time` | ⏰ When the AC has to start for the ready time |
| `binary_sensor.bedroom_start_now_for_ready_time` | ▶️ Turns on at that moment – trigger your AC with it |
| `sensor.bedroom_feels_like` | 🥵 Heat index from temperature and humidity |
| `sensor.bedroom_dew_point` · `sensor.bedroom_absolute_humidity` | 💧 Humidity you can compare inside vs. outside |
| `binary_sensor.bedroom_dry_mode_recommended` | 💨 Humidity, not heat, is the problem |
| `sensor.bedroom_runtime_today` | ⏳ How long the AC ran today |
| `sensor.bedroom_cooling_rate` | 📊 Learned capacity of the unit in °C/h |

---

## 📦 Installation / upgrade

- **HACS:** update **ThermalTwin** and restart Home Assistant. Not installed yet? HACS → ⋮ → **Custom repositories** → `https://github.com/mb26-dev/ha-thermal-twin` as **Integration**.
- **Upgrading from 0.1.x or the betas:** learned data is kept. Open **Configure** on a room to add humidity sensors, a weather entity, a power meter or a *Ready by* time.
- Add the card with `type: custom:thermal-twin-card` – if the card is not found right after the update, reload the browser once.
- Requires Home Assistant **2026.3** or newer.

---

## ℹ️ Good to know

- 🧭 ThermalTwin is an **advisor, not a controller** – it creates sensors; your automations decide. The included **blueprint** turns the AC on at the planned start.
- 📉 Watch **Model quality**: a low value means the room barely follows the outdoor temperature – treat predictions as rough.
- 🧱 **Heavy rooms cooled every night** warm up fast in the morning and slowly in the afternoon. A single-zone model reads that as high internal gains, so **Settles at** can show a value far above what the room really reaches, and forecasts lean warm.
- 🔒 100 % local, Python standard library only.

---

## 🙏 Credits

Thanks to everyone who installs ThermalTwin, opens issues and shares how their rooms behave – every report makes the twin better. If ThermalTwin keeps your rooms comfortable, a coffee keeps the next project going: [ko-fi.com/mb26dev](https://ko-fi.com/mb26dev)

MB
