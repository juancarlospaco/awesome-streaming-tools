# Awesome Streaming Tools

![](https://img.shields.io/github/stars/juancarlospaco/obs-starter-kit?style=for-the-badge)
![](https://img.shields.io/github/last-commit/juancarlospaco/obs-starter-kit?style=for-the-badge)
![](https://img.shields.io/liberapay/patrons/juancarlospaco?style=for-the-badge)

Visually attractive eye candy and useful tools that you can show off on your stream, install the ones you see fit...


# Table Of Contents

| | | | |
|:--------:|:--------:|:--------:|:--------:|
| [OBS Plugins](#obs-plugins) | [Overlays](#overlays) | [Desktop Apps](#desktop-apps) | [Web Based Tools](#web-based-tools) |
| [Mobile Apps](#mobile-apps) | [Twitch Extensions](#twitch-extensions) | [Stream Animator](#stream-animator) | [Livestreaming Glossary](#livestreaming-slang-twitch-glossary)         |


# OBS Plugins

- `obs-multi-rtmp` https://github.com/sorayuki/obs-multi-rtmp (Alternative is to use [
](#ReStream) )
- `obs-linuxbrowser` https://github.com/bazukas/obs-linuxbrowser
- `obs-input-overlay` https://github.com/univrsal/input-overlay
- `obs-plugin-spectralizer` https://github.com/univrsal/spectralizer
- `closed-captioning-obs-plugin` https://github.com/ratwithacompiler/OBS-captions-plugin#closed-captioning-obs-plugin
- OBS Move Transitions https://github.com/exeldro/obs-move-transition
- OBS Background removal https://github.com/royshil/obs-backgroundremoval#introduction
- Kori https://github.com/askq-git/kori — Open-source Windows beta plugin for smooth, focus-point and whole-scene zoom animations in OBS Studio.
- Meta G Link Direct https://github.com/RandyNorthrup/meta-g-link-direct — Open-source Windows beta plugin that adds Ray-Ban Meta (Gen 2) glasses as a live first-person camera source in OBS Studio, over a Wi-Fi network the glasses host (no phone app).
- OBS IRL Control https://github.com/gleem-gg/obs-irl-control — Open-source (GPL-2.0) Linux plugin that switches to your offline scene when an IRL stream drops or its RTT gets too high, and back when it recovers. Runs inside OBS, no obs-websocket or Node.js needed.
- Loudness Balance Monitor https://github.com/AllegroMoltoV/obs-loudness-balance-monitor — Open-source (GPL-2.0) OBS Studio dock that rates voice-to-BGM loudness balance, mix level, and clipping risk as green, yellow, or red, and can record the final mix for playback. Windows release; macOS and Linux build from source.
- AI Assistant for OBS Studio https://github.com/AllegroMoltoV/ai-assistant-for-obs — Open-source (GPL-2.0) OBS Studio dock where an AI assistant reads OBS state, scenes, and logs to troubleshoot stream problems, and applies OBS setting changes only after you approve them. Uses your own OpenAI API key. Windows only.
- StreamoScope https://github.com/tjnk24/streamoscope — Open-source (MIT) OBS Studio dock that shows live stats for every running stream output side by side, whether OBS itself, obs-multi-rtmp or another plugin started it: bitrate with a two-minute graph, dropped frames, network congestion, uptime and status, plus FPS, encoder and render lag and, on Windows, GPU load. Windows installer with background updates signed with minisign.
- PPTBridge SK https://github.com/srdjankotarlic/pptbridge-sk-obs — OBS Studio plugin that adds two sources for presentations: a clean Slide source for program or projector, and a Presenter source with the current and next slide, timer and notes for a confidence monitor. PDFs render without PowerPoint; live .pptx with animations and video works with desktop PowerPoint. Control it from OBS hotkeys, a clicker, Bitfocus Companion or OSC. OBS 30+, Windows x64 and Apple Silicon Mac. Source is public; official installers cost $2 once.
- VocalStack for OBS https://vocalstack.com/obs-studio-transcription-plugin/ — Open-source (GPL-2.0) OBS Studio plugin for live captions: draws captions into your scene, sends closed captions to the CC button on YouTube and Twitch, saves .srt subtitles beside recordings, and gives viewers a link or QR code to read the captions translated into up to 10 languages. Speech is transcribed by the VocalStack cloud service, paid per transcribed second, with $5 of free credit on sign-up and no card. Windows, macOS and Linux, OBS 31+. Source: https://github.com/vocalstack/obs-plugin
- Lumetric Corrector https://github.com/The-Geek-Freaks/lumetric_corrector — Open-source (GPL-3.0) Lua script that adds a color correction and grading filter to OBS Studio, with presets, 3D LUT loading and LUT export. One file, added under Tools → Scripts; Windows, Linux and macOS. Built with an AI coding assistant (Claude); see the README.
- Lenscorrector Professional https://github.com/The-Geek-Freaks/Lenscorrector-Professional — Open-source (GPL-3.0) Lua script that adds a lens distortion correction filter to OBS Studio, with focal length presets, alignment grids, split-screen comparison and camera profiles. One file, added under Tools → Scripts; Windows, Linux and macOS. Built with an AI coding assistant (Claude); see the README.
- Vignetter https://github.com/The-Geek-Freaks/Vignetter — Open-source (GPL-3.0) Lua script that adds a vignette filter to OBS Studio, with four shapes, colour blend modes and 16 presets. One file, added under Tools → Scripts; Windows, Linux and macOS. Built with an AI coding assistant (Claude); see the README.
- Auto-Fullscreener https://github.com/The-Geek-Freaks/Auto-Fullscreener — Open-source (GPL-3.0) Python script for OBS Studio that opens a fullscreen projector on the display you choose: when OBS starts, with a hotkey or with a button. One file, added under Tools → Scripts; tested on Windows and Linux. Built with an AI coding assistant (Claude); see the README.

**Plugin Install:**

- Linux: Plugins should be installed to `~/.config/obs-studio/plugins/`
- Windows: `C:\Program Files\OBS-Studio\obs-plugins\64bit\`
- Plugins are `*.so` files on Linux and Mac, and `*.dll` on Windows.


# Overlays

- [RemoveBackgroundFromVideo](https://removebackgroundfromvideo.org/change-video-background): Free online AI video background remover and replacer with alpha transparency, no green screen required.
- [Lower Thirds Skills](https://github.com/iart-ai/lower-thirds-skills): Free, open-source (MIT) agent skill that has your AI coding agent design animated lower thirds and name cards from one sentence, exported with a real transparent background as WebM (VP9 alpha) for an OBS Media Source, or kept as an HTML Browser Source so you can change names without re-rendering.
![](streamelements.png)

[Streamelements](https://streamelements.com) is a Free service that provides Overlays,
Alerts, Monetization, Merchandasing Store, Chat Bots, Spam Filters, Stats, Chat Commands,
Media Requests (viewers can musicalize the stream via Youtube links), Stats and more for streamers.

All the Overlays are provided via 1 URL link that you use on your OBS Studio "Browser Source" (`obs-linuxbrowser`).
Overlays has an online web visual editor with a lot of free themes to use and remix.

Overlays and Alerts are important because is the only *visual* way to know when someone is giving you money,
like Donations, Bits, Cheers, etc and also important events like Raids with lots of new viewers.

## TalkAStranger Stream Overlays

[TalkAStranger Stream Overlays](https://github.com/umairkhan2582/talkastranger-stream-overlays) is an open-source suite of HTML5/CSS3 browser sources for OBS Studio and Streamlabs across 10 categories (Tactical FPS, 8-Bit Retro Arcade, Esports, Frosted Glass, Lofi, Podcasts, Synthwave, Crypto, IRL, and Speedrunning). It provides 30 animated 1080p scenes (In-Game HUD, Starting Soon, and Intermission), Web Audio synthesized alert chimes, an offline HTML personalizer for channel handles and colors, and a free open-source community edition alongside $10 commercial 3-scene theme packs.

## NeonStreamLab

[NeonStreamLab](https://neonstreamlab.com/free) offers free themed stream overlay packs for OBS Studio, Streamlabs and StreamElements. Packs include animated starting, BRB and ending screens, webcam frames, chat overlays, alerts and matching panels for Twitch, YouTube, Kick and VTubers.

## Fikir Overlay

[Fikir Overlay](https://github.com/EEspinoso/fikir-overlay) is a free open source Node.js overlay that lets viewers submit ideas via chat commands (`/idea`, `/fikir`, and 30+ language triggers) on YouTube, Twitch and Kick. Accepted ideas appear as draggable post-it notes on the OBS overlay. Includes a streamer control panel, stats dashboard, multi-language UI (10 languages), rate limiting, profanity filter, and SQLite storage.

## All-Chat

[All-Chat](https://allch.at) is an open-source multi-platform chat overlay that merges Twitch, YouTube, Kick, TikTok, and Discord into a single OBS browser source via a URL.

It renders 7TV, BTTV, and FFZ emotes natively and syncs moderation deletions across platforms so removed messages disappear from the overlay too. Available as a hosted service or self-hostable via Docker (AGPL 3.0, source at https://github.com/caesarakalaeii/all-chat).

## CodingFreaks Overlays

[CodingFreaks Overlays](https://twitch-overlays.coding-freaks.com/en/overlays/) is a collection of chat-driven overlays for OBS. Downloads are self-contained HTML files that run locally in your Browser Source, with no cloud service and no account. Viewer points, if you use them, can go through StreamElements, Firebot or Streamer.bot.

## PixelyChat

[PixelyChat](https://pixelychat.com) is a free desktop app that merges Twitch, YouTube, TikTok, and Kick chat into one
unified feed you can pipe into OBS/Streamlabs as a live overlay or dock, with built-in neural
text-to-speech, real-time chat translation, alerts overlays and moderation/bot tools.

## Ambiant Pixel

[Ambiant Pixel](https://ambiantpixel-lab.github.io/obs-stream-background-pixel-art/) makes animated pixel art scenes for OBS Studio and Streamlabs: Starting Soon, Be Right Back, Ending and Just Chatting with a webcam frame, as video loops and as an HTML Browser Source that keeps running live with your own title. The stream packs are paid ($8 per theme); the [free Jungle wallpaper](https://ambiantpixel.itch.io/jungle-free) is a single HTML file that also works as a Browser Source background.

## FWG Studio Gridline

[FWG Studio Gridline](https://forgeworldgaming.itch.io/gridline-animated-obs) is a downloadable OBS overlay pack with an offline HTML personalizer for four animated 1920 × 1080 local Browser Source scenes (Starting Soon, Be Right Back, Ending and Offline), plus webcam frames, channel panels and editable SVGs. The separately licensed commercial pack has a regular one-time price of US$15 on itch.io, and the [US$13/month Gumroad membership](https://fwgworld.gumroad.com/l/gridline-obs-membership) covers channel use and downloads during the paid period. A [free sample](https://forgeworldgaming.itch.io/gridline-free-stream-sample) provides two static PNGs, a Starting Soon screen and an About panel. The abstract backgrounds are AI-assisted.

## GGCombat Esports Overlay

[GGCombat Esports Overlay](https://ggcombat.com/en/widgets) is a free 800x140 browser source for casters and watch-party streams of pro League of Legends, Dota 2, Mobile Legends and Arena of Valor matches.
Paste a match link into the generator, add the overlay URL as an OBS Browser Source (800 x 140), and it shows both teams, the live score (or Bo1/Bo3/Bo5 before the start) and an Elo-based win-chance bar, reloading every 30 seconds. No account, five languages. The panel carries a small "ggcombat.com" credit line.

## Tramevia Dock

[Tramevia Dock](https://github.com/Tramevia/Tramevia-Dock) is a free, open-source (AGPL-3.0) set of OBS docks and overlays for streamers who go live on Twitch, Kick, YouTube and TikTok at the same time.
The docks give you one chat for every platform (reply or send to several channels at once), one event feed, the community list and the stream title and category for every channel at once. The overlays are browser sources: chat, featured message, alerts with ten animated styles and a live viewer counter. It runs on your own PC (Windows, macOS, Linux) or in one click on Railway, and your logins stay on your own server.

## Fut Overlay

[Fut Overlay](https://futoverlay.com) is a browser-source football overlay for OBS Studio with live scoreboards, lineups, stats and match events. Pick a theme, paste one URL into OBS, and the screen updates in real time during the match, with no manual edits. Works for live streams and recordings on Twitch, YouTube and Kick, with themes in Portuguese, English and Spanish. A free trial is available to test it before subscribing.

## Basketball Score Review Rehearsal

[Basketball Score Review Rehearsal](https://github.com/JacobiusMakes/parlayapi-obs-overlay/blob/main/SCORE-REVIEW.md) is an offline OBS browser source for practicing an on-air scoring correction. Click through a fictional fourth-quarter basket, hold the score during review, then change the original two-point call to a three. The transparent graphic fits landscape and portrait scenes. A printable cue sheet lets a second operator call each change. [Try the five cues in your browser](https://jacobiusmakes.github.io/parlayapi-notebooks/broadcast-rehearsal/#call-a-shot-under-review).

## Layrs

[Layrs](https://layrs.tv) is a free hosted overlay editor for Twitch and Kick that streamers build together with their mods, live in the browser.
It has chat with 7TV, BTTV and FFZ emotes and 7TV paints, alerts, goals, a subathon timer and polls built in, imports StreamElements overlays, and goes into OBS as one Browser Source URL. No ads or watermarks on stream.

## chatlogs.de Overlays

[chatlogs.de](https://chatlogs.de/en/?ref=awesome) offers five free browser source overlays for Twitch, set up in the browser and added to OBS Studio or Streamlabs as one URL. Nothing to install, no ads, in English and German.

- [Subathon timer](https://chatlogs.de/en/timer?ref=awesome): subs, gift subs, Bits, raids and follows add time on their own, with happy hour, a time cap and goals. The server keeps the time, so an OBS crash or a scene switch loses nothing. Mods run it from a phone web app.
- [Prize wheel](https://chatlogs.de/en/wheel?ref=awesome): viewers spin it with a channel points reward. Up to ten wheels with up to 100 fields each, 17 designs, and an optional result announcement in chat via Streamer.bot.
- [Chat overlay](https://chatlogs.de/en/chatbox?ref=awesome): live chat with Twitch, 7TV, BTTV and FFZ emotes, badges, subs and raids in 15 customisable designs. Messages deleted by mods disappear at once.
- [Clip overlay](https://chatlogs.de/en/clips?ref=awesome): random clips from the channel's whole clip library without repeats, with a lower third in 17 designs.
- [Chat stats](https://chatlogs.de/en/chatstats?ref=awesome): top chatters, favourite emotes, busiest hours and today's chat as animated tiles.

The clip overlay and the wheel work for any Twitch channel. The timer, chat overlay and stats need the channel in the chatlogs.de chat archive, where streamers can add their own channel after signing in with Twitch.

## OverlayCast

[OverlayCast](https://overlaycast.com) is a web app for building OBS browser-source overlays: live chat and chat bars, donate alerts, goal bars, timers, polls and chat-driven community widgets. Customise a widget in the browser, paste its single URL into OBS, and later edits update the running overlay without touching OBS. Reads YouTube, Twitch and Kick chat (TikTok LIVE through TikFinity) and Streamlabs donations. Eight widgets are free with a watermark; the rest need Pro, with a 30-day free trial.

## send21 Stream Tips

[send21 Stream Tips](https://github.com/send21io/send21-stream-tips) is a free, open-source (MIT) tip-alert overlay for OBS, built on send21: crypto pay links and API for people and AI agents. Viewers tip from their phone, and the Browser Source plays the alert once, only after the payment is confirmed; self-hosted, with a goal bar, moderation queue and test alerts, and tips go straight to the streamer's own wallet.

## Crypto Jar

[Crypto Jar](https://github.com/kraiwen23/crypto-jar) is a free, open-source (MIT) crypto donation page and OBS goal widget with no account and no custody. Enter a title, a goal and your USDT (TRC20 / TON), TON or Bitcoin addresses to get a shareable jar page (progress bar, QR codes, latest donations) and a Browser Source goal bar (600×160) that shows an alert on each new donation. Totals are read from public block explorers, all jar data lives in the URL, and donations go wallet-to-wallet with no platform fee. [Web app](https://kripto-banka.pages.dev/en/) in English, Ukrainian and Russian.

## Nano Stream Tip

[Nano Stream Tip](https://github.com/jnki/nano-stream-tip) is a small self-hosted Node.js server that lets viewers tip a Twitch or YouTube streamer in Nano (XNO), a feeless cryptocurrency. The tip page creates an invoice through [NanoPay.me](https://nanopay.me), and once the payment's webhook arrives the server triggers a [Streamer.bot](https://streamer.bot) action that shows the alert (name, amount in XNO and USD, message) on stream. Tips go to the streamer's own Nano address set in the `.env` file.

## Oxygen Donuts

[Oxygen Donuts](https://oxygendonuts.com/en) is a hosted donation page with a full set of OBS Browser Sources for Twitch, Kick and YouTube streamers: alerts, text-to-speech, meme donations and a donation goal, plus a `!donate` chat bot for Twitch and Kick, with nothing to host yourself. Viewers pay in crypto: USDT, USDC, BNB or ETH on BNB Chain and Base, USDT on TRON, or USDT and TON through @CryptoBot in Telegram. They need no wallet of their own and can pay by QR from an exchange app; there is no card payment. On BNB Chain and Base the money goes to the streamer's own wallet in the same transaction through a public smart contract.
The overlays carry no ads and no watermark. Sign-up is free; each donation pays a 2% fee (5% on TRON and @CryptoBot), and an optional Oxygen Plus pass (4.99 USD for 30 days, no auto-renewal) adds 62 alert themes. Closed source, in English, Ukrainian and Russian.

## CrossChat

[CrossChat](https://github.com/RandyNorthrup/crosschat-obs) is a free, open source (MIT) companion for OBS Studio when you stream to several platforms at once. It reads Twitch, YouTube, Kick, X, TikTok, Facebook, Instagram and Rumble chat into one window, lets you answer everyone with one message (or one person on their own platform), and moderates Twitch, YouTube, Kick and Rumble (and deletes Facebook comments).
Its chat, featured message, viewer counter and alert widgets are OBS Browser Sources with a theme editor. It runs on your own PC (Windows, macOS, Linux) with no account, server or telemetry.

## ControllerOverlay

[ControllerOverlay](https://controlleroverlay.com) shows your PS5, PS4 or Xbox controller on stream: every button, trigger and stick lights up as you press it. It is one Browser Source link at 800x600 with a transparent background, and the link stays the same when you change the design.
The stock pads are free with an account and show the site's name under the pad; a one-time $14.99 removes it and adds 39 skins. It also has a free [gamepad tester](https://controlleroverlay.com/gamepad-tester) (buttons, stick drift, vibration) that needs no account.

## Padcraft

[Padcraft](https://padcraft.shop) shows your PS5, PS4 or Xbox controller on stream as an OBS Browser Source with a transparent background, and follows every button, trigger and stick.
Three realistic controllers are free with an account. A browser editor lets you change the shell and button colors, add text and place your own images; designs are paid once per overlay link, from $9.99. The [gamepad tester](https://padcraft.shop/gamepad-tester) is free.

## Neon Stream Overlay

[Neon Stream Overlay](https://github.com/berkantshn/neon-stream-overlay) is a free, open-source (MIT) neon chat box for an OBS Browser Source. For Twitch it reads public chat directly, with no backend, account or login; Kick chat is optional and runs through Kick's official webhooks and a small bridge you deploy to your own free Cloudflare account.
A [setup page](https://berkantshn.github.io/neon-stream-overlay/) builds the link: five themes, custom colours, particle bursts on `!hype` or your own keywords, mod-only controls and a demo mode, and messages that mods delete on Twitch disappear from the overlay too. There is no watermark; an optional small credit line is off unless you turn it on.

## TokElements

[TokElements](https://tokelements.com/tiktok-overlay) is a web app for TikTok LIVE overlays in OBS Studio and TikTok LIVE Studio. Pick gift alerts, goals, leaderboards, chat widgets or games viewers join with TikTok chat commands. Add the overlay URL as an OBS Browser Source or as a Link source in TikTok LIVE Studio. Free widgets are available with an account.

## Wheel of Item

[Wheel of Item](https://wheelofitem.com) is a web app with a spin wheel, a gachapon capsule machine, a tarot draw and a claw machine that each run as an OBS Browser Source. Type your own list, style it in the browser and spin from the page. On the paid Pro plan a viewer's tip (Streamlabs, StreamElements, Ko-fi, YouTube Super Chat, TikTok gifts through TikFinity) or a Twitch Channel Points redeem plays it live on stream, with text-to-speech reading the name and an optional VTube Studio hotkey.
The games themselves are free with no account, and Pro has a free trial. A free Discord bot (`/gacha`, `/claw`, `/tarot`) comes from the same project.

## Overtok

[Overtok](https://overtok.live) is a web app for TikTok LIVE overlays in OBS Studio and TikTok LIVE Studio: gift alerts, gift goals, top gifters, battle effects, chat games, text-to-speech and chat overlays, plus a link-in-bio page and stats from past LIVEs. A scene is one URL you add as an OBS Browser Source or a LIVE Studio Link source.
It is paid, with a 7-day free trial and no card needed. Its free tools, like the [TikTok coins calculator](https://overtok.live/tiktok-coins-calculator) and the [OBS settings guide for TikTok LIVE](https://overtok.live/tiktok-live-obs-settings), need no account.

## Overlay Folio

[Overlay Folio](https://overlay-folio.com) is a browser-based generator for personalized stream overlays for OBS Studio, Streamlabs, Twitch, YouTube and Kick.
Choose from 25 themes and personalize matching Starting Soon, Be Right Back, Stream Ending screens and webcam frames with your channel name.
Three themes are completely free, with no registration or watermarks. Each theme includes three color variants and four resolution tiers. Optional premium themes are available as one-time purchases.

## DankMachine Stream Tools

[DankMachine](https://dankmachine.com) is a free meme soundboard with three OBS Browser Sources built on it: a [countdown timer](https://dankmachine.com/timer/) that ends with a meme sound (vine boom, airhorn, bruh or any other) and has a transparent background, a [Be Right Back and Starting Soon screen](https://dankmachine.com/brb/) with a dancing pixel frog, your own text and a random meme sound every few seconds, and a [Sound Room overlay](https://dankmachine.com/obs/) that pops up and plays every sound your viewers press in a live room. Free, no account, no watermark.

## CommunityGames

[CommunityGames](https://www.communitygames.io) runs games a stream's chat plays together: a 3D marble race, a duck race, Plinko, Bingo, a name wheel, Tug of War and trivia brackets. Viewers join by typing one word in Twitch, Kick or YouTube chat, and one lobby takes all three at once, up to 500 players a round. You start a round from a web dashboard and it plays in one OBS Browser Source, with your own logo and colours and no watermark. Every winner card carries a round code and a verify ID that anyone can check on the site after the stream, so it also works for giveaways. Paid, $9 a month, closed source.

## Modly

[Modly](https://modly.tv/overlays) lets a Twitch or Kick streamer and their moderators edit the same overlay live from their browsers. The streamer adds one Browser Source in OBS and [invites a mod](https://modly.tv/tutorials/let-mods-edit-overlay).

A mod can [prepare a meme or video just outside the frame](https://modly.tv/tutorials/preload-zone). OBS loads it in the background, so the mod can drag it on screen when the joke lands. During a game, a mod can draw an arrow to point out a play or type `!death` in Twitch or Kick chat to update an on-screen death counter.

The streamer chooses what each teammate can edit. The free plan includes one overlay and one moderator.

## Fair Spinner Wheel

[Fair Spinner Wheel](https://fairspinnerwheel.com/obs-spinner-wheel/) is a free spinner wheel that runs as an OBS or Streamlabs Browser Source with a see-through background. Type your options, copy the overlay link and spin it live by clicking the wheel or pressing the space bar. For giveaways, its [fair draw](https://fairspinnerwheel.com/fair-draw/) seals the entry list before a public drand randomness round and gives a certificate link that viewers can re-check after the stream. Free, no account.

## Nexus Control Center

[Nexus Control Center](https://monsonfab.com/nexus/) is a free, MIT-licensed simulated sci-fi control-center dashboard in a single HTML file: animated resource charts, eight agent cards, a node grid, an event log and a terminal that reacts to typed commands (status, run diagnostics, boost load, scale up). All data is random and simulated, and it makes no network requests. Use it as an OBS Browser source (Local file or URL) and right-click Interact to type live. Source and Mac app: [GitHub](https://github.com/monsonfab/nexus-control-center).

## Pixel Stream Starter

[Pixel Stream Starter](https://github.com/DLAte-1201/free-pixel-ui-godot-rpgmaker/blob/main/STREAM.md) includes a free 1920 × 1080 pixel art starting screen for OBS Studio. Add the English or Japanese PNG as an Image source, or put a Text source over the blank version for your own title. The ZIP also includes a transparent 16:9 webcam frame and two dragon reactions sized for Twitch and Discord. No account or credit required.

## aq studio

[aq studio](https://aq.chat/) turns plain-English prompts or reference images into custom stream overlays, animated alerts and chat widgets. Add a scene to OBS, Streamlabs or Meld as a browser source. Design changes appear without replacing the link. The free plan includes 300 AI credits per month and two weeks of live use. After that, live use starts at $15/month.

## Bonkstorm Lite

[Bonkstorm Lite](https://iviani.itch.io/bonkstorm-lite) is a free Windows companion for OBS Studio that lets chat trigger animated props over an avatar or stream scene. Try the [free browser demo](https://iviani.itch.io/bonkstorm-web-demo) with simulated chat before connecting a live channel. An optional paid Pro edition is available. AI-assisted development. (Disclosure: submitted on behalf of the Bonkstorm creator.)

# Fiver Twitch Store

Anything you need for a few dollars

- https://www.fiverr.com/stores/twitch
- https://www.fiverr.com/categories/programming-tech/development-for-streamers


# Desktop Apps

## StreamKit

[StreamKit](https://github.com/saftman/streamkit) is a free, open-source (MIT) local dashboard and setup helper for OBS Studio and a MediaMTX relay. It generates a loopback MediaMTX configuration for RTMP/SRT ingest, checks OBS over obs-websocket 5, shows measured relay bitrate, and exports standalone BRB and offline HTML overlays for an OBS Browser Source. Standalone builds exist for Windows, Linux and macOS, but only the Windows loopback flow and overlay preview are verified so far; the current release is alpha (v0.3.0-alpha). No account, cloud service or telemetry; stream keys stay local and masked.

## vMix

[vMix](https://www.vmix.com/) is live video production and streaming software for Windows with multi-camera mixing, titles, and recording.

## Meld Studio

[Meld Studio](https://meldstudio.co/) is a free live streaming and recording app for macOS and Windows, with a modern interface, multistreaming to Twitch, YouTube and other platforms, and vertical streaming for TikTok and YouTube Shorts.

## NerdyTeK Music

[NerdyTeK Music](https://github.com/NerdyTeK/NerdyTeK-Music) is a free Windows app for streamers who play music on stream. A small now-playing bar sits on top of your game, so when chat asks "what song is this?" you can see it right away, and you can skip a song or turn the music down without alt-tabbing out of the game. It works with Apple Music, Spotify and other players that show up in Windows' media controls, plus VLC, and it has a full-screen visualizer that moves with the music. Windows 10/11, no installer, no account; the only internet call is an optional album-cover lookup that can be switched off. Made with AI help.

[![](https://raw.githubusercontent.com/NerdyTeK/NerdyTeK-Music/main/docs/img/bars.png)](https://github.com/NerdyTeK/NerdyTeK-Music)


## NerdyTeK GoXLR

[NerdyTeK GoXLR](https://github.com/NerdyTeK/NerdyTeK-GoXLR) is a free control panel (beta) for streamers with a TC-Helicon GoXLR or GoXLR Mini. Your four faders and your mic mute sit in a small bar on top of your game, so you can fix your stream mix (game too loud, music too quiet, mute your mic) mid-match without leaving the game. The full window has the mixer, routing, mic, effects, lights, sampler and scenes. It is built on the open-source [GoXLR Utility](https://github.com/GoXLR-on-Linux/goxlr-utility) and opens in Preview, so it changes nothing on the device until you switch Live on. Unofficial, not affiliated with TC-Helicon. Made with AI help.

[![](https://raw.githubusercontent.com/NerdyTeK/NerdyTeK-GoXLR/main/docs/img/mixer.png)](https://github.com/NerdyTeK/NerdyTeK-GoXLR)


## NerdyTeK Audio

[NerdyTeK Audio](https://github.com/NerdyTeK/NerdyTeK-Audio) is a free volume mixer (beta) for streamers without a GoXLR, and it works with any sound hardware. Your main volume, your mic and each app's volume (game, music, Discord, browser) sit in a small bar on top of your game, so you can balance what you and your viewers hear without opening Windows settings mid-stream. It saves every volume when it starts and has one button to put them all back. Pairs with NerdyTeK Music: the bars snap together and move as one. Made with AI help.

[![](https://raw.githubusercontent.com/NerdyTeK/NerdyTeK-Audio/main/docs/img/mixer.png)](https://github.com/NerdyTeK/NerdyTeK-Audio)


## CamSwitch

[CamSwitch](https://camswitch.app/) is a Mac app for multicamera live production and recording. Build scenes with cameras, screen sharing, graphics and media, switch angles live, and stream to RTMP or RTMPS destinations. It can save separate camera recordings and publish a virtual camera to compatible apps. Apple silicon, macOS 26 or later. Paid, closed source, with a seven-day trial.

## Corneta

[Corneta](https://www.corneta.live) is a free, [open-source](https://github.com/pitroldev/corneta) (MIT) Windows app that sends one OBS feed to Twitch, YouTube, Kick and custom RTMP destinations from your own PC. It combines streamer chat, optional local recording and stream reports with chat replay. Straight up mode passes video through without re-encoding; each destination uses your upload bandwidth. Built by Petro Cardoso (pitroldev) with AI assistance.

## InstantClone

[InstantClone](https://s1moscs.dev/instantclone) is a free, [open source](https://github.com/Soulhackzlol/InstantClone) (GPL-3.0) stream delay for OBS on Windows and Linux. It runs on your own computer between OBS and Twitch, YouTube or Kick, so you can add, change or drop the delay while you are live, without ending the stream: add one to stop stream snipers during a match, then cut back to real time after it. It works with Twitch's Enhanced Broadcasting and can send one stream to several platforms at once.

## Link

[Link](https://linkturbo.app) is a free, [open source](https://github.com/shushu-eco/link) (GPL-3.0) way from a live stream to a clip that runs on your own computer: nothing is uploaded and there is no account. **Link Lite Recorder** is an extension for Chrome, Edge and Brave that records the Kick or Twitch stream in your tab as one mp4, lets you mark highlights with a hotkey (or by itself when chat speeds up), keeps a rewind so you can save a moment after it happened, and hands the marks to your editor as a list or as markers for DaVinci Resolve. **Link TURBO** is the Windows program: it records up to 3 streams at once, ranks up to 30 moments per recording from loudness, movement and chat speed, and makes 9:16 clips with a hook and captions timed to the voice; Link Night records for the hours you choose while you sleep.
Built with AI assistance (Claude Code).

## VanishCam

[VanishCam](https://virtualriotc.github.io/Vanish-cam/) is a free, [open-source](https://github.com/Virtualriotc/Vanish-cam) (MIT) offline virtual camera for macOS and Windows that dissolves you into a 3D cloud of smoke on a peace sign, namaste, or wave gesture and leaves your empty room behind. Works in OBS, Zoom, Teams, and Google Meet with local on-device tracking and zero cloud upload.

## Vidora

[Vidora](https://getvidora.com) is a Chrome extension that saves the video playing in a tab as one file with picture and sound, including HLS (.m3u8) and DASH streams, and records live HLS streams until you press Stop. Streamers can use it to keep a copy of a public Twitch VOD or clip before it is deleted (subscriber-only VODs are not supported). Free during launch, closed source; bug reports and site requests go to the [community repo](https://github.com/romainGouraud/vidora).

## ClipKeeper

[ClipKeeper](https://github.com/Alukkart/ClipKeeper) is a free, open source (MIT) tray companion for OBS on Windows 10/11 for people who clip with the replay buffer. It watches OBS through obs-websocket and fixes what silently breaks a recording — a source losing its audio device after a driver update, a crashed replay buffer, audio that never reaches OBS, a black capture — and checks every saved clip. It also sorts clips into a library by game, with a trim editor and one-click export for Discord.
Built with AI assistance (Claude Code).

## Onion Board

[Onion Board](https://onionalien.com/onionboard/) is a free soundboard for Windows 10/11. Sounds go straight through the mic you already use, with no virtual cable, so people in Discord or in a game's voice chat hear them, and the hotkeys work while you're in a fullscreen game. It also has an on-screen overlay, a live voice changer, text-to-speech, a separate output for OBS so the stream hears the sounds too, and screen triggers that play a sound when something appears on screen, like a "YOU DIED" banner.
The [source is on GitHub](https://github.com/Onion-Alien/onion-board) under the GPL-3.0 license (open source). Built with AI assistance (Claude Code).

## BubbleFacts

[BubbleFacts](https://bubblefacts.frolic.org) is a free, [open source](https://github.com/frolicchris/bubblefacts) desktop app for musicians and DJs who stream.
It follows the song you're playing through StreamerSongList, StreamElements, Nightbot's desktop app, Streamling, or any app that writes a now playing file, and pops up short fact bubbles about it in OBS, written on your own computer from Wikipedia, Wikidata and MusicBrainz, plus any facts you add yourself.
For Mac, Windows and Linux. Built with AI assistance (Claude Code).

## ChatPiP

[ChatPiP](https://chromewebstore.google.com/detail/chatpip/afnglohgkkpmbeggclalkohkdjbfadai) is a desktop Chrome extension that keeps Twitch or YouTube video and live chat together in a floating window. Chat can sit beside, below or over the video, and multiple streams can keep their own chats. Includes a seven-day trial followed by a paid license.

## Composi Chat

[Composi Chat](https://chromewebstore.google.com/detail/composi-chat/mbbcmagdpiccgebggnkhpiledgodffbh) is a free Chrome and [Firefox](https://addons.mozilla.org/firefox/addon/composi-chat/) extension that merges Twitch, Kick and TikTok live chat into one browser side panel, with 7TV, BTTV and FFZ emotes, first-timer tags and a combined viewer count. It is read-only and needs no account and no OBS setup.

## Twitch Alternate Player

[Twitch Alternate Player](https://github.com/Allrounder687/Twitch-Alternate-Player) is a free, MIT-licensed Chrome/Edge extension for Twitch viewers with a grid of up to four streams, keyboard audio focus, customizable chat with 7TV/BTTV/FFZ emotes, and per-channel settings. Install it manually from the [GitHub release](https://github.com/Allrounder687/Twitch-Alternate-Player/releases/latest).

## BetterTTV

![](betterttv.png)

[BetterTTV](https://betterttv.com/emotes/top) is an [open source web browser extension](https://github.com/night/BetterTTV)
that adds extra features to Twitch stream chats like animated emotes and more, is very popular on streams,
if you dont understand why a lot of people on your chat types `monkaS` is probably that you need this browser extension,
you can also add you own customized animated emotes for your chat, also supports not-animated emotes, its free $0 cost.


## StreamPulse

[StreamPulse](https://streampulse.fr) is a free, [open source browser extension](https://github.com/AlexisAMZ/streampulse-extension) for Chrome, Firefox and Edge that shows which Twitch and Kick streamers you follow are live, sends desktop alerts when they go live, and claims channel points and Drops automatically while you watch. It needs no account and no Twitch login, and works alongside BetterTTV, 7TV and FrankerFaceZ.


## Boltis

[Boltis](https://boltis.app) is a free Windows app that clips your Twitch stream with one hotkey, saving the last 60 seconds via Twitch's official clip API with no FPS impact. It has a built-in editor to crop clips to vertical, add captions, cuts and GIF/text/image overlays, and export for TikTok and Shorts. You pick the moment live rather than letting AI guess it. Exported clips have no watermark.

[![](https://boltis.app/images/edit-and-export.png)](https://boltis.app)


## Clips Kitty

[Clips Kitty](https://colingpt9.github.io/clips-studio/) is a free, [open source](https://github.com/ColinGPT9/clips-studio) Windows app that turns a Twitch, YouTube or Kick VOD into ready-to-post vertical clips without uploading the footage anywhere. Paste a link and it transcribes the stream on your own machine, picks the moments worth cutting, crops them to 9:16 with whoever is speaking kept centred, and burns in word-synced captions you can edit before exporting. The AI runs on your own GPU rather than a cloud service, so there is no per-clip charge, no subscription and no watermark.


## Deckboy

[Deckboy](https://utopian-academy.github.io/Deckboy/) is a free, [open source](https://github.com/Utopian-Academy/Deckboy) cue deck for Windows, macOS and Linux: a list of clips, stills, slides, web pages and live sources that you take to air one at a time with fades, loops and a last frame that holds instead of showing your desktop. It streams to RTMP or SRT and records at the same time, can take a window on your machine as a cue (a game, a chat, a timer) at its own resolution, and runs from a Stream Deck, Bitfocus Companion, OSC or MIDI. No account, no subscription, no watermark.

[![](https://utopian-academy.github.io/Deckboy/images/hero.png)](https://utopian-academy.github.io/Deckboy/)


## Orion

[Orion](https://alamminsalo.github.io/orion) is an open source crossplatform Qt5/QML Twitch Desktop Client app, with all basic features working,
emojis and unicode works, copy&paste works, is very lightweight being coded on C++, it wont replace the web but if you only need to watch streams is very comfy.

[![](https://user-images.githubusercontent.com/5585454/27840063-b6429fce-60fe-11e7-9e96-54d6d0657953.png)](https://alamminsalo.github.io/orion)


## Klakk

[Klakk](https://tryklakk.com/en/download/) plays mechanical keyboard sounds as you type on macOS and Windows. For a typing demo, capture the app audio if your recording or streaming setup supports it. A three-day trial starts at first launch, followed by a one-time purchase per platform.

## LofiLatte

[LofiLatte](https://getapps.cafe/app/lofilatte) is a desktop app for macOS and Windows that generates endless lo-fi music live (beat, chords and piano, never the same loop twice) and lets you mix in rain, thunder, campfire and jungle ambience, each with its own volume, over changeable backdrops. Runs offline. Paid, closed source.

[![](https://files.getapps.cafe/lofilatte-getapps-cafe-42bb08a721de3dc1.png)](https://getapps.cafe/app/lofilatte)



## Webcamoid

[Webcamoid](https://webcamoid.github.io) is an open source Qt5 WebCam app with advanced settings and real time filters and effects,
is very lightweight being coded on C, uses few resources, it can add custom effects to your webcam on real time,
it can cover faces with PNG images, it can blurry faces, it can add face masks, cover you with fire or glow halo and more fancy toys.

[![](https://webcamoid.github.io/theme/images/screenshots/Effects.png)](https://webcamoid.github.io "Real time effects for your camera")


## Webcam Settings

[Webcam Settings](https://github.com/tadas-subonis/webcam-settings) is an open source cross-platform C++/Qt desktop app and CLI for discovering and adjusting webcam controls without OBS or vendor software. It verifies camera-accepted values, saves reusable profiles, and can identify applications that are holding a camera open.

[![](https://raw.githubusercontent.com/tadas-subonis/webcam-settings/main/artifacts/12-camera-user-detection.png)](https://github.com/tadas-subonis/webcam-settings)


## CamCascara

[CamCascara](https://getapps.cafe/app/camcascara) is a webcam recording app for macOS and Windows: live focus, exposure and colour readouts with focus peaking and zebra stripes, background replacement or blur, vertical framing and colour looks, recorded with sound exactly as shown on screen. Paid, closed source.

[![](https://files.getapps.cafe/camcascara-getapps-cafe-272a05cf19e11b0d.png)](https://getapps.cafe/app/camcascara)


## Visual Studio Code

[Visual Studio Code](https://code.visualstudio.com) is an open source ElectronJS code editor that [has stream oriented plugins](https://dev.to/ninjabunny9000/5-useful-vscode-extensions-for-live-coding-239b),
that allows your viewers to interact with the editor and the code in it using chat commands and more.
It is the only editor that we can find that has stream oriented plugins.

![](https://res.cloudinary.com/practicaldev/image/fetch/s--s0A4Ri0H--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_66%2Cw_880/https://github.com/clarkio/vscode-twitch-highlighter/raw/master/resources/intro-vid.gif)


## RIPcord

![](https://cancel.fm/ripcord/static/ripcord_screenshot_win_6.png)

[RIPCord](https://cancel.fm/ripcord) is an alternative Discord Chat Client.
RIPcord is a lot faster and more ligh weight compared to the official one,
it is written in C and Qt 5, has Dark theme and also supports Slack chats.


## Clementine

[Clementine Music Player](https://www.clementine-player.org) is an open source crossplatform Qt5 Music player with very modern and visually attractive UI,
that makes it ideal for playing music while occasionally showing the player on stream and dont get everyone bored quickly,
it uses few resources and disk space because its C, uses less resources than Spotify, and uses no Network by default.

It has a playlist with "Mood bars" that represents the mood of the song using colors (sad music, happy music, slow paced music, etc).
The playlist also has a column "Play Count" so you can see how many times that song has been played on stream.
The Playlist has a Rating colum with 5 Stars widgets, so you can rate the songs too.
It can show random baby Kitten photos for missing music cover photos.
If you dont have Designs for *"Will be back soon"* kind of screens, just leaving the player on shuffle will do, at least for a while.

[![](https://raw.githubusercontent.com/juancarlospaco/obs-starter-kit/master/clementine.png "Visually attractive music player!")](https://www.clementine-player.org)


## Flameshot

[Flameshot](https://github.com/lupoDharkael/flameshot) is an open source crossplatform Qt5 Screenshot app with tools and nice UI, it has a TryIcon and a window widget,
very nice if you need to take screenshots for your stream.

[![](https://raw.githubusercontent.com/lupoDharkael/flameshot/master/img/preview/animatedUsage.gif)](https://github.com/lupoDharkael/flameshot#--------------------------------flameshot---- "Cool screenshots")


## Cool Retro Term

[Cool Retro Term](https://github.com/Swordfish90/cool-retro-term#cool-retro-term) is a is an open source crossplatform Qt5/QML Terminal app,
with configurable effects, you can disable any or all effects too, copy&paste works, for the rest is a normal terminal app but looks fancy.

[![](https://user-images.githubusercontent.com/121322/32070717-16708784-ba42-11e7-8572-a8fcc10d7f7d.gif) ![](https://user-images.githubusercontent.com/121322/32070716-16567e5c-ba42-11e7-9e64-ba96dfe9b64d.gif)](https://github.com/Swordfish90/cool-retro-term#cool-retro-term)


## SWCursor

[SWCursor](https://github.com/andykitchen/swcursor#swcursor) is a simple C program that allows you to use any PNG image as Mouse cursor,
so you can use your Logo as cursor or an extra big cursor on your stream. You can remove the cursor by closing the program.

[![](https://raw.githubusercontent.com/andykitchen/swcursor/master/screenshot.png)](https://github.com/andykitchen/swcursor#swcursor)


## Oneko

Kitten that chases the mouse pointer desktop toy, very very lightweight and simple.
http://www.daidouji.com/oneko
https://aur.archlinux.org/packages/oneko


## Blender

[Mixer](https://github.com/ubisoft/mixer#mixer) is a Blender addon developed at Ubisoft Animation Studio for Real Time Collaboration in 3D edition.
It allows multiple Blender users to work on the same scene at the same time.
If you livestream digital Art, you can colab with other streamers or viewers.


## Crossfade

[Crossfade](https://gleem.gg/crossfade) is a free, [open source](https://github.com/gleem-gg/crossfade) (Apache-2.0) virtual audio mixer for streamers on Linux, built on PipeWire. Every channel gets its own Monitor and Stream fader, so what you hear and what your viewers hear are separate mixes, with virtual microphones for OBS and Discord. An optional VOD mix feeds a second OBS audio track, so music can play live but stay out of the recording. It also hosts LV2 and VST effects per channel and works with MIDI controllers, without needing any specific hardware.

## Annotator

[Annotator](https://getannotator.app) is a free, [open source](https://github.com/dorlugasigal/annotator) (Apache-2.0) screen annotation app for macOS and Windows 11. Press a shortcut while you stream to draw arrows, boxes, highlights, a spotlight, zoom or blur over any app, and the marks stay editable until you clear them.

## CutBench

[CutBench](https://cutbench.com) is a Windows app that turns a long stream or gameplay recording into short vertical clips, ranked best first, with subtitles burned in. Give it a file from your drive or a link to your Twitch or YouTube video; the clips are made on your own PC, and the recording is not uploaded for processing. Subtitles follow the language spoken on the recording and are never translated. It is a batch tool, not a recorder: you start a job and come back to the clips. Paid, one purchase on Steam, with no subscription and no watermark by default. Windows 10/11 only; the supported spec is an NVIDIA GPU with 6 GB or more of VRAM and CUDA. On AMD and Intel Arc, the work runs on the processor, tens of times slower, and still completes.


## Yaptake

[Yaptake](https://yaptake.com) is a Mac video editor for cutting a stream highlight or a talking video into posts by editing its transcript. Delete a word and its sound and picture go with it; ask for a tighter cut and a model on your Mac trims filler words and long pauses as one undo step. It exports 9:16, 4:5, 1:1 and 16:9 with burned-in captions, keeps the speaker in frame for vertical crops, and levels sound to −14 LUFS. Everything runs on your Mac with no uploads and no account. Editing is free, and the first 3 exports are free with no watermark; after that, exporting needs a subscription ($9.99 a month or $79 a year). Apple silicon, macOS 26 or later; speech recognition is English only.


## motu-ui

[motu-ui](https://dvinerlove.github.io/motu-ui/) is a free, [open source](https://github.com/dvinerlove/motu-ui) (MIT) control panel for MOTU M-series (M2/M4/M6) USB audio interfaces on Windows. For streamers it answers "is OBS actually getting my audio": a live LOOP meter shows the level of the MOTU loopback capture device — the exact signal OBS, Discord, or any recorder hears — next to IN and OUT meters, plus a test-tone button that lights both up. It also exposes driver-level controls the stock panel hides: buffer size, sample rate, low-latency mode, WaveSRC, and editable latency presets (e.g. Record vs Stream). Windows 10/11 only; it wraps the official MOTU driver, nothing else to install.


## Mic Control

[Mic Control](https://miccontrol.app/en/dji-mic-3-obs/?ref=awesome-streaming-tools) is a free, [open source](https://github.com/qubik89/DJIMic3) (The Unlicense) desktop app that controls DJI Mic 3 and Mic Mini wireless mic receivers over USB, so you can watch each mic's level, mute it, start its internal recording and change gain, noise cancelling and other settings from the same computer that runs OBS, without a phone or the DJI Mimo app. The audio keeps going through the receiver's normal USB audio interface; the app only changes settings and has no network access. Tested on macOS (Apple silicon) with a DJI Mic 3; Windows and Linux builds are previews not yet tested with a receiver. Unofficial, not affiliated with DJI.

[![](https://raw.githubusercontent.com/qubik89/DJIMic3/main/docs/screenshots/main-dark.png)](https://miccontrol.app/en/dji-mic-3-obs/?ref=awesome-streaming-tools)


## Kyron Studio

[Kyron Studio](https://srdjankotarlic.github.io/protimer/kyron-studio/) is a desktop app that turns text into scrolling news tickers and transparent lower thirds, rendered as looping video files. Pick one of 15 editable designs, add logos or artwork, and export WebM VP9 or MOV (PNG or ProRes 4444) with alpha, or MP4, from 720p to 4K at up to 60 fps. Use the file as a looping Media Source in OBS. Works offline, Windows 10/11 and Apple Silicon Mac. Application code is [open source](https://github.com/srdjankotarlic/kyron-studio) (MIT); official installers cost $4 once.


## ProTimer

[ProTimer](https://srdjankotarlic.github.io/protimer/) is a stage timer for live events and streams. Run up to three independent countdown, stopwatch or clock timers and send each to its own screen: a confidence monitor, the venue screen or an OBS source. Add or remove minutes while a timer is running, run a rundown with auto-advance, key it over video with a luma or chroma background, and control it from a Stream Deck XL with the included plugin. Windows 10/11 and Apple Silicon Mac. [Open source](https://github.com/srdjankotarlic/protimer) (MIT); official installers cost $1 once.


## Fader

[Fader](https://fader.pantafive.dev) is a free, [open source](https://github.com/pantafive/fader) (MIT) menu bar audio mixer for macOS on Apple silicon. Each app gets its own volume and output device, so game or music audio can go to headphones while the rest stays on speakers. It can also mute single apps, switch the microphone and play to several outputs at once, and it needs no virtual audio driver.

## Cinema LUT CLI

[Cinema LUT CLI](https://github.com/pjrpjr/cinema-lut-cli) is a free, open-source (MIT), zero-dependency Python and Node.js CLI that generates standard `17x17x17` and `33x33x33` `.CUBE` 3D LUT files for OBS Studio's built-in Apply LUT webcam filter (as well as DaVinci Resolve, Premiere Pro, CapCut, and Final Cut Pro). Run it directly with `uvx` or `npx` to export 6 built-in camera color-grading presets (`tokyo-neon`, `portra-400`, `golden-silk`, `teal-orange`, `velvet-noir`, `seoul-glass`) with adjustable blend intensity — no FFmpeg, GPU, ads, or watermarks.

## StageDeck

[StageDeck](https://srdjankotarlic.github.io/stagedeck/) is an [open-source](https://github.com/srdjankotarlic/stagedeck) (MIT) desktop app for Windows and Mac that plays PowerPoint and PDF presentations at live events and on stream. StageDeck Free supports up to 3 presentations per event. StageDeck Pro supports up to 32 for a one-time payment of $19.95. Give each screen a role (audience slides, PowerPoint Presenter View for the speaker, or controls only), then press GO to show the selected presentation. PDFs play without Office, and an optional Elgato Stream Deck XL profile starts and closes each deck with one key.

[![](https://raw.githubusercontent.com/srdjankotarlic/stagedeck/main/docs/media/stagedeck-hero.png)](https://srdjankotarlic.github.io/stagedeck/)

## PrompterDeck

[PrompterDeck](https://srdjankotarlic.github.io/prompterdeck/) is a desktop teleprompter for Windows and Mac. In PrompterDeck Free, paste one script, adjust text size and scrolling speed, and pause or resume without a time limit. PrompterDeck Pro ($19.95 once) adds voice following, PowerPoint speaker notes, a mirrored display for teleprompter glass, an OBS dock and phone control. Voice following runs locally after the initial model download and works best on Apple silicon or a recent graphics card. The [source code](https://github.com/srdjankotarlic/prompterdeck) is MIT-licensed. (Disclosure: submitted by the developer.)

## Kyuva

[Kyuva](https://kikuai.dev/apps/kyuva/) is a free, [open-source](https://github.com/kiku-jw/kyuva) teleprompter for macOS 13 or later. For a one-minute stream intro, put the script beside the webcam and set the target time to 60 seconds. A centered cue marks the line to read, and you can dim stage directions in brackets. The prompt is a normal Mac window, so check the capture preview before going live. (Submitted by the Kyuva team.)

## Sekans

[Sekans](https://sekansmedia.com) is a Windows video editor for turning long stream recordings into finished videos. Drop in a 2-4 hour VOD and it cuts the dead air and silent parts automatically, generates captions, suggests a title, description and chapters, and keeps every cut editable on a normal multi-track timeline. A gaming preset protects quiet but active moments, and it can pick up OBS recordings as soon as you stop recording. The free version exports without a watermark; some extra tools are paid.

## FacefxLive

[FacefxLive](https://facefxlive.com/) is a lightweight Windows virtual camera app for OBS Studio, Twitch, and TikTok Live Studio that runs real-time 3D face filters, animated 3D headgear, and AI webcam effects locally at 60 FPS with zero cloud video uploads (free starter effects included; optional paid upgrades available).

## Octocast Studio

[Octocast Studio](https://octocaststudio.com/) is a streaming and recording app for Windows 10/11. It can put a PS5 on stream without a capture card (over your home network, with a spare Twitch account and one setting changed on the console), captures PC games, screens and cameras, and sends to Twitch, YouTube, Kick and TikTok from your own PC, so each destination uses your upload bandwidth. Scenes can be imported from OBS Studio. Closed source, freemium: the free plan needs no account and streams to two platforms at once up to 1080p, with a three-second end card and no watermark.

## myPresenter

[myPresenter](https://github.com/blackshrub/myPresenter) is free, open-source (GPL-3.0) presentation software for Windows and macOS, made for streaming church services. It sends song lyrics, Bible verses and lower thirds to OBS Studio or vMix over NDI with a transparent background, while the room and the stage get their own screens. Speakers move their own slides from a phone. [The OBS and vMix setup](https://mypresenter.app/guide/lyrics-in-obs-and-vmix/).

## CTD Live Studio

[CTD Live Studio](https://cinetech.digital/live-studio/) is a multiview and control app for OBS Studio on macOS 13+ and Windows 10+. See preview, program and your scenes in one window, stage a scene and TAKE it to program, ride the audio levels, and run macros or timed scene playlists. Scenes and macros can be bound to hotkeys, MIDI or a game controller, and it runs full screen on a ROG Ally. It uses the WebSocket server built into OBS 28 and later, so there is no plugin to install, and it can run next to OBS or on another computer on the same network. The multiview tiles are fast-refreshing stills, not full-motion video. US$9.99 once, no subscription, no account. Closed source.


## Stream Deck Mega Pack

[Stream Deck Mega Pack](https://github.com/srdjankotarlic/stream-deck-mega-pack) is a set of Elgato Stream Deck plugins and icon packs for OBS Studio, vMix, Resolume and DaVinci Resolve on Windows and macOS. The [free versions](https://github.com/srdjankotarlic/stream-deck-mega-pack/releases/latest) give you 20 keys per plugin or icon pack: switch preview and program scenes, start streaming and recording, mute audio and save replays in OBS. The full pack is $6 once. Closed source, early access. (Disclosure: submitted by the developer.)

# Mobile Apps

## Mouse Jiggler for Mac

[Mouse Jiggler for Mac](https://mousejigglermac.com/) is a menu bar app that keeps a Mac awake during live streams, presentations and long downloads. It can prevent sleep without moving the cursor, or move the cursor with an adjustable idle delay, interval and range. You can give it a weekday schedule or a stop time, or run it only while selected apps are open. It pauses when the screen is locked and stops on low battery. Free download on the [Mac App Store](https://apps.apple.com/app/id6740313656) with an optional one-time PRO in-app purchase, no subscription. macOS 12 or later, closed source. No ads.

## Twire

[Twire](https://f-droid.org/en/packages/com.perflyst.twire) is an open source Android Twitch Client app for Mobile,
is a lot more lightweigth than the official app and the features are almost the same, copy&paste works, emoji and unicode works too.

## LOLS IRL

[LOLS IRL](https://irl.lols.gg) is a free Android app for IRL streaming to Twitch, Kick or any SRT or RTMP server. It can bond Wi-Fi and cellular into one stream with srtla, so the stream keeps going if one network drops, through free relays or your own BELABOX compatible receiver. It also has scenes and chat overlays, front and rear cameras at once, and several destinations with a local recording while live. No account with us, no watermark, no paid tier. On [Google Play](https://play.google.com/store/apps/details?id=gg.lols.irl).

## Ultimate Streamer

[Ultimate Streamer](https://ultimate-streamer.com/) is an iPhone app for producing sports broadcasts. Record games locally or stream to YouTube or a custom RTMP destination with sport-specific scoreboards and game clocks. Replay key plays live, queue clips into playlists, add custom transitions and replay bumpers. Show team logos and play sponsor videos during the broadcast. A second volunteer can update the score and clock remotely from another device while the camera operator follows the action.

## CTD Live Mobile

[CTD Live Mobile](https://cinetech.digital/live-mobile/) is an OBS remote for iPhone and iPad (iOS or iPadOS 26 and later). Tap a scene to put it in preview, press TAKE to send it to program, or hold a scene to cut to it for as long as you hold. It also starts and stops the stream and the recording, and works with MFi, Xbox and PlayStation controllers. To connect, scan the QR code in the WebSocket settings of OBS 28 or later on the same network. US$1.99 once, no subscription, no account. Closed source.


## MicDrop

[MicDrop](https://github.com/maskarauder/MicDrop) lets you use an Android phone or iPhone as a wireless microphone for OBS Studio on Windows 11. Pair over local Wi-Fi, then route the phone mic through a separately installed virtual audio cable. With VB-CABLE, choose **CABLE Input** in MicDrop and **CABLE Output** in an OBS **Audio Input Capture** source. Leave monitoring off for your first test recording to avoid echo. The [OBS setup guide](https://maskarauder.com/guides/phone-microphone-obs/) covers levels and sync. The desktop app and developer builds are free. The mobile store builds are one-time purchases. No ads or subscriptions.

# Web Based Tools

## Pixel Fish Starting Soon Screen

[Pixel Fish Starting Soon Screen](https://kibumcoding.itch.io/starting-soon-screen) is a free browser tool that makes a Starting Soon, BRB or ending screen with swimming pixel fish, saved as one file for an OBS Browser Source. The page also links our paid fish add-ons.

## ClearFrame OBS Stinger Maker

[OBS Stinger Maker](https://bgrm.video/en/obs-stinger-maker?utm_source=streaming_tools&utm_medium=community&utm_campaign=obs_cut_point) exports a silent, transparent 720p WebM in your browser. Choose a style, enter a title and set a color. In OBS, add the file under **Scene Transitions → Stinger** and set **Time** to **1000 ms** for these two-second clips. The frame covers the scene change at that point. Free, no login or watermark.

## TalkAStranger Streamer Companion

[TalkAStranger Streamer Companion](https://github.com/umairkhan2582/talkastranger-streamer-extension) ([Direct Extension ZIP](https://talkastranger.com/talkastranger-streamer-extension-v1.0.2.zip)) is an open-source Manifest V3 Chrome, Edge, and Brave extension providing a docked Side Panel HUD for live broadcasters. It features real-time viewer counters, live chat feed, synthesized Web Audio gift alerts, a screen and tab broadcast studio, and instant launcher for TalkAStranger's 10-theme stream overlay suite.



## TalkAStranger Live Linker SDK

[TalkAStranger Live Linker SDK](https://github.com/umairkhan2582/talkastranger-live-linker-sdk) is an open-source WebRTC live broadcast and stream bridge library. It provides client-side WebRTC lifecycle management (`RTCPeerConnection`, STUN/TURN, SDP negotiation), a 1-to-N multi-viewer relay hub (`LiveBroadcasterHub`), in-browser screen and audio capture with presets, multi-platform stream URL routing for Twitch, Kick, YouTube, and TikTok, normalized cross-platform chat aggregation, and guest-seat co-hosting queues.
## Streamable

[Streamable](https://streamable.run/?utm_source=github&utm_medium=awesome-list&utm_campaign=juancarlospaco-awesome-streaming-tools) is cloud-hosted OBS that you control from a browser. Send your phone or backpack feed to it, switch scenes remotely, and keep the stream up through signal drops with stream drop protection. It streams to Twitch, Kick and other RTMP destinations. Paid plans from $39/mo.

## Chroma Audio Browser DSP Bench

[Chroma Audio Browser DSP Bench](https://chroma-cdn.chromaaudio.workers.dev/demo) lets streamers drop a local mic test or stream audio WAV/MP3 recording into the browser to audition studio EQ, compression, vocal processing, and stereo widening with instant dry/wet A/B comparison. Audio runs 100% locally via WebAudio with zero file upload and zero sign-up.

For live OBS Studio audio chains, Chroma Audio also offers permanently free 64-bit Windows VST2 plugins ([ChromaWidener and ChromaTransientShaper](https://haidood.github.io/chroma-release/free-vst-plugins/)) that load directly inside OBS Studio's built-in VST 2.x audio filter, alongside a paid studio plugin suite with 14-day trials (including ChromaVoice with a 5ms live vocal mode). (Disclosure: maintained by @haidood.)

## YAMS Studio
## YAMS Server

[YAMS Server](https://yams.zhuwenq.cc/en/#server) lets you test an OBS broadcast on your computer before going live.
[Start the server](https://github.com/Leonezz/media-server#yams-server) with its sample configuration, then set the custom server in OBS to `rtmp://127.0.0.1:1935/live` and the stream key to `demo`.
On the same computer, connect [Studio](https://yams.zhuwenq.cc/en/#studio), the server’s optional browser console, to `http://127.0.0.1:8000`.
Open `live/demo` to compare HTTP-FLV and fragmented MP4 playback side by side and check each player’s bitrate and frame rate against the incoming feed.

## Olicast

[Olicast](https://olicast.tv) runs a 24/7 TV-style channel from the browser: uploaded videos play to a schedule with a playlist for the gaps, a live show from OBS cuts in and hands back to the schedule when it ends, and on-screen graphics include a clock, a ticker and a sports scoreboard. It streams to YouTube, Twitch, Facebook or any RTMP destination and to its own web player at the same time. Paid plans from $49/mo, with a 7-day free trial.

## ByteMate

[ByteMate](https://bytemate.me) is a free all-in-one Twitch chat bot with a web dashboard: commands, timers, chat alerts, giveaways, polls, watchtime and moderation filters, with permissions set per moderator.
It also includes an OBS chat overlay with 7TV/BTTV/FFZ emotes and an Overlay Builder. Nothing to install, available in English and German. Free to use, optional paid plans add extra features.

## Facecam PNGTuber

[Facecam](https://www.facecam.ai/pngtuber-maker) is a free PNGTuber maker in the browser: pick a character or upload your own PNGs, and it talks when you talk.
Copy one link into an OBS Browser Source for a transparent, mic-driven avatar. No sign-up.

## No Stairs Please MCP

[No Stairs Please MCP](https://nostairsplease.com/mcp) is a live music venue directory and remote MCP server for bands, live-streamed shows, and tour managers searching under-400 capacity venues across North America.

## PNGTuber Maker

[PNGTuber Maker](https://pngtubermaker.net/) is an AI PNGTuber generator in the browser: describe a character or upload a reference image, pick one of four AI designs, and get transparent idle, talking and blinking frames.
One link adds it to OBS as a Browser Source that talks when you talk and blinks on its own. The first four designs are free, then paid credit packs; free preview frames carry a watermark, frames from a paid pack do not.

## Emote Resizer

[Emote Resizer](https://emoteresize.com) is a free, fully client-side tool that resizes one image into every Twitch, Discord, 7TV/BTTV/FFZ, and Slack emote/badge/sticker size.
Handles PNG and animated GIF, batch processing, and automatic compression. Nothing is uploaded — everything runs in your browser.

## GifSizer

[GifSizer](https://gifsizer.com/twitch-emote-resizer) is a free, browser-only GIF compressor and emote/badge/banner resizer for Twitch (112/56/28 px emotes under 1 MB, 72/36/18 px sub badges), Kick, BTTV, Discord, and Telegram video stickers. Powered by Gifsicle compiled to WebAssembly, it compresses animations to exact KB/MB caps locally with zero uploads, no ads, no watermarks, and no sign-up. (Disclosure: I built this tool.)

## TinyTools Background Remover

[TinyTools Background Remover](https://tomaserben.com/free-tools/image-background-remover) is a free, fully client-side tool that cuts the background from one photo at a time and exports a transparent PNG. Nothing is uploaded — everything runs in your browser with no sign-up. (Disclosure: I built this tool.) It pairs with Emote Resizer above: cut the face or symbol here first, then resize it into every Twitch and Discord emote size there.

## bgnix

[bgnix](https://bgnix.com/) removes the background from photos for PNGTuber avatars, emotes, stickers and thumbnails, and exports a full-resolution transparent PNG or a white/coloured background. It also does batches of up to 20 images.
Free, no watermark, no sign-up; images are processed in your browser and never uploaded. The AI model downloads on first use and is slow on old phones. (Disclosure: I built this tool.)

## TinyTools Background Blur

[TinyTools Background Blur](https://tomaserben.com/free-tools/background-blur) is a free, fully client-side tool that blurs the backdrop of a photo while keeping the subject sharp, for softer thumbnails, panels, and channel art. Nothing is uploaded — everything runs in your browser with no sign-up. (Disclosure: I built this tool.) It pairs with TinyTools Background Remover above: cut the subject out there first when the backdrop is beyond saving.

## TinyTools ASCII Art Converter

[TinyTools ASCII Art Converter](https://tomaserben.com/free-tools/image-to-ascii-art) is a free, fully client-side tool that turns any image (JPG, PNG, GIF, WebP) into text art with an adjustable width slider, for Twitch chat art, panels, and channel descriptions. Nothing is uploaded — everything runs in your browser with no sign-up. (Disclosure: I built this tool.)

## RunCue

[RunCue](https://runcue.fly.dev/launch?utm_source=awesome_streaming_tools&utm_medium=resource_list&utm_campaign=runcue_launch) is a browser timer and cue board for webinars and remote productions.
The producer controls the clock and private cues while speakers and viewers use separate clean links. Includes a 15-minute trial.

## Kloot

[Kloot](https://kloot.gg) is a live control deck for streamers: one browser source in OBS adds giveaways, polls, lower thirds, alerts and hype effects, all fired manually from your phone.
Viewers join giveaways and polls by scanning a QR code or typing a short join code, no chat bot required. Free tier available, paid plans from $15/mo.

## Poltergeist

[Poltergeist](https://poltergeist.cc) hands control of a stream's overlay to its moderators on Twitch, Kick and YouTube. Each mod gets a browser dashboard, usable from any device, to draw on the stream, play clips from a shared soundboard, animate elements on a keyframe timeline, show images, video and web pages, and prepare changes off-screen before sending them live. Setup is a single OBS browser source.
It covers the usual stream widgets too: alerts, combined Twitch and Kick chat, goal bars, timers, counters, polls, Twitch predictions, a prize wheel, a chat-played carnival booth and viewer Media Share with a mod approval queue. Custom games and widgets can be written in HTML, CSS and JS, such as chat-played Connect Four or darts. A chatbot builder and an event trigger system can turn subs, raids, Bits, Kicks and Channel Points into on-screen moments.

## PickerSpin

[PickerSpin](https://pickerspin.co) is a free browser-based wheel spinner for drawing giveaway winners live on stream, with a dice roller, bingo caller and team picker built in.
Every draw uses the browser's Web Crypto API before the wheel animates, and there's a public page where viewers can verify the draw wasn't rigged. No signup, no account, nothing to install.

## RandomWheel

[RandomWheel](https://randomwheel.com/streaming) is a free spinning wheel for giveaways and decisions on stream. Add any public wheel to OBS or Streamlabs as a browser source with a transparent background, then spin it with a click or the Space key.
You can have it remove the winner after each spin, and it works in 18 languages. No account needed to spin, no ads, no watermark.

## SpinWheelNames

[SpinWheelNames](https://spinwheelnames.com) is a free spin wheel for drawing giveaway winners live on stream, with weighted entries, elimination mode and a transparent OBS overlay. Add any saved wheel as a browser source, spin it with a click or the Space key, and share the result as an image or video.
Picks use crypto-secure random, not Math.random, with a public 100,000-spin fairness test. No signup, no account, nothing to install.

## Custom Spinner Wheel

[Custom Spinner Wheel](https://customspinnerwheel.com) is a free spinner wheel for picking random names, splitting viewers into teams and drawing giveaway winners live on stream — add your entries, spin, and let the wheel decide. It also includes an Instagram comment picker and a truth-or-dare wheel.
No signup, no account, nothing to install — it runs entirely in the browser, and it is also available in Spanish, French and Portuguese.

## Emote Studio — Free Twitch Emotes & Resizer

[Emote Studio](https://twitchemotemaker.app/free-twitch-emotes) offers 42 free original Twitch emotes (30 static PNGs and 12 animated GIFs) with a live 28 px light/dark chat preview and one-click ZIP downloads pre-sized to 28, 56, and 112 px — no sign-up required. It also includes a free browser-based [Twitch Emote Resizer](https://twitchemotemaker.app/twitch-emote-resizer) and size checker; optional paid credit packs unlock AI-generated custom emotes. (Disclosure: I built this tool.)

## ImageBranch Emote & Badge Resizers

[ImageBranch emote and badge size chart](https://imagebranch.com/tools/emote-sizes?utm_source=github&utm_medium=awesome-list) lists the upload sizes and file limits for Twitch, Kick, YouTube memberships, Discord, 7TV, BTTV and FFZ in one table, each linked to a free resizer that runs in your browser.
Drop a whole set of PNGs and get every size in one ZIP, with a dark and light chat preview at the real size (28 px emotes, 18 px badges) and any file over the platform's limit flagged. It also covers Twitch sub and Bits badges, Kick emotes and YouTube membership emoji and loyalty badges. Nothing is uploaded, no sign-up, no watermark. (Disclosure: I built this tool.)

## EmoteStudio (emotestud.io)

[EmoteStudio](https://emotestud.io) turns your own photo into a chat emote: it removes the background, lets you crop and adjust it with a live light/dark chat preview, and downloads PNGs sized for Twitch, Discord, Slack, YouTube and Kick.
It also makes free Spin, Shake and Bounce GIFs and has a [GIF optimizer](https://emotestud.io/gif-optimizer/) that shrinks animated emotes to fit Slack, Discord, Twitch, 7TV and Kick limits. Free, no sign-up, no watermark on free downloads; an optional $3.99 24-hour pass unlocks more animations.

## ReStream

[ReStream](https://restream.io) re-streams your stream into several platforms for free,
you need to register and it will provide you with an URL and secret token to use on OBS.

![](restream.png)

## Pogged TV

Uses AI to analize video and chat in real time and generate a 24/7 continous stream of "Pog Moments" on Twitch https://pogged.tv
https://pogged.tv/

## ClipMe

[ClipMe](https://clipme.com) is an AI clip maker for live streams,
it turns Twitch, Kick and YouTube streams and VODs into captioned vertical shorts,
ranking the moments using signals that include chat activity.

## klypra

[klypra](https://klypra.app) is an auto-clipping platform. It watches streams live,
detects highlights, clips them (+ subtitles and cutting out silence) and delivers them 
straight to your phone or web dashboard - currently for free.

## plan.video

[plan.video](https://plan.video/features/clip-studio) turns a past Twitch, Kick or YouTube stream into vertical clips in the browser. Paste the stream's link into Clip Studio and it finds the moments worth clipping from chat, how loud the stream gets and what viewers clipped, then cuts each one with captions; in a Valorant stream it also reads the killfeed for your multi-kills. Clips can be scheduled straight to TikTok, YouTube Shorts, Instagram and other networks. It has a free plan and is [open source](https://github.com/plan-video/plan-video) (AGPL-3.0). Its [free tools](https://plan.video/tools) need no account: Twitch and Kick clip downloaders, killfeed generators for Valorant, CS2 and other games, and a fake chat generator.

## TwitchRoulette

[TwitchRoulette](https://twitchroulette.net) Spin the wheel and match with a random streamer with no viewers.
Say hi! Make new Friends!.

## Papich Wheel

[Papich Wheel](https://karaseklobys.github.io/papich-wheel/) (Колесо Папича) is a self-contained HTML wheel for running weighted lot auctions on stream — viewers pledge points on lots (games, challenges, anything), points become the wheel's weight, and each spin eliminates one lot until a single winner remains.
No signup, no server, works fully offline — open it locally, try the live demo, or drop it into OBS as a Browser Source. [Source on GitHub](https://github.com/KarasEklobys/papich-wheel).


## MultiTwitch

You can use [MultiTwitch](http://www.multitwitch.tv) to watch any number of [Twitch](https://www.twitch.tv) streams at the same time (as long as your computer can handle it).
Simply put the streams you want in the url.
[MultiTwitch](http://www.multitwitch.tv) will optimize the layout of streams to give you the maximum size on each of the streams,
while maintaining aspect ratio.
Source https://github.com/bhamrick/multitwitch

## WatchAllNow

[WatchAllNow](https://watchallnow.com/) lets you watch multiple Twitch streams at once with quick audio switching, integrated chat, theater mode and shareable layouts.


## Featured Chats

https://featured.chat is a free web tool for Streamers created by [Djwheat](https://twitch.tv/djwheat),
it is a tool to showcase and groom all the chat activity on a channel and feature individual chat messages on screen in the broadcast.

It is not an extension: The tool is made up of 2 web pages.
One for Management, a webpage in your browser to curate/moderate the messages,
one for your broadcast software, a browser source you can plug into OBS.

Documentation Manual: https://featured.chat/manual


## Gather Town

https://gather.town free tier up to 25 people, free for guests, everyone can build stuff like a game, chat, video and audio streaming calls, can login with Google,
password protection option, Admins can configure the virtual spaces, 2D game look and feel makes it lightweight and fun, lots of maps.


## Bonk

https://bonk.io is a web browser game.

## Jackbox

https://jackbox.tv is a web browser game designed for Twitch.

## BetterStreams

[BetterStreams](https://betterstreams.tv) is a web-based Twitch automation tool. Connect channel point redeems, subs, raids, and 16 other trigger types to OBS actions, TTS, and giveaways. Includes reward management with auto-toggling by game category, cost scaling, and redemption analytics.

## Voice Avatar

Waifu Avatar Voice Synth, free online anonymous no-registration https://nanakoe-nina.dena.ai
After making a new recording click on "Good" button and it will give you a download button.


## LiberaPay

![](liberapay.jpg)

[LiberaPay](https://liberapay.com) is an open source free web service that allows you to take Donations $,
it is like an alternative to Patreon and similar services,
when you stream on a fixed constant schedule eventually people will start asking for a way to Donate to you,
this is the only service we can find that do not take a big chunk of your donation,
with this service 100% of the money goes to you, as far as we know it works internationally.

## Prosper Social

[Prosper Social](https://prosper-social.com) is a web platform for creators where viewers send a tip and a message from a link or a QR code, without creating an account.
Add one URL as a Browser Source in OBS Studio, Streamlabs or Twitch Studio (1280 x 720, transparent background) and each tip plays an on-screen alert, with a banner that shows your tip link.
The same account also publishes articles, newsletters and podcasts, with paid subscriptions.
Free to use, with an 8% commission on creator revenue plus payment processing fees. Closed source, interface in French, alerts show the Prosper Social logo.

## OpenSelery

[OpenSelery](https://github.com/protontypes/openselery#continuous-and-transparent-developer-payout) is a decentralized framework for a free and transparent salary distribution in free software.
It defines a funding distribution to generate a transparent and adaptable cash flow to your digital project and all its contributors.
Transparent payout to the developers of your Github project.
Distribution of money is done via Bitcoin (currently via Coinbase).
Transparent payout with public Logs. This tools remains to be investigated, but is still in development too.

## ShowMeTheWay

[ShowMeTheWay](https://osmlab.github.io/show-me-the-way) is an open source web service that shows real time updates on [OpenStreetMap](https://www.openstreetmap.org),
If you dont have Designs for *"Will be back soon"* kind of screens, just leaving this web on screen will do, at least for a while.

## LiveOpenStreetMap

[LiveOpenStreetMap](http://live.openstreetmap.fr) is an open source web service that shows real time updates on [OpenStreetMap](https://www.openstreetmap.org),
If you dont have Designs for *"Will be back soon"* kind of screens, just leaving this web on screen will do, at least for a while.

## Jamendo

[Jamendo](http://jamendo.com) is a web service where you can find free music without copyright nor royalty costs,
you can download full quality music for free to use on your streams and dont get muted, etc.

## BudgetPixel Background Music

[BudgetPixel Background Music](https://budgetpixel.com/background-music) has 700+ free instrumental tracks (lofi, ambient, upbeat, cinematic) in WAV and MP3,
plus [2,600+ sound effects](https://budgetpixel.com/sfx) for alerts and transitions. Everything is AI-generated and licensed CC BY 4.0:
use it on streams and in VODs, and credit "BudgetPixel AI" in your panel or video description.

## Soundza

[Soundza](https://soundza.com/) has free sound effects for alerts and transitions, plus music beds and ambience, in WAV and MP3, and a free sound effect generator.
Free for streams and VODs, including monetized ones; no attribution needed.

## LiveCollect

[LiveCollect](https://livecollect.tv) is a web-based Twitch tool that turns subscriptions into collectible on-stream pack openings through an OBS browser source. Viewers can collect cards, track rarities, and build their collection over time.


## PeerFast

[PeerFast](https://diegorbaquero.github.io/PeerFast) is a Free Open-Source Internet speed check,
it runs completely on your PC, it is anonymous, no login nor account required, runs from your browser.

## WindowSwap

- https://window-swap.com

## Vizz.fm

[Vizz.fm](https://vizz.fm) is a free browser-based music visualizer.
Drop the URL into an OBS "Browser Source" and it visualizes your stream's audio.
Includes customizable scenes and savable presets.


## SoundFlick

[SoundFlick](https://soundflick.com/) is a free browser-local audio visualizer and synced lyric video studio.
Exports 16:9, 9:16, and 1:1 1080p MP4s directly in the browser with zero server uploads and no signup required.


## VoiceNotebook

[VoiceNotebook](https://voicenotebook.com) can save transcriptions of your streams in real time automatically for free,
keep transcription logs of past streams!.

Speech to text online, Mac, Windows and Linux integration.
Direct speech input in Windows, Mac and Linux. Voice typing to clipboard.
Free Audio to text transcription (mp3, mp4, Youtube). Android and iOS Apps.


## Tetris Online Multiplayer

- [Tetrio](https://tetr.io) is a free open source online multiplayer with custom rooms that you can use to play with viewers.
  Desktop App for Linux, Windows, Mac.


## Skribbl

- [Skribbl.io](https://skribbl.io) is a free online multiplayer drawing and guessing game that can be used to play with viewers. Rooms can either be randomized or private. Custom drawing prompts can be created in private rooms.


## GeoGuessr

- [GeoGuessr](https://www.geoguessr.com) is an online multiplayer Geography Trivia game that you can use to play with viewers.
  Places to guess are randomized. You must pay to use it, free tier is 1 game per day. Has a dedicated category on Twitch.

See also:
- https://geotips.net
- https://chatguessr.com


## City Guesser

[City Guesser](https://virtualvacation.us/multiplayer) is similar to GeoGuessr but free and uses video with audio instead.
Free multiplayer private rooms with admin customized settings, Streamer mode, no registration required,
people can join by PIN or link, singlePlayer mode, rankings and leaderboard at the end of the game, all game flow has auto timeout,
Kilometer or Miles option, 2x video speed, option to jump back 10 seconds on the video. [Has a dedicated category on Twitch.](https://www.twitch.tv/directory/game/City%20Guesser)

## Keyma

[Keyma.sh](https://keyma.sh) online multiplayer Typing race game where you can go head to head versus players around the world.
[Has a dedicated category on Twitch.](https://www.twitch.tv/directory/game/Keyma.sh)

## JSTris

https://www.twitch.tv/directory/game/Jstris
https://jstris.jezevec10.com

## Mozilla Hubs

https://hubs.mozilla.com


## DuoLingo

- [DuoLingo](https://www.duolingo.com) is a free game app to learn spoken languages that you can use to play with viewers.
  Has a dedicated category on Twitch.

## HigherLower

- http://www.higherlowergame.com


## E-Girls

Do you want to stream a multi-player game and no one of your friends like to play the game?,
you can rent [E-Girls](http://egirl.gg) to play game sessions with you (or [E-Boys](http://egirl.gg)).
The service is NOT Free, you must pay, prices may vary.

## Live Curtain

[Live Curtain](https://livecurtain.com) is a web page that displays a message of your choice, and an optional countdown clock. It's easy to use, whenever you want to show a message to your audience, such as: a 'stream starting soon' screen, or to say you're on a break. Enter your text, choose a theme, and share your browser window in your streaming tool.

## StreamTranslate
[StreamTranslate](https://streamtranslate.live) -
Real-time translated subtitles for Twitch, YouTube, Kick, and TikTok streams in 49 languages through an OBS browser source.

## DubMochi
[DubMochi](https://dubmochi.com/) is a browser-based live captioning and translation overlay for OBS Studio. It turns your microphone into real-time original and translated captions inside an OBS Browser Source, with no local plugin to install.
It supports 16 languages, multilingual speech recognition (for example Japanese and English on the same stream), bilingual layouts, transparent themes, and a custom glossary of up to 50 terms. There is a 30-minute free live trial with no credit card, plus an unlimited free Demo mode for layout testing; paid packs and monthly plans are available after that.

## NoSub

[NoSub](https://nosubapp.com) is a free web player for Twitch and Kick VODs, including sub-only replays the platforms still serve, with the original chat replayed in sync and searchable.

It marks the passages Twitch muted for copyright on the seek bar so you can skip them, shows chapters to jump between games, and cuts shareable clips. No account, nothing to install, available in English, French, Spanish and Portuguese.

## Captions Generator

[Captions Generator](https://captionsgenerator.app/) is a browser-based AI caption and subtitle generator for stream clips, highlights and other videos.
It transcribes speech, lets you edit the text and timing, pick a caption style and translate into 100+ languages, then exports SRT/VTT files or MP4 with burned-in captions. Free plan available (watermarked video exports), Pro $9.99/mo.

## Remove Music from Video

[Remove Music from Video](https://remove-audio.com/tools/remove-music-from-video) by Remove Audio takes the music out of a stream clip and keeps only the voice, for example to rescue a clip that was muted or flagged for copyrighted music before you post it to YouTube or TikTok. Game sound goes with the music, since only speech is kept.
It runs an AI separation model in your desktop browser on WebGPU, so the clip is not uploaded. Free with no account and no watermark for clips up to 15 minutes; an optional paid Cloud mode handles longer videos and phones.

## RaidPort

[RaidPort](https://raidport.tv/?utm_source=github&utm_medium=referral&utm_campaign=building&utm_content=awesome-streaming-tools) is a Twitch channel built as a live gameshow for raids, made for small streamers.
Raid the channel at the end of your stream and your name goes on a wheel that chat spins; whoever it lands on gets raided by the whole channel. Free, no login, nothing to install and no bot in your chat. Opens fall 2026, signups are open now.

## BudgetPixel Design Templates

[BudgetPixel Design Templates](https://budgetpixel.com/design/templates/creators) are free, editable templates for channel art: [YouTube thumbnails](https://budgetpixel.com/design/templates/youtube-thumbnails), banners, profile pictures and social posts for announcing a stream or a new video.
Open one in the browser editor, change the text and swap in your own images, then download a PNG or JPG. Free with a free account; the optional AI designer uses paid credits.

## ScaleReach

[ScaleReach](https://www.scalereach.ai) turns a stream recording, or any long video, into vertical 9:16 clips with AI captions and a face-tracking crop.
Paste a Twitch VOD link, a Kick VOD link or a YouTube link, or upload a file, then pick from the clips it suggests (each has a virality score) and schedule them to Instagram, TikTok and YouTube. There is a one-time free trial with no credit card; trial clips carry a watermark, paid plans do not. Live streams cannot be clipped until they finish, so it works on finished VODs.

## CutoutClip

[CutoutClip](https://backgroundremovervideo.com) removes the background from a clip of a person and gives you a transparent WebM (VP9 with alpha) to add in OBS as a Media Source, for a facecam or presenter overlay without a green screen. It also exports MOV ProRes 4444 with alpha and a green screen MP4.
Free for clips up to 10 seconds, with no sign-up and no watermark. Free uploads are deleted after 24 hours.

## Yap Audio to Text

[Yap Audio to Text](https://yapapp.cc/audio-to-text) turns a stream recording, a downloaded VOD or a clip into text and SRT/VTT subtitles right in the browser, so the video is not uploaded.
Free, with no sign-up.

## Speaker & Headphone Test

[Speaker & Headphone Test](https://theaudiostuff.com/tools/speaker-test/) checks that left and right come from the correct side and that your speakers or headphones are in phase, and sweeps for rattles, so you can confirm your monitoring before going live.
Free, with no sign-up. Runs in the browser.

## setupdoc

[setupdoc](https://setupdoc.com/) checks your microphone (level, clipping, background noise), webcam (light, fps, resolution), speakers, keyboard, mouse and gamepad before you go live, gives a clear verdict for each test and the steps to fix the problem on Windows, macOS, iOS or Android.
Free, no sign-up, no ads, runs in the browser and nothing is recorded or uploaded. (Disclosure: I built this tool.)

## EmoteSize

[EmoteSize](https://emotesize.com/twitch-emote-resizer) is a free browser tool that resizes images and GIFs to Twitch, Discord, Kick and Slack emote sizes.
Files are processed on your device and never uploaded, and each size guide cites the official help page with the date it was read.

## Image Format Converter

[Image Format Converter](https://image-format-converter.com/webp-to-png/) turns a WebP image into a PNG with its transparency kept, or a PNG into WebP or JPEG.
It helps when an emote, badge or overlay graphic arrives as WebP and the upload form asks for a PNG.
The image is converted in the browser and is not uploaded. It takes one still image at a time, up to 20 MB, and refuses animated WebP. Free, no account and no watermark.


## Animated Emote Maker

[Animated Emote Maker](https://animatedemotemaker.com) turns one picture, or a character it designs with you, into a matching set of animated Twitch and Discord emotes, plus sub badges, PNGTuber states and channel panels in the same style.
It also has a free [emote resizer](https://animatedemotemaker.com/twitch-emote-resizer) that exports Twitch, Discord, 7TV and BTTV sizes at once in the browser. New accounts get 3 free credits; after that, one-time credit packs (no subscription required).

## Burncaps Teleprompter

[Burncaps Teleprompter](https://burncaps.app/free-online-teleprompter?utm_source=awesomestreamingtools) is a free browser teleprompter for reading a prepared script while you film: paste it, set the speed in words a minute, mirror it for a teleprompter glass and fill the screen.
It does not record, listen or follow your voice, and the script is never sent or saved. Free, with no sign-up.

## MediaTranscode2

[MediaTranscode2](https://mediatranscode.vercel.app/) compresses stream clips to a target file size or converts one clip into multiple MP4 resolutions. Guests can preview and download the results for free without a watermark. Supported jobs can run on the device, with server processing available for other jobs.

## Video Size Reducer

[Video Size Reducer](https://video-size-reducer.com/) compresses a video to a target file size, such as Discord, email or WhatsApp limits, and returns an H.264 MP4 with no watermark. It takes MP4, MOV, WebM and MKV; compression runs on its servers, nothing to install.
Visitors can try it without signing up; new accounts get 30 one-time free credits, free uploads up to 1 GiB, paid plans from $9.99/mo.

## Plugin Soko-kun

[Plugin Soko-kun](https://soko-kun.a11v.dev/about?lang=en) is a free, unofficial catalog of third-party OBS Studio plugins in 7 languages. Each listed release file is checked against MalwareBazaar, and downloads go directly to GitHub Releases. AI agents such as Claude Code and Codex can search plugins over MCP, and authors can submit their own GitHub repositories. Not affiliated with the OBS Project.

## GIFKit Discord GIF Checker

[GIFKit Discord GIF Checker](https://gifkit.app/discord/cannot-resize-gif/) checks a GIF's format, dimensions, file size and frames against Discord's custom emoji and sticker upload limits, shows what fails when Discord says "Cannot resize GIF", and lets you fix and recheck the file on the same page.
GIFKit also has a [GIF resizer](https://gifkit.app/tools/gif-resizer/) with Discord (128×128) and Twitch (112×112) emote presets. Free, no sign-up, no watermark; files are processed in the browser and never uploaded. The site also sells custom emote sets.

## ClipX

[ClipX](https://clipx.io/tools/twitch-clip-maker) turns a Twitch, Kick or YouTube VOD into vertical clips for TikTok, YouTube Shorts and Reels. Paste the VOD link, and it ranks the best moments, puts your facecam over the gameplay and adds captions you can edit.
Free plan to try it: process, edit and preview clips, and the first export is free. More exports need Pro ($19.99/mo) and have no watermark. For full stream replays there is a [stream highlights generator](https://clipx.io/tools/stream-highlights-generator).

## GetYouTubeTranscript

[GetYouTubeTranscript](https://getyoutubetranscript.com/) pulls the captions of a YouTube video or past livestream as text with timestamps, and exports TXT, SRT or VTT files, which helps when writing show notes, picking clip moments or re-uploading a VOD with subtitles. It can also translate the transcript and summarize the stream with AI.
Visitors can fetch a few transcripts a day without signing up; new accounts get 100 one-time free credits, paid plans from $5/mo.

## TranscriptFetch

[TranscriptFetch](https://transcriptfetch.com) gets the transcript of a YouTube video or past livestream with timestamps, and does the same for TikTok and Instagram videos. When a video has no captions it transcribes the audio. It is an API with a hosted MCP server for AI assistants, which helps when writing show notes or finding clip moments in a VOD.
New accounts get 50 free credits with no card, failed requests cost nothing, and paid plans start at $5/mo. (Disclosure: I work on TranscriptFetch.)

## EasyClippers

[EasyClippers](https://easyclippers.com) clips a Twitch, Kick or YouTube stream while it is still live: it records from the channel link in the cloud, so nothing extra runs on your PC, and turns the moments worth posting into captioned vertical shorts for TikTok, YouTube Shorts and Reels, during the stream (a moment you clip is ready in a couple of minutes), with your facecam over the gameplay. It can post them for you, and it also takes past Twitch and Kick broadcasts. Its Film Studio edits raw footage into finished Shorts and YouTube videos.
Free plan: 30 minutes of streaming every week with no card (720p, small watermark), or a free 1-hour trial with a card; plans from $9.99/mo. Its free [Twitch clip maker](https://easyclippers.com/tools/twitch-clip-maker) and [Kick clip maker](https://easyclippers.com/tools/kick-clip-maker) turn a clip link into a vertical clip with captions.

## cv.cm Tier List Maker

[cv.cm Tier List Maker](https://cv.cm/en/tier-list/) is a free tier list maker in the browser: type names or drop in pictures, drag them into S to D or your own rows, then download a PNG or copy the ranking as text to paste into chat. Handy for ranking games, snacks or viewer suggestions live on stream, and the PNG goes straight into an OBS Image source.
Pictures stay in the browser and nothing is uploaded. No sign-up, available in 8 languages. (Disclosure: I built this tool.)

## Arcanastream

[Arcanastream](https://arcanastream.io) streams your VODs and YouTube videos 24/7 to Twitch, YouTube, Kick or any custom RTMP destination from the cloud, so no PC has to stay on at home. You build the schedule in a timeline studio with overlays and automatic subtitles, it can import new videos from your YouTube channel automatically, viewers vote in chat for the next video, and the stream restarts by itself if it drops.
Paid service, plans from $39/mo. Hosted in Switzerland, interface in English and French.

## RipClip

[RipClip](https://ripclip.org) is a browser app that clips, edits, posts and tracks short-form video. Paste a Kick or Twitch link, or upload any long video, and it finds the moments, frames them on the speaker and captions them word by word. Each clip opens in a multi-track timeline editor. Schedule posts from one calendar, and each post's views come back into the app.
A free plan is available every month, with exports that carry a watermark. Paid plans start at $29.99 a month, with a 7-day trial that does not ask for a card.

## ControllerTest

[ControllerTest](https://controllertest.com/tools/) is a free browser-based controller diagnostics tool to check buttons, sticks, triggers, vibration and stick drift before streaming; no download/sign-up, readings stay local, six languages. Disclosure: I run ControllerTest.com.

## Webcam Test

[Webcam Test](https://bestlatestapps.com/tools/webcam-test/) is a free browser page for checking a camera before going live: it shows a live preview, the real resolution and frame rate the camera delivers, lets you switch between cameras and mirror the view, and takes a snapshot. No sign-up or install. The site shows ads. (Disclosure: I built this tool.)

## SurgeShorts

[SurgeShorts](https://surgeshorts.com) reads the chat of a past YouTube live, Twitch VOD or Kick broadcast, marks where chat reacted most and ranks those moments, and plays each one on the page next to what chat said. Any part of the stream exports as a 9:16 short for TikTok, YouTube Shorts and Reels, or as a 16:9 MP4 for your editor; Twitch and Kick clip links work too. In English, Japanese, Spanish and Portuguese.
Finding where chat reacted is free, with no sign-up. The free plan has a few exports a day, each ending with a 2-second SurgeShorts card; Pro is $19/month (7-day free trial) with no end card and longer clips. (Disclosure: I work on this tool.)

## YapCam Teleprompter

[YapCam Teleprompter](https://yapcam.cc/teleprompter) is a free browser teleprompter that follows your voice: it scrolls your script as you read it aloud, waits when you pause and catches up when you skip a line, using the browser's own speech recognition (Chrome, Edge or Safari). It can also scroll at a fixed speed in any browser, mirror the text for teleprompter glass and fill the screen.
Free, with no sign-up and no ads (the end screen links to our iPhone app); the script stays in your browser. The voice-following engine is open source ([voice-follow](https://github.com/founden-bot/voice-follow), MIT). (Disclosure: we make this tool and the YapCam iPhone app.)

## TwirlPick

[TwirlPick](https://twirlpick.com/) is a free spin wheel and set of random pickers that run in the browser. Press Embed under a wheel to get its address, add it as an OBS Browser Source, and put `?bg=none` before the `#` for a transparent background.
For giveaways, the giveaway and comment pickers draw from a future round of the public drand randomness beacon, so viewers can recheck the winner from a proof link. It does not read chat; you paste the entries or spin it yourself. No account and no watermark. (Disclosure: I publish this tool.)

## CommuDeck

[CommuDeck](https://commudeck.com) is a web app where a streamer builds a trading card game for their community. Cards are made by hand or imported from Twitch emotes, chat members, clips and highlights, from the images, videos and sounds of a Discord server, or from Wikipedia, Deezer or YouTube, and packs drop with Channel Points, subs, gifted subs, Bits, Hype Trains and raids. Each opening plays on stream through one OBS Browser Source; on the game's site, viewers keep an album, trade duplicates, climb the channel's leaderboard and duel each other (duels are in beta). Twitch comes first, and Kick, YouTube and Discord events can open packs too. Available in 13 languages, including English, French and Spanish.
Viewers play for free and nothing in the game is sold to them. The Free plan holds up to 200 cards and shows a small "with CommuDeck" credit on the overlay; the Booster plan (€3.99/month) removes the card limit, and a one-time €50 Founder spot gives one year of the full plan without the credit. (Disclosure: I work on CommuDeck.)

## Audio Visualizer Online

[Audio Visualizer Online](https://audiovisualizeronline.com/) is a free, 100% client-side browser audio visualizer powered by Web Audio API and WebCodecs. It includes a [Live Audio Visualizer](https://audiovisualizeronline.com/live-audio-visualizer) for real-time microphone/audio-reactive visuals as well as 14 additional modes (spectrum bars, radial rings, circular waveform, Spotify Canvas loops, lyric videos, and sound wave art) with local MP4, WebM, PNG, and SVG export.
All audio decoding and video rendering run locally in the browser with zero server uploads, no sign-up, and no watermarks. (Disclosure: I am the creator of Audio Visualizer Online.)

## SPclips

[SPclips](https://spclips.com) is a web app that turns Twitch and Kick clips into 9:16 vertical videos for TikTok, YouTube Shorts and Instagram Reels. Paste a clip link and it finds the webcam, reframes the gameplay and lets you pick one of seven layouts, add word-by-word captions, a hook and the real Twitch chat replayed on the video. The MP4 is rendered in your browser, with nothing to install and no render queue. Free plan with unlimited 720p exports and a small badge; paid plans from €4.99/month remove it and export in 1080p.

## Fake Stream Chat Overlay

[Fake Stream Chat Overlay](https://github.com/RainverseLLC/fake-stream-chat-overlay) is a free, MIT-licensed HTML/CSS template for a scrolling fake live chat in a Twitch, YouTube Live (with Super Chat cards) or TikTok LIVE look. Edit the messages in one HTML file, then add it to OBS as a local Browser Source, or screen-record it on a green or blue background and key it out in CapCut, Premiere or DaVinci Resolve. URL options set the look, background, speed, scale and looping. No build step, no dependencies, no account and no watermark; there is a [live demo](https://rainversellc.github.io/fake-stream-chat-overlay/?style=twitch&bg=dark). Handy for stream intros, skits, tutorials and previewing a layout before going live.
The same team makes [FakeComment](https://fakecomment.net/fake-live-chat), a hosted editor for fake Twitch, YouTube Live, Kick, TikTok LIVE and Instagram Live chats and stream donation alerts: PNG exports are free with no watermark, free videos run up to 15 seconds with a small corner mark, and Pro (from $6.99/month) removes it. (Disclosure: I work on both.)

## EmoteMaker

[EmoteMaker](https://emotemaker.app/) is a free browser-based emote resizer and compressor for Twitch (112/56/28 px PNG & animated GIF, plus 72/36/18 px sub badges under 25 KB), Discord (128 px emoji under 256 KB & 320×320 APNG stickers under 512 KB), and 7TV/BTTV.
All resizing and frame-by-frame GIF re-encoding run locally in your browser with byte-limit meters and 28 px dark/light chat previews—no account or file upload required. It also includes an optional credit-based [AI Emote Maker](https://emotemaker.app/generate/) (10 free credits on sign-in, then one-time packs from $4.99, no subscription).

## YToolkit

[YToolkit](https://ytoolkit.app) is a free set of 114 browser tools for video, audio, image and YouTube creators: compress, trim, merge, resize and convert video, normalize audio and remove noise, generate auto captions with Whisper, and analyze channels and find keywords for YouTube. The media tools run locally with WebAssembly and WebCodecs, so files are not uploaded; no signup, no watermark.

## HookReel

[HookReel](https://hookreel.io/) is a 100% browser-local audio visualizer, synced lyric video maker, MP3-to-MP4 converter, and 9:16 Spotify Canvas studio built with Web Audio API, Canvas 2D, and MediaRecorder so audio files never leave your device. Includes 6 studio looks, 7 live 60fps FFT visualizers, 1-click Auto-Hook Finder (local loudness scan), and Tap-to-Sync bilingual lyrics with free LRC/SRT export. Unlimited 720p exports are free forever with no sign-up or card (small corner mark); optional one-time 1080p packs start at $7.99 ($19.99 for 5 songs, never expire).

## ClipReap

[ClipReap](https://freeaiclipper.com/stream-clipper) is a browser-based AI stream clipper that turns Twitch VODs, YouTube live replays, and long videos into captioned 9:16 vertical shorts with full-frame layouts (Title Bar, Blur Fill, or Center Crop) so game HUDs, slides, and facecams stay uncropped. Free without sign-up for one video a day (up to 15 minutes; preview every clip and save one clip you pick in 720p with a moving ClipReap mark, kept 7 days); optional one-time packs start at $4.99 for 60 minutes (never expire, 1080p clean, kept 90 days) with no subscription required. Also includes a dedicated [Twitch clip maker](https://freeaiclipper.com/twitch-clip-maker) and MIT-licensed local FFmpeg 9:16 recipes in [ai-video-clipper-benchmark](https://github.com/xxrenzhe/ai-video-clipper-benchmark).

## Kit SRT Clip Extractor

[Kit SRT Clip Extractor](https://kit.chcbz.net/tools/clip-subtitle-extract/) takes the existing SRT for a stream recording and the in/out times of one continuous highlight. It trims cues at both boundaries, shifts them to the highlight’s zero point, and downloads a new SRT. It works in the browser with no sign-up, subtitle upload, ads, or watermarks. It does not edit video or join separate clips.


## StemLUFS & stemlufs-cli

[StemLUFS](https://stemlufs.com/loudness-penalty-checker) is a free, zero-upload browser ITU-R BS.1770-4 LUFS and 4x oversampled True Peak (dBTP) meter paired with an open-source zero-dependency MIT Python CLI ([stemlufs-cli](https://github.com/northbeam-dev/stemlufs-cli)) for checking YouTube (-14 LUFS), Twitch, Spotify, and podcast/ACX loudness compliance and clipping before upload. Local browser analysis and the CLI are free with no signup; optional paid cloud DSP mastering starts at $14.90 one-time for 5 tracks (stereo mixes only, no 4-stem separation).
## EmoteFit

[EmoteFit](https://emotefit.com/) crops still images and animated GIFs for Twitch and Discord in your browser. Trim transparent padding and check light and dark chat previews at 28 px for emotes or 18 px for subscriber badges. Download a ZIP of Twitch sizes or a 128 px Discord emoji. Free, no sign-up, uploads, ads or watermarks. (Disclosure: submitted by the EmoteFit team.)

## PitchShiftLab

[PitchShiftLab](https://pitchshiftlab.com/) changes the pitch and tempo of an audio file in your browser, independently of each other. Useful for karaoke and singing streams (move a backing track down a few semitones to fit your voice) or for slowing a song down to learn it on stream. Pitch goes ±12 semitones with cents fine-tuning, tempo 0.5x–2x without changing the key, with an A/B loop and an instant original/processed toggle; export as WAV or MP3. Files are processed locally and not uploaded. Free, no sign-up, ads or watermarks. (Disclosure: submitted by the PitchShiftLab developer.)

## X Downloader

[X Downloader](https://xdownloader.site/) saves public X (Twitter) videos and eligible X broadcast clips as HD MP4 files in your browser, with batch downloading for up to 10 links at once, post screenshots, and local 192 kbps MP3 audio extraction via `ffmpeg.wasm` (no file upload). Useful for pulling public social clips into OBS media sources, stream reaction segments, or cross-platform edits; it also supports YouTube videos and Shorts (up to 1080p), TikTok without watermarks, Instagram and Facebook Reels, and Threads. Free, no sign-up, ads or watermarks. (Disclosure: submitted by the X Downloader maintainer.)

## Offline GIF Editor

[Offline GIF Editor](https://offlinegifeditor.com/) is a 100% client-side browser GIF and clip studio for streamers and community managers: capture screen or video to GIF, compress animated emotes to exact Discord 256 KB and Slack 128 KiB budgets using `gifsicle-wasm`, remove backgrounds, add keyframed blur or kinetic captions, and export WebP, APNG, sprite sheets, or WebCodecs MP4. Free, zero uploads, zero sign-up, zero ads, and zero watermarks. (Disclosure: submitted by the Offline GIF Editor creator.)

## LocalFileKit

[LocalFileKit](https://www.getlocalfilekit.com/) is a set of free file tools that run in your browser, so stream recordings and clips are never uploaded. Compress a video before posting it, turn a short clip into a GIF, or pull the audio out of a VOD as MP3 (the video tools run on FFmpeg.wasm locally). It also compresses, resizes and converts images such as thumbnails and overlays (JPG, PNG, WebP, AVIF, GIF) and merges or splits PDFs. Free, no sign-up. (Disclosure: I built this tool.)

## VideoTranslator.org

[VideoTranslator.org](https://videotranslator.org/) translates stream VODs, YouTube clips, and long-form recordings (up to 120 minutes / 2 GB) into editable subtitles (`SRT`, `VTT`, `ASS`), burned-in bilingual MP4s, and optional [AI voice dubbing](https://videotranslator.org/ai-video-dubbing) across 31 languages with background music ducking. It also includes a permanently free [AI SRT Translator](https://videotranslator.org/tools/srt-translator) (up to 50 cues without sign-up / 500 cues with a free account) and browser-side `FFmpeg.wasm` media converters; full cloud video translation starts with 100 free trial credits + a 2-minute preview and optional non-expiring pay-as-you-go packs from $2. (Disclosure: I built this tool.)

## VTT to SRT & TXT Converter

[VTT to SRT & TXT Converter](https://vimeodownloader.app/tools/vtt-to-srt/) is a free, 100% browser-based, no-upload WebVTT (`.vtt`) to SubRip (`.srt`) and plain-text (`.txt`) subtitle converter. Drop in WebVTT files exported from VODs, recordings, or streaming platforms to strip `WEBVTT`/`NOTE`/`STYLE`/`REGION` headers and `<v>`/`<c>` cue tags, normalize `HH:MM:SS,mmm` timestamps for NLEs and players, or export clean deduplicated `.txt` transcripts from rolling captions. Runs entirely locally in the browser (works offline once loaded), with no sign-up, uploads, ads, or watermarks. (Disclosure: I built this tool.)

## Marly Clip Hook Grader

[Marly Clip Hook Grader](https://marly.studio/tools/clip-hook-grader?utm_source=github&utm_medium=referral) is a free, ad-free, no-signup browser tool for streamers that scores a short clip's opening hook line for filler starts, context dependency, and 3-second retention punch before you post to Shorts, TikTok, or Reels. Part of [Marly Studio](https://marly.studio/?utm_source=github&utm_medium=referral), which also cuts Twitch and Kick VODs into 1080x1920 up-to-60fps vertical MP4 clips (guest VOD jobs are free with no sign-up and carry a small brand watermark; paid plans remove it). (Disclosure: I built this tool.)

## Magic Hour

[Magic Hour](https://magichour.ai) is a browser-based AI video, image, and audio creation and editing platform for creators and streamers. It offers [AI Video Editor](https://magichour.ai/products/ai-video-editor), [Lip Sync](https://magichour.ai/products/lip-sync), image-to-video, talking photo, face swap, and automatic captions/subtitles for turning clips, thumbnails, and stream highlights into ready-to-post videos without local GPU hardware. Basic accounts include 300 signup credits (plus up to 7 daily 100-credit claims), with optional non-expiring credit packs and paid plans. (Disclosure: I am affiliated with Magic Hour.)

## cv.cm Small Text Generator

[cv.cm Small Text Generator](https://cv.cm/en/small-text/) turns what you type into tiny Unicode letters (superscript, subscript or small caps) that paste as plain text into a stream title, chat message, panel or Discord name, and it tells you which letters a style has no tiny version of. The same site has an [upside-down and mirror text](https://cv.cm/en/upside-down-text/) tool and a [Zalgo glitch text](https://cv.cm/en/zalgo-text/) generator with a remover. Free, no account, everything runs in the browser.

## Doodraw PNGtuber Maker & Animated Emote Maker

[Doodraw PNGtuber Maker](https://doodraw.com/pngtuber-maker/) makes a simple PNGTuber in the browser: draw, type or drop a picture for the idle, talking and optional blink states, and the lines get a looping hand-drawn wiggle. Test the mouth with your microphone or a hold-to-talk button, then download transparent APNG or GIF files for veadotube mini, or a sprite sheet for PNGTuber Plus.
The same site has an [Animated Emote Maker](https://doodraw.com/animated-emote-maker/) that turns a drawing or a picture into a wiggling, transparent emote and downloads GIFs at the Discord (128 px) and Twitch (112, 56, 28 px) sizes, with the file size checked against each limit. Both are free, with no account, no watermark and nothing uploaded. (Disclosure: I'm one of the Doodraw developers.)

## SpokesX

[SpokesX](https://www.spokesx.com) is a browser-based AI spokesperson video creation and marketing workspace for creators, streamers, and small teams, featuring reusable AIGC actors, Spokesperson and Prompt video modes (Seedance, Veo, Nano Banana 2), pre-run credit quotes, pre-publish review, and direct MP4 downloads. It also provides six free, no-signup browser tools at [SpokesX Free Video Tools](https://www.spokesx.com/tools) — including a [9:16 Safe Zone & Video Specs Checker](https://www.spokesx.com/tools/short-form-video-specs-checker), [Spokesperson Script Timer](https://www.spokesx.com/tools/ai-spokesperson-script-timer), and [Hook & CTA A/B Test Matrix Planner](https://www.spokesx.com/tools/ai-video-hook-ab-test-matrix-planner) — for Shorts, TikTok, and Reels pre-production QA; AI video generation requires a paid plan starting at $49/month. (Disclosure: I am affiliated with SpokesX.)

## Keguang OBS Timer

[Keguang (刻光)](https://keguang-obs-timer-cn.pages.dev/) is a free Chinese-language editor that exports a countdown as a standalone HTML file for an OBS Browser Source. For short and long breaks, export two files, add each to a separate scene as a new local Browser Source, and enable “Refresh browser when scene becomes active” on both. Each timer restarts when you switch back and works offline. You can set a message to display at zero. Disclosure: I help with outreach for Keguang.

## XXF M3U8 Player

[XXF M3U8 Player](https://xxf.app/tools/m3u8-player/) lets streamers check an HLS feed in a browser before sharing it with viewers. Paste a public playlist URL to inspect playback and buffering, or use the built-in 180p/360p test pattern to check quality switching. Cross-origin streams need compatible CORS headers, and native HLS playback can limit manual quality selection. Free, no account required.

## HLS vs. DASH

[HLS vs. DASH](https://arcmira.com/speech-glossary/captions/hls-vs-dash) is an interactive browser explainer for comparing HTTP Live Streaming and MPEG-DASH manifests, segments, codecs, and adaptive bitrate behavior.

## StreamerRankings

[StreamerRankings](https://streamerrankings.com) is a free statistics and ranking site for Twitch and Kick channels. It has channel profiles with viewer stats and past streams, top lists by game and language, a channel comparison, a raid finder and a game picker. Streamers can claim their profile and add a free OBS browser source that shows their rank and vote link. Browsing needs no account. (Disclosure: I run StreamerRankings.)

## VideoClipper

[VideoClipper](https://videoclipper.co/) is an ad-free, watermark-free browser video clipper for cutting exact timestamp segments from YouTube (including Shorts and completed `/live/` replays), Twitch clips & public VODs, and Kick clips without downloading the full video first. Supports a `youtube.com` → `videoclipper.co` URL shortcut, works on desktop and mobile browsers, and auto-deletes private exports after 24 hours. Guests get 1 free 720p MP4 YouTube clip/day (1–60s, no signup, no watermark); optional one-time credit packs start at $4.99 (no subscription) for 1080p–4K native 60fps, cuts up to 60 minutes, MP3/Opus audio, and 9:16 vertical layouts with auto captions. (Disclosure: I built this tool.)

## Audio Visualizer Online

[Audio Visualizer Online](https://audiovisualizeronline.com/live-audio-visualizer) is a free, zero-signup browser-local audio visualizer powered by Web Audio API, WebGL2 shaders, and WebCodecs. Streamers can run [Live Audio Visualizer](https://audiovisualizeronline.com/live-audio-visualizer) directly from microphone or tab audio in an OBS Browser Source, or export lossless 32-bit RGBA straight-alpha MOV overlays via [Transparent Audio Visualizer](https://audiovisualizeronline.com/transparent-audio-visualizer) with no watermark or server uploads. (Disclosure: I am the creator of Audio Visualizer Online.)

## PepeHost

[PepeHost](https://pepehost.eu/en/) is Minecraft server hosting in Europe, with servers in Germany and Poland, for streamers who want their own server to play on with their Twitch, YouTube or Kick community. It runs on a Pterodactyl web panel with console, file manager, a plugin installer, and extra ports for plugins such as voice chat or a web map. There is a 7-day free test server, and plans start at €0.99 per week. Code PEPEHOST10 adds 10% extra balance to top-ups. Paid, closed source. (Disclosure: I run PepeHost.)

## Dusk Countdown

[Dusk](https://ahmetyxx.github.io/dusk-timer-obs/) makes a local HTML countdown for OBS in English or Turkish. Pick a start time and load the same file in a portrait and a landscape scene. Both reach zero together, even if one source reloads mid-countdown. You can also restart a fixed duration on every scene entry, show your own ending message, or use a transparent background over gameplay.

## TikTok Diamonds Calculator

[TikTok Diamonds Calculator](https://tik.tools/tiktok-diamonds-calculator) converts TikTok LIVE diamonds to USD and back while you type, so you can see what a gift cost the viewer and roughly what it pays you as the streamer. Amounts are estimates before taxes and any agency share. Free, works in the browser, no sign-up.
The same team keeps an open [TikTok gift list](https://github.com/tiktool/tiktok-gift-list) (MIT, JSON and CSV) with coin prices for common gifts and the coins needed for gifter levels 1 to 50, handy for goals and alert thresholds in OBS overlays. (Disclosure: submitted by the TikTools team, the rest of the site also has paid plans.)

## Caught

[Caught](https://caught.studio) clips Twitch, Kick and YouTube streams while they are live, for clippers and streamers. You add a channel once; when it goes live Caught watches chat, and when chat spikes an AI editor judges the moment, cuts it to a vertical 9:16 clip with captions and a hook, and sends it to your phone, about 80 seconds later on median. Each moment is cut five ways so two clippers on the same streamer don't post the same video, and it shows which streamers run paid clipping campaigns. Free plan: one clip every day with no watermark and no card; paid plans from $9.99 a month. (Disclosure: I made Caught.)

## surstreaming

[surstreaming](https://surstreaming.live) reads your TikTok LIVE, Twitch and Kick chat aloud in your browser, with nothing to install. Speech is generated on your own device in 31 languages, and each viewer can have their own voice. It also has overlays and widgets for OBS and TikTok LIVE Studio. Free for 3 hours a week, then €1.99 a month. (Disclosure: submitted by the maker.)

## aiclip

[aiclip](https://clippingaifree.com/) turns long Twitch VODs, podcasts, and YouTube streams into 9:16 Shorts, Reels, and TikTok clips locally in the browser. Zero video uploads, no login, no ads, and no watermarks. Features local audio-peak and scene-cut markers, drag-to-reframe canvas, hook caption overlays, and copy-ready FFmpeg batch commands for multi-hour streams.


## PNGTuber Software

[PNGTuber Software](https://pngtubersoftware.com/) is a free browser-based mic-reactive PNGTuber studio: upload 1 to 4 character PNGs for 4-state blinking and talking, switch expressions with `1`–`9` hotkeys, and tune 2.5D bounce or speaking glow locally via WebAudio with no webcam or sign-up.
One link adds a transparent avatar to OBS as a Browser Source via BroadcastChannel (no green-screen chroma key), or records transparent 1080p60 VP9 WebM clips directly in Chromium browsers. Optional AI character and 2.5D rig generation uses paid credit packs from $6.99. (Disclosure: I built this tool.)

## Relay Pro

[Relay Pro](https://github.com/ItsLimitlezz/Relay-Pro) is a free, open source (AGPL-3.0) server that you run yourself. OBS sends it a landscape and a vertical feed, and it streams each one on to Twitch, YouTube, Kick, Facebook or your own RTMP server, without re-encoding by default. Every platform's chat lands in one list, and overlays are built in. Open beta with no tagged release yet, so you build it with Docker Compose. Instagram, TikTok and X are experimental and can break when those sites change.


## Free Online Teleprompter

[Free Online Teleprompter](https://greenscreenapp.us/tools/online-teleprompter/) is a free teleprompter that runs in the browser. Paste a script, adjust the scrolling speed and font size, and read it in fullscreen, or turn on mirror mode if you read through teleprompter glass. No sign-up is needed, and the script stays in your browser. (Disclosure: submitted by the developer.)

## Moltum

[Moltum](https://moltum.io) is an AI video editor for long recordings. It turns Twitch, Kick and YouTube VODs, podcasts and vlogs into one story-driven YouTube video in chronological order, plus vertical Shorts with word-by-word captions, chapters and thumbnails. It only edits your own footage and does not generate video. Recordings are processed in the cloud. Paid, with a one-time free trial (720p, watermark, no card). (Disclosure: submitted by the founder.)

## CueDocket

[CueDocket](https://payhip.com/b/1d7DJ) compares the original and translated SRT or WebVTT tracks for a stream replay by time, not row number. A split can hide a missing subtitle even if the cue counts match. Check possible gaps and changed numbers, edit the returned text, then export a revised SRT or a time-coded review report. Runs offline as a local HTML file in Chrome or Edge on Windows. US$5 once per user. (Disclosure: submitted by FrameQuill Studio, the maker. AI assisted development and this submission.)

# Twitch Extensions

Few Twitch extensions for tech streams, random order, as example, theres always more on the Twitch catalog.

Something to consider for tech streams is that sometimes the most popular and effective Twitch Extensions for other categories can fail on tech streams,
that tend to have less than 100 viewers, because if the extension is too Bits hungry no one will really use it,
so Twitch Extensions without Bits, at least for basic functionality are preferred.

The Gaming stream extensions are over-saturated, the Tech stream extensions are underrated.

## Exclusive Content for Subscribers

https://dashboard.twitch.tv/extensions/7kodks69rwf64tad7558abd0268uzl-0.0.4

## Streamer Timezone

https://dashboard.twitch.tv/extensions/zowhdiwf4lqqoa99rphz5y38235qxu-0.0.1

## Overlays as Extensions

https://dashboard.twitch.tv/extensions/tdldrg6rlw5eewiwcpxo3dv0obyckc-0.9.1

## GitHub Projects

https://www.twitch.tv/ext/yncbd7i177on3ia536r307nlvt8g1w-0.1.1

## GitHub Repo Browser

https://www.twitch.tv/ext/4pk2cbv7h3ur5j934vhe0gt8a829tj-1.1.2

## GitHub Profile

https://www.twitch.tv/ext/ipthd4t8w0euh9djnycwc4a12e0694-1.1.2

## StackOverflow Profile

https://dashboard.twitch.tv/extensions/e2vjyjiur6ak0mip91qrjnjcliq8n8-1.0.1

# Uptime & Watchtime

https://www.twitch.tv/ext/jk6sz43il0oyzfl8xipehqacw8bchv-1.0.2

## Better Information Panel

https://www.twitch.tv/ext/pp16i51f77pxhwls8tqqo72f5m5ttz-0.4.0

## NicoNico

https://www.twitch.tv/ext/gh70y1spw727ohtgzbhc0hppvq9br2-0.2.0

## Twitter Timeline

https://www.twitch.tv/ext/qcxdzgqw0sd1u50wqtwodjfd5dmkxz-1.0.0

## Latest Followers

https://www.twitch.tv/ext/wb3bnc8np7tdnxj2sfbk0aa3vklulo-1.0.6

## Viewer GeoLocation

https://www.twitch.tv/ext/9zqhb3hba48m0c382uno7k2t74isfi-0.1.4

## Suggestion Box

https://www.twitch.tv/ext/6rh8h42nhnjmirlyxc0w9lbpmeehi0-0.4.2

## Schedule

https://www.twitch.tv/ext/6t1ip2ejuoshyb63c9rq9rvacageuk-0.0.1

## Snow

https://www.twitch.tv/ext/xbfr3j9z0wzaov6bkvaam7wsovlxqj-1.0.0 (Stopped working?)

## Streamer on a Map

https://dashboard.twitch.tv/extensions/1pr3m2sq25u56a8xeg1ntoc5za9mep-1.0.0

## StreamTranslate

https://dashboard.twitch.tv/extensions/b4k0szr4ie1lbgpfrpesbke7on0ty3 - 1.1.0

# Stream Animator

Optional tips and tricks to animate your stream and avoid akward long silences.

- Use Twitch Polls.
- Ban Trolls with zero tolerance.
- Remember people to Follow and Subscribe.
- Use a Chat Bot for Media Requests via Youtube links.
- Have a "Be Right Back" scene with video with music and chat.
- Have a "Starting Soon" scene with video with music, chat and countdown.
- Have a "Stream Ending" scene with video with music, chat and countdown.
- Have a "Technical Difficulties" scene with video with music and chat.
- Think everything in loud voice, describe everything you think and do.
- Thank Lurkers for viewing, in a generic way, do not name them, do not call them out,
  a lot of streamers do not remember this, you can even thank Lurkers on the Starting/Ending/BRB video scenes.
- Have a "Polemic Topic" to chat and opinion about on each stream,
  the more polemic the better, that will bait them to chat.
- The "Viewer Geolocation" Twitch extension is useful to know where viewers are from,
  ask random questions about the country were most viewers watches you from, that will bait them to chat.


## Livestreaming slang: Twitch Glossary

<details>

#### Admin
A role for users on Twitch.
Admins are paid by Twitch to enforce the Terms of Service, review user reports, and to assist in settling disputes around the site.
Their role can be identified in chat via the yellow adorning a badge alongside their name.

#### Affiliate
A voluntary designation given to particular Twitch channels that have met a certain set of requirements that grants the channel features above that of a regular user.
Current features are mainly limited to the ability to collect bits through Cheering (as well as priority placement in the transcoding queue), but will eventually expand into limited subscriptions, ad revenue, and game sales. Affiliate invitations are provided automatically, once a channel meets the requirements.

#### Bits
A single unit of the currency provided to a broadcaster by a viewer.
Bits are purchased by viewers at a rate dictated by Twitch using real-world money, and then can be given to broadcasters by way of Cheering.
Broadcasters, in turn, receive one cent per bit provided.
Bits can only be given to broadcasters that are either Partnered or Affiliated, and then only those who have enabled the feature for their channels.

#### Bitrate
The rate at which data is being sent to Twitch from a broadcaster, typically measured in kilobits per second.
The higher the rate, the more data will make it to Twitch for each second of a stream, which means the content can be viewed at higher resolutions and frame rate.
Bitrates are typically limited by an Internet Service Provider (ISP), which can hamper a streamer's ability to broadcast at high rates, as well as prevent viewers from viewing high bitrate streams.

#### Bot
An automated user generally used to enhance the Chat experience.
Bots can be used to moderate, provide alerts, and give interactivity to viewers in various ways.

#### ViewBotting
An illicit method of boosting concurrent viewer numbers by creating synthetic viewers to "watch" a broadcast.
Botting services can be bought by the broadcaster, but can also be used maliciously against a broadcaster to cast doubt on their viewership.
Also known as Botting.

#### Broadcaster
An individual that streams data from their device to Twitch in order to allow viewers to view their content.
Also known as the Streamer.

#### Capture Card
An electronic device that allows a user to capture the view of another device,
such as a gaming console or another computer, so that it may be used for broadcasting or recording.
Capture cards can either be external (connected to a PC via USB or other port outside the PC) or
internal (connected directly to the computer's motherboard, typically via PCIe), and can contain a variety of potential inputs.

#### Chat
A live chatroom accompanying a channel.
All users are able to view the Chat, but only users with an account may submit messages for others to see.
The Chat can be moderated by the broadcaster themselves, automated systems (like Twitch's Auto-Mod, or 3rd party "bots"),
moderators designated by the broadcaster, and admins, global moderators, and Staff members from Twitch itself.
The Chat will support text-based messages, as well as emotes approved by Twitch.
These emotes can be global emotes to be used all around Twitch, or
channel-specific emotes provided by subscriptions, Twitch Crates, or through unofficial extensions like BTTV.

#### Cheer Badge
A badge provided to users that have given certain amounts of bits overall to a given channel.
As a user provides more bits, their badge will evolve.
Partnered broadcasters can create custom Cheer Badges for their channel,
whereas Affiliated broadcasters use the default icons.

#### Cheering
The process by which a user gives bits to a broadcaster.
Cheering is accomplished via the chat, and can be accompanied by text, emotes (known as "cheermotes"), or both.
To cheer, a user types the phrase `CheerX`, where the X represents the desired number of bits the user wishes to cheer.
Once cheered, a viewer's bits balance decrements appropriately.

#### Clips
A feature on Twitch that enables users to create short videos of a particular livestream, either while live or afterwards.
These videos can be easily spread via social media, and lead back to the originator's content when shared.

#### Communities
An additional tag broadcasters can use to better describe their type of content.
Besides the stream title and game selection, the broadcaster can select (or create!)
a community to place their channel in, and when they go live, their channel will appear within that community page.
Popular communities include varietystreaming, positivity, game-specific tags, speedrunning, etc.
The Creative side of Twitch also depends on this system, giving broadcasters the option to describe their craft (like food, digitalart, etc.)

#### Concurrent Viewers
The number of devices viewing a broadcast simultaneously.
The term is usually dealt with in terms of live concurrent (how many viewers a broadcaster has at that moment),
peak concurrent (the highest number of viewers a broadcaster has in a timespan),
and average concurrent (average number of viewers at a certain rate).

#### Directory
The location on Twitch at which users may find live channels streaming under certain categories.
Game Directories classify the channels by game (from highest live concurrent viewership to lowest),
while Community Directories classify the channels by self-described labels (from highest live concurrent viewership to least).

#### Discord
A conversational tool used by many streamers and gaming enthusiasts to interact with another outside of Twitch or other social media.
Each Discord server is made to match some purpose, such as a place to congregate for followers of a particular channel, or individuals sharing a common interest.
These servers contain text and voice channels, which can be themed to match the genre of conversation.

#### Emotes
Small pictures that can be embedded within text-based messages in Chat.
Emotes (or Emoticons) can be accessed by typing a specific, case-sensitive phrase (like Grey Face, with no space).
Some emotes are available for all users on Twitch (known as Global Emotes), while many are locked behind channel-specific subscriptions.
If a user subscribes to a channel, they may use the channel's emotes throughout the rest of Twitch.
Popular extensions like BTTV can also add additional emote functionality,
by converting unofficial emote phrases into images that can only be seen by other users of said extensions.

#### Follow
A method of signing up with a channel so that the user will receive alerts (if requested) of when a channel is live.
Followed channels will be displayed on a user's channel page, as well as a list of the users that follow their channel.

#### Frame
A single image that, when ran in conjunction with other images, forms a moving picture.
A stream will typically run at a rate of 30 to 60 frames per second (FPS) to create a fluid video.
If the streaming device has difficulty encoding frames at any point,
or if the connection between the streaming device and Twitch servers is disrupted,
the stream will begin to skip some frames in order to compensate, otherwise known as dropping frames.

#### Friend
A user that accepted a friend request from another user.
A Friend will be alerted when another friend enters a channel they're in,
as well as will be provided with their status on Twitch (online/busy/idle, streaming, etc.).

#### Global Moderator
A role for users on Twitch.
Global Moderators are unpaid volunteers selected by Twitch, and have access to moderator tools across all channels.
Their role can be identified in chat via the dark green badge containing an axe alongside their name.

#### Highlights
A method by which broadcasters and editors can make VODs out of VODs.
These VODs have no expiration date, and can be viewed by anyone visiting the channel.

#### Host
A method of providing support to another channel, where a broadcaster's channel acts as a portal to another channel's live broadcast.
Any viewers that the host's channel has at the time will be applied to the concurrent viewership of the hosted.
For this reason, hosts are frequently used as a part of Raiding.
To host a channel, a broadcaster must type `/host username` in their own chat.
If a channel is hosted while a broadcast is ongoing, the host will deactivate once the channel goes offline.

#### Lurker
An informal nickname given to users who view a broadcast without actively interacting with the Chat.

#### Marathons
A stream or series of streams that emphasize the length of time as a test of endurance.
Some may feature one game activity, while others may only have a loose theme connecting the variety of content.
Marathons are frequently used as fundraisers for charities or projects for the broadcaster.

#### Moderator
A role for users on Twitch.
Moderators are chosen by a broadcaster, and are responsible for enforcing rules within a channel's chat.
A Moderator has the power to purge (remove all messages from a specific user),
time out (prevent a user from sending messages to the chat for a specified amount of time),
and ban (prevent a user from sending messages permanently) in order to maintain order.
Their role can be identified in chat via the bright green badge containing a sword alongside their name.

#### Overlay
An image or a series of images that are placed over the main content of a broadcast.
Typical Overlay components include the name of the streamer, aesthetic borders and flair,
information about donations/social media/follows/various other stats, space for a webcam, and more.

#### Panels
A series of subsections below a channel's video player that can be used to convey whatever information the broadcaster chooses.
Each panel can contain a picture that can be linked to another page, if desired.
Typical panels include a description of the channel, links to social media, a method of giving money to the broadcaster, channel rules, and more.

#### Partner
A designation provided to channels that meet certain requirements, which provides a multitude of features to the broadcaster,
including the ability to collect subscription fees, ad revenue, and bits, as well as receive guaranteed Transcoding servers,
priority placement into beta featured programs, and more.
The requirements for Partnership vary from channel to channel, and are reviewed only when a channel applies for the opportunity.
Partners are required to stream at least 12 days per month.

#### Prime
A subscription service made via Amazon Prime.
For a recurring rate, users can receive a handful of Twitch-specific benefits,
including Ads removal, free subscriptions, free games, free badges, and more.
Viewers with Prime can subscribe to a streamer for free.

#### Raid
The process in which a broadcaster directs their viewers to spam messages as they join another channel simultaneously, akin to a flash mob.
broadcasters use Raids to support each other with large influxes of viewership, usually when the raid leader has finished their stream.

#### Staff
A role on for users on Twitch.
Staff members are users that are employed throughout Twitch,
and can be spotted in chat via the black badge containing a wrench alongside their name.

#### Streaming
The process by which a broadcaster uses a program to transmit images and sound from their device to Twitch, and therefore allow others to view.

#### Subscription
A monthly payment users can make to Partnered channels in exchange for emotes and other benefits that vary from channel to channel.
Users can choose to pay $4.99 USD, $9.99 USD, or $24.99 USD if the option has been provided by the channel,
and each provide a percentage back to the channel owner.

#### Team
A group of channels on Twitch.
Partnered channels can create Teams to work together alongside other channels, Partnered or not, to better assist in growth and community building.

#### Transcoding
The method by which Twitch can reduce the original quality of a broadcaster's stream in order to allow more devices to view it.
Some viewers may not be able to view a broadcaster's stream at the original bitrate provided, and so by reducing the quality,
Twitch can reduce the bitrate needed to view it by the user.

#### Turbo
Similar to Prime. Provides the same features as Prime, at a higher cost.

#### Verified
A badge provided to Partnered channels that can be seen in any chat on Twitch.
The Verified badge is purple, and contains a check mark.

#### Video on Demand (VOD)
A previously-recorded video that is viewable on Twitch.
Streams on Twitch can generate recorded VODs on Twitch, if requested, to serve as a location for viewers to catch streams they either missed or wished to see again.
VODs can also be uploaded to Twitch manually by a user.
VODs can be named and provided with thumbnails by the broadcaster and their editors, and can be viewed by anyone visiting the channel.
Stream recordings on standard channels will be automatically deleted 14 days after the stream occurred,
while Partners and users that have Prime or Turbo can keep them for 60 days.
Highlighted and uploaded VODs will remain on the site until the owner deletes them.

#### Whisper
A private message sent to users that can only be seen by those involved.
A whisper may be viewed within the Chat, as well as separate windows generated when a whisper is attempted.

#### Lurker
Someone who watches the stream but doesn't actively participate in chat.

</details>


# Disclaimer

Cringe warning, some of the info are copy-pasted from unusual places like dead blogs or the waybackmachine or similar,
so some are kind of cringe and poorly redacted, feel free to send Pull Request to improve grammar, punctuation, and wording.


# Donate

<details> 
<summary title="Send Bitcoin"><kbd> Bitcoin BTC </kbd></summary>

**BEP20 Binance Smart Chain Network BSC**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
**BTC Bitcoin Network**
```
1Pnf45MgGgY32X4KDNJbutnpx96E4FxqVi
```
</details>

<details> 
<summary><kbd> Ethereum ETH </kbd> <kbd> Dai DAI </kbd> <kbd> Uniswap UNI </kbd> <kbd> Axie Infinity AXS </kbd> <kbd> Smooth Love Potion SLP </kbd> </summary>

**BEP20 Binance Smart Chain Network BSC**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
**ERC20 Ethereum Network**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
</details>
<details> 
<summary title="Send Tether"><kbd> Tether USDT </kbd></summary>

**BEP20 Binance Smart Chain Network BSC**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
**ERC20 Ethereum Network**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
**TRC20 Tron Network**
```
TWGft53WgWvH2mnqR8ZUXq1GD8M4gZ4Yfu
```
</details>
<details> 
<summary title="Send Solana"><kbd> Solana SOL </kbd></summary>

**BEP20 Binance Smart Chain Network BSC**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
**SOL Solana Network**
```
FKaPSd8kTUpH7Q76d77toy1jjPGpZSxR4xbhQHyCMSGq
```
</details>
<details> 
<summary title="Send Cardano"><kbd> Cardano ADA </kbd></summary>

**BEP20 Binance Smart Chain Network BSC**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
**ADA Cardano Network**
```
DdzFFzCqrht9Y1r4Yx7ouqG9yJNWeXFt69xavLdaeXdu4cQi2yXgNWagzh52o9k9YRh3ussHnBnDrg7v7W2hSXWXfBhbo2ooUKRFMieM
```
</details>
<details> 
<summary title="Send Sandbox"><kbd> Sandbox SAND </kbd> <kbd> Decentraland MANA </kbd></summary>

**ERC20 Ethereum Network**
```
0xb78c4cf63274bb22f83481986157d234105ac17e
```
</details>
<details> 
<summary title="Send Algorand"><kbd> Algorand ALGO </kbd></summary>

**ALGO Algorand Network**
```
WM54DHVZQIQDVTHMPOH6FEZ4U2AU3OBPGAFTHSCYWMFE7ETKCUUOYAW24Q
```
</details>

<details> 
<summary title="Send via Binance Pay"> Binance </summary>
  
https://pay.binance.com/en/checkout/e92e536210fd4f62b426ea7ee65b49c3
</details>
<details>
<summary title="Send via Lemon"> Lemon </summary>
  
**LemonTag**
```
$juancarlospaco
```
</details>


# Contributing

- At least Tweet-sized documentation must be provided, so people can understand what it is.
- No Ads, Watermarks, or similar on the contributed resources, to keep it clean for everyone.
- You can link to your pages and add explicit credit on documentation of such resources.
- Basically the resources contributed here must be clean, if you want to link your page and charge for premium resources there, is Ok, but resources on this repo must be clean.


[  ⬆️  ⬆️  ⬆️  ⬆️  ](#table-of-contents "Go to top")


# Stars

![](https://starchart.cc/juancarlospaco/awesome-streaming-tools.svg)
:star: [@juancarlospaco](https://github.com/juancarlospaco '2022-02-16')	
:star: [@allanice001](https://github.com/allanice001 '2022-02-24')	
:star: [@TheVakman](https://github.com/TheVakman '2022-02-27')	
:star: [@DarkMetatron](https://github.com/DarkMetatron '2022-03-07')	
:star: [@bonohub13](https://github.com/bonohub13 '2022-03-11')	
:star: [@NEEROL](https://github.com/NEEROL '2022-03-18')	
:star: [@raspi](https://github.com/raspi '2022-03-26')	
:star: [@pjlahaie](https://github.com/pjlahaie '2022-04-02')	
:star: [@ortega-isai](https://github.com/ortega-isai '2022-04-09')	
:star: [@RealJustMe](https://github.com/RealJustMe '2022-04-27')	
:star: [@AlanBeII](https://github.com/AlanBeII '2022-04-27')	
:star: [@develooper1994](https://github.com/develooper1994 '2022-05-05')	
:star: [@ChristianFrisson](https://github.com/ChristianFrisson '2022-05-07')	
:star: [@paperManu](https://github.com/paperManu '2022-05-07')	
:star: [@LeWarpy](https://github.com/LeWarpy '2022-05-08')	
:star: [@MaxSonicDev](https://github.com/MaxSonicDev '2022-05-08')	
:star: [@vlnk](https://github.com/vlnk '2022-05-09')	
:star: [@a-y-u-s-h](https://github.com/a-y-u-s-h '2022-05-17')	
:star: [@Tower450](https://github.com/Tower450 '2022-05-31')	
:star: [@jmakhack](https://github.com/jmakhack '2022-06-04')	
:star: [@ant0n-anon](https://github.com/ant0n-anon '2022-06-08')	
:star: [@ant0n-anon](https://github.com/ant0n-anon '2022-06-15')	
:star: [@FSharpCSharp](https://github.com/FSharpCSharp '2022-06-30')	
:star: [@MattiaPell](https://github.com/MattiaPell '2022-07-04')	
:star: [@jonathan-davies-uk](https://github.com/jonathan-davies-uk '2022-08-15')	
:star: [@jogerj](https://github.com/jogerj '2022-08-22')	
:star: [@shadowro14](https://github.com/shadowro14 '2022-08-27')	
:star: [@onkelsofus](https://github.com/onkelsofus '2022-08-28')	
:star: [@CelestialReaver](https://github.com/CelestialReaver '2022-09-04')	
:star: [@ilyazub](https://github.com/ilyazub '2022-09-16')	
:star: [@madewithlinux](https://github.com/madewithlinux '2022-09-17')	
:star: [@colingourlay](https://github.com/colingourlay '2022-09-20')	
:star: [@edinella](https://github.com/edinella '2022-09-20')	
:star: [@maiconcarraro](https://github.com/maiconcarraro '2022-09-21')	
:star: [@devJimmyboy](https://github.com/devJimmyboy '2022-09-21')	
:star: [@radiusgreenhill](https://github.com/radiusgreenhill '2022-09-22')	
:star: [@watdafawx](https://github.com/watdafawx '2022-09-30')	
:star: [@tomdevlive](https://github.com/tomdevlive '2022-10-01')	
:star: [@Damilo0laKarp](https://github.com/Damilo0laKarp '2022-10-02')	
:star: [@keeganmccallum](https://github.com/keeganmccallum '2022-10-13')	
:star: [@zare88](https://github.com/zare88 '2022-10-17')	
:star: [@fieu](https://github.com/fieu '2022-10-23')	
:star: [@etrusci-org](https://github.com/etrusci-org '2022-10-26')	
:star: [@gumbolastima](https://github.com/gumbolastima '2022-10-29')	
:star: [@L0rdShrek](https://github.com/L0rdShrek '2022-10-30')	
:star: [@badkarmaMCMXCII](https://github.com/badkarmaMCMXCII '2022-11-02')	
:star: [@schniggie](https://github.com/schniggie '2022-11-10')	
:star: [@adlihm](https://github.com/adlihm '2022-11-14')	
:star: [@DTubbs](https://github.com/DTubbs '2022-11-25')	
:star: [@luizeof](https://github.com/luizeof '2022-11-26')	
:star: [@daweedkob](https://github.com/daweedkob '2022-11-26')	
:star: [@sorousherafat](https://github.com/sorousherafat '2022-11-27')	
:star: [@REL1G405](https://github.com/REL1G405 '2022-12-05')	
:star: [@SplinterGP](https://github.com/SplinterGP '2022-12-11')	
:star: [@rcy1314](https://github.com/rcy1314 '2022-12-11')	
:star: [@themorya](https://github.com/themorya '2022-12-11')	
:star: [@Fiberian1981](https://github.com/Fiberian1981 '2022-12-14')	
:star: [@weblot](https://github.com/weblot '2022-12-18')	
:star: [@JunhuaLiu0](https://github.com/JunhuaLiu0 '2022-12-20')	
:star: [@vensauro](https://github.com/vensauro '2023-01-01')	
:star: [@PuffinRub](https://github.com/PuffinRub '2023-01-02')	
:star: [@roushjosh](https://github.com/roushjosh '2023-01-05')	
:star: [@prime-optimal](https://github.com/prime-optimal '2023-01-10')	
:star: [@fsouzas](https://github.com/fsouzas '2023-01-15')	
:star: [@Sandalots](https://github.com/Sandalots '2023-01-18')	
:star: [@abougouffa](https://github.com/abougouffa '2023-01-19')	
:star: [@drewbitt](https://github.com/drewbitt '2023-01-20')	
:star: [@tttxxx](https://github.com/tttxxx '2023-02-03')	
:star: [@hcvst](https://github.com/hcvst '2023-02-05')	
:star: [@TenviLi](https://github.com/TenviLi '2023-02-06')	
:star: [@vuvuvu](https://github.com/vuvuvu '2023-02-07')	
:star: [@HyperPigeon](https://github.com/HyperPigeon '2023-02-08')	
:star: [@stonerchickttv](https://github.com/stonerchickttv '2023-02-08')	
:star: [@Robbankz](https://github.com/Robbankz '2023-02-25')	
:star: [@danieldatri](https://github.com/danieldatri '2023-03-20')	
:star: [@404matt](https://github.com/404matt '2023-03-20')	
:star: [@inoicouldalwaysturn2u](https://github.com/inoicouldalwaysturn2u '2023-03-21')	
:star: [@peterspat](https://github.com/peterspat '2023-04-09')	
:star: [@melaphor](https://github.com/melaphor '2023-04-19')	
:star: [@recordlight](https://github.com/recordlight '2023-04-26')	
:star: [@victorfontes](https://github.com/victorfontes '2023-04-27')	
:star: [@ryanr14](https://github.com/ryanr14 '2023-04-27')	
:star: [@seb86](https://github.com/seb86 '2023-04-27')	
:star: [@davidsmorais](https://github.com/davidsmorais '2023-04-27')	
:star: [@oatovar](https://github.com/oatovar '2023-04-28')	
:star: [@Dexus](https://github.com/Dexus '2023-05-02')	
:star: [@Kensingtonn](https://github.com/Kensingtonn '2023-05-02')	
:star: [@nexnc](https://github.com/nexnc '2023-05-03')	
:star: [@12hummer34](https://github.com/12hummer34 '2023-05-12')	
:star: [@kaban001](https://github.com/kaban001 '2023-05-28')	
:star: [@VitalyAnkh](https://github.com/VitalyAnkh '2023-06-04')	
:star: [@borbe7](https://github.com/borbe7 '2023-06-06')	
:star: [@KesarBrown](https://github.com/KesarBrown '2023-06-08')	
:star: [@aprkwiki](https://github.com/aprkwiki '2023-06-12')	
:star: [@sylverr](https://github.com/sylverr '2023-06-20')	
:star: [@Berserk-Guppies](https://github.com/Berserk-Guppies '2023-06-20')	
:star: [@HimoriK](https://github.com/HimoriK '2023-06-20')	
:star: [@subsidedmonster](https://github.com/subsidedmonster '2023-06-25')	
:star: [@Binnette](https://github.com/Binnette '2023-06-27')	
:star: [@Strauss1989](https://github.com/Strauss1989 '2023-06-30')	
:star: [@abs1256](https://github.com/abs1256 '2023-07-05')	
:star: [@abdulelakiri](https://github.com/abdulelakiri '2023-07-07')	
:star: [@yaaama](https://github.com/yaaama '2023-07-08')	
:star: [@austinsonger](https://github.com/austinsonger '2023-07-09')	
:star: [@drunkod](https://github.com/drunkod '2023-07-18')	
:star: [@Chloramine](https://github.com/Chloramine '2023-07-21')	
:star: [@shandanjay](https://github.com/shandanjay '2023-08-04')	
:star: [@hugmatj](https://github.com/hugmatj '2023-08-07')	
:star: [@arbal](https://github.com/arbal '2023-08-08')	
:star: [@benbyy](https://github.com/benbyy '2023-08-11')	
:star: [@Arcane-Mechanista](https://github.com/Arcane-Mechanista '2023-08-15')	
:star: [@NiceygyLive](https://github.com/NiceygyLive '2023-08-31')	
:star: [@lain808](https://github.com/lain808 '2023-09-11')	
:star: [@0rhan](https://github.com/0rhan '2023-09-14')	
:star: [@4x10m](https://github.com/4x10m '2023-09-14')	
:star: [@szmyty](https://github.com/szmyty '2023-09-15')	
:star: [@mbledkowski](https://github.com/mbledkowski '2023-09-17')	
:star: [@TOWUK](https://github.com/TOWUK '2023-09-21')	
:star: [@ShuzhaoXie](https://github.com/ShuzhaoXie '2023-09-27')	
:star: [@QuantumScribble](https://github.com/QuantumScribble '2023-10-02')	
:star: [@incacolor](https://github.com/incacolor '2023-10-31')	
:star: [@matiasdieztj](https://github.com/matiasdieztj '2023-11-01')	
:star: [@hashem222](https://github.com/hashem222 '2023-11-02')	
:star: [@deandrawashere](https://github.com/deandrawashere '2023-11-13')	
:star: [@honeyspoon](https://github.com/honeyspoon '2023-11-13')	
:star: [@Ferulaindig](https://github.com/Ferulaindig '2023-11-16')	
:star: [@Tweezii](https://github.com/Tweezii '2023-11-16')	
:star: [@BlackyWhoElse](https://github.com/BlackyWhoElse '2023-11-17')	
:star: [@turdfurgeson78](https://github.com/turdfurgeson78 '2023-11-22')	
:star: [@devjusty](https://github.com/devjusty '2023-11-29')	
:star: [@GarageMech](https://github.com/GarageMech '2023-12-02')	
:star: [@jedichrome](https://github.com/jedichrome '2023-12-07')	
:star: [@m0chimxchi](https://github.com/m0chimxchi '2023-12-10')	
:star: [@Lehamelexxe](https://github.com/Lehamelexxe '2023-12-14')	
:star: [@aeongdesu](https://github.com/aeongdesu '2023-12-15')	
:star: [@AndyMathias](https://github.com/AndyMathias '2023-12-21')	
:star: [@skylerfrags](https://github.com/skylerfrags '2024-01-03')	
:star: [@faraz](https://github.com/faraz '2024-01-10')	
:star: [@EchoRickZz](https://github.com/EchoRickZz '2024-01-11')	
:star: [@arosesiejdev](https://github.com/arosesiejdev '2024-01-12')	
:star: [@ishan-marikar](https://github.com/ishan-marikar '2024-01-15')	
:star: [@midonasser](https://github.com/midonasser '2024-01-22')	
:star: [@bobdigga](https://github.com/bobdigga '2024-02-06')	
:star: [@LuisFigueiredo](https://github.com/LuisFigueiredo '2024-02-06')	
:star: [@wannabe-webdev](https://github.com/wannabe-webdev '2024-02-06')	
:star: [@megdtay86](https://github.com/megdtay86 '2024-02-07')	
:star: [@GL-Red](https://github.com/GL-Red '2024-02-23')	
:star: [@DeepFal](https://github.com/DeepFal '2024-02-27')	
:star: [@notdaniel](https://github.com/notdaniel '2024-03-05')	
:star: [@oguzakd](https://github.com/oguzakd '2024-03-16')	
:star: [@krzemienski](https://github.com/krzemienski '2024-03-18')	
:star: [@21Klawton](https://github.com/21Klawton '2024-04-01')	
:star: [@zhengyangz1007](https://github.com/zhengyangz1007 '2024-04-17')	
:star: [@ouor](https://github.com/ouor '2024-04-23')	
:star: [@SeductiveSeaweed](https://github.com/SeductiveSeaweed '2024-05-08')	
:star: [@svg153](https://github.com/svg153 '2024-05-10')	
:star: [@LetsMakeaTulpa](https://github.com/LetsMakeaTulpa '2024-05-15')	
:star: [@Evergowst](https://github.com/Evergowst '2024-05-20')	
:star: [@sirius-y123](https://github.com/sirius-y123 '2024-05-28')	
:star: [@Astolfo2001](https://github.com/Astolfo2001 '2024-05-28')	
:star: [@itscharukadeshan](https://github.com/itscharukadeshan '2024-06-05')	
:star: [@xrockat](https://github.com/xrockat '2024-06-13')	
:star: [@w00-die](https://github.com/w00-die '2024-06-20')	
:star: [@m3mph1z789](https://github.com/m3mph1z789 '2024-06-26')	
:star: [@benjohnston](https://github.com/benjohnston '2024-06-27')	
:star: [@PedrocaaZ](https://github.com/PedrocaaZ '2024-06-28')	
:star: [@ranjian0](https://github.com/ranjian0 '2024-07-02')	
:star: [@2Lias](https://github.com/2Lias '2024-07-04')	
:star: [@GitUrun](https://github.com/GitUrun '2024-07-04')	
:star: [@TIFFAbean](https://github.com/TIFFAbean '2024-07-08')	
:star: [@Its-Lex](https://github.com/Its-Lex '2024-07-16')	
:star: [@Chronyxt](https://github.com/Chronyxt '2024-07-27')	
:star: [@rickninja765](https://github.com/rickninja765 '2024-08-18')	
:star: [@squidboi666](https://github.com/squidboi666 '2024-08-23')	
:star: [@syphrpunk](https://github.com/syphrpunk '2024-08-30')	
:star: [@fernbacher](https://github.com/fernbacher '2024-09-02')	
:star: [@DEV-MalletteS](https://github.com/DEV-MalletteS '2024-09-09')	
:star: [@p00pcvm](https://github.com/p00pcvm '2024-09-18')	
:star: [@NeelPatra](https://github.com/NeelPatra '2024-09-21')	
:star: [@patchradford](https://github.com/patchradford '2024-09-24')	
:star: [@icedream](https://github.com/icedream '2024-10-06')	
:star: [@Cosby5](https://github.com/Cosby5 '2024-10-07')	
:star: [@Azazelrus](https://github.com/Azazelrus '2024-10-21')	
:star: [@WuhDaFak](https://github.com/WuhDaFak '2024-10-21')	
:star: [@HKFTV](https://github.com/HKFTV '2024-11-01')	
:star: [@Mudkipboo](https://github.com/Mudkipboo '2024-11-01')	
:star: [@CavalierKnite](https://github.com/CavalierKnite '2024-11-01')	
:star: [@Justin-Schmitz](https://github.com/Justin-Schmitz '2024-11-02')	
:star: [@DracoMan671](https://github.com/DracoMan671 '2024-11-06')	
:star: [@ared469](https://github.com/ared469 '2024-11-11')	
:star: [@Gakurankuran](https://github.com/Gakurankuran '2024-11-20')	
:star: [@luiskba40](https://github.com/luiskba40 '2024-11-24')	
:star: [@Pent](https://github.com/Pent '2024-11-26')	
:star: [@Blu3Coding](https://github.com/Blu3Coding '2024-11-30')	
:star: [@HridayAgg](https://github.com/HridayAgg '2024-12-08')	
:star: [@sametaor](https://github.com/sametaor '2024-12-09')	
:star: [@CMD-reverse](https://github.com/CMD-reverse '2024-12-14')	
:star: [@dexit](https://github.com/dexit '2024-12-15')	
:star: [@justicelee](https://github.com/justicelee '2024-12-16')	
:star: [@ervinjay](https://github.com/ervinjay '2024-12-20')	
:star: [@usmc2033](https://github.com/usmc2033 '2024-12-21')	
:star: [@irockdude554](https://github.com/irockdude554 '2025-01-05')	
:star: [@MrMisfit5150](https://github.com/MrMisfit5150 '2025-01-06')	
:star: [@MahmaPuu](https://github.com/MahmaPuu '2025-01-08')	
:star: [@WhyWolfie](https://github.com/WhyWolfie '2025-01-14')	
:star: [@vemorith](https://github.com/vemorith '2025-01-14')	
:star: [@SiriusV21](https://github.com/SiriusV21 '2025-01-22')	
:star: [@gn0b0dy](https://github.com/gn0b0dy '2025-01-27')	
:star: [@davidldennison](https://github.com/davidldennison '2025-01-27')	
:star: [@NuriEraySahin](https://github.com/NuriEraySahin '2025-02-03')	
:star: [@danger-crypt](https://github.com/danger-crypt '2025-02-08')	
:star: [@luascfl](https://github.com/luascfl '2025-02-10')	
:star: [@baileyraetz1](https://github.com/baileyraetz1 '2025-03-01')	
:star: [@Bigguysahaj](https://github.com/Bigguysahaj '2025-03-23')	
:star: [@trinhminhtriet](https://github.com/trinhminhtriet '2025-03-27')	
:star: [@andreswebs](https://github.com/andreswebs '2025-04-08')	
:star: [@tomij2k](https://github.com/tomij2k '2025-04-15')	
:star: [@JamesAlfonse](https://github.com/JamesAlfonse '2025-04-29')	
:star: [@fbrunosf](https://github.com/fbrunosf '2025-05-01')	
:star: [@vnxcnt](https://github.com/vnxcnt '2025-05-10')	
:star: [@BarkBarklington](https://github.com/BarkBarklington '2025-05-14')	
:star: [@breaking153](https://github.com/breaking153 '2025-05-15')	
:star: [@galsfw](https://github.com/galsfw '2025-05-16')	
:star: [@xyself](https://github.com/xyself '2025-05-16')	
:star: [@cybersader](https://github.com/cybersader '2025-05-18')	
:star: [@duhongming1990](https://github.com/duhongming1990 '2025-05-21')	
:star: [@6uhrmittag](https://github.com/6uhrmittag '2025-05-22')	
:star: [@florianamette](https://github.com/florianamette '2025-06-03')	
:star: [@therealmanbro](https://github.com/therealmanbro '2025-06-04')	
:star: [@erinspc4](https://github.com/erinspc4 '2025-06-08')	
:star: [@doggomanic](https://github.com/doggomanic '2025-06-15')	
:star: [@mdrews93](https://github.com/mdrews93 '2025-06-27')	
:star: [@Yohan-gd3](https://github.com/Yohan-gd3 '2025-06-27')	
:star: [@Luohti](https://github.com/Luohti '2025-07-21')	
:star: [@nitinongit](https://github.com/nitinongit '2025-07-21')	
:star: [@Cheesikq](https://github.com/Cheesikq '2025-07-22')	
:star: [@ndlrfz](https://github.com/ndlrfz '2025-07-25')	
:star: [@justclaidy](https://github.com/justclaidy '2025-07-26')	
:star: [@ciberocio](https://github.com/ciberocio '2025-08-07')	
:star: [@ssavala](https://github.com/ssavala '2025-08-09')	
:star: [@vritla](https://github.com/vritla '2025-08-18')	
:star: [@smokedzn](https://github.com/smokedzn '2025-08-29')	
:star: [@DecentralizedInfo](https://github.com/DecentralizedInfo '2025-09-05')	
:star: [@leonadler](https://github.com/leonadler '2025-09-05')	
:star: [@jcassady](https://github.com/jcassady '2025-09-06')	
:star: [@ENVYFGC](https://github.com/ENVYFGC '2025-09-11')	
:star: [@poboyle23](https://github.com/poboyle23 '2025-09-13')	
:star: [@Rizzarooski](https://github.com/Rizzarooski '2025-09-14')	
:star: [@Dionysius39](https://github.com/Dionysius39 '2025-09-14')	
:star: [@RodrigoChiquito](https://github.com/RodrigoChiquito '2025-09-14')	
:star: [@ElSaico](https://github.com/ElSaico '2025-09-15')	
:star: [@Analpet72](https://github.com/Analpet72 '2025-09-22')	
:star: [@madssLl](https://github.com/madssLl '2025-09-29')	
:star: [@designorant](https://github.com/designorant '2025-10-04')	
:star: [@Coldblackice](https://github.com/Coldblackice '2025-10-11')	
:star: [@KunwarSudeep](https://github.com/KunwarSudeep '2025-10-12')	
:star: [@skatermpc](https://github.com/skatermpc '2025-10-15')	
:star: [@microcandella](https://github.com/microcandella '2025-10-21')	
:star: [@PinkFloyd1213](https://github.com/PinkFloyd1213 '2025-10-29')	
:star: [@Loip104](https://github.com/Loip104 '2025-10-30')	
:star: [@nikmosi](https://github.com/nikmosi '2025-10-31')	
:star: [@wallacesilva](https://github.com/wallacesilva '2025-10-31')	
:star: [@ishfuseini](https://github.com/ishfuseini '2025-11-17')	
:star: [@millanjk](https://github.com/millanjk '2025-11-26')	
:star: [@Shaka610](https://github.com/Shaka610 '2025-12-03')	
:star: [@joel-bug](https://github.com/joel-bug '2025-12-11')	
:star: [@tvsr8](https://github.com/tvsr8 '2025-12-26')	
:star: [@OrcaSounds](https://github.com/OrcaSounds '2026-01-01')	
:star: [@tearaglass](https://github.com/tearaglass '2026-01-04')	
:star: [@qyyx87c95c-krypto](https://github.com/qyyx87c95c-krypto '2026-01-05')	
:star: [@Coffeinated](https://github.com/Coffeinated '2026-01-08')	
:star: [@cdecker1](https://github.com/cdecker1 '2026-01-11')	
:star: [@NotAViper](https://github.com/NotAViper '2026-01-12')	
:star: [@ricksamplez](https://github.com/ricksamplez '2026-01-14')	
:star: [@Kongcivic4805](https://github.com/Kongcivic4805 '2026-01-22')	
:star: [@FelipeGlauber](https://github.com/FelipeGlauber '2026-01-30')	
:star: [@CtrlZArchiving](https://github.com/CtrlZArchiving '2026-01-31')	
:star: [@mashunterbd](https://github.com/mashunterbd '2026-02-01')	
:star: [@thomwilman-web](https://github.com/thomwilman-web '2026-02-05')	
:star: [@nito2981-cmyk](https://github.com/nito2981-cmyk '2026-02-15')	
:star: [@kw6dgz6m4z-prog](https://github.com/kw6dgz6m4z-prog '2026-02-26')	
:star: [@theaeomanation](https://github.com/theaeomanation '2026-02-28')	
:star: [@Muratuser05](https://github.com/Muratuser05 '2026-03-03')	
:star: [@mccarthy1993](https://github.com/mccarthy1993 '2026-03-19')	
:star: [@joshi-jhon](https://github.com/joshi-jhon '2026-03-21')	
:star: [@1Molinari](https://github.com/1Molinari '2026-03-24')	
:star: [@JTGP1504](https://github.com/JTGP1504 '2026-03-24')	
:star: [@vincent-cholet](https://github.com/vincent-cholet '2026-03-29')	
:star: [@MohamedReda-Foshi](https://github.com/MohamedReda-Foshi '2026-04-06')	
:star: [@Gater73](https://github.com/Gater73 '2026-04-08')	
:star: [@justanoni](https://github.com/justanoni '2026-04-09')	
:star: [@tacamihail](https://github.com/tacamihail '2026-04-30')	
:star: [@goddess-tex](https://github.com/goddess-tex '2026-05-14')	
:star: [@dakota01372-cmd](https://github.com/dakota01372-cmd '2026-05-17')	
:star: [@rachistoteles](https://github.com/rachistoteles '2026-06-22')	
:star: [@cybersylph](https://github.com/cybersylph '2026-06-22')	
:star: [@APLINC-Dev](https://github.com/APLINC-Dev '2026-06-23')	
:star: [@Armoulin](https://github.com/Armoulin '2026-07-06')	
:star: [@neirneirneir](https://github.com/neirneirneir '2026-07-16')	
:star: [@marksignals](https://github.com/marksignals '2026-07-17')	
:star: [@RallySlow92](https://github.com/RallySlow92 '2026-07-23')	
:star: [@Lady-Hope](https://github.com/Lady-Hope '2026-08-05')	
:star: [@dylanoco](https://github.com/dylanoco '2026-08-06')	
:star: [@toomcis](https://github.com/toomcis '2026-08-08')	
:star: [@redbouk](https://github.com/redbouk '2026-08-09')	
:star: [@G10hdz](https://github.com/G10hdz '2026-08-17')	
:star: [@OpticReshape](https://github.com/OpticReshape '2026-09-04')	
:star: [@Ignatz-CastroR](https://github.com/Ignatz-CastroR '2026-09-07')	
:star: [@sugareatable](https://github.com/sugareatable '2026-09-14')	
:star: [@AlexisAMZ](https://github.com/AlexisAMZ '2026-09-15')	
:star: [@Goldnwolf](https://github.com/Goldnwolf '2026-09-18')	
:star: [@frolicchris](https://github.com/frolicchris '2026-10-03')	
:star: [@BloodDragooner2](https://github.com/BloodDragooner2 '2026-10-10')	
:star: [@yofriendfromschool1](https://github.com/yofriendfromschool1 '2026-10-11')	
:star: [@shivanshjain456](https://github.com/shivanshjain456 '2026-10-12')	
:star: [@Error-Cezar](https://github.com/Error-Cezar '2026-10-16')	
:star: [@samuelschristian100-coder](https://github.com/samuelschristian100-coder '2026-10-22')	
:star: [@CrashBandicooch](https://github.com/CrashBandicooch '2026-10-25')	
:star: [@JohnnyAe](https://github.com/JohnnyAe '2026-11-02')	
:star: [@frolicchris](https://github.com/frolicchris '2026-11-03')	
:star: [@robotter112](https://github.com/robotter112 '2026-11-05')	
:star: [@Onion-Alien](https://github.com/Onion-Alien '2026-11-07')	
:star: [@WildGenie](https://github.com/WildGenie '2026-11-07')	
:star: [@lamps-dev](https://github.com/lamps-dev '2026-11-10')	
:star: [@moodcat02-tech](https://github.com/moodcat02-tech '2026-11-17')	
:star: [@moodcat02-tech](https://github.com/moodcat02-tech '2026-11-20')	
:star: [@Azuillian](https://github.com/Azuillian '2026-11-21')	
:star: [@rowanwalker-g](https://github.com/rowanwalker-g '2026-11-24')	
:star: [@344glitch](https://github.com/344glitch '2026-11-27')	
:star: [@exp-lab-usa](https://github.com/exp-lab-usa '2026-12-02')	
:star: [@biceroy](https://github.com/biceroy '2026-12-03')	
:star: [@stlcours](https://github.com/stlcours '2026-12-03')	
:star: [@SaulZhang](https://github.com/SaulZhang '2026-12-14')	
:star: [@cser700](https://github.com/cser700 '2026-12-15')	
:star: [@ping-chen-liang325](https://github.com/ping-chen-liang325 '2026-12-16')	
:star: [@bwcummings1](https://github.com/bwcummings1 '2026-12-26')	
:star: [@doubleplusc](https://github.com/doubleplusc '2026-12-28')	
:star: [@sametaor](https://github.com/sametaor '2026-12-28')	
:star: [@pakuss](https://github.com/pakuss '2026-12-29')	
