<p align="center">
  <img src="docs/app/app-icon.png" alt="Twelve Skies app icon" width="120"><br><br>
  <img src="docs/app/brand/twelve-skies-wordmark-light.svg" alt="Twelve Skies" width="360">
</p>

# Twelve Skies

DES 112 UX/UI final project (working title: Cultural Time App). Twelve Skies is a calm clock whose sky changes color through the day. It includes a Time Constellation of personal memories, Family Traditions and the twelve Chinese Zodiac Hours (十二时辰).

Twelve Skies is an interactive cultural time app that connects the changing colors of the sky with personal memories, family traditions, and the traditional Chinese Zodiac Hours.

DES 112 UX/UI Final Project · UC Davis · Fall 2026 · Designed by Shuping Yu

## Live links

- **Live app:** https://des112-f26.github.io/des112-twelve-skies/app/
- **Documentation website:** https://des112-f26.github.io/des112-twelve-skies/
- **Are.na research board:** https://www.are.na/ui-ux-uc-davis-v4s7pns60my/timeline-q7qish6bdfk

**About the name:** the traditional Chinese day has twelve double-hours (十二时辰), and each one has its own sky. Your memories become stars in that sky.

The app is a static web app: one `index.html` plus icons, a manifest and the brand files, in `docs/app/`. It has no server, no build step to deploy, no accounts and **no API keys**. Every file path is relative, so it works from any GitHub Pages address. Memories, traditions and settings are saved in the browser's local storage, so they stay after a refresh. They live on that one device and browser.

## What the app does

- **Color Changing Clock:** the clock and the sky behind it change color across Morning, Afternoon, Evening and Night. Drag the clock hands to explore any hour; *Back to now* returns to the present.
- **Interactive 24-hour Timeline:** the *Your day* panel shows the whole day as one band of sky color, with sunrise, solar noon, sunset and saved memories marked on it.
- **Time Constellation:** saved memories become stars placed at the hour they happened, colored by category (Family, Friends, School, Personal).
- **Family Traditions:** traditions keep their celebrations through the years, including holidays that follow the Chinese lunar calendar, with a countdown to the next celebration.
- **Chinese Twelve Zodiac Hours:** the day divided into the twelve traditional double-hours (十二时辰), each named for a zodiac animal.

## Put it on GitHub Pages

GitHub Pages serves the `docs/` folder: the documentation website is `docs/index.html`, and the app is in `docs/app/`.

1. Push this repository to the `main` branch.
2. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch **main** and folder **/docs**. Save.
3. After about a minute:
   - the documentation website is live at `https://des112-f26.github.io/des112-twelve-skies/`
   - the app is live at `https://des112-f26.github.io/des112-twelve-skies/app/`

On a phone, open the **app** link (`…/app/`) and use **Share → Add to Home Screen**. The app installs with the Memory Constellation icon and the name “Twelve Skies.”

## How it displays

- **On a phone**, the app adapts to the screen: it fills any iPhone or Android screen size and keeps its content clear of the Dynamic Island, the Home Indicator and browser toolbars. On shorter screens it hides a few secondary elements (such as the time-of-day shortcut buttons) so nothing overlaps, and on very short screens the page scrolls instead of cutting anything off. Added to the Home Screen, it opens full screen with the Twelve Skies icon and name, without browser bars.
- **On a desktop browser**, the app shows as a phone-shaped window up to iPhone 17 Pro Max size (440 × 956 px), centered on a plain white page, and shrinks to fit a smaller browser window. It is never stretched into a desktop layout. When the window is tall enough, the Twelve Skies wordmark appears above the app.

**Customizing the page:** the page around the app is styled near the top of `build/build.py`. Change the white background, the wordmark (`#brand`) or the spacing (`.page`) there, then run `python3 build/build.py` to update `docs/app/index.html`.

## Handy links

- `app/?screen=zodiac` opens Zodiac Hours directly. `app/?screen=constellation` and `app/?screen=family` work the same way. These are handy for a critique or demo.

## Brand

| Asset | Use |
| --- | --- |
| `docs/app/brand/twelve-skies-wordmark-dark.svg` | Wordmark for dark backgrounds (light letters, glowing stars) |
| `docs/app/brand/twelve-skies-wordmark-light.svg` | Wordmark for light backgrounds (dark letters, deeper star colors) |
| `docs/app/app-icon.png` | App icon, 1024 × 1024 PNG |
| `docs/app/apple-touch-icon.png` | iPhone Home Screen icon, 180 × 180 PNG |
| `docs/app/icon.svg` | Browser tab icon (same design, as a vector) |

The wordmark is lowercase “twelve skies” in light, widely spaced letters. A constellation links stars above the t, l and k and the dot of the i, in the four memory colors: lavender (Personal), yellow (Friends), blue (School) and pink (Family). Both SVGs are pure vector shapes with transparent backgrounds, so they look the same everywhere without needing a font.

