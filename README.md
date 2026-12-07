# CYD bedside clock

A bedside clock for the ESP32‑2432S028R ("Cheap Yellow Display"), in ESPHome.
Big digital time from Home Assistant, outside temperature and a weather icon
below it, and a backlight that fades down for the night — with a touch slider to
set the brightness for day and night separately.

![day](preview/clock-day.png)
![editor](preview/editor-day.png)

More renders in `preview/`: `clock-night.png` (what the night level looks like),
`clock-snow.png`, `clock-fog.png`.

## What it does

| | |
|---|---|
| Time | from Home Assistant, with NTP as a fallback, 24 h, `HH:MM` at 100 px |
| Blink | the colon swaps for a space once a second — the clock looks alive without a seconds number |
| Night | 22:00 → 09:00 uses the night level, 09:00 → 22:00 the day level |
| Brightness | day and night levels are stored **separately** and survive reboots |
| Editor | tap anywhere: DAY/NIGHT toggle, the % above the bar, a thin bar with a knob, and a DONE button. Only the bar changes the value; any other tap just keeps the screen up |
| Per mode | the toggle picks which level you are setting, so day and night are set on the same screen without waiting for 21:00 |
| Floor | nothing below 15 %, so the panel can never be dimmed into unreadability |
| Weather | icon + temperature from `weather.quebec_forecast` |

## Install

1. Copy `secrets.example.yaml` to `secrets.yaml` and fill in your Wi‑Fi.
2. ESPHome → **New device** → *Continue* → paste `bedside-clock.yaml`.
3. Set `rotation:` to match how the board sits in its case: `90` is landscape
   with the USB socket on the **right** (this is what the repo ships), `270` is
   landscape with it on the left, and `0`/`180` give portrait 240 × 320 — which
   the layout does not fit, since it is written for landscape.
4. Flash over USB or OTA.

Home Assistant needs a weather entity named `weather.quebec_forecast`. For a
different city, change the two `entity_id:` lines near the top of the file.

## Changing the levels

On the panel: tap anywhere → the toggle says which mode you are setting → drag the
bar → **Done**. Flipping the toggle keeps whatever you set on the other side and
jumps the bar to the stored value of the mode you just picked, previewing it on
the backlight. Done returns to the clock and puts the backlight back to the level
this time of day actually calls for.

The defaults live in `globals:`:

```yaml
g_day_bright    0.90   # 90 %
g_night_bright  0.18   # 18 %
```

The editor closes after 30 s of no touching, which is only a safety net (so the
clock can never be left hidden) - **Done** is the normal way out. If the timeout
fires it commits the value the same way Done does.

The floor is the `0.15f` in three lambdas (touch, update, interval). It is
deliberately repeated rather than shared, so the value is visible where it
matters. Below ~15 % a CYD backlight is barely visible in daylight.

The night window is one line in the `interval:` lambda:

```cpp
bool night = (t.hour >= 22 || t.hour < 9);
```

## Fonts

The clock digits come from `fonts/clock-font.ttf` — put that file in
`/config/esphome/fonts/` (keep the filename and just swap the file to audition a
different face) (the `file:` path is relative to the YAML). It is **not**
in this repo and is git-ignored on purpose: DIN 1451 is a licensed typeface, so it
shouldn't be republished from here.

The three clock settings live at the top of the YAML, so nothing has to be hunted for
in the middle of the display lambda:

```yaml
clock_font: "fonts/clock-font.ttf"   # swap the file, keep the name
clock_color: "E7EBF0"               # hex RRGGBB
clock_size: "100"                   # px
```

Switch back or to another face with one substitution:

```yaml
clock_font: gfonts://Arimo          # bundled, no file needed
clock_font: fonts/MyFont-Regular.ttf
```

Labels, the percentage, the temperature and the calibration screen stay on
`label_font` (Arimo by default). That is deliberate: DIN 1451 is a signage face and
may not contain `°`, `%` or lowercase, and **a glyph missing from the file draws as a
filled box**. If you want the labels in DIN too, point `label_font` at the same file
and watch the build log for `Glyph ... not found in font`.

Two things to check the first time you flash a new face:

- **Height and position.** `size: 100` with the text drawn at `y = 30` was tuned for
  Arimo. If DIN looks small or sits low, change the `size:` first, and `y` if needed.
- **The blinking colon.** The time is one centred string (so the clock as a whole
  stays optically centred) and the colon's x is measured with `Font::measure()` on
  every update, then painted out in the panel colour to blink. Measuring matters:
  assuming the colon sits at the centre is only true when all four digits are the
  same width. With Georgia's proportional figures the colon is 9 px off that
  assumption, which is exactly enough for the erase to miss and the colon never to
  blink. Note `measure()` reports `width` as *advance sum − x_offset*, so the prefix
  advance needs the offset added back.

