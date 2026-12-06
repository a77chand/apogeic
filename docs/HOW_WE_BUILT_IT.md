<div align="center">

# How we built AP0GEIC 11

**A tour of the idea, the design, the data and the tests behind our NASA Space Apps 2026 game.**
*Team Nebula Forge · Challenge: Space Mission Design Game*

![The animated title screen of AP0GEIC 11](screenshots/01_title.gif)

[▶ Play it](https://a77chand.github.io/apogeic-game/) · [Back to the README](../README.md) · [Credits](CREDITS.md) · [NASA data and resources](NASA_DATA.md) · [Full software spec](SOFTWARE_SPEC.md)

</div>

---

## At a glance

| | |
|:--|:--|
| 🚀 **30 missions** | each based on a real spaceflight, from Sputnik 1 (1957) to the Mars CubeSats (2018) |
| 🧩 **4 training puzzles + 1 NASA problem** | mass, power, data link, budget and time, then a hopping rover at the Moon's south pole |
| ✅ **8 automated test suites** | including one that proves every mission can be won, and one that plays the real screens |
| 🎨 **60 original images** | rocket animation, CubeSat modules, backgrounds, icons and event pictures |
| 🧮 **About 13,600 lines of GDScript** | in 55 scripts, built in Godot 4.7 and exported to the web |
| 🌍 **Runs in the browser** | no install, no account |

## Contents

1. [The challenge, and our answer](#1-the-challenge-and-our-answer)
2. [The game loop: from concept to operation](#2-the-game-loop-from-concept-to-operation)
3. [From a real spaceflight to a level](#3-from-a-real-spaceflight-to-a-level)
4. [All 30 missions](#4-all-30-missions)
5. [How we know it is fair: tests](#5-how-we-know-it-is-fair-tests)
6. [The NASA problem: a hopping rover](#6-the-nasa-problem-a-hopping-rover)
7. [How the code is built](#7-how-the-code-is-built)
8. [Shipping to the web](#8-shipping-to-the-web)
9. [Who did what](#9-who-did-what)
10. [How we used AI, honestly](#10-how-we-used-ai-honestly)
11. [What is still open](#11-what-is-still-open)

---

## 1. The challenge, and our answer

NASA asked for a **game that teaches how real space missions are designed**: the trade-offs between mass, power, communications, orbit, budget and time, and what happens when something goes wrong.

We decided on three rules before drawing anything:

| Rule | What it means in the game |
|:--|:--|
| **Learn by failing** | A bad design is not just a red number. You *watch* it fail: the battery dies in the dark, the rocket shakes the antenna loose, the data never reaches the ground. |
| **Real missions, real lessons** | Every level is a real spaceflight with a cited source. Some succeeded, some failed, and the lesson from each is on the card. |
| **Honest numbers** | Where a number comes from a source, we say so. Where it is a game placeholder, the screen says **PLACEHOLDER NUMBERS**. |

---

## 2. The game loop: from concept to operation

Every mission follows the same path an engineering team would.

```mermaid
flowchart LR
    A([🎯 Briefing<br/>goal, limits, real story]) --> B([🔧 Workshop<br/>choose and fit parts])
    B --> C([🧪 Test lab<br/>shake, heat, fix])
    C --> D([🚀 Launch<br/>stage by stage])
    D --> E([🛰️ Operations<br/>12 weeks, timed decisions])
    E --> F([📋 Report<br/>stars + cause chain])
    F -. "try again,<br/>with what you learned" .-> B
```

<table>
<tr>
<td width="50%"><img src="screenshots/10_missions_master.png" alt="The mission list, showing level 27 First Satellite with its real rocket, a Falcon 9"/><br/><b>Pick a mission.</b> Each card shows the real rocket, the real story and the lesson. One star opens the next mission.</td>
<td width="50%"><img src="screenshots/03_briefing.png" alt="The briefing screen with the goal, the concept and the requirements"/><br/><b>Read the briefing.</b> What the real spacecraft was, and the six or seven limits you must hit.</td>
</tr>
<tr>
<td><img src="screenshots/13_workshop_mars.png" alt="The workshop with a satellite and six live checks"/><br/><b>Build it.</b> Drag parts on. Six live checks (mass, power, battery in eclipse, data, budget, time) turn red and tell you why.</td>
<td><img src="screenshots/09_decision.png" alt="A decision card with a clue button, an expert button and a timer"/><br/><b>Decide under pressure.</b> Events give you 30 seconds, a free clue, or paid expert advice.</td>
</tr>
<tr>
<td><img src="screenshots/11_launch.png" alt="A rocket lifting off a launch tower at sunset"/><br/><b>Launch.</b> Max-Q, second stage and separation: a heavy or untested design can fail at any of them.</td>
<td><img src="screenshots/12_operations.png" alt="The operations screen with a satellite orbiting Earth, battery, data and fuel meters"/><br/><b>Operate.</b> Twelve weeks in orbit: battery, storage, fuel, and a ground station that is only in view part of the time.</td>
</tr>
<tr>
<td colspan="2"><img src="screenshots/08_report.png" alt="The mission report with stars and the cause chain"/><br/><b>Learn from it.</b> The report gives your stars and a PROBLEM → RESULT → FIX chain, so a failure teaches something.</td>
</tr>
</table>

### Why the failures are shown, not told

The training puzzles end with a short animation of what *really* happens to your design. Here is the first one: packing the rocket.

![Training puzzle 1: pack the rocket within the mass limit](screenshots/05_puzzle_mass.png)

---

## 3. From a real spaceflight to a level

Each level is a plain JSON file (`data/level*.json`) generated from a real mission. We did not hand-write 30 levels. We wrote two small tools and a list of real missions.

```mermaid
flowchart TD
    R[("📚 A real mission<br/>+ its source")] --> M["tools/make_missions.py<br/>story, lesson, rocket, difficulty step"]
    M --> T["tools/tune_missions.py<br/>spacecraft type, parts tray,<br/>data target, spare power, shadow time"]
    T --> L[("data/levelN.json")]
    L --> G["Game: briefing, workshop,<br/>simulation, report"]
    L --> C{"tests/mission_check.gd"}
    C -- "a 3-star design exists<br/>and is unique" --> OK(["✅ ships"])
    C -- "no 3-star design, or a<br/>copy of another level" --> M
```

**A worked example: Level 26, Mars On A Budget.**

| | |
|:--|:--|
| **Real mission** | India's Mars Orbiter Mission (Mangalyaan), 2013 |
| **What really happened** | It reached Mars orbit on its first try, for about 73 million US dollars, the cheapest Mars mission so far |
| **Lesson on the card** | *A tight budget forces smart choices, not weaker ones.* |
| **Rocket drawn on the card** | PSLV-XL, with its six strap-on boosters |
| **Game numbers** | 4 kg limit, 980k budget, launch by day 155, 15 MB/week of photos, 36 min of shadow per orbit |
| **Parts tray** | The small battery and the ground-station booster are left out, so the design has to be built another way |
| **Its one best design** | `small solar + standard battery + camera + UHF radio + big antenna` |

The parts tray and numbers change from level to level, so you cannot just reuse the design that won the last one.

---

## 4. All 30 missions

Easy to Expert come from the first 20. The last ten are the **Master** tier. **Every outcome is real:** a mission is marked a failure only when the real mission failed.

<details>
<summary><b>Show the full list of 30 missions</b> (click to open)</summary>

| # | Level | Real mission | Country, year | Real outcome | Rocket | Tier | Lesson |
|--:|:--|:--|:--|:--|:--|:--|:--|
| 1 | **Earth Imager** | [Landsat 1](https://landsat.gsfc.nasa.gov/satellites/landsat-1/) | USA, 1972 | ✅ Success | Delta 900 | Easy | A camera mission lives or dies by how much data it can get down. |
| 2 | **Beep From Orbit** | [Sputnik 1](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=1957-001B) | USSR, 1957 | ✅ Success | R-7 Sputnik | Easy | Without a way to recharge, every mission has a short clock. |
| 3 | **Radiation Counter** | [Explorer 1](https://science.nasa.gov/mission/explorer-1/) | USA, 1958 | ✅ Success | Juno I | Easy | Data you cannot store or send is data you lose. |
| 4 | **Second Try** | [Vanguard TV-3](https://en.wikipedia.org/wiki/Vanguard_TV-3) | USA, 1957 | 💥 Failure | Vanguard | Easy | A launch is only as ready as its least-tested part. |
| 5 | **East Is Red** | [Dong Fang Hong 1](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=1970-034A) | China, 1970 | ✅ Success | Long March 1 | Easy | Every kilogram has to be paid for by the rocket. |
| 6 | **Power Fault** | [Aryabhata](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=1975-033A) | India, 1975 | ⚠️ Partly worked | Kosmos-3M | Medium | Power is the part that, when it fails, takes everything else with it. |
| 7 | **Student Satellite** | [UoSAT-1](https://en.wikipedia.org/wiki/UoSAT-1) | UK, 1981 | ✅ Success | Delta 2310 | Medium | A careful, cheap design can outlast an expensive one. |
| 8 | **Air Quality Sniffer** | [Sentinel-5 Precursor](https://en.wikipedia.org/wiki/Sentinel-5_Precursor) | Europe, 2017 | ✅ Success | Rokot | Medium | Air instruments need steady power, all day and all night. |
| 9 | **Magnetic Map** | [Ørsted](https://en.wikipedia.org/wiki/%C3%98rsted_(satellite)) | Denmark, 1999 | ✅ Success | Delta II | Medium | A rideshare seat is cheap, but you go where the main passenger goes. |
| 10 | **Check The Units** | [Mars Climate Orbiter](https://science.nasa.gov/mission/mars-climate-orbiter/) | USA, 1999 | 💥 Failure | Delta II | Medium | Small mistakes in numbers can end a whole mission. Test everything twice. |
| 11 | **Tiny And Tough** | [PROBA-1](https://en.wikipedia.org/wiki/PROBA-1) | Europe, 2001 | ✅ Success | PSLV | Hard | Good margins let a small satellite outlive its plan. |
| 12 | **Lost At Launch** | [Dnepr launch failure](https://en.wikipedia.org/wiki/Dnepr_(rocket)) | Russia / Ukraine, 2006 | 💥 Failure | Dnepr | Hard | On a shared rocket, its risk is your risk too. |
| 13 | **Too Hot** | [Chandrayaan-1](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=2008-052A) | India, 2008 | ⚠️ Partly worked | PSLV-XL | Hard | Heat is a power problem in disguise. |
| 14 | **Flood Watch** | [Flock-1 Doves](https://en.wikipedia.org/wiki/Planet_Labs) | USA, 2014 | ✅ Success | Antares | Hard | When a disaster strikes, fast photos matter more than perfect ones. |
| 15 | **Junk Collision** | [Iridium 33 and Kosmos-2251](https://en.wikipedia.org/wiki/2009_satellite_collision) | USA / Russia, 2009 | 💥 Failure | Proton-K | Hard | Space junk is real, and dodging it costs time and fuel. |
| 16 | **Stuck In Orbit** | [Fobos-Grunt](https://en.wikipedia.org/wiki/Fobos-Grunt) | Russia, 2011 | 💥 Failure | Zenit-2SB | Expert | If the spacecraft cannot fix itself, the mission is over. |
| 17 | **Spin Out** | [Hitomi](https://en.wikipedia.org/wiki/Hitomi_(satellite)) | Japan, 2016 | 💥 Failure | H-IIA | Expert | Software in orbit must be tested like hardware. |
| 18 | **Shell Stuck** | [PSLV-C39 / IRNSS-1H](https://en.wikipedia.org/wiki/IRNSS-1H) | India, 2017 | 💥 Failure | PSLV-XL | Expert | One stage of the launch going wrong is enough. |
| 19 | **Storm Drag** | [Starlink Group 4-7](https://en.wikipedia.org/wiki/Starlink) | USA, 2022 | 💥 Failure | Falcon 9 | Expert | Space weather can undo a launch in days. |
| 20 | **Storm Chasers** | [TROPICS](https://science.nasa.gov/mission/tropics/) | USA, 2023 | ✅ Success | Astra Rocket 3.3 | Expert | Learn from a failure, fix it, and fly again. |
| 21 | **Radio Blackout** | [Telstar 1](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=1962-029A) | USA, 1962 | ⚠️ Partly worked | Thor-Delta | Master | Radiation wears out electronics, so shield what you cannot replace. |
| 22 | **Ten Year Margin** | [Alouette 1](https://nssdc.gsfc.nasa.gov/nmc/spacecraft/display.action?id=1962-049A) | Canada, 1962 | ✅ Success | Thor-Agena B | Master | Generous margins are what let a spacecraft outlive its plan. |
| 23 | **Wrong Shape** | [Hubble Space Telescope](https://science.nasa.gov/mission/hubble/) | USA / Europe, 1990 | ⚠️ Partly worked | Space Shuttle | Master | Test the finished instrument as a whole, not just its parts. |
| 24 | **Stuck Antenna** | [Galileo](https://science.nasa.gov/mission/galileo/) | USA, 1989 | ⚠️ Partly worked | Space Shuttle | Master | Plan for the day your best antenna does not open. |
| 25 | **Slow Road To The Moon** | [SMART-1](https://en.wikipedia.org/wiki/SMART-1) | Europe, 2003 | ✅ Success | Ariane 5 | Master | A gentle engine saves fuel, but it needs steady power for a long time. |
| 26 | **Mars On A Budget** | [Mars Orbiter Mission (Mangalyaan)](https://en.wikipedia.org/wiki/Mars_Orbiter_Mission) | India, 2013 | ✅ Success | PSLV-XL | Master | A tight budget forces smart choices, not weaker ones. |
| 27 | **First Satellite** | [GhanaSat-1](https://en.wikipedia.org/wiki/GhanaSat-1) | Ghana, 2017 | ✅ Success | Falcon 9 | Master | A small, simple design is enough for a country's first satellite. |
| 28 | **Relay In Deep Space** | [Mars Cube One (MarCO)](https://science.nasa.gov/mission/marco/) | USA, 2018 | ✅ Success | Atlas V | Master | Small spacecraft can do a big job if the radio link is planned well. |
| 29 | **Sail On Sunlight** | [LightSail 2](https://en.wikipedia.org/wiki/LightSail_2) | USA, 2019 | ✅ Success | Falcon Heavy | Master | Even gentle sunlight can steer a spacecraft, if the design is light enough. |
| 30 | **Second Chance At Venus** | [Akatsuki](https://global.jaxa.jp/projects/sas/planet_c/) | Japan, 2010 | ⚠️ Partly worked | H-IIA | Master | With enough spare fuel and a clever plan, a failed mission can get a second chance. |

</details>

**What the mix looks like:** 16 successes, 6 partly worked, 8 failures, from the USA, USSR/Russia, China, India, Europe, Japan, the UK, Denmark, Canada, Ghana and commercial operators. The failures are often the most useful levels, because the lesson is on the card before you start.

---

## 5. How we know it is fair: tests

A game that teaches engineering must not teach wrong things, or be unwinnable. So the rules are tested.

| Test | What it proves |
|:--|:--|
| `sim_tests` / `run_tests` | The rules give the numbers we worked out separately from the data files |
| `craft_tests` | CubeSat sizes (1U, 3U, 6U) scale mass, power and data correctly |
| `progress_tests` | One star opens the next mission, and every 6 missions is a stage needing 15 of 18 stars |
| `truck_tests` | The rover's sensor and route rules behave as sourced |
| `trivia_tests` | Trivia never repeats a question until a level runs out |
| `load_check` | Every script compiles, and nothing loads a file the web build leaves out |
| `flow_check` | A bot plays the real screens: test lab, launch, operations, report |
| **`mission_check`** | **Every mission can earn 3 stars, and no two missions share the same best design** |

`mission_check` is the one we are proudest of. It tries every combination of parts for every mission and prints the cheapest design that earns 3 stars. Here are three of the 30 results from the real run:

```text
level9   3u  Student Satellite   best: solar_small + battery_small + camera_std + radio_uhf
level20  3u  Storm Chasers       best: solar_large + battery_small + spectrometer + radio_uhf + shielding
level26  3u  Mars On A Budget    best: solar_small + battery_std + camera_std + radio_uhf + antenna_big
```

Three different missions, three different answers. If a new level has the same best design as an old one, the test fails and we change the level.

---

## 6. The NASA problem: a hopping rover

Artemis robots will drive near the Moon's south pole, where the Sun sits 1 to 2 degrees above the horizon and rocks hide in long shadows. Our NASA problem has three challenges: choose **sensors**, plan a **route** around dust and shadow, and time the drive while the **shadows move**.

<table>
<tr>
<td width="60%"><img src="screenshots/06_rover_route.png" alt="Planning a rover route around shadows and dust"/></td>
<td width="40%">

**What is real**
- The lighting setup comes from a NASA south-pole lighting study.
- The sensor ideas come from VIPER and IPEx papers.
- Only one figure is a measured detection rate: structured light, about 97% (NASA Ames).

**What is game design**
- The other sensors are shown as *Covered / Weak / Blind*, never as made-up percentages.

All sources: [TRUCK_SOURCES.md](TRUCK_SOURCES.md) · [NASA_DATA.md](NASA_DATA.md)

</td>
</tr>
</table>

---

## 7. How the code is built

```mermaid
flowchart TB
    subgraph data["📄 data/  (JSON: every balance number)"]
      L["level*.json<br/>30 missions"]
      O["parts, events, puzzles,<br/>craft, truck, trivia, sources"]
    end
    subgraph core["⚙️ scripts/core/  (rules only, no screens)"]
      S["sim.gd"]
      C["craft.gd"]
      TS["truck_sim.gd"]
    end
    GS["🎮 autoload: game_state.gd<br/>play-through, lives, star dust, save"]
    subgraph ui["🖥️ scripts/screens/ + scripts/ui/"]
      SC["one script per screen"]
      W["shared widgets: cards, charts,<br/>rocket art, film, music"]
    end
    data --> core
    core --> GS
    GS --> ui
    tests["🧪 tests/"] -. checks .-> core
    tests -. plays .-> ui
```

- **The rules never touch the screen.** That is why they can be tested without opening the game.
- **Every screen builds its interface in code**, from a shared set of widgets, so the whole game has one consistent mission-control look.
- **All sound is generated in code.** There are no audio files, so nothing to license.
- **All numbers live in JSON.** Balancing the game never means editing a screen.

---

## 8. Shipping to the web

A game that judges cannot open is a game that does not exist, so the browser build got as much care as the game.

| Problem we hit | What we did |
|:--|:--|
| The exported game opened to a blank placeholder | The export had left out a folder a script depended on. We fixed the preset, then made `load_check` fail if any script loads a file the web export excludes. |
| JSON data files were missing in the browser | Godot does not pack `.json` unless told to. The export preset now includes it, and we check the packed file for every data file before publishing. |
| Needed to run on a plain host | Threads are turned off, so the build works on GitHub Pages without special headers. |
| Wanted a moving title image in the README | A video cannot autoplay on GitHub, so we recorded the title screen with Godot's movie maker and made an animated GIF. |

Before every publish we open the build in Chrome and check the console for errors.

---

## 9. Who did what

| | |
|:--|:--|
| 🎨 **Adity Agrawal and Tanvi Padala** | All of the game's images and animation: the rocket launch, the CubeSat, antenna and dish modules, the Moon, Sun and Earth, the icons and the Mission Completed / Failed titles |
| 🧮 **Amudha Lakshmanan** | Team lead, and much of the mission calculations, especially Mission 1 and its different CubeSat types (1U, 3U, 6U) |
| 💻 **Anusha Chandra, Aadhav Dijay, Bhairavi Swaminathan** | Software development |

Full credits for every font, photo and tool: [CREDITS.md](CREDITS.md).

---

## 10. How we used AI, honestly

Some of the code, the tests, the tools in `tools/` and the written documentation (including this page) were written with the help of **Claude**, an AI assistant from Anthropic, working through Claude Code. The team chose the idea, directed every design decision and reviewed the results. **No images or audio are AI-generated**, and AI was not used to come up with the solution to the challenge.

---

## 11. What is still open

- **Placeholder numbers.** The craft sizes and mass limits come from the CubeSat Design Specification, but many game numbers are placeholders. They are labelled on screen, and checking them against primary sources, mission by mission, is the next job.
- **A colour-blind friendly option and a leaderboard** are not built yet.
- **Playtesting with people who have never seen the game.** We want to watch where they get stuck.

---

<div align="center">

**[▶ Play AP0GEIC 11](https://a77chand.github.io/apogeic-game/)** · [Source code](https://github.com/a77chand/apogeic) · Built by **Nebula Forge** for NASA Space Apps 2026

</div>
