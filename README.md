<p align="center"><img src="logo.svg" width="128" alt="EmbeRoom logo"></p>

<h1 align="center">EmbeRoom</h1>

<p align="center"><em>Interactive 3D fireplace</em></p>

An interactive 3D Christmas fireplace in a single HTML file, with the sound of burning wood.

**[Light the fire](https://mrjoelpt.github.io/emberoom/)**

![The fireplace lit, with stockings, wreath and Christmas tree](preview.jpg)

## Features

- Volumetric fire, embers, sparks and live shadows (WebGL)
- Crackling wood and music synthesised in the browser, with no audio files
- Stoking timer: when the time you set runs out, the fire dies down to embers
- Separate lights on the tree, garland and wreath, with 19 modes and 13 colour sets
- Candles, curtains, stockings and presents react to a tap
- The wax of the candles comes in any colour (right-click or hold Candles)
- Optional folding fire screen that stops the sparks
- At midnight on Christmas Eve Santa comes down the chimney
- **New Year mode**, from 18:00 on December 31 to the end of January 1, or any day from *More*, *New Year*: a mirror ball, bunting and a party hat for the pet. Fireworks outside the window count down the last ten seconds and then write *Happy New Year* and the year in your language
- For midnight: champagne to open, twelve grapes to eat with the twelve strokes of the clock, rockets to launch, sparklers to draw with, confetti, a disco tune, *Auld Lang Syne*, and a wish on paper to burn in the fire, which is never saved or sent
- Presents open to show a small toy and a joke, dealt out again on every visit
- A cat or a dog sleeps on the rug and chases the toy car (choose its breed, coat and eyes), a train runs round the tree, along the hearth and round the low table, cookies vanish when nobody is looking, and there is a marshmallow to toast
- Nineteen old carols on a music box, played at random without repeating the last three, with separate volumes for fire, wind, effects and music
- *Customize* gathers tree, room, candles, stockings, pet and toys in one menu with tabs, with a shuffle for every part and a turntable for the train, the car and the nutcracker
- The room in other styles: 5 fireplaces, 16 floors (wood, marble, tiles, stone), 12 rug patterns and 12 curtain patterns in 8 colours each, 12 windows, 15 clocks (six of them digital), 7 picture frames, 6 fire screens, 7 wreaths, 7 garlands, 18 kinds of candle and 13 kinds of stocking (one for all, or a different one each), 12 walls (paint, papers, boards, panelling, brick), 6 ceilings, and 6 skirting boards and 6 cornices, with the walls, ceiling, trims and window frame in any colour. Whatever has no padlock changes on every visit. The camera goes to whatever is being changed, down to a single candle or stocking, and looks at the rug from above
- Every style is shown as a small picture; a star makes it a favourite, and shuffling then draws only from the favourites
- Ten ready-made themes change the whole room at once, and you can save up to twelve of your own
- Undo and redo for everything in *Customize* (Ctrl+Z, Ctrl+Y), and a button that folds the menu away
- *Share room*, under *More*, makes a QR code and a link that hold the whole room: whoever scans or opens them gets a copy, and nothing is stored on a server. The same menu scans a code with the camera, and saves or opens a room as a file
- The two modern fireplaces have a glass front that slides up into the wall for a new log, for marshmallows and for Santa
- Fourteen remote-control cars, from a track racer to a fire engine, in any two colours, or a different one each time
- Eight nutcrackers take turns, another one on every walk, and the presents are wrapped in other papers and ribbons on every visit
- Icicles on the window crack, fall and grow back
- Eight trains (steam, diesel, electric, high-speed, tram, wooden, candy, metro) in two colours of your choice, with seven kinds of wagon, or shuffled
- The train has an on/off switch, speed, a pause between laps and volume
- A low table by the presents holds the marshmallows, the cookies and a glass of milk
- Boxes in the corner are ready for New Year's Eve
- The snow stops now and then; with the window open it blows in, settles on the rug and melts
- A picture frame on the mantel for a photo of your own, which stays in your browser
- Each candle and each stocking can have a colour of its own, or be put away with the eye under it in *Customize*
- A short bar at the bottom, with the other buttons under *More*; choose which go where in the settings
- A full reset at the end of the settings puts everything back to the start
- A small 3D world outside the window, with hills, fir trees and falling snow
- The tree is dressed differently on every visit: lights, two garlands and 124 ornaments of 14 kinds. Fifteen tops for the tree, nine of them stars. The Tree menu changes each of them, one ornament at a time if you like, padlocks keep the parts you want to stay, and the whole tree turns, with its top or without it
- **Remote control from a phone:** open [/remote](https://mrjoelpt.github.io/emberoom/remote/), type the 6-character code from the Remote button (or scan its QR code) and change anything from there, with a live picture to tap and turn; hold a button to open its menu. Messages pass through the public MQTT relays of EMQX and HiveMQ, encrypted end to end. The invitation to *Fireplace for Two (or more)* can be made and shared from the phone too.
- A snowman with a bowler hat and a lantern hops past the window and says hello
- Walk around the whole room with WASD and the mouse (developer mode, on a computer)
- See the room split into meshlets, one colour each, with a live count (developer mode)
- Tells you when a new version is out
- Animals in the yard: a fox, a hare, a stag, an owl on the fence and geese in the sky, leaving tracks in the snow
- Low-spec mode in the settings for weaker PCs
- A nutcracker marches past the hearth and the car races over the rug from time to time
- Santa flies past the moon now and then, and sometimes slips off the roof
- The window opens: wind and snow blow in, the fire leans and the candles go out, and if it stays open too long so does the fire
- Lean out of the open window for a full-screen view of the snow, the animals, Santa and the New Year fireworks
- The interface hides after 5 seconds
- Follows the device language: Português, English, Español, Català, Français, Deutsch, Italiano, Hrvatski, Polski, Svenska
- An optional resource monitor in the settings: frames per second, CPU and GPU time, memory, drawing and network

## Controls

| Action | Mouse or touch | Key |
| --- | --- | --- |
| Turn the view | Drag | Arrows |
| Move the camera | Right button or middle button and drag, or two fingers (also on a touchpad) | Shift + arrows |
| Tilt the view | Twist two fingers, or drag up and down | Arrows |
| Zoom | Wheel or pinch (Ctrl + two fingers on a touchpad) | `+` / `-` |
| Go back to your preferred view (saved in the settings) | | `R` |
| Light or put out the fire | Button | `F` |
| Add a log | Button | `L` |
| Stoke | Button, or tap the fire | `A` |
| Next light mode | Button, or tap the tree, garland or wreath | `N` |
| Turn one string of lights on or off | Press and hold it | |
| Candles | Tap each candle, or *Customize* | `V` |
| Lights, candles, song list and sound mixer | Right-click (or press and hold) Lights, Candles, Music or Sound | |
| Move a popup | Drag it | |
| Open the window | Tap its brass handle | `J` |
| Look outside | Tap the eye by the open window, drag to look around | arrow keys, `Esc` to go back in |
| Curtains | Tap the window | `C` |
| Santa at the window | Press and hold the window | |
| Fire screen | Button; tap the screen to remove it | `G` |
| Music | Button | `M` |

## Fireplace for Two (or more)

Under *More*, *Fireplace for Two (or more)* makes a private link. Whoever opens it shares the room with you, as many people as you like: fire, lights, candles, tree, stockings, presents, pet, train, visits, weather in the window and music are the same for everyone, the New Year countdown and champagne included, and a heart button sends hearts. The one who invites sets work mode and moves the camera for everyone; a guest can keep a camera of their own with the *Camera* button on the bar. Photos and volume are not shared. Messages pass through the same public relays as the remote, encrypted end to end; the key is in the part of the link that browsers never send.

## Real weather and time

Day and night outside the window follow the clock of the device. For the weather the browser asks for permission to use your location; you can type a city in the settings instead. Weather data by [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0), which receives the location rounded to about ten kilometres, or the name of the city. If you say no, nothing is sent and it snows as usual. The whole thing can be turned off in the settings, and it starts off in the low-spec modes.

## Ambient mode

The Ambient button hides everything but the room and stops the surprises for as long as you choose. Over the last minutes the fire turns to embers, sound and light fade, and the screen goes black. Any key or touch brings up the time left; on the black screen it wakes the room.

The clock on the mantel shows the time of the device. It ticks when you come close and strikes the hours, except in ambient mode; the chime can be turned off in the sound menu.

## On a TV

Open the page in the TV browser. Smart TVs get a big layout made for the remote: arrows choose, OK presses, holding OK opens more options. Going up from the buttons leads into the room. If a TV is not recognised, add `?tv` to the address or turn on TV mode in the settings. The screen stays awake while the page is open.

Very slow TVs switch by themselves to an ultra-light mode: the room is drawn once and only the fire, the lights and the snow move, which takes a small fraction of the work. It can also be turned on in the settings or with `?lite`. Everywhere else, phones and tablets included, the picture is drawn at full quality; the resolution only drops if the device cannot keep up, and on phones never so far that it looks blurry.

On Android TV and Google TV (Xiaomi and others) browsers usually turn the arrows into a pointer. In TV Bro, hold OK, then press Down for Direct navigation, and the arrows go from button to button.

## Credits

- 3D drawing by [three.js](https://threejs.org) (MIT License)
- The remote reads QR codes with [jsQR](https://github.com/cozmo/jsQR) (Apache License 2.0) on browsers that have no reader of their own
- The way the cat and the dog lie down, sit, get up, walk and shake is taken from motion capture of a real dog, from [AI4Animation](https://github.com/sebastianstarke/AI4Animation) (Sebastian Starke, He Zhang, Taku Komura, Jun Saito: *Mode-Adaptive Neural Networks for Quadruped Motion Control*, University of Edinburgh). That data is licensed [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/): it was resampled and adapted here, and it may not be used commercially.

## Copyright

© 2026 MrJoelPt. All rights reserved. You are welcome to open and enjoy the page; copying, changing or republishing the code or the artwork needs written permission. The third-party parts listed under Credits keep their own licenses. See [LICENSE](LICENSE).

made by MrJoelPt ❤️
