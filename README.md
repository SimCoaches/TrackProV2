# TrackPro V2

TrackPro V2 is the Sim Coaches Windows app for sim racers who want one place to set up their hardware, review laps, watch onboard video, compare telemetry, and manage their racing data.

## Download

Download the latest signed installer from the [TrackPro V2 releases page](https://github.com/SimCoaches/TrackProV2/releases/latest).

TrackPro updates are delivered through this public release channel. The app checks the latest release, shows the changelog, downloads the signed installer, applies the update, and restarts.

Latest stable release: TrackPro V2 2.26.330.

Beta [2.26.335](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.335) ships **Blip 0.9** (`coaching_student_v3`, `run_id = 330`, **Blip v0.308**) with live 60 Hz vehicle-dynamics coaching (18 continuous per-phase metrics, Driver vs. Car causation, 8 directional control edits, 12 physical coaching levers, `0.00%` Raidillon / flat-corner "brake later" bugs, `79.2 ms` median local CPU inference, 1,080 newly rendered 6-voice `$0` clips, and all-4-sim auto-corner fallback), a comprehensive **Blip One-Voice fix** eliminating the quieter/different-pitch "second voice in the background" (`-16 dBFS` active-speech clip leveling + 14 dB geometric stitcher, instant stock-6 `rt21-v1` lock with zero `gpt-4o-mini-tts` or `"onyx"` fallback, hard PTT/live interruption without blocking Spotter traffic or flags, recent automatic-line memory in diagnostics, `5 ms` / `4.0 st` pitch gate + re-rendered outlier clips, and late-lap / final-lap strategy fixes), **Ambient Lighting night-eye brightness & per-flag controls** (alert scaling within master brightness, Govee H6056 exit-brightness restoration before streaming release, separate Idle brightness, Alert strength, per-flag toggles + Flag duration, calm steady pit limiter, and clearer device-card labeling), full **Blip Drive <-> Blip 0.9 <-> Setup Lab closed-loop synergy**, **Level 1 + Level 2 safe auto-updates**, and the TrackPro-native Blip 0.9 launch modal with a 7-day no-card Blip GO trial. Stable users remain isolated on Blip 0.8 (`run_id = 329`). Includes everything in beta 2.26.334, beta 2.26.333, beta 2.26.332, beta 2.26.331, and stable 2.26.330. Checked with 12,309 coach-gate tests, 2,448 spotter tests, 172 Core Ambient unit/UDP tests, 42 Core AI driver tests, 5 tray + 3 native inference + 1 IPC contract tests, real-weight 3-way parity (`1.24e-05` max error, `16/16` top-1 match at `79.2 ms`), independent adversarial audits (all High/Medium/Low findings resolved), `npm run build` (TypeScript + Vite + 10,296 Opus clips), live Supabase migrations + Edge Functions + `coaching_student_v3` `run_id = 330` activation, `blip-tests --beta-check` READY, release asset & localized installer guards, and full EV-signed installer build; live physical-rig Blip 0.9 & One-Voice ear check, physical Govee H6056 night-dimming check, Setup Lab handling check, live Blip Drive A/B loop, and installed upgrade verification pending.

Beta [2.26.334](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.334) delivers a complete **Simagic Pedal Haptics overhaul** (P-HPR / P-HPR GT / P-HPR Neo) and an **Ambient Lighting shadows, full-dimming, HDR, and automatic cockpit-cropping overhaul**: adds priority-tiered monophonic pedal arbitration with pulse-trough ownership, 13 distinct tactile pedal signatures (hydraulic ABS hammer, sustained wheel-hop Lockup, native/derived Traction Control, two-stage Rev Match, load-scaled Gear Shift, sim-calibrated Suspension Compression, redline RPM warning), linear vs. rotary ERM motor drive curves, authentic per-effect USB HID Play previews with universal E-Stop abort, one-click Feel Presets (`Race Cues`, `Immersion`, `Formula`), per-pedal Motor selector, and Simagic/Fanatec Rescan; moves Ambient scene intensity onto the hardware `brightness` channel with dark-noise-safe normalized chromaticity so whole-light Govee LAN kits (`colorwc` + `brightness`, H6056/H6047) actually dim smoothly down to 1% in shadows, tunnels, and night without relay flapping (plus asymmetric fast-darken smoothing, streaming `0xb0` gain parity, and `120 ms` dark-end pacing); adds dual-band road/sky 3-minute `SceneLevel` shadow tracking (`floor 100 / 58`, `3 s` sun lift, `18–24 s` glare decay) and 4K HDR 2×2 sub-grid tone-mapping; and upgrades automatic cockpit cropping to keep smooth 4K asphalt in view while excluding floating/roof virtual mirrors, charcoal pillars, `<= 30%` hood shadow sweeps, night-startup headlight cones, and twilight erosion. Includes everything in beta 2.26.333, beta 2.26.332 (**Blip v0.307**), beta 2.26.331, and stable 2.26.330. Checked with 29 Core Simagic pedal haptics tests + 15 UI Simagic tests, 166 Core Ambient unit & localhost UDP integration tests + 73 UI ambient tests (8 files), 2-round independent adversarial reviews (0 High / 0 Medium) on both Pedal Haptics and Ambient Lighting, `npm run build` (TypeScript + Vite + Opus clips), `blip-tests --beta-check` READY, release asset & localized installer guards, and full EV-signed installer build; physical-rig Simagic pedal feel, Govee H6056/H6047 + 4K HDR ambient feel, motion/shaker feel, Blip v0.307 headset ear check, and installed upgrade verification pending.

Beta [2.26.333](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.333) brings a full **Motion elevation, crest-unloading & fault-reliability overhaul**, a **Bass-Shaker Haptics Mono channel-picker & DSP upgrade**, and **live OTA Blip tuning version badges & report attribution**: introduces a dedicated Crest Engine (`crest.rs`) for authentic light feel over hilltops while preserving elevation travel, cleanly separates elevation, suspension, and planar actuator haptics with gravity-leak removal and rF2/LMU + BeamNG telemetry upgrades, adds a top-level **Mono output channels** selector right in Shaker Setup (`Both (1 + 2)`, `Out 1`–`Out 8`, `+ More outputs`) with dynamic Core/WASAPI Exclusive multichannel opening (`16/8/6/4/2`), disabled-jack probing, stale split-mask cleanup, unreachable-channel alerts, fixed `"Impact / Collision"` test in Refined/Optimized, consistent 1.5x Refined RPM Buzz sync across all send paths, accurate Refined Signal Headroom (`100%` linear stroke), and ATS/ETS2 (`scs`) telemetry honesty. Includes everything in beta 2.26.332 (**Blip v0.307**), beta 2.26.331, and stable 2.26.330. Checked with 723 Rust motion tests + 98 integration tests + 65 UI motion tests, 408 Core Rust haptics tests + 20-minute thermal/Refined bench simulations + 446 UI haptics tests (29 suites), 3-round independent adversarial reviews (0 High / 0 Medium) on both Motion and Haptics, `npm run build` (TypeScript + Vite + 10,296 Opus clips), `blip-tests --beta-check` READY, and full EV-signed installer build; live physical-rig motion/shaker feel checks, Blip v0.307 ear check, and installed upgrade verification pending.

Beta [2.26.332](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.332) upgrades **Blip v0.307** with Corner-Physics Priority, Phase-Loss Attribution, 60 Hz Brake-Shape Coaching, and **OTA Remote Blip Tuning Policy** so Blip's coaching thresholds, fault rankings, callout cadence, and live Realtime/text coaching directives can be tuned fleet-wide within 5 minutes without shipping an app update: retires noisy "brake 5 meters later" calls, classifies corners from measured map geometry (`exit_priority`, `chicane_entry`, `momentum_sweeper`, `heavy_stop`, `standard`), splits corner time loss into entry vs. exit + straight carry, detects brake double-pumping and timid ramp-in at 60 Hz with 132 newly rendered 6-voice `$0` stitched clips (full Blip and Blip GO), and fixes a quiet-lap guide deadlock. Includes everything in beta 2.26.331 and stable 2.26.330. Checked with 12,434 coach tests (519 files), 2,447 spotter tests, `test:coach:session` production replays, 14 mounted-coach whole-coach replays (0 worse vs `2247ba93f`, `quiet-lap-yes` 12/12 green), 3-round independent adversarial reviews (0 High / 0 Medium), `blip-tests --beta-check` READY, live Supabase migrations + Edge Functions (`ai-coach-realtime-token` v198, `ai-coach-voice` v177), and full EV-signed installer build; live physical-rig Blip v0.307 ear check and installed upgrade check pending.

Beta [2.26.331](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.331) carries everything in stable 2.26.330 (**Blip v0.306**) plus faster, cleaner installs and updates: replaces the slow full-profile legacy installer scan with targeted shallow + depth-3 `Downloads`/`Desktop`/`Documents` cleanup (~64 ms, catching browser duplicate `(1).exe` and `.msi` installers while never killing unrelated `ffmpeg` processes, cleanup revision 2), adds a sub-millisecond NSIS Visual C++ runtime registry fast-path and `HIDClass`-scoped pedal filter binding, automatically prunes stale ~150 MB `%TEMP%\TrackPro-*-updater-*` folders for already-installed versions on startup, and enables thin LTO + symbol stripping on `trackpro-ui.exe` for a smaller installer download. Checked with 7/7 Tauri `install_health` tests, 10/10 HidHide + 23/23 legacy cleanup regression tests, 4/4 localized installer guards, `blip-tests --beta-check` READY, and full EV-signed installer build; installed upgrade check on a real PC and live physical-rig Blip v0.306 ear check pending.

Stable [2.26.330](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.330) upgrades **Blip v0.306** so corner-by-corner Lap Guide coaching actually deepens and adapts lap by lap instead of repeating static lines: unlocks immediate post-corner positive and negative reinforcement across both default Automatic + Chatty and explicit Lap Guide mode, briefly holds corner exits and intentionally yields the immediate next routine corner on tight/medium straights when Blip needs to explain the corner you just exited, progresses repeated faults through deeper EYES/FEEL/HOW layers before resting in a 3-lap anti-nag cooldown (resetting immediately on breakthroughs or fault shifts), and layers **"good brake mark → trail brake longer / lighter"** coaching once you nail your brake marker (`±10 m`)—backed by 462 newly rendered 6-voice stitched clips at zero voice cost (for full Blip and Blip GO). Checked with 12,410 coach tests, 2,447 spotter tests, `test:coach:session` production replays, 14 mounted-coach whole-coach replays (0 worse, 5 better vs 2.26.329: fewer silent practice laps and 0 long lines), independent adversarial diff review, `blip-tests --beta-check` READY, and full EV-signed installer build; live physical-rig ear check pending. Everything in 2.26.329 is included.

Previous stable release [2.26.329](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.329) brought every improvement from betas 2.26.325–2.26.328 plus **Blip v0.305** to all drivers: live **BLIP APEX 9.1M Pro** neural root-cause coaching on PC, zero-cost 6-voice deep car-balance coaching (exit oversteer, front-wash scrub, hot entry) & Wave-2 60 Hz physics drills, **Blip GO ($9/mo)** unlimited automatic radio coaching (listen-only, no two-way talk or Setup Shop) surfaced clearly on Home, the Blip page, and onboarding, one-click **Reset to defaults** in Blip Settings (restoring every-corner practice Lap Guide and coaching controls live without touching your headset, PTT key, or voice), honest zero-talk-time billing notes for automatic calls, hardened Stripe webhook & subscription sync, the always-current updater with 12-hour snooze, fluid window sizing & DPI/taskbar clamping, 1,209 eye-verified visual track anchors across 30 road circuits, redesigned Brake Approach HUD, native IL-2 Sturmovik motion & flight haptics, and strictly employee-gated TrackPro OS provisioning with zero effect on regular customer PCs. Checked with 12,402 coach tests, 2,447 spotter tests, `test:coach:session` production replays, adversarial diff review, `blip-tests --beta-check` READY, and full EV-signed installer build; live physical-rig ear check pending.

Earlier beta builds, all included in 2.26.329 (their notes describe each build as it was tested):

Beta [2.26.328](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.328) ships Blip v0.304 with zero-cost deep car-balance coaching (clean-corner exit oversteer, front-wash steering scrub, and hot-entry diagnostics with exit-phase honesty and 2.5 s anomaly cap), full 6-voice pre-recorded clip parity across Wave-2 closed-loop follow-ups, all 7 active physics drills, mastery celebrations, and BLIP APEX 9.1M Pro neural root-cause hints (366/366 live CDN clips verified with 0% clipping), un-starved 1/lap 60 Hz Wave-2 technique coaching with single-1x resilience, BLIP APEX secondary-angle Focus wiring, zero-leak TTS queue lookup hardening, `lap_guide_fade_notice` cache routing, and safe 15-minute parked/sim-quit Realtime idle disconnect with automatic track-rollout reconnect — alongside employee-gated TrackPro OS zero-touch rig commissioning and the Windows USB startup and port reliability hardening suite. Checked with 12,398 coach tests, 2,447 spotter tests, `test:coach:session` production replays, live `brain-registry` (`coaching_student_v2` `run_id = 329`), `blip-tests --beta-check` READY against 2.26.326, and full EV-signed installer build; live physical-rig ear check pending. Everything in 2.26.327, 2.26.326, 2.26.325, and 2.26.324 is included.

Beta [2.26.327](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.327) adds native **IL-2 Sturmovik: Great Battles** motion platform and flight haptics support directly into TrackPro — no SimHub required. Automatically configures `data\startup.cfg` for both 50 Hz UDP streams (`motiondevice` + `telemetrydevice`, safely coexisting with SimShaker/SRS/TelemFFB via `addr1` chaining), drives full flight motion cues plus actuator and bass-shaker haptics (warbird piston/jet RPM & firing-order rumble, native stall buffet, gunfire recoil, gear/flap clunks, touchdowns, live concrete-vs-grass runway roughness with headwind suppression, and combat hits, flak damage, bomb drops, and rocket launches), and adds IL-2 to Ambient window tracking and Console Mode. Checked with 254 Rust Core flight/IL-2/motion/haptics tests, 7 Tauri `console_launcher` tests, 85 targeted UI flight/haptics/i18n tests, `blip-tests --beta-check` READY against 2.26.326, and full EV-signed installer build; live in-sim IL-2 flight check on a physical rig pending. Blip v0.303; everything in 2.26.326, 2.26.325, and 2.26.324 is included.

Beta [2.26.326](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.326) ships Blip v0.303 with live **BLIP APEX 9.1M Pro** (`coaching_student_v2`, `run_id = 329`) on the PC — bringing 10-class physical root-cause diagnosis, calibrated confidence, `-11.4%` lower corner time error (`-22.7%` on fast drivers), `2.06x` fewer false alarms, a `1.83x` faster `4x2` tiled CPU inference kernel (`~1.32s/corner`, bit-identical parity), resilient legacy `v1` fallback, and isolated `v1`/`v2` staged server canaries — alongside Wave-2 Pro 60Hz physics drills, closed-loop cue follow-up, Assetto Corsa / ACC Brain parity, 1,209 eye-verified visual track anchors across 30 road circuits, the redesigned Brake Approach HUD (reference brake pressure + Blip reference sync + stale Last Corner fix), and multi-class `DriverV3` runtime support in `trackpro-core`. Checked with 12,388 coach tests, 2,446 spotter tests, `blip-tests --beta-check` READY against 2.26.325, live `BLIP APEX 9.1M Pro` PC parity (`5.03e-7s`, `16/16` root causes), and full EV-signed installer build; live rig ear check, real-load `readMs` timing check, and installed upgrade check pending. Everything in 2.26.325 and 2.26.324 is included.

Beta [2.26.325](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.325) simplifies Blip Settings into 4 non-overlapping cards with "Ask only" mode and deduplicates the Blip Home page (Blip v0.302), upgrades the in-app updater to always offer and install the newest eligible release for your channel (never chaining back-to-back updates) with a 12-hour "Remind me later" snooze, makes TrackPro's window sizing, taskbar clamping, auto-compact sidebar, and modals fluid across Windows zoom and display scales, adds 140 verified visual track anchors across 6 circuits, and brings Blip Driver high-speed cornering and Setup Shop telemetry-guided donor scoring updates. Checked with Rust `window_layout` tests, targeted Blip/updater/layout UI suites, `blip-tests --beta-check` READY against 2.26.324, and full production build; multi-monitor DPI/taskbar, installed upgrade, and live rig checks pending. Everything in 2.26.324 is included.

Earlier beta builds, all included in 2.26.324 (their notes describe each build as it was tested):

Beta [2.26.323](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.323) ships Blip v0.300 (Wave 2 & Wave 3: Persistent Cross-Session Sim + Real Car Driver Technique Profile, 60Hz real-time braking/steering/throttle/spatial technique recognition, 60Hz Incident & Mistake Root-Cause Autopsy Engine, skill-tier adaptive coaching for live Blip and Blip GO, longitudinal day/month/year mastery progression, Coach/Brain feedback card on the Coach page, and 100% 6-voice pre-recorded clip parity across all 6 stock OpenAI voices), plus coaching-student rollback hardening, Setup Shop v4 class-pooled GPU surrogates (0/3300 tech violations), and Blip Driving post-catch stability updates. Checked with 12,229 coach tests, 2,441 spotter tests, 14 recorded-session whole-coach replays (0 regressions vs 2.26.322, beta-check READY), and full Vite + Opus production build; live rig ear check pending. Everything in 2.26.322, 2.26.321, and 2.26.320 is included.

Beta [2.26.322](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.322) ships Blip v0.299 (Blip GO $9/mo listen-only radio tier, Wave 1 Advanced Technique Training 60Hz physics drills, WHY loss explanations, and Stock-6 OpenAI voice standardization), Blip Driving RL v2 and steering/grip physics upgrades (lead-matched yaw curvature, anti-sawing steer damping, slip-aware unwind guard, Rule-of-1 steering/braking, composite optimal reference), and Setup Shop's symmetric coupled solver with mirrored axle fuel terms, L/R ride-height symmetry, fleet-wide splitter floor/click-rounding guards, and 107-car tech audit. Checked with 12,200 coach tests, 2,441 spotter tests, 400 targeted Blip GO/billing/overlay tests, and 14 recorded-session whole-coach replays (0 regressions vs prior run). Everything in 2.26.321 and 2.26.320 is included.

Beta [2.26.321](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.321) upgrades Blip into a full before-and-after technique coach in Chatty mode: unified Lap Guide fixes with rotating plain-English HOW sentences before corners, 60+ natural telemetry-grounded after-corner debrief variations (time gained, right on pace, progress, over-correction, or specific diagnosis), concise straight-line WHY + HOW technique teaching and 2-corner habit detection, humanized rotating focus verdicts with progressive coaching angles, up to 5 predictive fixes per lap (5 s spacing), and the Blip Brain `focus_pick` Lap-2 fix. Checked with 12,215 coach tests, 2,628 spotter tests, and 14 recorded-session whole-coach replays (130/130 bars, 109/109 scenario checks); live rig ear check pending. Blip v0.298. Everything in 2.26.320 is included.

Earlier beta builds, all included in 2.26.320 (their notes describe each build as it was tested):

Beta [2.26.319](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.319) stops Blip's recorded lines coming out as a second voice: they play on the same speaker and through the same level chain as his live voice, the lap guide is only ever said in your own Blip voice, and a line recorded with a different voice engine is never played. Checked with tests and a replay of recorded sessions, not yet heard on a rig. Blip v0.296. Everything in 2.26.318 is included.

Beta [2.26.318](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.318) makes both shakers of a two-shaker kit play every effect in full. Every rig started with effects placed by side, so a kerb under one side of the car played as low as 28% on the other shaker; on one seat the two cannot be told apart, and that only made effects weaker. A rig still on that start is moved once, with one button to go back, and a line under the Spatial slider says what it is doing. A custom zone set to every corner now plays effects at full strength instead of the average of its corners. Measured on the haptics bench, not yet felt on a rig. Blip v0.295. Everything in 2.26.317 is included.

Beta [2.26.317](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.317) makes "stop" mean stop for Blip's recorded corner calls: asking him to stop the lap guide, the corner calls or "the other voice" ends the lap guide, the corner read and the "Brake now. Turn in. Unwind the wheel." calls together for the rest of the session, and he can say which one is speaking. It includes beta 2.26.316: a second shaker amplifier is easy to add on the Haptics page, and the corner cards in Fix this corner line up. Blip v0.295. Everything in 2.26.315 is included.

Earlier beta builds, all included in 2.26.315 (their notes describe each build as it was tested):

Beta [2.26.314](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.314) no longer buzzes the rig and flashes the lights every few seconds after iRacing crashes or freezes, saves clean laps again, and lets you ask Support for a person in one step. Blip talks more by default, names the car's part in a fault with a plan, and reads the right lap time on Assetto Corsa, ACC, Le Mans Ultimate and rFactor 2. Blip v0.293. Everything in 2.26.313 is included.

Beta [2.26.313](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.313) makes Blip and the Spotter work as one radio: no lap time read twice, calls that finish before you brake, a quick fuel note each run when the reference ran a different load, talk more that really says more, and braking zones found from your own laps on tracks with no corner map. Blip v0.292. Everything in 2.26.312 is included.

Beta [2.26.312](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.312) opens force feedback to every driver. TrackPro drives the wheel from the game's own steering force, starts new drivers on the car's own steering with clear ABS, lockup, shift and limiter cues, plays the force smoothly in games that send it one value at a time, and keeps a steering weight for each game. It also adds a satellite map of your laps, your saved laps on your phone or laptop, and a long list of Blip and Spotter work. Blip v0.291. Everything in 2.26.311 is included.

Beta [2.26.311](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.311) adds a "Your rig" step to sign-up: TrackPro shows every sim, pedal set, wheel light, bass shaker and motion platform it finds on the PC, working. A bass shaker setup from another program comes over in one press, and one more press stops that program starting with Windows. A first drive follows the plan step. It also brings what was prepared for 2.26.309 and 2.26.310: Teams with private chat, private voice and the Endurance race planner inside, the Race Pass reward tracks, the turn-in and throttle tones on their points, and a long list of Blip fixes. Blip v0.290. Everything in 2.26.308 is included.

Beta [2.26.308](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.308) adds "Fix this corner" to the top of Blip's page (your costliest corner against the reference lap, what to change, and a jump to that corner in Telemetry), a lap guide where Blip says the braking, brake pressure and gear before every corner on every lap and tells you what to change at the corners where you repeat a mistake, turn-in and throttle tones beside the brake tone, and tyre calls: Blip knows when the tyres are not in yet or running hot. Blip v0.288. Everything in 2.26.307 is included.

Beta [2.26.307](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.307) has Blip tell a driver who has never talked to him that he answers, with their talk button named; gives the gear to be in at a corner's apex when laps can show one; and renames "Suggestions per lap" to "Fixes per lap" (1, 2 or 3) with a note that more fixes uses talk time faster. Blip v0.287.

Beta [2.26.306](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.306) makes the Pedals page say which pedals it works with (Sim Coaches P1 Pro Pedals and Fanatec ClubSport V3, for now), reports which game controllers are connected so the next supported pedal sets can be chosen, and has Blip v0.286. Everything in 2.26.305 is included.

Beta [2.26.305](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.305) adds TrackPro credit that comes off Sim Coaches gear at the in-app checkout, starts Setup Shop setups for 31 cars from their season setups, runs Race Pass Season 2 for six months, and has Blip v0.286. Everything in 2.26.304 is included.

Beta [2.26.304](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.304) opens League Night Season 2 (from Nov 27, with a fun race on Nov 20) with a driver's best 8 of 12 Fridays counting, a Beat Blip time trial open all week and weekly awards, puts the Friday race at the top of Home with Blip's Verdict on your last session, lets drivers send setups to friends by link or file, and has Blip v0.286. Everything in 2.26.303 is included.

Beta [2.26.303](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.303) adds wet setups, a setup tuned to your own driving, a safer version and this week's target pace to Setup Shop, draws dashes at the game's full frame rate, lets drivers share haptics, motion, dash and LED setups, and puts a tooltip on every control. Everything in 2.26.302 is included.

Beta [2.26.302](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.302) stops custom Blip voices cutting off a second into every line, lets shade on a bright day dim the Ambient lights, fills the pit wall with your own laps when you drive alone, and has Blip v0.285. Everything in 2.26.301 is included.

Beta [2.26.301](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.301) stops Spotter calls flashing Ambient lights that are switched off, adds a choice for what the lights do when no game is running, groups the left menu into Rig, Driving and Community with an icon per entry, and draws your setup on the car in Setup Shop. Everything in 2.26.300 is included.

Earlier beta builds, all included in 2.26.300 (their notes describe each build as it was tested):

Beta [2.26.299](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.299) gives every car a setup at every track, lets you change how a setup handles as your own file, keeps TrackPro's setup for the car you drive in your iRacing setups, records laps for drivers with no account, and has Blip v0.284's clearer calls that name the control and keep to one corner. Everything in 2.26.298 is included.

Beta [2.26.298](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.298) reports a motion controller whose USB connection drops at once instead of freezing motion, opens TrackPro, the Monitor Dash and overlays on the screen you left them on, and keeps Ambient lighting on the game's colour while a full-screen game is minimised. Everything in 2.26.297 is included.

Beta [2.26.297](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.297) launches iRacing from Arcade mode: players pick a car and track on the arcade and TrackPro starts the Test Drive in iRacing for them. Car and track pictures show again on the Arcade and Console pick screens. Everything in 2.26.296 is included.

Beta [2.26.296](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.296) shows your best and optimal lap on the dash the moment you load in, races Assetto Corsa online from Console mode with drivers hosting from their own PCs, and adds Console mode, Arcade mode with free play on any PC, and starting games from a Stream Deck key. Everything in 2.26.294 is included.

Beta [2.26.294](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.294) makes wheel buttons answer back: colours blow out from the button you press, and button lights come alive with moving patterns, race moments, button abilities, Music Mode and games on the wheel. Wheel dashes find their screen again after a USB port change or a wheel swap, and wheel screens start more carefully after a USB drop. It also stops force feedback starting twice and knocking the wheel out, keeps real pedals hidden from games after a USB drop, waits for the real green in iRacing, and lets only a car beside you talk over Blip. Everything in 2.26.291 is included.

Beta [2.26.291](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.291) saves laps and hillclimb runs up to 30 minutes, stops false lap warnings, retries update checks and gives iRacing your wheel and force feedback back after Blip. Everything in 2.26.290 is included.

Beta [2.26.290](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.290) adds actuator effects and Speed Feel for custom motion games, stops false crash reports, matches real crashes to their Windows records and keeps iRacing laps saving past lap 1024. Everything in 2.26.288 is included.

Beta [2.26.288](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.288) recognises Sim Coaches' own SCLMP3 wheel when it is plugged in and turns on its 10 rev lights by themselves. Everything in 2.26.287 is included.

Beta [2.26.287](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.287) ends Blip's warm-up after a stop on a straight, catches the rear from 0.10 rad, goes flat out of turn 6, and keeps Blip from adding speed into a corner it is already running wide. It also stops a handle leak behind window crashes on rig PCs, has Blip shift up before the rev limiter and without the clutch at speed, hold its gear through a hard turn on the brake, push where it has grip to spare, wait for the car to turn before the power and use less wheel at low speed, and says on Blip Drives when the car's setup is not the one Blip learned on.

Beta [2.26.284](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.284) builds VR motion compensation into TrackPro, with nothing else to install, shows a custom motion game as soon as it connects, and gets a better Blip map to a drive already under way.

Beta [2.26.283](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.283) gets Blip out of the pits on any PC, with its pit lane map and walls going with its learning, and has it learn its own line and its speed from its laps.

Beta [2.26.282](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.282) gets Blip shifting up again after a spin (it had run whole laps in first on the limiter), keeps it going after spins, resets and replays, makes it remember what went wrong where and how much of the car's grip it used, so it speeds up where it can and backs off where it went wrong, steadies its steering at speed, brakes ahead for fast corners within the car's grip, smooths its pedals, records every incident and every step of a recovery, and carries what it learned from PC to PC (Blip v0.280). Includes 2.26.281. Supervised testing only; none of this has been tried on track yet.

Beta [2.26.281](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.281) gets Blip into gear the way iRacing takes it (before, it never left its pit box and never got going again after a spin that stopped it), fixes TrackPro's controller buttons (bind Blip's shift buttons again), lets Blip learn from its own laps, find its own way out of its pit box and back from a run-off and shift by the car's revs, adds the Paint Studio Gallery and the AI Designer's online search, and adds American Truck Simulator and Euro Truck Simulator 2 crash lines to TrackPro's diagnostics (Blip v0.280). Includes 2.26.280. Supervised testing only; Blip's way out of its pit box and the controller buttons haven't been tried on a rig yet.

