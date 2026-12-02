# UNO-Unlimited

## Friend chat (online play)

During an online game, the old top-left **Clockwise / Counterclockwise** pill is now a **💬 Chat** button. Tap it to message everyone in the room, use quick replies, and see an unread badge when friends message you. The turn direction is still shown inside the clock pill (for example `⏱ 01:24 · ↻ CW`). On phones, chat opens as a compact short box with a scrollable message area.

Chat messages travel over the same PeerJS room connection as the game, work in the lobby and during play, and are cleared when you leave the room.

## Voice chat reliability

Voice now uses one call per pair with a deterministic owner (the lower peer ID calls), so four players connecting at the same time no longer create duplicate/glaring calls. Calls are staggered and retried with backoff. Mono audio, noise processing, and a capped Opus bitrate (10 kbps on slow/save-data connections or with 4+ players, otherwise 18 kbps) keep it usable on low internet.

Switching the mic on or off rebuilds calls with the current stream, so a player who joins voice late is actually heard. If the browser blocks audio autoplay, tap anywhere once to enable playback. Voice requires HTTPS or localhost for microphone access.
