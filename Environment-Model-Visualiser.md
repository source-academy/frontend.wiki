# Overview

This tool generates drawings of the environment model of a program at a particular point in its execution. The model aims to follow as closely as possible the structure [defined in the official module textbook](https://www.comp.nus.edu.sg/~cs1101s/sicp/chapters/52).

To generate the model, select a breakpoint in the gutter on the left, then run the program. Click the "Env Visualizer" button to switch to the environment model tab and view the model. Function objects can be clicked on to view their associated parameters and function body.

# Technical Details

The visualiser depends closely on the Inspector module to function. Whenever the interpreter meets a breakpoint, the current program context is sent to both the debugger and the visualiser. <editing in progress>