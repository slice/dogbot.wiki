Dogbot has music! It's only available to donators.

## Commands

- `d?m join` — Makes Dogbot join your voice channel. You need to do this before doing anything else.
- `d?m leave` — Makes Dogbot leave your voice channel.
- **Music:**
  - `d?m play <url or search>` — Plays music. Paste a link to play the music there, or put a YouTube search query to play music from Youtube.
    - `d?m play blank banshee` — Searches YouTube for `blank banshee`, and plays the first result.
    - `d?m play https://soundcloud.com/anechoik/fluid` — Plays music from that URL.
  - `d?m skip` — Votes to skip this song. 40% of users in the voice channel need to vote in order to skip. If you are a Dogbot Moderator, you instantly skip the song. If someone leaves the voice channel, run this command to re-calculate required votes.
  - `d?m vol` — Adjusts the volume.
    - `d?m vol 100` — Sets the volume to 100%.
    - `d?m vol 0` — Sets the volume to 0%.
- **Queue and State:**
  - `d?m np` — Shows the now playing song.
  - `d?m queue` — Shows upcoming songs. **Doesn't show the current song.** Use `d?m np` for that.
  - `d?m loop` — Toggles Dogbot looping this song forever.
- **Stopping and starting:**
  - `d?m stop` — Makes Dogbot stop playing music, and empties the queue.
  - `d?m pause` — Pauses the music.
  - `d?m resume` — Unpauses the music.
