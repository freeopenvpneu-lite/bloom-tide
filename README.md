# 🫧 Bloom Tide

**[Play Bloom Tide in your browser](https://freeopenvpneu-lite.github.io/bloom-tide/)**

Draw a string, flick a bubble into it, and listen. Add a few more strings and the bubbles can play a tune of their own.

Bloom Tide is an open-ended musical playground for touchscreens and computers. Each new world has its own sky, sounds, and cast of expressive bubbles. You can teach a bubble a dance, build a musical machine, or save a whole world for someone else to play.

## Try making a bubble harp

1. Tap the smiling bubble to start.
2. Draw three strings of different lengths in empty space. Shorter strings play higher notes.
3. Sweep across the strings to hear them together.
4. Flick a bubble through your harp. Listen for how the speed of each hit changes the volume.
5. Draw a line connecting the strings. Pluck one and listen for the others to answer.

## Controls

| Gesture | What happens |
| --- | --- |
| Tap empty space | Create a bubble |
| Tap a bubble | Pop it |
| Hold a bubble | Comfort it |
| Drag and release | Move a bubble or flick it across the screen |
| Bring two bubbles together gently | Give them a chance to combine |
| Move a bubble in two circles | Teach it a dance |
| Draw in empty space | Make a musical string |
| Pull either end of a string | Change its pitch without erasing it |
| Hold the middle of a string until it fades | Erase it |
| Hold two fingers still for two seconds | Pause play and open the Sound Garden |

**Keyboard** Press **G** or **P** to open or close the menu and **M** to toggle sound. Use **←** and **→** to choose a bubble, **Space** to comfort it, and **Enter** to tap it.

## 🎵 Sound Garden

Tap the **sliders icon** beside **?** on the welcome screen to adjust the sound before playing. The garden repeats a short musical preview while you listen.

| Control | What it changes |
| --- | --- |
| 🫧 Bubble | Bubble voices and pops |
| 🎵 Note | Musical strings |
| 🌙 Moon | Background music |
| Pink ring around the note | How long each string note lasts |

Slide a sound up to make it louder or all the way down to silence it.

**Sustain** is how long a note keeps ringing after you pluck a string. Turn the pink ring clockwise for notes that blend into one another. Turn it the other way for short, separate plucks.

Tap the smiling bubble to play. Open **?** for more gestures and the **Reduce motion** option.

## Save and share

**Save before closing the page.** Bloom Tide does not save automatically.

| Button | Download | What you get |
| --- | --- | --- |
| 🪐 Save world | HTML | A playable copy of your world, including the bubbles, learned movements, strings, and sound settings |
| 📖 Save music | WAV | Up to 15 seconds of recent play, recreated from the notes the game generated |
| 📷 Save picture | PNG | A picture of your playground without the menu |

Open a saved world in a browser to keep playing offline. You can also send the HTML file to a friend, who can add to your creation and send it back. Only open HTML files from people you trust.

Music is synthesized in the browser. The game uses no microphone. The WAV leaves out Sound Garden previews and live echoes.

## Play offline

Each standalone HTML edition contains the game, graphics, and sound engine. Open the file in a modern browser. No installation or local server is required.

The **Random** edition picks a musical character for each new world. The five named editions keep a particular sound while still generating new worlds.

| Edition | Sound |
| --- | --- |
| Water | Flowing, harp-like plucks |
| Forest | Soft wooden percussion |
| Crystal | Bright, bell-like notes |
| Moon | Deep, lingering singing bowls |
| Earth | Warm bass and layered harmonics |

## Build from source

<details>
<summary>Build and test Bloom Tide 1.5.0 · Lull</summary>

From the source folder containing `build.cjs`, `shell`, and `LICENSE`, run the following command with Node.js. The project was tested with Node.js 24.

```sh
node build.cjs
```

This generates six self-contained HTML files, including `Bloom-Tide-Lull-Random.html`. To serve that edition as a static website, copy it to your publishing folder as `index.html`.

The test scripts use simulated browser and audio objects. Install the canvas dependency and run these checks from the same folder.

```sh
npm install --no-save @napi-rs/canvas
node welcome.cjs
node check.cjs
node physics.cjs
node silk.cjs
node extra.cjs
node pace.cjs
```

Run `node audition.cjs` to hear the same musical phrase rendered in all five sound styles as a 25-second WAV sampler.

</details>

## License and contact

Bloom Tide is released under the [MIT License](https://opensource.org/license/mit). The full notice is also available at the end of **Help** in the game.

[freeopevpn.eu@gmail.com](mailto:freeopevpn.eu@gmail.com)
