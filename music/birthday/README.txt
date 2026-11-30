Put your own songs for the birthday journey here, then list them in src/audio/music.ts → WORLD_SONGS
(bday_house, bday_drive, bday_meadow, bday_hall, bday_r1 … bday_r10, bday_sakura, bday_night, bday_home, and the shared `bday`).
Example:  bday_r3: [{ name: 'Hedwig night', file: '/music/birthday/r3.mp3' }, ...]

REASON WORLD THEMES: r1.mp3 … r10.mp3 (one per reason world, in order). Volume per world: src/audio/music.ts → BDAY_THEME_VOLUME.
BIRTHDAY CELEBRATION SONG (44 s): birthday_song.mp3 — plays when he says "Let's celebrate you. Properly." in the ceremony hall.
  Volume / length / file name: src/audio/bdayAudio.ts → CELEBRATION_SONG_VOLUME / CELEBRATION_SECONDS / CELEBRATION_SONG_FILE

THE WAY OUT: bedroom.mp3 (inside the house, while she changes) · outside.mp3 (ONE theme from the house, the drive and the valley up to the palace — it keeps playing, never restarts) · hall.mp3 (the palace hall)
  Volumes: src/audio/music.ts → BDAY_THEME_VOLUME (bedroom, outside, hall).

THE SAKURA ENDING: sakura.mp3 — volume: src/audio/music.ts → BDAY_THEME_VOLUME.sakura
