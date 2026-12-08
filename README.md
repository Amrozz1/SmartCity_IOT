# AutoLight — Smart City IoT Prototype

A smart-street prototype built on an ESP32: lights switch on only where people are, a flame sensor triggers an alarm, and a chat assistant (LangChain + Gemini) can read the sensors and move actuators in plain language.

Built during the IoT summer training at the Faculty of Computers and Data Science, Alexandria University (July–August 2025).

## How it works

```
ESP32 (IR, LDR, flame sensors · LEDs, buzzer, servo)
        │  MQTT over TLS (HiveMQ Cloud)
        ▼
FastAPI backend ── LangChain agent (Gemini 2.5 Flash) ── Supabase (auth + data)
        ▲
React / Vite dashboard (login, live readings, control panel, chat)
```

- **Presence lighting:** two IR sensors light only the LED segment where movement is detected; the LDR keeps lights off in daylight.
- **Hazard alarm:** the flame sensor sounds the buzzer and publishes an alert.
- **Natural-language control:** ask "is there a fire?" or "open the gate to 90°" and the agent calls the right sensor/actuator tool over MQTT.

## Repository layout

| Path | Contents |
|---|---|
| `main.cpp` | ESP32 firmware (Arduino framework) |
| `AutoLight/Backend/main.py` | FastAPI server, MQTT client, LangChain agent |
| `AutoLight/vite-project/` | React dashboard |
| `AutoLight/docker-compose.yml` | Runs backend + frontend together |

## Run locally

1. Copy `.env.example` to `.env` and fill in your own Supabase, HiveMQ and Gemini credentials.
2. Backend:
   ```bash
   cd AutoLight/Backend
   pip install -r requirements.txt
   uvicorn main:app --reload --port 8000
   ```
3. Frontend:
   ```bash
   cd AutoLight/vite-project
   npm install
   npm run dev
   ```
4. Firmware: open `main.cpp` in PlatformIO or the Arduino IDE, put your Wi-Fi and MQTT details in `secrets.h` (see `secrets.example.h`), and flash the ESP32.

## Tech stack

ESP32 · C++ · MQTT (HiveMQ) · Python · FastAPI · LangChain · Gemini · Supabase · React · Vite · Docker