Two things to check the first time you flash a new face:

- **Height and position.** `size: 100` with the text drawn at `y = 30` was tuned for
  Arimo. If DIN looks small or sits low, change the `size:` first, and `y` if needed.
- **The blinking colon** is the anchor of the layout: it is drawn dead on the
  screen's centre line and the digits are placed around it, with the gap measured
  from the font's own colon advance. Blinking just skips that draw, so nothing can
  shift and nothing needs erasing. Two earlier versions failed on fonts with uneven
  digit widths — swapping the colon for a space moved the time, and painting the
  colon out at the centre missed it entirely.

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
touchscreen are separate settings, and **changing `rotation:` alone is enough
here**: the calibration derives the axis swap and mirroring from where you put
your four taps, so a new orientation never needs a `transform:` edit.

## Troubleshooting

**`--` for the temperature.** The panel now tells you which failure it is,
in small grey text under the weather row:

| On screen | Meaning | Fix |
|---|---|---|
| `no HA link` | the API connection to HA is not up at all (the HA clock is also missing, so time is coming from NTP) | link the device to HA — see below |
| `entity not found` | the link is up but the state did not arrive either — wrong entity id | fix `weather_entity` |
| a condition word, e.g. `partlycloudy` | link and entity are fine; only the `temperature` **attribute** is not being delivered | the panel already falls back to a second import of the same attribute as text; if that also misses, use the template sensor below |

The ESPHome `homeassistant` sensor subscribes at `setup_priority::AFTER_CONNECTION`,
so it cannot receive anything before the API link exists — this is the usual cause.

**Adopted, `loaded`, but no entities and still `no data from HA`.** Reload the
entry: *Settings → Devices & Services → ESPHome → ⋮ → Reload*. This cost a whole
evening here: HA had cached the entity list from an older firmware on the same
board, so the device record existed with zero entities and never re-subscribed.
A reload re-reads the entity list and subscribes on the spot.

Also worth knowing: the panel can show the right time with **no HA link at
all**. `on_get_time_response` accepts a time from any API client, and the ESPHome
Device Builder answers those requests too — so the time is not evidence of a
connection. The temperature is.

**A normal sensor instead of the attribute.** Importing an attribute works, but a
plain state is simpler and immune to attribute plumbing. Add this in HA, then
point `weather_entity` at it:

```yaml
# configuration.yaml
template:
  - sensor:
      - name: Quebec outside temperature
        unique_id: quebec_outside_temperature
        unit_of_measurement: "°C"
        device_class: temperature
        state_class: measurement
        state: "{{ state_attr('weather.quebec_forecast', 'temperature') }}"
```

```yaml
# bedside-clock.yaml, substitutions
weather_entity: sensor.quebec_outside_temperature
```

...and delete the `attribute: temperature` line, since a sensor's state is what
you want. If the link itself is missing:

1. ESPHome logs should show
   `[D][api.connection:...] Client 'Home Assistant' connected` within a few
   seconds of boot. If that line never appears, open HA →
   *Settings → Devices & Services → ESPHome*: the board may be sitting there as
   a **Discovered** device waiting for *Configure*.
2. The temperature needs a weather entity that actually exists. Check the exact
   id under *Developer Tools → States* (`quebec`), and put it in
   `substitutions: weather_entity:`. The condition state picks the icon; the
   `temperature` attribute picks the number.

The clock itself now works without HA — remove the `sntp` block only if you want
it to depend on HA entirely.

## Build warnings

The build should be silent. If `-Wformat-truncation` shows up again, it is the same
class of thing each time: `snprintf` into a buffer the compiler cannot prove is big
enough, because the value comes from an `int` or a `float` rather than a literal. The
fix is never to silence the warning — bound the value. Four instances have been handled:

| where | why it warned | fix |
|---|---|---|
| `"%d / 4"` into `char[12]` | an `int` may be 11 digits | a table of four fixed strings |
| `"%d%%"` into `char[8]` | same, via a float cast | value clamped to 0..100, buffer 12 |
| `"%02d"` into `char[4]` | `t.hour` is an `int` | buffers sized for the worst case |
| `"%s"` / `"%.1f"` into `char[16]` | unbounded string / double | `%.8s`, and the temperature clamped |

## Notes and limits

- **Two time sources.** HA is the primary so the panel follows the same clock
  and DST rules as the house; SNTP (`timezone: ${timezone}`, default
  `America/Toronto`) is used while HA has not sent a time yet. `syncing time`
  means neither has answered, which in practice means no Wi-Fi.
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