Beta [2.26.280](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.280) lets iRacing bind Blip's steering, pedals and shift buttons each to its own input (each setup button now moves only its own control, and the pedal buttons press to 65535, let up to 0 and wait there for iRacing's Next), stops the laps-not-saving warning when you restart before finishing a lap, and lets you invite Endurance teammates by their TrackPro username, with up to five teams to switch between (Blip v0.280). Includes 2.26.279. Supervised testing only; the setup buttons haven't been tried on a rig yet, team invitations haven't been tried between two drivers yet, and Blip's controls need binding again in iRacing.

Beta [2.26.279](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.279) fixes freezes in races (lap ends no longer pause TrackPro's window, and after a race the window no longer falls behind the sim's data) and a sign-in that could lapse after a long freeze, adds Turn lock to lock to Blip's steering setup, and the Setup Shop server update is live (Blip v0.280). Includes 2.26.278. Supervised testing only; the freeze and sign-in fixes haven't been tried in a race yet.

Beta [2.26.278](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.278) makes Blip's steering setup work with iRacing's calibration (exact 90° and 30° turns), lets your own wheel steer through TrackPro whenever Blip isn't driving, labels Blip's spins and offs for its learning, kicks every truck gear and judges Setup Shop setups by same-session A/B laps (Blip v0.280). Includes 2.26.277. Supervised testing only; none of it has been tried on a rig yet, and the Setup Shop changes wait on a server update.

