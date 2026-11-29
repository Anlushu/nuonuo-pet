# Nuonuo 🐾 — free pet pack

A cream cat that watches your agent work. Free to install in **Codex**, **Claude Code** and the **ChatGPT desktop app** (anything that reads the `pet.json` + `spritesheet.webp` pet format).

**9 expressions** · thinking / typing / celebrate / error / sleep / stretch / blink / happy / idle
**Sprite atlas** 1536×1872 (8×9 cells of 192×208), transparent WebP

## Install

```
git clone https://github.com/Anlushu/nuonuo-pet
```

Copy the folder into your pets directory, then restart the app and pick **Nuonuo** in the pet picker.

- Codex CLI: `/pets` → select `nuonuo-cream`
- ChatGPT desktop: Settings → Pets → your custom pets
- Claude Code: whatever pet picker your build exposes

## Want the full desktop pet?

This pack is the *art only* — a static pet inside your terminal/app.

The full app ([**nuonuo.anlushu.asia**](https://nuonuo.anlushu.asia)) puts the same cat on your **whole desktop**:

- floats above all windows, click-through except the cat
- 16-direction gaze that follows your cursor
- 3 idle animations (walks around, rolls over, gets shy when petted)
- reacts to Claude Code / Codex / Cursor / Gemini CLI sessions in real time
- plugins: pomodoro, reminders, sticky note, system stats
- macOS + Windows · runs locally · no telemetry
- **$3.90 one-time**, 3-day free trial, 3 devices

→ [Download / free trial](https://nuonuo.anlushu.asia/download.html)

## Sprite layout

| Rows | Contents |
|---|---|
| 0 | idle |
| 1 | blink |
| 2 | happy |
| 3 | thinking |
| 4 | typing |
| 5 | celebrate |
| 6 | error |
| 7 | sleep |
| 8 | stretch |

Each row is an 8-frame loop of 192×208 cells.

## License

The art in this pack is free to use with the pet apps above. The Nuonuo desktop application is separate proprietary software.
