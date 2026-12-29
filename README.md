# Line Distribution

A web app for making K-pop line distribution videos. Tap along to a song to record who sings when, add lyrics, then edit and export the result as a video.

![The video editor, with a preview of the finished picture above a timeline of text, lyrics, video, audio and member tracks](docs/editor.png)

Everything is in one file, `line_distribution.html`. There is nothing to install, and your songs, videos and photos stay on your computer.

## Get started

1. Download [`line_distribution.html`](line_distribution.html) and open it in Chrome or Edge on a computer.
2. Add your members: name, colour, photo and a key for each one. Press a key to light up its member's row and check it works. Then press **Start**.
3. Load a song with **Video** or **Audio** at the top.
4. Press Play. Press a member's key when they start singing, and again when they stop.
5. Open **Edit video** to fix the timing and add text.
6. Press **Export** to make the video file.

## What it does

**Recording**
- Add or remove members at any time, even mid-song, in **Customise members**. Undo brings a member back with their lines and lyrics.
- Record with keys, by clicking a member's row, or with on-screen tap pads.
- **Redo a part**: play one stretch in a loop and record it again until it's right. Everything outside it stays as it was. Replace everyone's lines there, or only those of the members you record.
- Save a group's names, colours, photos and keys once, then start from it every time.
- Mark ad-libs separately, and mute members you don't want to record.

**Lyrics**
- Paste lyrics, or open an LRC, SRT or VTT file.
- Give each line to one member or several.
- **Split** a line so different members sing different words. Each part gets its member's colour, name and seconds. The recorded lines update as soon as you save, and follow when you retime the line or its words. You can switch that off in the same window.
- Have members sing different lines at the same time: give both lines the same start, or press the button that links a line with the one above. Every style shows them together.
- Set times by pressing Enter as each line starts, or type them in.
- Karaoke fill: words colour in as they're sung. Times are estimated, read from karaoke LRC files, or tapped in word by word.
- Join lines together or split them, keeping their singers, subtitles and word times.
- Every style works with Japanese, Chinese and Korean. Lines break between words, not inside them.
- Kanji can show their readings above them, in every style. Press **Fill in the readings** to add them with a Japanese dictionary (18 MB, loaded only when you ask), then correct any the song sings differently. You can also paste lyrics that already have them, like 夜空(よぞら).
- Styles that type, such as Typewriter, Search bar and Visual novel, write Japanese and Korean like a phone's 10-key pad. Kana turn into kanji and letters build into syllables, and you can turn on a small keypad that shows the keys.
- Put the video and the lyrics anywhere: under Layout, choose "Move the video and lyrics", drag them and pull a corner to resize. They snap to the edges, the middle and each other, and a saved look remembers their places.
- Show them in 73 styles, or make your own. Some are screens, such as a group chat, a record player, photocards, a comic page, a cinema sign, love letters, a metro line or a news channel. Others animate the words, such as a bouncing ball, balloons, keyboard keys, a slot machine, folded paper and hanging signs.
- Or make your own: choose how words arrive, move while they're sung and leave, plus the lettering and speed. Start from a ready-made mix, or press **Surprise me**.
- Place them above, below, beside or instead of the bars. Above and below, they lie over the picture, so the bars and video never move or change size. Turn on **Make room for the lyrics** to give them a space of their own.
- An optional shadow keeps the words readable over a background or a dimmed video. It comes in 10 shapes, such as soft, pill, ribbon, cloud or just around the letters, with a strength setting.
- Add a romanization, a translation or both under each line, or make either one the main line. Korean can be romanized automatically.
- Import lyric times into the recordings: see what each member gets first, then fill the gaps in what you recorded or replace it. Lines sung in parts give each member their own words, shared lines can count in full or be split, and lines in (brackets) can be ad-libs.
- Match lyrics to the members you recorded singing them.
- Lines stay hidden until they are sung. The **Lyric sheet** is the exception: it always shows the lines before and after the current one. With the **Words** styles you can turn on **Preview the next line** to show what's coming.

To assign members while pasting, write their names in front:

```
Ari, Bora: we sing this together
[Ari] I start and [Bora] you finish
[0:12.50] Chae: this one is timed
All: everybody
```

