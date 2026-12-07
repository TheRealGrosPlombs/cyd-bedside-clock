# CYD bedside clock

A bedside clock for the ESP32‑2432S028R ("Cheap Yellow Display"), in ESPHome.
Big digital time from Home Assistant, outside temperature and a weather icon
below it, and a backlight that fades down for the night — with a touch slider to
set the brightness for day and night separately.

![day](preview/clock-day.png)
![slider](preview/slider.png)

More renders in `preview/`: `clock-night.png` (what the night level looks like),
`clock-snow.png`, `clock-fog.png`.

## What it does

| | |
|---|---|
| Time | from Home Assistant, 24 h, `HH:MM` at 100 px |
| Blink | the colon swaps for a space once a second — the clock looks alive without a seconds number |
| Night | 22:00 → 09:00 uses the night level, 09:00 → 22:00 the day level |
| Brightness | day and night levels are stored **separately** and survive reboots |
| Slider | touch anywhere, drag to set the level of the mode you are in |
| Floor | nothing below 15 %, so the panel can never be dimmed into unreadability |
| Weather | icon + temperature from `weather.quebec_forecast` |

## Install

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your Wi‑Fi.
2. ESPHome → **New device** → *Continue* → paste `bedside-clock.yaml`.
3. Set `rotation:` to match how the board sits in its case (`270` is landscape
   with the USB socket on the left; `0`/`180` give portrait 240 × 320, but the
   layout below is written for landscape).
4. Flash over USB or OTA.

Home Assistant needs a weather entity named `weather.quebec_forecast`. For a
different city, change the two `entity_id:` lines near the top of the file.

## Changing the levels

These live in `globals:` and are what the slider writes:

```yaml
g_day_bright    0.90   # 90 %
g_night_bright  0.18   # 18 %
```

The floor is the `0.15f` in three lambdas (touch, update, interval). It is
deliberately repeated rather than shared, so the value is visible where it
matters. Below ~15 % a CYD backlight is barely visible in daylight.

The night window is one line in the `interval:` lambda:

```cpp
bool night = (t.hour >= 22 || t.hour < 9);
```

## Touch calibration

Every one of these panels is a little different. If taps land in the wrong
place, add this to the `touchscreen:` block temporarily:

```yaml
    on_touch:
      - lambda: |-
          ESP_LOGI("cal", "x=%d y=%d x_raw=%d y_raw=%d", touch.x, touch.y, touch.x_raw, touch.y_raw);
```

Touch the four corners and put the raw values into `calibration:`:

```yaml
    calibration:
      x_min: <raw x, left edge>
      x_max: <raw x, right edge>
      y_min: <raw y, top edge>
      y_max: <raw y, bottom edge>
```

If the slider moves the wrong way, add `transform: { mirror_x: true }` to the
same block. If dragging vertically changes the brightness, swap with
`swap_xy: true`. Note that `rotation:` on the display and `transform:` on the
touchscreen are separate settings and both have to describe the same physical
orientation.

## Notes and limits

- **Time comes from HA**, so if HA is down or restarting the panel shows
  `syncing time` instead of a wrong time. Changing to a local NTP clock is a
  three-line edit (`time: platform: sntp, timezone: ...`), just ask.
- Brightness is applied linearly (`gamma_correct: 1.0`) so "20 %" means 20 % PWM
  duty. Perceptually the low end looks brighter than the number suggests; that
  is why the floor is a percentage and not a raw duty cycle.
- The slider redraws at 10 fps while it is on screen, through an `interval:`.
  Redrawing inside the touch handler would be a blocking full-frame SPI write in
  the touch loop, so don't move it there.
- Only the slider *release* writes to flash — one write per adjustment. The
  light calls pass `set_save(false)` / `set_publish(false)` for the same reason:
  the default is to save, and a drag fires dozens of calls a second.
- 24 h only. For 12 h you need `%I` plus an AM/PM draw, and the string stops
  being fixed-width, so the blink trick needs adjusting.

## Licence

MIT.