Beta [2.26.277](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.277) grinds the gears on a truck's motion rig and shakers when American Truck Simulator or Euro Truck Simulator 2 refuses a shift, keeps the shift kick on slow truck shifts, keeps laps Blip drove out of your coaching and gets Blip going again after a spin (Blip v0.280). Includes 2.26.276. Supervised testing only; the truck changes and Blip's recovery still need a check on a rig.

Beta [2.26.276](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.276) starts the brain call's fair test: one brain call in four, chosen at random, is held back so the staff Brain page can measure whether the calls make drivers faster (Blip v0.279). Includes 2.26.275. Supervised testing only; the fair test hasn't run on a rig yet.

Beta [2.26.275](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.275) lets Blip drive in offline iRacing AI sessions as well as a solo Test Drive, where it had refused with "2 cars are in the session" (Blip v0.278). Includes 2.26.274. Supervised testing only; Blip doesn't see other cars yet, and Blip driving still needs a check on a rig.

Beta [2.26.274](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.274) moves the data that grows with every race and setup change out of the app's small local storage, so a full storage can no longer crash the app (Blip v0.278). Includes 2.26.273. Supervised testing only; Blip v0.278 and the paint fixes still need a check on track.

Beta [2.26.273](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.273) adds the staff AI Designer to Paint Studio, makes Paint Studio work for every car iRacing lets you paint (including clear windows on cars with paintable glass), and has Blip coach with references to aim for (Blip v0.278). Includes 2.26.272. Supervised testing only; Blip v0.278 and the paint fixes still need a check on track.