**Look**
- The settings panel is split into topics: Look, Layout, Motion, Background, Lyrics, Show and More. In the video editor there is also Edit, which opens by itself when you select something.
- 56 layouts: rows such as Piano, Ribbon and Concert ticket, cards such as Vinyl and Bubble tea, and 13 that use the whole stage, such as Spotlight, Formation, Mosaic and Pie.
- 20 sorting animations for when members change places, such as Leapfrog, Somersault, Shuffle and deal, and Glitch, with a speed setting. Overtakes can be marked with arrows, a flash, a sweep of light or a crown for the new leader. A few joined-up layouts, such as Pie, keep their own movement.
- Bars grow against the current leader, or against a fixed maximum: a number of seconds you set, or the most lines any member has by the end of the song.
- 26 colour themes, 18 dark and 8 light, a choice of fonts, and a separate font for the lyrics. You can add your own font files; they stay in your browser. Large ones make exporting slower.
- A look for each member, with a live preview: photo framing, shape, border and filter, bar pattern, name font and outline, glow and an emoji badge. Start from a quick look, then copy it to the others in their own colours. Right-click a member to open it. The zoom, position and flip you set for a photo also apply on the intro and outro, in lyrics and in photo backgrounds.
- 43 moving backgrounds, such as a lightstick ocean, a concert crowd, a galaxy, the singer's photo or your own picture. Change the speed, zoom, blur, edges and colour behind, or lay a second one on top.
- 33 equalizers that follow the song, under, above, behind or beside the bars. Choose which notes they follow, add glow or a reflection, and put a panel or any moving background behind them.
- Backgrounds and equalizers take the colours of whoever is singing, all members, a rainbow or colours you pick, so audio-only videos don't look empty.
- **Video frames:** put the video in one of 61 frames, such as neon light, a Polaroid-style photo, a photocard sleeve, a cassette, a backstage pass, an arcade machine or a billboard, or cut it to one of 22 shapes. Set the crop, colours, text, size, tilt, shadow and zoom, or let the frame take the colour of whoever is singing.
- **Shine on the bars:** choose from 8 kinds, such as a sweep, stripes, sparkles or a rainbow, and set who shines, the colour, direction, speed, strength and width. It rises on upright bars.
- Beat effects: photos, bars or both pulse with the song, for everyone or whoever is singing. The strength is adjustable.
- 80 bar styles in three groups. Rows include a train, a pencil, a laser sword, a music player and a neon tube. Cards include polaroids, candles, potions and speedometers. Whole-stage styles include a Ferris wheel, a photo wall, rockets and a bullseye.
- Choose the number of columns, or leave it on Auto. Card styles such as Portrait line, Mini box and Photocard can go from one column to everyone in a single row.
- Names in capitals, or exactly as you typed them.
- Optional percentages, share chart and member positions. Seconds and percentages can have one or two decimals.
- Save a bar style, theme, font and layout together as a look, and apply it in one click.

**Video editor**
- **Intro**, **Song** and **Outro** buttons in the control bar jump to each part, or add the screen if it isn't there yet.
- Separate tracks for the intro and the outro, plus watermarks, text, images, lyrics, video, audio and each member.
- Intro and outro screens with their own time: the song starts after the intro and stops before the outro, even when the song is trimmed or a screen gets longer.
- 21 intro styles, such as a magazine cover, a concert ticket, a record sleeve, backstage passes, a film countdown or a stage curtain, and 21 outro styles, such as a podium, a race, a scoreboard, lightsticks, a skyline, a trophy or an end screen with room for YouTube's buttons. Change the text, font, colours, background picture, logo, animations and transitions.
- Intros and outros can have their own sound: 8 built-in ones, or your own file.
- Watermarks, as text or a picture: in one place, repeated all over, drifting, or moving from corner to corner. Put one on every new video automatically. They sit over the background and equalizer, behind the bars and lyrics, or in front of everything if you prefer.
- Album covers and other images, for part of the video or all of it.
- Line up a music video with a separate audio track, by hand or automatically from their sound.
- Drag, trim, split, copy and select several clips at once, with snapping, undo and redo.
- Drag a line onto another member to give it to them.
- Fold the tracks down to a time ruler for a bigger picture. While you record, the tracks, the settings and the Edit video tab step aside by themselves and come back when you pause. You can turn that off under **Show** in the settings panel.
- Shapes: 16:9, 9:16, 1:1, 4:5, 3:4, 4:3 and 21:9. Pick one in the editor or when you export.
- Start and end points, fades, and a hold on the final result.

