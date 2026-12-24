# 2027 Feng Shui Compass · 2027 流年罗盘

A single-page compass that shows the traditional 2027 (丁未) Flying Star reading for each direction of a home. On a phone it follows the built-in compass sensor; on a computer you drag the dial.

**Open it:** https://chunjie0213-ai.github.io/fengshui-compass-2027/

## Features

- Live direction from the phone's compass, or a dial you can drag to preview
- What to do and what to avoid for each of the eight directions and the centre
- Save the direction of each room and copy a short text report
- A nine-square floor plan you can mark by hand
- Three dial styles, a manual calibration offset, and Chinese or English text

## Use it

1. Open the page on a phone. Chrome, Edge or Samsung Internet on Android; Safari on iPhone.
2. Hold the phone flat in the middle of the room and tap **开启实景罗盘** (Start live compass). On iPhone, allow motion access when asked.
3. Turn slowly. The top pointer shows the direction you are facing.

Keep away from metal doors, routers and magnetic cases. They disturb the sensor.

## Run it locally

It is one HTML file with no build step.

```bash
git clone https://github.com/chunjie0213-ai/fengshui-compass-2027.git
cd fengshui-compass-2027
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000. To use the live sensor on a phone, open the published page instead, because browsers only allow sensor access over HTTPS.

## Privacy

There is no account, server or analytics. Rooms, checked items and the chosen style are saved only in your browser's local storage. The page loads one font from Google Fonts.

## Please note

The readings come from traditional Chinese feng shui and are for cultural interest only. They are not scientific, medical, financial or building advice. A phone compass can be off by several degrees, so do not use it for navigation or construction.