Beta [2.26.272](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.272) adds a staff garage pass for proving each car's camber, toe, ride heights and caster from iRacing's own setups, and stops a full local storage from crashing the app (Blip v0.277). Includes 2.26.271. Supervised testing only; the garage pass hasn't been used in the app yet.

Beta [2.26.271](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.271) keeps the seat quiet in the pit box until the engine is running: in iRacing an engine that's off no longer buzzes the seat or grows with the throttle, and the engine-start knock now plays there (Blip v0.277). Includes 2.26.270. Supervised testing only; the haptics still need a rig check.

Beta [2.26.270](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.270) engineers TrackPro AI setups from how the car handles: every session reports understeer, oversteer, bottoming and wheelspin, and the setup engineer changes the setup the way a race engineer would, keeping a change only when the handling gets better (Blip v0.277). Includes 2.26.269. Supervised testing only; the handling reports still need a rig check.

Beta [2.26.269](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.269) adds qualifying, race and endurance setup files that load the fuel the distance needs, reads iRacing's own setups in every installed car, keeps saved haptics profiles safe from presets, and adds car setting boxes you tap to cycle on the dashes (Blip v0.277). Includes 2.26.268. Supervised testing only; the new setup files still need a check in a real garage.

Beta [2.26.268](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.268) lets Blip run the iRacing admin and chat commands you ask for on the radio, calls the coach Blip everywhere in the app, and brings the seat alive in the pit box, with a knock when the engine starts (Blip v0.277). Includes 2.26.267. Supervised testing only; the admin commands still need a hosted-session check and the haptics a rig check.