**Export**
- MP4 or WebM, from 720p to 4K, at 24, 30 or 60 frames per second.
- Several shapes in one go, such as 16:9 and 9:16, each as its own file.
- Each frame is drawn one at a time, so a slow computer takes longer but doesn't drop frames.
- Exporting fills the whole screen until it finishes. Keep the tab open and in front.
- Recording the screen instead also goes full screen before it starts.
- Save the final ranking, or any moment, as a PNG picture.

**Thumbnails**
- Choose **Make a thumbnail** in the editor, or after an export. It starts from your song, members, photos and results.
- Everything is sorted into topics: Templates, Words, Style, Hide, Add and Layers. **Add** shows each part in your design's own fonts and colours before you pick it.
- 37 templates, plus a blank one. Pick a featured member for the close-up styles, or press **Surprise me**.
- Bars can show made-up placements as a teaser. Shuffle them, or set each member's place and bar length. Your real results don't change.
- Turn on **Hide who the members are** to avoid spoilers. Every photo, name and colour is replaced, in any template, by shadow figures, question marks, photocard backs, pixels or a blur. Show only the members you choose. The editor points out anything that could still give someone away, such as the group's name or a picture you added.
- Move, resize and turn anything. Add text, photos, members, charts, shapes and your own pictures, and change their fonts, colours, outlines, shadows and glow.
- Sizes for YouTube, vertical, square and more, or your own. Check how it looks small before you save.
- Save as JPG, PNG or WebP, up to three times the size, and keep it under YouTube's 2 MB limit.
- Keep your own designs as templates, and export them to share.

![Eighteen of the thumbnail templates, shown with drawn faces](docs/thumbnails.jpg)

**Comparing**
- Put two saved distributions side by side.
- Add up several songs for album totals. Members are matched by name.

## Saving your work

**Save / open** keeps distributions in your browser. They include the members, lines, lyrics and edits. The song and video are kept too when the browser has room; if not, the app asks you to load them again.

Unsaved work is also kept every few seconds. If the tab closes or crashes, the start screen offers it back.

To move a video to another computer, choose **Save project file** in **Save / open**. That one file holds everything: lines, lyrics, edits, photos, the look, your own fonts, and the song and video. Open it there with **Import**.

Clearing your browser data deletes your saves, and another browser or a moved copy of the file may not show them. Use the export buttons in **Save / open** to keep a backup file, and **Import** to load it again. Backup files don't contain the song or video; project files do.

## Shortcuts

Press **?** in the app for the full list.

| Key | While recording | In the video editor |
| --- | --- | --- |
| Member's key | Start or stop their line | Arm them; they record when you press Play |
| Space | Play or pause | Play or pause |
| Home | Go to the start | Go to the start |
| R | Retake: back to the start, dropping lines recorded since the last pause | |
| ← → | Skip 5 seconds, or 1 with Shift | One frame, or 1 second with Shift |
| ↑ ↓ | | Previous or next cut |
| Delete | Remove the last recorded clip | Remove the selection |
| `/` | | Split at the playhead |
| Ctrl Z | Undo | Undo; Ctrl Shift Z to redo |
| Ctrl C, V, D | | Copy, paste, duplicate |
| P, K | Show percentages, key labels | Show percentages, key labels |
| H | Hide the controls | Hide the tracks |
| `` ` `` | Open the video editor | Back to recording |

If a member uses P, K, R or H as their key, hold Shift for the shortcut. On a Mac, use Cmd in place of Ctrl.

## Good to know

- **Browsers:** developed and tested in Chromium. Safari and Firefox haven't been tested.
- **Internet:** recording and editing work offline. Exporting, the share chart and the web fonts need a connection to load.
- **MP4 sound:** if your browser can't make AAC sound, the file uses Opus, which some players won't open. The export window tells you when that happens.
- **If a file won't load:** try an MP4 (H.264) video or an MP3.

## Built with

Plain HTML, CSS and JavaScript, with no build step. These load from the web when needed:

- [Chart.js](https://www.chartjs.org/) for the share chart
- [Mediabunny](https://mediabunny.dev/) for reading and writing video files
- [kuromoji.js](https://github.com/takuyaa/kuromoji.js) and its IPADIC dictionary for kanji readings
- [Google Fonts](https://fonts.google.com/)
