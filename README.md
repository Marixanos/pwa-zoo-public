# PWA Zoo

[![GitHub Pages](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-0f62fe?style=flat&logo=github)](https://marixanos.github.io/pwa-zoo-public/)

> **Live Gallery:** All Progressive Web Apps in this repository are hosted and directly runnable at:  
> **[https://marixanos.github.io/pwa-zoo-public/](https://marixanos.github.io/pwa-zoo-public/)**

---


A collection of single-file web apps, each one a self-contained HTML page. Almost all of them present themselves as Progressive Web Apps (PWAs). 
This all had been done just experimental - feel free to use the apps and have fun.

## Contents

| Folder | Files | What it holds |
| :--- | ---: | :--- |
| [`atari-and-retro/`](atari-and-retro/) | 5 | Atari 800 XL emulator and games, and a Doom-style raycaster |
| [`mandelbrot-and-vice/`](mandelbrot-and-vice/) | 6 | 3D Mandelbulb worlds and the "Vice Miami / West Coast" open-world series |
| [`simulations/`](simulations/) | 9 | Science simulations: ecology, reaction-diffusion, artificial life, astronomy |

## What is a PWA?

A **Progressive Web App** is a web page that can behave like an installed app. It is still ordinary HTML, CSS and JavaScript, opened through a browser. Three parts make it a PWA:

- **A web app manifest.** A small JSON description (name, icon, colours) that lets the browser offer "install" or "add to home screen".
- **A service worker.** A script that the browser runs in the background. It can keep copies of the app's files, so the app opens without a network connection.
- **A secure context.** Service workers work only on `https://` pages or on `localhost`. A page opened with `file://` does not get one.

A PWA needs no app store. It updates when the page changes, and it runs on any device with a current browser.

The PWAs here had been done just for by the owner of this git repository in his private time and with resources (LLMs) outside of the company the author works for. Often by simple one shot prompting with a private Google Gemini Pro licence. Some of the apps had been iterated. But it is a simple vibe coding. Less than the author does in his professional live.

### How the apps here are built

All files are meant to be **self-contained**: scripts, styles, fonts and images sit inside the one HTML file. 22 of them reference no outside script or stylesheet. Three load libraries or fonts from the internet (see "Things to know").

Most of them also build their service worker in JavaScript at run time, since there is no separate file to point to. A text search of the 25 files found the following. I have not run them, so I cannot say whether registration succeeds in a given browser.

- **22 register a service worker from a `Blob` URL** (`URL.createObjectURL(...)`, directly or through a variable `swUrl`). Chrome rejects service workers loaded from `blob:` URLs;  Whether these apps work offline is therefore not known until each one is tested.
- **This folder holds no manifest, icon or service-worker file.** `other/index.html` links `manifest.webmanifest` and `icon.svg`, and neither exists here.
- **Be aware that more apps had been produced, but some of them are internal and not for free public use - so the numbers stated here might be not accurate
- **You can install the apps also on Smartphones. The are single self-contained html files with some scripting. Be aware that all the files just had been made for playing with the AI systems of Google and do not follow the usual professional Software Development Lifecycle Process. Nevertheless: as they are self-contained, and follow internet-standards - they are very stable and not harmful to any kind of computer or smartphone.  

## Technology

"Uses" here means the file contains the call or API name that a text search looked for. A hit does not show that the feature runs.

| Technology | What it does | Files with a hit |
| :--- | :--- | ---: |
| Canvas 2D (`getContext('2d')`) | Draws 2D graphics, or the 3D scene of a raycaster | 19 |
| WebGL2 (`getContext('webgl2')`) | GPU graphics: raymarching, volumetric effects, shading | 12 |
| Web Audio API (`AudioContext`) | Generates sound and music in the browser, with no audio files | 21 |
| `requestAnimationFrame` | Draws a new frame in step with the screen | 20 |
| Speech synthesis (`speechSynthesis`) | Speaks text through the browser | 3 |
| `localStorage` | Saves small values in the browser | 6 |
| IndexedDB | Saves larger data in the browser | 1 |

The counts come from a text search of the 25 files on 12 December 2026.
(be aware there are more apps, but some of them are not released in this repository)

## The folders

### [`atari-and-retro/`](atari-and-retro/)

Remakes or homages of 1980s home-computer software, drawn with Canvas 2D. All five hit on the Web Audio API and on service-worker registration.

| File | Title | Notes |
| :--- | :--- | :--- |
| [`Atari Turbo Basic XL.html`](atari-and-retro/Atari%20Turbo%20Basic%20XL.html) | Atari 800XL, Turbo-BASIC XL V1.5 (Happy Computer 12/85) | Its description calls it a self-contained emulator of the Atari 800XL and the Turbo-BASIC XL V1.5 language from the magazine Happy Computer, December 1985. Uses `localStorage` |
| [`agent-usa-atari800xl-pwa.html`](atari-and-retro/agent-usa-atari800xl-pwa.html) | AGENT USA, Atari 800 XL Edition | Title only; I did not look into the game |
| [`atari_800_xl_pac_man_pwa.html`](atari-and-retro/atari_800_xl_pac_man_pwa.html) | PAC-MAN, Atari 800 XL Edition | Uses `localStorage` |
| [`rescue_on_fractalus_atari_800_xl_pwa.html`](atari-and-retro/rescue_on_fractalus_atari_800_xl_pwa.html) | Rescue on Fractalus!, Atari 800 XL | Uses `localStorage` |
| [`ack_ack_doom_self_contained_pwa.html`](atari-and-retro/ack_ack_doom_self_contained_pwa.html) | ACK! ACK! DOOM, Mars Attacks! Raycaster | A Doom-style raycaster, by its title |

The titles use names of existing games and a magazine. I cannot tell from the files whether these are faithful remakes, loose homages, or merely named after them.

### [`mandelbrot-and-vice/`](mandelbrot-and-vice/)

Large 3D worlds built on WebGL2. Their descriptions share a few ideas: a **Mandelbulb** (a 3D relative of the Mandelbrot fractal), a **Gray-Scott reaction-diffusion** system (a model of pattern formation, linked to Alan Turing's work on morphogenesis), flying saucers in the style of *Mars Attacks!*, and procedurally generated music. The three "Vice" files add an open-world city. Their descriptions mention Miami, the West Coast, Art Deco hotels, gangsters and party dancers.

| File | Title and what its description adds |
| :--- | :--- |
| [`mandelbrot_universe_3d_psychedelic_infinity.html`](mandelbrot-and-vice/mandelbrot_universe_3d_psychedelic_infinity.html) | MANDELBROT UNIVERSE 3D: PSYCHEDELIC INFINITY. No description |
| [`mandel_turing_cosmos_3d.html`](mandelbrot-and-vice/mandel_turing_cosmos_3d.html) | MANDEL-TURING COSMOS 3D. A Mandelbulb universe with GPU Gray-Scott reaction-diffusion |
| [`mandel_mars_psychedelic_cosmos_3d.html`](mandelbrot-and-vice/mandel_mars_psychedelic_cosmos_3d.html) | MANDEL-MARS: PSYCHEDELIC COSMOS 3D. Adds a shooter against flying saucers and seven music styles |
| [`vice_mandel_vi_west_coast_mars_invasion_3d.html`](mandelbrot-and-vice/vice_mandel_vi_west_coast_mars_invasion_3d.html) | VICE MANDEL VI: WEST-COAST MARS INVASION 3D. 138 KB |
| [`vice_miami_mandel_vi_ocean_drive_gangsters_3d.html`](mandelbrot-and-vice/vice_miami_mandel_vi_ocean_drive_gangsters_3d.html) | VICE MIAMI MANDEL VI: Ocean Drive, Gangsters and Party Dancers 3D. 154 KB, with 3-minute procedural soundtracks |
| [`vice_miami_mandel_vi_ocean_drive_gangsters_vocal_radio_3d.html`](mandelbrot-and-vice/vice_miami_mandel_vi_ocean_drive_gangsters_vocal_radio_3d.html)
- [Vice Miami Mandel VI Local LLM Vocal Radio 3D](./mandelbrot-and-vice/vice_miami_mandel_vi_ocean_drive_gangsters_local_llm_vocal_radio_3d.html) | VICE MIAMI MANDEL VI: Ocean Drive, Gangsters and Vocal Radio 3D. 189 KB, the largest file of the collection. Ten radio stations with synthesised singing; the only file in this folder with a speech-synthesis hit |

### [`simulations/`](simulations/)

Models from biology, ecology and physics. Six of the nine hit on WebGL2. The two Wa-Tor files hit on Canvas 2D only. ASTRALIS loads the three.js library from the internet.

| File | Model | Notes |
| :--- | :--- | :--- |
| [`daisyworld_gaia_3d_webgl2_planetary_climate_feedback_pwa.html`](simulations/daisyworld_gaia_3d_webgl2_planetary_climate_feedback_pwa.html) | Daisyworld | Its description cites James Lovelock and Andrew Watson (1983): daisies of different colours regulate a planet's temperature |
| [`morphogenesis_turing_studio.html`](simulations/morphogenesis_turing_studio.html) | Gray-Scott reaction-diffusion, 2D | Pattern formation, with lighting and a bloom effect |
| [`morphogenesis_3d_turing_sculpture.html`](simulations/morphogenesis_3d_turing_sculpture.html) | Gray-Scott reaction-diffusion, 3D | A GPU-computed surface drawn by raymarching |
| [`particle_life_primordial_cosmos_3d.html`](simulations/particle_life_primordial_cosmos_3d.html) | Particle Life | Artificial life: simple attraction rules between particle types give rise to organism-like groups |
| [`physarum_mycelial_nexus_3d.html`](simulations/physarum_mycelial_nexus_3d.html) | Physarum polycephalum | A slime-mould network in 3D |
| [`pelagic_vortex_3d_webgl2_volumetric_flocking_apex_predation.html`](simulations/pelagic_vortex_3d_webgl2_volumetric_flocking_apex_predation.html) | Boids flocking with a predator | A 3D ocean with schooling prey and an apex predator |
| [`wa_tor_abyss_predator_prey_ocean_pwa.html`](simulations/wa_tor_abyss_predator_prey_ocean_pwa.html) | Wa-Tor | A. K. Dewdney's predator-prey ocean model on a torus; the description mentions reef fish and sharks. Canvas 2D |
| [`wa_tor_abyss_3d_3d_toroidal_ocean_pwa.html`](simulations/wa_tor_abyss_3d_3d_toroidal_ocean_pwa.html) | Wa-Tor, 3D | The same model in three dimensions. Canvas 2D |
| [`3d_solar_system_galaxy_simulator_pwa.html`](simulations/3d_solar_system_galaxy_simulator_pwa.html) | ASTRALIS 3D | A solar system and galaxy viewer. Loads Tailwind CSS, three.js (r128, from cdnjs) and Google Fonts from the internet, so it is not self-contained |


## Things to know

- **Three files need the internet** for full display: `simulations/3d_solar_system_galaxy_simulator_pwa.html`. Uses Tailwind CSS from a CDN, and fonts from Google. Offline they may look broken or not start.

## How to open an app

Service workers need `https://` or `localhost`, so serve the folder instead of double-clicking a file:

```sh
cd /Users/mrich/repos/pwa-zoo-public
python3 -m http.server 8000
```

Then open `http://localhost:8000/simulations/` in a browser and pick a file. Stop the server with `Ctrl+C`. It listens on all network interfaces by default; add `--bind 127.0.0.1` to keep it to your own machine.

A file opened with `file://` still shows the page, but a service worker does not register from there, so the install button will not appear.