Beta [2.26.267](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.267) makes Ambient lighting work without setup: no Advanced settings, a colour for each racing alert, car alongside on the left or right per light, a Screen choice that follows the game or keeps the screen you pick, and the view ahead read on every screen setup (singles, TVs, every ultrawide, triples), with sharper shadows (AI Coach v0.276). Includes 2.26.266. Supervised testing only; the lights still need a check on real triples and super-ultrawides.

Earlier beta builds, all included in 2.26.266 (their notes describe each build as it was tested):

Beta [2.26.265](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.265) lets any phone or tablet on the same Wi-Fi show a live dash (Wheel Studio > Phone & tablet) sends dash frames as the game makes them, and turns motion off fast when a game sends a stuck, impossible value (AI Coach v0.276). Includes 2.26.264. Supervised testing only; the tablet dash still needs a check on real devices.

Beta [2.26.264](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.264) stops one big bump from turning motion off for the session, makes Road Texture felt on iRacing and lets every haptic driving effect reach the shaker's full stroke at 100% in the Optimized mix, has the ambient lights follow the view out of the car (darker in shade, tunnels and at night, no pedal flashes, automatic two-step setup) and adds a brightness slider for wheel LEDs and button lights (AI Coach v0.276). Includes 2.26.262. Supervised testing only; the motion, haptics, ambient and LED changes still need rig checks.

Beta [2.26.262](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.262) makes motion follow the game by itself: ATS Truck on ATS and ETS2, your last Omega profile on every other game, with smoother Omega Comfort and Full defaults (AI Coach v0.276). Includes 2.26.260. Supervised testing only; the switching and the new defaults still need checks on more rigs.

Beta [2.26.260](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.260) makes the truck games lean through a whole turn: the game reports no acceleration in a steady corner, so TrackPro now adds the turn itself (speed times yaw rate) and the lean holds and grows as you turn harder. Includes everything in 2.26.259.

Beta [2.26.259](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.259) signs the ATS / ETS2 plugin so Windows Smart App Control lets the game load it: on PCs where 2.26.258 showed the truck plugin as installed but sent no data, truck motion works again. Includes everything in 2.26.258.

Beta [2.26.258](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.258) stops the sudden motion jolts on 60 Hz games such as the truck games, gives the ATS Truck profile gentle limits you can see and change, adds a Gear shifts control, and makes every motion control do what it says (AI Coach v0.276). Includes 2.26.256. Supervised testing only; the truck motion still needs a check on a real rig.

Beta [2.26.256](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.256) smooths the truck cab sway: the seat follows the cab like a damped spring, keeping the sway and leaving out the cab's quick wobble that made it shake (AI Coach v0.276). Includes 2.26.255. Supervised testing only; the truck sway still needs a check on a real rig.

Beta [2.26.255](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.255) makes the motion seat follow the truck's cab sway in American Truck Simulator and Euro Truck Simulator 2, raises Thanos rigs left at the old 50 mm/s setup speed to their actuators' rating, plays iRacing force feedback on the sim's own clock, adds a one-shaker BST-1 kit to haptics, and lets Ambient lighting follow the game's screen by itself (AI Coach v0.276). Includes 2.26.254. Supervised testing only; the truck sway and the force feedback timing still need checks on real rigs.

Beta [2.26.254](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.254) makes motion strong again: braking, throttle and cornering keep their travel at any strength and borrow what the track's shape is not using, road camber no longer leans the rig, and on race tracks the rig levels out when the car stops. It also adds American Truck Simulator and Euro Truck Simulator 2 motion and Blip's six-voice list (AI Coach v0.275). Includes 2.26.253. Supervised testing only.

Beta [2.26.252](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.252) lets drivers choose the lap Blip coaches them against, adds brake-board coaching and a fix after any corner that cost a tenth, records track conditions on every lap, brings RPM tables, up to 200% strength and a real shift thud to haptics, shows every flag and faster traffic on wheel side lights, and puts the AI setup into iRacing with one click in Setup Shop (AI Coach v0.273). Includes 2.26.251. Supervised testing only; haptics feel and side lights still need hardware checks.

Beta [2.26.251](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.251) opens LEDs & Dash to every driver from the left menu, turns wheel LEDs and dash screens off while the PC sleeps or shuts down, lays out the SIMDID DV480 lights in a GT layout, stops Ambient lighting glowing brake red on a parked car, and gives the Support assistant new checks for pedals, devices, microphone, lap saving, sim telemetry and installs (AI Coach v0.272). Includes 2.26.250. Supervised testing only; the SIMDID changes still need checks on real hardware.