**Palette:** night `#1D1850` · paper `#F7F2FF` · ink `#2B1D45` · Family `#FF8FC0` · Friends `#FFD45E` · School `#7CB4FF` · Personal `#C9A9FF`

## Files

| File | What it is |
| --- | --- |
| `docs/index.html` | The documentation website |
| `docs/assets/` | Images, icons, screenshots, the screen recording and the user flow diagram for the documentation website |
| `docs/app/index.html` | The whole app (ready to deploy) |
| `docs/app/manifest.webmanifest` | App name, colors and icons for "Add to Home Screen" |
| `docs/app/brand/` | Final wordmark, light and dark SVGs |
| `docs/.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `icon-explorations/` | The three icon concepts (A Sky Dial, B Memory Constellation, C Zodiac Hour), the final refined B, and before/after previews, for documentation |
| `wordmark-explorations/` | The three wordmark concepts (1 Constellation, 2 Twelve Hours, 3 Sky Serif), each in dark and light SVG, plus the concept board, for documentation |
| `src/Main.dc.html` | The design source the app is built from |
| `build/build.py`, `build/dc-lite.js` | Rebuild script and the small runtime it bundles |

**Rebuilding:** `src/Main.dc.html` and `build/build.py` include the responsive layout and the iPhone Home Screen fixes, so running `python3 build/build.py` writes exactly the published `docs/app/index.html`. Make future changes in the source and rebuild.

## Test locally

Run `python3 -m http.server` in the `docs` folder, then open http://localhost:8000 for the documentation website and http://localhost:8000/app/ for the app.

## Tools used

- **Claude** (Anthropic): app prototypes, interface and interaction design, branding explorations, coding, and the documentation website
- **HTML, CSS and JavaScript:** the app runs as a static web app
- **GitHub Pages:** hosting
- **Are.na:** visual research board

## How I used AI

I used Claude to generate and refine app prototypes, explore interface designs, develop interactions, create branding explorations, and assist with coding. I used my own research, sketches, and feedback to guide the design decisions. I reviewed the generated results and revised my prompts throughout the design process.

My original prompts and the design rounds they produced are documented in the Process section of the documentation website.

## Credits

**Design and development:** Shuping Yu

**Interviews:** five interview participants: Jennifer, Xiaoqi, Yuhui, Mafer and Emily.

**Visual research sources**

1. Sky Color Gradients: OPPO ColorOS, via Singtel blog. https://www.singtel.com/personal/singtel-blog/color-os-oppo
2. Glassmorphism Clock: Behance. https://www.behance.net/gallery/142675021/Glassmorphism-Clock
3. Seven Hours of a Sunset: photo by Isil Karanfil, via PetaPixel. https://petapixel.com/2012/10/15/7-colorful-hours-of-a-sunset-captured-in-a-single-photograph/
4. Spiral Clock: CERN Indico (PDF, page 4). https://indico.cern.ch/event/1258750/contributions/5287204/attachments/2740055/4766520/MPA_Implications_23.pdf#page=4
5. Time Passing Animation: Dribbble. https://dribbble.com/shots/7107741-Time-passing-gif-animation
6. Melting Clock: Third Door Brooklyn, via Ticket Tailor. https://www.tickettailor.com/events/thirddoorbrooklyn/2142164
7. Overlapping Clocks: YouTube. https://youtu.be/aQB1or_HS90?si=LnoQNjYxsNQrrbK
8. Sunset and Sunrise Widget: Dribbble. https://dribbble.com/shots/2867210-Sunset-sunrise-widget-animation
9. Minimalist Font Clock: Behance. https://www.behance.net/gallery/77599675/Minimalist-Font-Clock
10. Creative Digital Clock Interface: Matt Urpani, "Clock interfaces". https://www.matturpani.com/blog/clock-interfaces
11. Sundial App: Sundial+ by Mike Muegel. https://sundialapp.com/

**Cultural time examples**

1. Traditional Chinese Zodiac Hours: IAK Switzerland, article by Jian Geyang. https://www.iak-switzerland.org/post/time-and-life-in-the-chinese-zodiac
2. Japanese Seasonal Calendar: Behance. https://www.behance.net/gallery/105419889/Illustrating-the-Japanese-seasonal-calendar
3. Ancient Sundial: Swiss National Museum blog, Thomas Weibel; photo: University of Basel / Kings' Valley Project / Matjaz Kacicnik. https://blog.nationalmuseum.ch/en/2024/03/only-count-the-sunny-hours/
4. Islamic Prayer Times: Wikimedia Commons. https://commons.wikimedia.org/wiki/File:Salat_times.svg
5. Maya Calendar System: painting by Patricia Morales, via UC Berkeley, Calendar in the Sky. https://multiverse.ssl.berkeley.edu/Calendar-in-the-Sky/Images/Illustrations/Illustrations/emodule/2223/eitem/949

**Typefaces:** Outfit, Inter and Noto Serif SC, via Google Fonts.
