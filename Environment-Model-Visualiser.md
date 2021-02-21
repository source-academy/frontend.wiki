## Overview

This tool generates drawings of the environment model of a program at a particular point in its execution. The model aims to follow as closely as possible the structure [defined in the official module textbook](https://www.comp.nus.edu.sg/~cs1101s/sicp/chapters/52).

To generate the model, select a breakpoint in the gutter on the left, then run the program. Click the "Env Visualizer" button to switch to the environment model tab and view the model. 

Function objects can be clicked on to view their associated parameters and function body. 
Data structures are visualised using  the box-and-pointer-notation. Each compound object is shown as a pointer to a box. 
The box for a pair has two parts, the left part containing the head of the pair and the right part containing the tail.
The box for an array comprises multiple parts, each representing the corresponding index in the array. 
Arrows linking different data structures can be hovered over to see where they link to.

## Technical Details

The visualiser depends closely on the Inspector module to function. Whenever the interpreter meets a breakpoint, the current program context is sent to both the debugger and the visualiser. The model drawn therefore closely mirrors the breakdown of the program as shown in the inspector panel. View the [Inspector page of the js-slang repo](https://github.com/source-academy/js-slang/wiki/Inspector) for more information on how the context is obtained.

The visualiser runs on HTML's Canvas API and the [ConcreteJS helper framework](http://www.concretejs.com/). The core logic is in a single JS file, at [`externalLibs/env_visualizer/visualizer.js`](https://github.com/source-academy/cadet-frontend/blob/master/public/externalLibs/env_visualizer/visualizer.js).


Data structures (lists and pairs) are drawn recursively. In each iteration, we draw the existing pair. Then, we check the head and tail of the pair to see if its contents are a primitive, function, or another data structure. If primitive, we simply fill in that value to the pair. Else if function, we draw the arrow from the pair to the function object. Else, it must be another data object and we recursively draw that.

## Limitations

Due to how the interpreter works, function frames that have finished execution are removed and discarded from the frame stack. The context passed to the visualiser (and the interpreter), and consequently the model drawn, is hence missing these frames. This means that the environment model drawn shows all currently active frames, rather than all frames that have been rendered up to that point.

Within the data structures themselves, there is an issue that needs to be fixed. All pairs have a fixed length and therefore long strings stored in pairs will exceed the pair width.

## Testing

Proper test cases should be introduced in the future. In the interim, below are some reference test cases for manual testing.

**Code Sample 1** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=MYewdgzgLgBAZmGBeGAKAlMgfDARAGVwG4AoUSWAD2RgG0BGAGhgAcBDASwCdUNsYmaTEhwAmdMwA2HaKkHtuqUcwDMEofzXM%2BIvABUAEgEkAyrmYBWZgDYAuqXLQYATxrTZlBreafR3mFCckqie9LbqgRzBvuHMCOikJLgARlwApmwA1iwgHGCwABZp6cRAA))

![Sample Result 1](https://i.imgur.com/TRAhnXA.png)

**Code Sample 2** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=MYewdgzgLgBAZmGBeGAKAlMgfDAjAbgChRJYAPZGAbVwBoYAHAQwEsAnVZ91OmAJnT0AzIJgAWALpES0GABtKcltB71CSlRqir%2Bw%2BgkFkaEmPRr0uHOgP1h6Y%2BgFYJ9wYQzYYATnpl0RQgAiACM2AFMmAGsGEBYwWAALMPDA-CA))

![Sample Result 2](https://i.imgur.com/NHVLuCR.png)

**Code Sample 3** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=MYewdgzgLgBAHgRhgXhgGwJbQBQIDQwBMAlANwBQokschK6WU2AzAQCxnnkQCmUA%2BgAseAQwAm2KCIxpstYgUSdeAqTMnTZSxSQrkARACMATqIDWABxAYwsYaf2kgA))

![Sample Result 3](https://i.imgur.com/bZLCuUG.png)

**Code Sample 4** ([link](https://share.sourceacademy.nus.edu.sg/cuuww))

![Sample Result 4](https://i.imgur.com/7C51Kxg.png)

**Code Sample 5** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&exec=1000&ext=NONE&prgrm=GYVwdgxgLglg9mABMATACgJSIN4ChEGIQIDOUiAhmHFABYCmATogLyIDaAjADSIq8BmALoBufIQBEAI0b0KAawAOcGGHINZEsYUSyoIRkio0NYgL65coSLASIANggDmwMJjw779cgA9WydAxtQi9yJDYfYIJiMDJEKHo4tnsYMjQfXn5EAV4AFkRuAFYg8QJraHgjd1KdIlJyVQTDCntCUamMBatGp0YuLB6AHcUpIdUqDRC3gA2XgB2EtrJGTklFTVEDXoe5YI9AyQADijECx0Dw0pMc0tHMBc3IKA))

![Sample Result 5 Part 1](https://i.imgur.com/MsRO70A.png)
![Sample Result 5 Part 2](https://i.imgur.com/LRXQz8y.png)

## Future Improvements
* Solve the limitation of not being able to show all historically created frames as mentioned above (will need changes to `js-slang`)
* Visualisation of arrays
* Representation of functions belonging to the global frame (e.g. const x = pair) should be implemented
* Improve text formatting in data structures (eliminate the problem of long text being cut off)
* Allow arrows to be hovered over individually instead of all at once (this involves coding each arrow as its own object with its own properties)