Beta [2.26.250](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.250) draws every dash flag as the real flag (a true checkered board, the meatball, the blue flag's stripe) on the wheel, overlay, studio and monitor dash, drives standard serial LEDs such as the SIMDID DV480 the way those devices expect, keeps earlier sessions' results and the starting grid on the monitor timing board, and refines the Optimized seat haptics and Ambient lighting (AI Coach v0.272). Includes 2.26.249. Supervised testing only; the serial LED change and the flags still need checks on real hardware.

Beta [2.26.249](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.249) makes Optimized the default seat haptics mix for new profiles: every effect in its own frequency range for the kit, hits get the shakers' full stroke, and gear shifts land as a real thud. It stops Spotter calls from shaking the seat, stops iRacing paved runoff rumbling like grass, and lets the FFB Lab take a wheel back in place after a brief loss of control (AI Coach v0.272). Includes 2.26.248. Saved haptics profiles are unchanged unless the driver takes the new feel. Supervised testing only; shaker feel and FFB recovery still need rig checks.

Beta [2.26.248](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.248) switches off Belt Tensioners and Wind Sim while they are being finished and tested, and lets Blip coach against verified trackside boards, kerbs and landmarks with the car's measured brake, turn-in and throttle points (AI Coach v0.272). Includes 2.26.247. Supervised testing only; plan changes have not yet been run against a real card charge, trackside references cover only verified corners, and live headset/shaker, simulator, streaming-provider and installed-upgrade checks remain pending.

Beta [2.26.247](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.247) shows each plan's AI Coach talk time and chat allowance, lets subscribers change plans in the app with the exact price shown first, fixes the plan cards and the signed-out trial label, removes the Home checklist, and brings Blip lap reads, Spotter traffic and recovery fixes, Endurance overlays, pedal upgrade recovery, belt tensioner tuning and a Visual C++ runtime fix to the installer (AI Coach v0.271). Includes 2.26.245. Supervised testing only; plan changes have not yet been run against a real card charge, and live headset/shaker, simulator, streaming-provider and installed-upgrade checks remain pending. Some screens still show English when Spanish is selected.

Beta [2.26.245](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.245) grounds Blip advice in measured results, adds supported slide explanations, protects voice routing from configured shaker outputs, expands stock Spotter reactions, and improves Setup Shop version tracking, Endurance sharing and overlay tests, streaming chat, floating track maps and wheel previews (AI Coach v0.270). Includes 2.26.244. Supervised testing only; live headset/shaker, simulator, streaming-provider and installed-upgrade checks remain pending. Every changed setup still needs its own garage and driving checks. Hosted feature activation is separate; creator conversion rewards are not activated by this installer. Some screens still show English when Spanish is selected.

Beta [2.26.244](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.244) improves Blip race information, fast-repair receipts, interrupted answers and corner references; restores lap-time Spotter reports; adds guided TrackPro Studio setup; and improves Setup Shop receipts and completed-season Race Pass results (AI Coach v0.269). Includes 2.26.243. Supervised testing only; live headset, simulator/provider and installed-upgrade checks remain pending. The Fuji correction passes recorded-session checks; three-game live acceptance remains separate. Pit-rejoin estimates remain uncalibrated, and hosted Setup Shop/streaming activation is separate. Some screens still show English when Spanish is selected.

Beta [2.26.243](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.243) combines Setup Shop starting files, TrackPro Studio controls for OBS/Streamlabs, Works Team and optional combined chat, the iRacing Endurance hub, Wheel Studio improvements, Blip control readiness and audio recovery, and Brake Approach updates (AI Coach v0.268). Includes 2.26.242. Supervised testing only; live simulator, headset, streaming-provider and installed-upgrade checks remain pending. Hosted feature activation is separate, and the known Fuji replay issue remains open.

Beta [2.26.242](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.242) removes redundant confirmations for direct Blip requests, fixes game chat and visor control routing, discovers simulator controls and supports observed parked setup for missing keyboard mappings (AI Coach v0.267). It also improves Spotter audio output recovery. Includes 2.26.240 and the unpublished 2.26.241 work. Controls unassigned everywhere still require parked setup; live driving, hardware and installed-app acceptance remain pending.

Beta [2.26.240](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.240) fixes recording audio interruptions, dashboard startup, expired-login session history and delayed Settings navigation. It also corrects FFB wheel setup and adds an optional FFB Lab toggle for the invited test account. Includes 2.26.239; AI Coach v0.265 is unchanged. Supervised testing only; physical wheel compatibility, LED output and installed-app acceptance remain pending.

Beta [2.26.239](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.239) combines the latest Blip guided-lap and reference work, per-output haptics tuning, Govee recovery and placement, brake guidance, shared maps, dial controls and community chat (AI Coach v0.265). Includes 2.26.238. Supervised testing only; live listening, driving and physical hardware acceptance remain pending.

Beta [2.26.238](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.238) shows coaching data delivery status and improves the completeness of Blip's advice and practice-comparison records (AI Coach v0.264). Everything in 2.26.236 is included. Supervised testing only; live listening and driving-improvement acceptance remain pending.

Beta [2.26.236](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.236) tracks Blip's coaching playback and comparable later corner results, and fixes enrollment in the practice comparison (AI Coach v0.263). Everything in 2.26.235 is included. Playback starts and later gains are measured separately; they do not prove the driver heard a full call or that coaching caused an improvement. Supervised testing only.

Beta [2.26.235](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.235) preserves community voice word beginnings and pauses while filtering rumble, improves seat haptics and output sharing, and fixes Govee ambient lighting and wheel connection diagnostics. Everything in 2.26.234 is included. Physical rig acceptance is still pending; supervised testing only.

Beta [2.26.234](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.234) lights recognised dashboards and DDUs automatically (the SIMDID DV480 and other VoCore dashes, Ascher, GRID, PSE and more), and waits for any other dash program to close instead of fighting it. Everything in 2.26.233 is included.

Beta [2.26.233](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.233) lights DDU and DIY LED boards (Find LED device in Wheel Studio), fixes 5-14 second window freezes on some PCs, makes the 4th-monitor dash cover the taskbar, and draws dash track maps correctly. Everything in 2.26.232 is included.

Beta [2.26.232](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.232) puts flags and the spotter on every wheel's side lights (green, yellow, blue, white, black, checkered, red, car left and right), brings flags from F1, rFactor 2 and Le Mans Ultimate to the wheel, lights MOZA rims, fixes Simagic and Fanatec lights, matches 120+ wheels to their makers' setups, and ties every button binding to its device (AI Coach v0.262). Everything in 2.26.231 is included.

Beta [2.26.231](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.231) makes every wheel LED combo work (2.26.230 shipped an older engine that refused them), sharpens wheel-screen text, adds new dashes (Endurance Pro, Oval Pro, Stage Pro, Navigator Pro, Pocket), a 4th-monitor dash, see-through and a touch Control Panel (AI Coach v0.261). Everything in 2.26.230 is included.

Beta [2.26.230](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.230) puts the brain's coaching model on your PC: in practice, Blip calls the corner that cost the most, the phase and the fix when the brain and the measurement agree (AI Coach v0.260). Everything in 2.26.229 is included.

Beta [2.26.229](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.229) makes wheel LEDs follow the game with one click, lights every wheel the way its maker set it up (rev, side and button lights from each maker's own setup, per-car rev lights, lock-up lights), reworks the wheel dash, and Blip remembers you across sessions and PCs (AI Coach v0.259). Everything in 2.26.228 is included.

Beta [2.26.228](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.228) plays the coach's focus calls again without the live coach voice, answers "where am I losing time" against the fast drivers in your car from lap 1 (AI Coach v0.258), and has the Spotter say what happened instead of incident points. Everything in 2.26.227 is included.

Beta [2.26.227](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.227) adds the fair test: in practice the coach sometimes waits, at random, before taking on a new corner, so we can measure how much its calls really help (AI Coach v0.257). Everything in 2.26.226 is included.

Beta [2.26.226](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.226) uploads every driver's corner times on every sim, saves untimed laps instead of dropping them, and makes the coach's calls fairer: no trail-brake call where it slowed drivers, and calls graded against the same fault with no call (AI Coach v0.256). Everything in 2.26.225 is included.

Beta [2.26.225](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.225) makes Blip's "He already found time in your laps" and Corner mastery judge each lap by its saved lap time; on iRacing, versions before 2.26.186 stored the previous lap's time on every corner (AI Coach v0.255, unchanged). Everything in 2.26.224 is included.

Beta [2.26.224](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.224) makes Blip number laps the way the sim does on Assetto Corsa, ACC, rFactor 2 and Le Mans Ultimate (it ran one lap behind the HUD), makes "compare my laps" read the laps you asked for, and stops AC saving lap 1 as a copy of lap 2 (AI Coach v0.255). Everything in 2.26.223 is included.

Beta [2.26.223](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.223) makes onboard recording film the centre screen on triple-screen rigs (it was picking a side screen) and gives Blip corner targets from the brain trained nightly on the server (AI Coach v0.254). Everything in 2.26.222 is included.

Beta [2.26.222](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.222) makes the coach's reference follow the database live: a quicker clean lap another driver banks during your session counts within about twenty seconds and the coach says so once (AI Coach v0.253). Spotter Market voices now say their own turn numbers. Everything in 2.26.221 is included.

Beta [2.26.221](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.221) speaks brake points as trackside markers wherever a verified marker is in reach ("brake right at the 100 board", "between the 100 and 50 boards"), replacing the meters in the pre-corner call, the guided lap and Blip's corner answers (AI Coach v0.252). Everything in 2.26.220 is included.

Beta [2.26.220](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.220) makes the coach's reference the fastest clean lap any other driver set for your car and track (AI Coach v0.251), and teaches the Support agent the Spotter and Blip: it checks whether your sim is connected, whether the Spotter is switched on and where the radio is playing, and can turn the Spotter on for you. Everything in 2.26.219 is included.

Beta [2.26.219](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.219) lets Blip change your in-car dials (TC, ABS, bias, bars, maps) through iRacing's F8 box with the change proven in telemetry, read a rival's lap every lap, fixes the start/finish gap read, keeps the spotter quiet in lone qualifying, and cuts headset screeches out of voice chat on both ends (AI Coach v0.250). Everything in 2.26.218 is included.

Beta [2.26.218](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.218) makes the Force Feedback page drive the wheel in Assetto Corsa: AC's gain is held at 5% (not 0, which blanked the steering force) and divided back out, and the page never judges one sim by another sim's last frame. Everything in 2.26.217 is included.

Beta [2.26.217](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.217) finds a throttle whose sensor lead was moved to another port during calibration, as the brake and clutch already were. Everything in 2.26.216 is included.

Earlier beta builds, all included in 2.26.216 (their notes describe each build as it was tested):

Beta [2.26.215](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.215) keeps the Lebois SRT80 a beta-channel option until it has run on a rig, no longer takes a Thanos or SRT80 controller at launch (press Enable), and is the candidate for the next stable release (AI Coach v0.249). Everything in 2.26.214 is included.

Beta [2.26.214](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.214) has the AI Coach call the corner you are working on live in practice ("Brake now.", "Turn in.", "Keep turning.", "Unwind.", "Accelerate."), speak in short instant clips, and treat suggestions per lap as a real count; it also supports Lebois SRT80 control boxes on firmware 2.1 (AI Coach v0.249). Everything in 2.26.213 is included.

Beta [2.26.213](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.213) makes TrackPro stop and latch motion the moment the rig's physical E-stop is pressed, read from the Sim Coaches Control Center display (its updated firmware required) (AI Coach v0.248). Everything in 2.26.212 is included; supervised testing only.

Beta [2.26.212](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.212) adds Race mode for the rig's corner LEDs: every flag and the start lights, pit lane and limiter, cars alongside, ABS and TC, a rev bar on the fronts and brake and throttle on the rears, each in its own colour with a Test button per cue; the Native 360 Hz diagnostics tile no longer fails healthy rigs (AI Coach v0.248). Everything in 2.26.211 is included; supervised testing only.

Beta [2.26.211](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.211) makes overlays fit at any display scale with a 50-200% size slider and free placement, makes the FFB overlay's buttons work, fixes the haptics Lo/Hi frequency sliders, and has the AI Coach describe positions from the apex instead of lap distances (AI Coach v0.248). Everything in 2.26.210 is included; supervised testing only.

Beta [2.26.210](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.210) makes the rig move as one rigid body with no diagonal frame twist, adds a live motion monitor on the Motion page, and makes corner LEDs work with Pro Micro boards (AI Coach v0.247). Everything in 2.26.209 is included; supervised testing only.

Beta [2.26.209](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.209) makes the rig lean into banking instead of cancelling it, drops the seat over crests and lifts it in compressions, maps each track's hills and banking and plays them a moment early, adds a Track feel card on the Motion page, and lets you ride along your last lap on the rig (AI Coach v0.247). Everything in 2.26.208 is included; supervised testing only.

Beta [2.26.208](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.208) makes kerb rumble hit hard on the actuators on the side that is on the kerb, gives elevation, suspension and haptics their own share of the stroke, and learns each track's banking and hills so Daytona's banking and big climbs use the travel (AI Coach v0.247). Everything in 2.26.207 is included; supervised testing only.

Beta [2.26.207](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.207) gives kerbs a hard thunk on the side and tyre that hit them, lets actuator haptics play at full strength again, puts track elevation ahead of suspension in the Omega motion tune, drives the rig's corner LEDs itself, lifts shaker kerbs above the engine, and lets Blip run without a microphone (AI Coach v0.247). Everything in 2.26.206 is included; supervised testing only.

Beta [2.26.206](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.206) runs motion tests started from the paired phone at 25% speed (enforced by the PC) and adds the full travel check to the phone, which runs only from Stopped and never leaves motion enabled. Everything in 2.26.205 is included; supervised testing only.

Beta [2.26.205](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.205) starts motion cues up to 3x sooner on every profile (the seat moves about 20 ms after the car's G on a brake stab), adds the Lebois SRT80 control box, an in-app handbrake firmware updater and phone control of every motion setting, lets new PCs drive first and sign up after, and brings AI Coach v0.246: doubled allowances, out-of-talk-time lines in every coach language, and guided "Brake now." calls on time under load. Everything in 2.26.204 is included; supervised testing only.

Beta [2.26.204](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.204) rebuilds Force Feedback around a simple page with an automatic setup check (rotation, force direction, clipping) and car-first effects: shifts are a small knock that cannot pull the wheel, ABS pumps the steering weight, and effects grey out in games that cannot drive them. Haptics outputs recover on their own and name who holds them, and Community gains a support channel. Everything in 2.26.203 is included; supervised testing only.

Beta [2.26.203](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.203) stops TrackPro from disturbing other motion software's VR motion compensation while TrackPro motion is off, lets custom games drive the motion platform (Generic Motion Telemetry v1 over UDP), and moves corner calls to iRacing's official turn numbers with Blip's ElevenLabs voices on Eleven v4 (AI Coach v0.245). Custom Spotter voices now come as three distinct takes. Everything in 2.26.202 is included; supervised testing only.

Beta [2.26.202](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.202) keeps League Night results from going missing: result saves retry until they land (even across a restart), a grid-time session no longer records your grid slot, and the server now places drivers whose result never arrived. Google profile pictures load again, and FFB Lab brings lost force back in under a second. Everything in 2.26.201 is included; supervised testing only.

Beta [2.26.201](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.201) makes custom Spotter voices usable in about 7 minutes, builds corner names only for the tracks you race with them on, and updates installed voices by themselves. It also fixes the Blip page flashing a sign-up screen and Navarra's corner numbers (AI Coach v0.244), and adds FFB Lab strength to 60 Nm with an end-stop guard. Everything in 2.26.200 is included; supervised testing only.

Beta [2.26.200](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.200) puts every Spotter Market voice in the Spotter voice menu for everyone and lets Pro 5× and Pro 20× members give Blip any of them (AI Coach v0.243). The Spotter's and Blip's radio clicks now follow their volume, and custom voices follow their description more closely. Everything in 2.26.199 is included; supervised testing only.

Beta [2.26.199](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.199) lets Blip tune your motion rig by voice on track, clear your own black flag in iRacing, and act as your endurance and oval strategist (AI Coach v0.242). The spotter now names the car to follow under caution, and a new motion Anticipation setting (off by default) starts cues from your steering, brake and throttle. Everything in 2.26.198 is included; motion needs rig acceptance; supervised testing only.

Beta [2.26.190](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.190) fixes AI Coach silences after actions and exact spoken volume levels.

Beta [2.26.189](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.189) adds AI Coach evidence, map, fuel and briefing improvements, and the in-game FFB overlay. It includes the 2.26.188 motion changes, which remain on validation hold.

Validation candidate [2.26.188](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.188) contains further motion persistence and controller-protocol corrections. **Supervised testing only; not approved for customer delivery.**

Beta [2.26.187](https://github.com/SimCoaches/TrackProV2/releases/tag/v2.26.187) is on **validation hold - do not use for customer delivery**. Reliability fixes and physical Thanos4U acceptance are pending.

### What's New in 2.26.320

- Setup Shop: upfront Driving Style selector (Safe, Balanced, Pointy, or My driving from Lap 1 with cross-session driving-style fallback), fuel and ride-height tech-compliance guardrails, high-speed gearing and aero transfer (stopping slow-track Short gear stacks on Daytona, Monza, Spa, Sebring, Bathurst, and Nordschleife), and foreign-garage, layout-name, and rear-toe file writer fixes.
- Blip (v0.297 & BLIP 0.7 Brain): one voice everywhere (same headset, level chain, and voice engine as live Blip, and "stop" silences all recorded corner feeds together), braking physics and light-tap fixes, verifiable outcome loop, next-lap optimal adjustments, Chase Session Optimal with Fresh Reset, split corner voice controls, higher telemetry upload priority, and the BLIP 0.7 model release popup.
- Haptics & Spotter: multi-amp setup up to four amps, Spatial 0% full-strength default on two-shaker kits, full-strength four-corner custom zones, channel split presets, a live headroom meter, and Spotter practice mode.
- League & Billing locks: League Night time trial shows every driver's name, and billing-locked rigs cover every monitor, keep sims closed, disable hardware outputs, and remove Ctrl+Alt+Del exit paths while locked.
- See the [changelog](CHANGELOG.md) for all changes since 2.26.315.

### What's New in 2.26.315

- Blip (v0.294): his lines are recordings every driver shares, so they start sooner and the live AI is kept for when you key up. At the Chatty level (now the default) he starts the lap guide by himself in practice, with braking, brake pressure, gear and speed before a corner you haven't got yet. One focus corner worked every lap, your lap time on short laps too, and one radio with the Spotter.
- Fix this corner at the top of Blip's page, with your costliest corner, what to change and a jump to it in Telemetry.
- Force feedback open to every driver, from the game's own steering force, with a steering weight for each game.
- A "Your rig" step at sign-up that finds your sims and hardware, and one press to bring a bass shaker setup over from another program.
- Setup Shop: wet setups, a setup tuned to your own driving, a safer version, target pace, and setups shared with friends.
- League Night Season 2, Race Pass Season 2, Teams with private chat and voice, and your saved laps on your phone.
- Fixes: clean laps save again, a frozen iRacing no longer buzzes the rig and flashes the lights, custom Blip voices no longer cut off, and the right lap time on Assetto Corsa, ACC, Le Mans Ultimate and rFactor 2.
- See the [changelog](CHANGELOG.md) for all changes since 2.26.300.

### What's New in 2.26.300

- Blip (v0.284): clearer calls that name the control, one corner at a time, quiet on your out lap, no repeats of a call you already fixed, and Blip's best lap in Telemetry to compare or race as a ghost (paid plans).
- Setup Shop: a setup for every car at every track written straight into iRacing, "Change how it handles", and setups engineered from how the car handles.
- Laps up to 30 minutes save whole, laps record with no account, and dashes show your best and optimal lap as you load in.
- Reliability: fewer freezes in races, no error screen from a full local storage, false crash reports stopped, a handle leak behind window crashes fixed.
- Motion: a dropped controller USB link is reported at once instead of freezing motion; VR motion compensation built in; custom motion game effects.
- Force feedback no longer starts twice and knocks the wheel out; real pedals stay hidden from games after a USB drop.
- Wheel light shows, wheel dashes that find their screen again, a simpler Ambient lighting page, Console mode, Arcade free play and online Assetto Corsa races.
- See the [changelog](CHANGELOG.md) for all changes since 2.26.266.

### What's New in 2.26.266

- Blip, your AI Coach: coaches against a lap you choose, calls every corner that lost time, brake-board coaching, corner targets from the nightly TrackPro Brain, and six voices.
- Motion: a big bump or crash no longer turns motion off for the session, motion follows the game (truck games and racing games each get the right profile), smoother Omega defaults.
- Force feedback no longer goes silent after iRacing loads a session.
- Haptics: Optimized and Refined mixes (opt-in), Road Texture felt on iRacing, 100% means full stroke, a Background dip slider on priority effects.
- Phone and tablet dash on any device on the same Wi-Fi, no app needed; faster, lighter ambient lighting with automatic setup; flags and spotter on wheel side lights.
- See the [changelog](CHANGELOG.md) for all changes since 2.26.216.

### What's New in 2.26.216

- Blip, your AI Coach: calls the corner you are working on live in practice ("Brake now.", "Turn in.", "Keep turning.", "Unwind.", "Accelerate."), speaks in short instant clips, coaches as many corners per lap as you set, stays quiet in qualifying and is your race engineer in a race.
- Motion: cues start sooner, kerbs and elevation felt separately, a Motion setup page with a response test, the rig's physical E-stop read by TrackPro, and a Thanos controller left alone until you press Enable (Stop releases it for other software).
- Force Feedback page rebuilt, haptics mixer and feel, corner LEDs with a Race mode, Spotter page and voice market, handbrake firmware updater, phone companion.
- Lebois SRT80 support is on the beta channel only until it has been run on a rig.
- See the [changelog](CHANGELOG.md) for all changes since 2.26.181.

### What's New in 2.26.181

- Coach PTT preserves slower transcriptions and accepts a held re-key when the previous question finishes.
- Includes recent Coach voice controls and audio improvements, the compact Haptics mixer, and warranty error-message fixes.
- See the [changelog](CHANGELOG.md) for all changes and known limitations. Headset/driving and physical hardware acceptance remain pending.

### What's New in 2.26.150

The biggest update since launch - everything from thirty beta builds, promoted after field testing:

- Home is rebuilt around your racing life: live community chat you can read and post from the dashboard, who's on track right now, League Night with one-click RSVP, your Race Pass standing with your named rival and the exact XP gap, and your coaching progress.
- League Night results are captured at the official final classification, with points scored server-side and a full audit trail.
- Chat got notifications (channel badge in the sidebar), inline YouTube players in channels and private messages, and the online bar shows every online driver.
- Reliability: lap saves and replay loads ride through momentary server congestion with automatic retries - no lap is ever lost; telemetry records a uniform 60Hz across every sim.
- Performance: post-lap onboard video work runs at idle priority so it can't steal frames from your sim at the start/finish line, and background database traffic is roughly halved.
- The AI Coach speaks with instant cached lines, knows human-reviewed track craft at fifteen circuits, and new drivers get the full coach free for 14 days.
- Assetto Corsa lap capture survives pauses and restarts; track and car names display properly everywhere.

### What's New in 2.26.120

AI Coach â€” three fixes that made the coach unusable for some drivers:

- Push-to-talk now registers every press. Wheel and controller buttons were only working on the first press of a session; after that TrackPro's own virtual pedal device masked the button and nothing reached the coach.
- You can talk to the coach again. Key-ups were being refused as "microphone unavailable" on headsets that report an idle mic as muted (Corsair VOID and similar), even when the microphone was working perfectly.
- Page navigation no longer freezes while the coach is running. Starting the coach could lock you on whatever page you were on until you restarted the app; the sidebar looked like it was ignoring clicks.

Includes the 2.26.117 fixes, which were pre-release only and never delivered by automatic update.

### What's New in 2.26.116

- Fixed third-party pedal axes being zeroed during report silence â€” a throttle held flat against its stop now holds. Silence means "unchanged", never "centered"; real disconnects are detected instantly and a frozen device is caught within seconds.
- Game-controller buttons (push-to-talk, hotkeys) are now read directly from the HID layer, eliminating a Windows-level registry-handle leak that could crash or hang long sessions.

### What's New in 2.26.114

- Fixed third-party pedals (including Fanatec ClubSport V3) disconnecting and reconnecting in a loop while idle â€” pedals that only send data when moved are no longer treated as unplugged.
- Fixed two startup crashes on PCs where TrackPro launches within a minute of Windows booting.
- Reduced background device polling and diagnostic disk writes that could interfere with pedals and controllers on USB-heavy rigs.

### What's New in 2.26.113

- Fixed third-party pedals (including Fanatec ClubSport V3) dropping out mid-corner: device detection is now push-based, eliminating the background device scans that could starve pedal reads on USB-heavy rigs. Hot-plug detection is faster than before.

### What's New in 2.26.112

- Freeze reports now identify exactly what blocked the app, so any remaining freeze can be diagnosed from a single occurrence.
- Includes all 2.26.111 fixes below.

### What's New in 2.26.111

- Fixed multi-second freezes and stalled navigation while the AI Coach was speaking or starting, and reduced background work for drivers using the free spotter or plain telemetry.
- Fixed disabled overlays continuing to process live telemetry invisibly.
- Fixed VR mirroring resource leaks, including frozen overlay frames left in the headset after closing TrackPro.
- Fixed clean app closes being misreported as crashes in reliability monitoring.
- Paint Studio is now in early access behind an access code.

## What TrackPro Does

- Sets up and calibrates supported Sim Coaches hardware.
- Shows live device status for pedals, motion, receiver search, and sim connection.
- Records and reviews laps with telemetry and onboard video.
- Displays speed, throttle, brake, clutch, steering, gear, lap data, and track maps.
- Helps drivers compare sessions and spot areas to improve.
- Keeps customer releases in one signed, updateable Windows installer.

## Requirements

- Windows 10 or Windows 11.
- A supported sim and supported Sim Coaches hardware for live hardware features.
- Internet access for sign-in, cloud sync, downloads, and updates.

Some setup and review screens can open without an active connection, but account, cloud, release, and online comparison features require internet access.

## Release Notes

Customer-facing changes are listed in [CHANGELOG.md](./CHANGELOG.md). Installer files are published as GitHub Release assets rather than committed to this repository.

## About This Repository

This repository hosts TrackPro V2 download information, the customer changelog, and signed release assets.
