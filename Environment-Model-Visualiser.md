## Overview

This tool generates drawings of the environment model of a program at a particular point in its execution. The model aims to follow as closely as possible the structure [defined in the official module textbook](https://www.comp.nus.edu.sg/~cs1101s/sicp/chapters/52).

To generate the model, select a breakpoint in the gutter on the left, then run the program. Click the "Env Visualizer" button to switch to the environment model tab and view the model. Function objects can be clicked on to view their associated parameters and function body. Data objects (lists and arrays) are represented as a triangle and not fully drawn out.

## Technical Details

The visualiser depends closely on the Inspector module to function. Whenever the interpreter meets a breakpoint, the current program context is sent to both the debugger and the visualiser. The model drawn therefore closely mirrors the breakdown of the program as shown in the inspector panel. View the [Inspector page of the js-slang repo](https://github.com/source-academy/js-slang/wiki/Inspector) for more information on how the context is obtained.

The visualiser runs on HTML's Canvas API and the [ConcreteJS helper framework](http://www.concretejs.com/). The core logic is in a single JS file, at [`externalLibs/env_visualizer/visualizer.js`](https://github.com/source-academy/cadet-frontend/blob/master/public/externalLibs/env_visualizer/visualizer.js).

## Limitations

Due to how the interpreter works, function frames that have finished execution are removed and discarded from the frame stack. The context passed to the visualiser (and the interpreter), and consequently the model drawn, is hence missing these frames.

## Testing

Proper test cases should be introduced in the future. In the interim, below are some reference test cases for manual testing.

**Code Sample 1** ([link](https://sourceacademy.nus.edu.sg/playground#chap=4&ext=NONE&prgrm=GYVwdgxgLglg9mABAQwBQAdkCdkFsCMANIpjrgEwCUiA3gLABQiziECAzlIgB6IC8iAETIARhEEBuRi1YcuAT36IANjE5SmLaS1CRYCRCNTV6mmczZhOiGEvwbzLZPmMOWAX23MviXdHhIEMa0PjKW1ooCzm6O4VwAXkqqnKhEKmpQqOTEAMyUlDHmcYjx%2BEkZWbkFoSxG1QyMPp5miD5B9c2MfvpIzsGmYXKIUACmnAD6pHh2hVgjUCBYSOQazcW8AvaMaJgwWMRq48lQ9UA))

![Sample Code](https://i.imgur.com/pyf56sA.png)

![Sample Result 1](https://i.imgur.com/rHyS6pg.png)

## Future Improvements
* Solve the limitation of not being able to show all historically created frames as mentioned above (will need changes to `js-slang`)
* Switch to the data visualiser tab and display the corresponding data structure when a data object is clicked