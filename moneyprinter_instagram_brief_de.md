# MoneyPrinterTurbo – Instagram Reel (15–20s) ohne Ton

Dieses Dokument ist **copy/paste-ready** für dein Projekt „Chã das Caldeiras“.

## 1) Projektziel
- Plattform: Instagram Reels
- Format: 9:16 (1080x1920)
- Länge: 15–20 Sekunden (Empfehlung: 18s)
- Stil: episch, cinematic
- Farblook: natürlich, moderat mehr Kontrast
- Audio: aus
- Text/Untertitel/Overlays: aus

---

## 2) Prompt-Variante A (Episch/Drama)
**Copy/Paste Prompt:**

> Drone footage above and around Chã das Caldeiras volcano, Cape Verde. Epic cinematic mood, majestic scale, slow stable camera motion, wide establishing views, crater edge reveals, push-in shots, dramatic terrain depth, clean natural colors, slightly stronger contrast, no extreme grading, no text, no subtitles, no logos, no watermark, no audio. Vertical composition for Instagram Reels, 1080x1920, 15–20 seconds.

## 3) Prompt-Variante B (Natürlich/Dokumentarisch)
**Copy/Paste Prompt:**

> Realistic drone travel footage in Chã das Caldeiras, Cape Verde. Natural documentary look, cinematic but authentic, smooth and calm camera movement, broad landscape shots, crater and lava field details, gentle reveal transitions, neutral color grading with mild contrast enhancement, no stylized effects, no text, no subtitles, no logos, no watermark, silent output. Vertical 9:16 for Instagram, 1080x1920, 15–20 seconds.

---

## 4) Negativ-Prompt (für beide Varianten)
Falls dein Setup Negativ-Prompts unterstützt:

`text, subtitles, captions, typography, logo, watermark, flicker, over-saturated, over-sharpened, extreme HDR, glitch, noisy artifacts, cartoon style, fast shaky camera, audio`

---

## 5) Shot-Plan (18 Sekunden)
1. **0.0–3.5s** – Weite Establishing-Einstellung über Vulkanlandschaft.
2. **3.5–7.0s** – Sanfte Seitwärtsfahrt entlang Kraterkante.
3. **7.0–10.5s** – Langsamer Push-in auf Krater/Flanke.
4. **10.5–14.5s** – Reveal auf Tal/Felswände/Lavafelder.
5. **14.5–18.0s** – Hero-Shot mit leichtem Pull-back und kurzem Hold.

---

## 6) Einstellungen in MoneyPrinterTurbo (Quick Setup)
- Aspect Ratio: **9:16**
- Resolution: **1080x1920**
- Duration: **18s** (oder 15–20s)
- FPS: **30**
- Style Strength: **mittel** (nicht zu stylized)
- Captions/Subtitles: **OFF**
- Text Overlay/Title: **OFF**
- Audio/Music/Voice: **OFF**
- Transition Speed: **langsam/mittel**

---

## 7) Export
- Container: MP4
- Codec: H.264
- Framerate: 30 fps
- Video Bitrate: 12–20 Mbps
- Audio Track: deaktiviert

---

## 8) Optionales Finishing mit ffmpeg (mildes Matching)
Wenn du den finalen Clip leicht angleichen willst:

```bash
ffmpeg -i reel_raw.mp4 \
  -vf "eq=contrast=1.08:saturation=1.03:brightness=0.01" \
  -an -c:v libx264 -crf 18 -preset slow reel_instagram_final.mp4
```

Optionales 9:16-Fit (falls Quelle nicht vertikal):

```bash
ffmpeg -i input.mp4 \
  -vf "scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920" \
  -an -c:v libx264 -crf 18 -preset slow output_9x16.mp4
```

---

## 9) Finaler Qualitätscheck
- [ ] Länge zwischen 15 und 20 Sekunden
- [ ] Seitenverhältnis 9:16, 1080x1920
- [ ] Keine Untertitel, keine Schrift, keine Logos
- [ ] Kein Ton (Audio-Track fehlt)
- [ ] Natürlicher Look, Kontrast leicht erhöht, nicht übertrieben
