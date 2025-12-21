[Welcome to the piano-with-sheetmusic wiki!](https://github.com/aibolem/piano-with-sheetmusic/wiki/Home/)

client.js ömräkning

```
const keys = {
    "a": "C3",
    "w": "C#3",
    "s": "D3",
    "e": "D#3",
    "d": "E3",
    "f": "F3",
    "t": "F#3",
    "g": "G3",
    "y": "G#3",
    "h": "A3",
    "u": "A#3",
    "j": "B3",
    "k": "C4",
    "o": "C#4",
    "l": "D4",
    "p": "D#4",
    ";": "E4"
};

```


https://codepen.io/barionleg/pen/raLBGmx

https://codepen.io/barionleg/full/raLBGmx

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/078c3613-2050-4903-bacc-31d8923ff81f" />

https://stackoverflow.com/questions/29656280/how-to-create-a-completely-flexible-piano-keyboard-with-html-and-css/50105166#50105166

```
<div class="key white c" ></div> <div class="key black c_sharp"></div> <div class="key white d" ></div> <div class="key black d_sharp"></div> <div class="key white e" ></div> <div class="key white f" ></div> <div class="key black f_sharp"></div> <div class="key white g" ></div> <div class="key black g_sharp"></div> <div class="key white a" ></div> <div class="key black a_sharp"></div> <div class="key white b" ></div>

```

# piano-with-sheetmusic

Live at [https://piano.mikeylab.com](https://piano.mikeylab.com)
It's a piano, but with sheet music.
For people who want to learn how to read sheet music or play the piano, this (hopefully) can help you do both of those things at once!

Warning: To this project, everything will be treated as a whole note!

Inspired by this post on [StackOverflow](https://stackoverflow.com/a/50105166) and [CodePen](https://codepen.io/gschier/pen/VKgyaY) and wanted to get experience using VexFlow. Licensed under CC BY-SA 3.0 since that's the license that StackOverflow answers are under, and since like 99% of this project is not my work!

## TODO

- Add bass clef
- Add better timing?
- Fix it so when you play multiple notes, it doesn't have any weird behavior
