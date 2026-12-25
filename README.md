<p align="center">
  <img src="logo.png" width="130" alt="Trixzbot">
</p>

<h1 align="center">Trixzbot</h1>

<p align="center">An all-in-one stream chatbot for Twitch, Kick, YouTube and Discord — runs on your own computer: Windows, macOS or Linux.</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a>
</p>

<p align="center">
  <a href="https://www.twitch.tv/trixz2007">Twitch</a> ·
  <a href="https://www.youtube.com/user/trixz2007">YouTube</a> ·
  <a href="https://discordapp.com/invite/trixzgaming">Discord</a> ·
  <a href="https://streamlabs.com/trixz2007/tip">Tip</a>
</p>

---

## What it does

Trixzbot is one program that replaces a whole shelf of stream tools — chatbot, points economy, games, moderation, alerts, song requests, clips, a Stream Deck and more. It runs on **Twitch out of the box, free**, and everything is managed from one clean local control panel. Your settings, logins and viewers all live on **your own computer** — never on anyone else's server.

- 🖥️ **One app, no install** — a single download for Windows, macOS or Linux; no Python or setup, and everything saves next to it
- 🔒 **Your data stays yours** — logins and viewer data never leave your PC, with daily automatic backups
- 🎨 **Looks right everywhere** — a modern control panel with themes, and a display-scale option so it looks the same on a 1080p screen or a 4K one
- 📱 **Use it from your phone** — run the full panel on your phone over your home Wi-Fi and add it to your home screen

### Free (Twitch)

- **Chat & scripting** — custom commands, timers, auto replies, quotes, and a full variable system: `@user@`, `@points@`, `@rank@`, `@uptime@`, random replies, math and logic (`@calc@`, `@if@`), web lookups (`@customapi@`) and more
- **Community** — a loyalty points economy with banking, automatic viewer ranks, viewer profiles & stats, the General command pack, and raffles, polls & prediction bets
- **Song requests** — a YouTube request queue your viewers help control
- **Alerts** — follow / sub / cheer / raid notifications, plus live overlay text files for OBS
- **OBS & sounds** — scene and source control, and a sound board with per-sound volume
- **Import** your users, points, commands and timers from Streamlabs Chatbot, StreamElements, DeepBot, Streamer.bot or any CSV
- **Themes**, and **daily automatic backups** of your data

### Premium (VIP)

Unlock with a license key:

- **More platforms** — Kick, YouTube and Discord chat, with Super Chats counted as donations
- **Social Stream Ninja** — pull in chat from TikTok, Instagram, Facebook, Trovo and 30+ more, so commands, points and moderation work there too
- **Moderation** — banned-word, link, caps and spam filters with per-role exemptions, plus follow-bot raid protection
- **All chat games + viewer queues** — slots, gamble, coinflip, dice, blackjack, fight, steal, heist, a spinning prize wheel and more — each with **customizable win / lose / jackpot messages**
- **Donations** from Streamlabs, StreamElements and YouTube Super Chats, matched to your viewers, with on-screen alerts
- **Clips & replays** — save hype moments from OBS, play them on stream, and share them as a link (native Twitch clip or a YouTube upload) — plus **vertical 9:16 clips** for TikTok/Shorts via the Aitum Vertical plugin
- **Overlays** — alert widgets and animated goal bars (tips / subs / follows / bits)
- **Rich Discord posting** — separate channels for commands, posts, embeds and announcements, and rich embeds from any command (`@discordembed@`)
- **Raid manager** and a **Twitch ad scheduler**
- **Integrations** — VTube Studio, Voicemod, Elgato Wave Link, LumiaStream, Pulsoid / HypeRate heart rate, and Last.fm now-playing
- **Virtual Stream Deck**, global **hotkeys** and **MIDI** control — fire any action from a button, a key combo or a pad
- **Mobile app** — run the control panel on your phone as a wireless second screen
- **Voice producer** — hands-free wake-word control that runs offline
- **Song copyright screening**, **all themes**, white-label **branding**, and more

Want a key? Ask in the [Discord](https://discordapp.com/invite/trixzgaming).

## Download & run

Grab the build for your system from the [latest release](../../releases/latest):

- **Windows** — download **Trixzbot.exe**, put it in a folder of its own, and double-click it.
- **macOS** — download **Trixzbot-macos**, then right-click it → **Open** the first time.
- **Linux** — download **Trixzbot-linux**, then in a terminal run `chmod +x Trixzbot-linux && ./Trixzbot-linux`.

Then open **Connections** and log in your Twitch streamer account (and a bot account if you have one). The control panel opens automatically — in its own window on Windows, or in your default browser on macOS and Linux.

No install and no Python needed; everything saves next to the app.

> **First-launch warning:** on **Windows**, SmartScreen may warn because the app isn't code-signed — click **More info → Run anyway**. On **macOS**, right-click → **Open** once for the same reason.
>
> A few Windows-only features (global hotkeys, game input, and Elgato Wave Link) show a "Windows only" note on macOS and Linux.

## Help

The **Help** and **Wiki** buttons (top-right in the app) have guides and answers for every feature, and the **Variables** page lists every scripting tag with examples. Stuck? Ask in the [Discord](https://discordapp.com/invite/trixzgaming).

## Credits & thanks

Trixzbot connects to the open or public APIs of these projects and services. It is **not affiliated with or endorsed by** any of them, and all trademarks belong to their owners. Huge thanks to the teams and creators who make them — and their APIs — available:

- [Social Stream Ninja](https://socialstream.ninja) — by Steve Seguin — multi-platform chat aggregation
- [Twitch](https://dev.twitch.tv) — chat, EventSub & Helix API
- [YouTube](https://developers.google.com/youtube) — live chat via the YouTube Data API
- [Kick](https://kick.com) — chat & channel API
- [Discord](https://discord.com/developers) — bots & webhooks
- [Streamlabs](https://streamlabs.com) & [StreamElements](https://streamelements.com) — donations / tips APIs
- [OBS Studio](https://obsproject.com) — scene & overlay control via obs-websocket
- [Aitum Vertical](https://aitum.tv) — vertical-canvas OBS plugin
- [VTube Studio](https://denchisoft.com) — by DenchiSoft — avatar control API
- [LumiaStream](https://lumiastream.com) — lights, alerts & scenes
- [Voicemod](https://www.voicemod.net) — voice-changer API
- [Elgato Wave Link](https://www.elgato.com/wave-link) — audio mixer API
- [Pulsoid](https://pulsoid.net) & [HypeRate](https://www.hyperate.io) — heart-rate APIs
- [Last.fm](https://www.last.fm) — now-playing / scrobbles API
- [Vosk](https://alphacephei.com/vosk) — by Alpha Cephei — offline speech recognition

Trixzbot talks to these only over their network APIs; it does not bundle or modify their source. If you own one of these projects and would like a credit changed or removed, open an issue or reach us on [Discord](https://discordapp.com/invite/trixzgaming).

## License

Trixzbot is **not** open source. © 2026 Trixz2007. All rights reserved — see [LICENSE](LICENSE). You may download and run Trixzbot for your own stream; you may not copy, resell, or reverse-engineer it.
