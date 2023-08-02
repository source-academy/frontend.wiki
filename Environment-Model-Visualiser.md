## Overview

This tool generates drawings of the environment model of a program at a particular point in its execution. The model aims to follow as closely as possible the structure [defined in the official module textbook](https://source-academy.github.io/sicp/chapters/3.2.html).

To generate the model, select a breakpoint in the gutter on the left, then run the program. Click the "Env Visualizer" button to switch to the environment model tab and view the model.

Data structures such as arrays and pairs are visualised using the box-and-pointer-notation. Each compound object is shown as a pointer to a box. 
The box for a pair has two parts, the left containing the head and the right containing the tail.
The box for an array comprises multiple parts, each representing the corresponding index in the array. 
Arrows linking different data structures can be hovered over to see clearly where they point to.

We followed certain heuristics when creating the diagram:
- Frames assigned an (x, y) grid coordinate with the y-coordinate being its depth from the global frame, and the x-coordinate representing the order of creation of each frame, where `x-coordinate of newer frames` ≥ `x-coordinate of older frames`.
- Function objects are placed to the right of its enclosing environment frame.
  - Function objects can be hovered over to view the tooltips containing its parameters and function body.
  - In print mode, all tooltips are expanded with the parameters and only the first few characters of the function body displayed.
- Arrays are placed in `ArrayLevel`s between `FrameLevel`s, with its x and y position being close to the mean position of arrays / bindings pointing to it. 
  - Each Array is assigned to an `ArrayLevel` based on its y position, and it is placed at the highest available array sublevel within the `ArrayLevel` at that x position.
  - In general, arrows point to arrays from its left/right, and exit from array units from its top/bottom, travelling horizontally/vertically to the target objects.
  - For arrays within the same `ArrayLevel` but at different array sublevels, arrows take shortest path from the array unit to the target array
  - For arrows from an array to itself, the arrow exits array unit from top and points back down.
- Arrows moving between different levels and frames move along `ArrowLane`s, which are just various x positions (vertical lanes to the left of Frames) and y positions (horizontal lanes between FrameLevels and ArrayLevels) which might intersect with arrays, but not Frames or function objects. Each ArrowLane consists of multiple "sublanes" (same x or y position), with sublanes being evenly spaced from one another. Arrows pointing to the same object will be assigned to the same sublane, and arrows within the same ArrowLane pointing to different objects might be assigned to the same sublane if all sublanes are filled.

## Technical Details

The visualiser works closely with JS Slang. Whenever the interpreter meets a breakpoint, the current program context is sent to both the debugger and the visualizer. The visualizer receives the context in the form of an `EnvTree`, which represents all of the frames created in the program's execution. Each node in the tree represents a frame, which in turn is a table of bindings (as defined in the textbook). The parent pointer of each node is hence a pointer to its enclosing environment. The tree is rooted at the node representing the global function bindings.

The visualizer depends on [`KonvaJS`](https://konvajs.org/) and its corresponding `React` bindings from [`react-konva`](https://konvajs.org/docs/react/index.html). The feature resides under `src/features/envVisualizer` and is exposed via [`EnvVisualizer.tsx`](https://github.com/source-academy/cadet-frontend/blob/master/src/features/envVisualizer/EnvVisualizer.tsx) in that directory.

We make use of Typescript and try to follow OOP concepts with JS ES6 classes. Drawing logic and dimension calculations etc. pertaining to a certain type of value (array, for example) are encapsulated within their own class files. Overall, this has led to better correctness, extensibility, maintainability, and collaboration (its predecessor was a single file with ~3K LoC).

For a rough outline, we have a `Layout` class that encapsulates the canvas and calculations. The [`Layout`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/EnvVisualizerLayout.tsx) contains a single [`Grid`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/components/Grid.tsx), which contains an array of [`Level`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/components/Level.tsx)s alternating between [`FrameLevel`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/components/FrameLevel.tsx)s and [`ArrayLevel`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/components/FrameLevel.tsx)s. 
Each `Frame` within the grid is assigned an (x, y) coordinate, with `Frame`s aligned horizontally by its x-coordinate, and vertically by its y-coordinate. The y-coordinate is determined by the `Frame`’s depth from the global frame, and the x-coordinate is determined by the order of creation of the frame.`FrameLevel`s each contain an array of [`Frame`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/components/Frame.tsx)s with the same y-coordinate. A `Frame` has [`Binding`](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/components/Binding.tsx)s, which consists of a key (string) and the associated data. The data can be of any type: functions, arrays, pairs, etc. Hence, we have [wrapper classes](https://github.com/source-academy/frontend/tree/master/src/features/envVisualizer/components/values) for each of these types, encapsulating the logic for dimension calculations and drawing for that specific type.

The x-position of frames (including function objects) and the relative position of bindings within each frame is first calculated for the entire diagram, and each `Frame` is added to the correct `FrameLevel`. Then, the ideal positions for `ArrayValue`s are calculated and they are added to the correct `ArrayLevel`. The y-position of each `Level` is updated based on the height of each `Level`.

After the objects are initialised and the dimensions/coordinates are calculated, `Layout.draw()` is invoked, which in turns triggers a cascade of `draw()` invocations in its children and their children etc. The arrows from any object or frame would be created and handled within the object’s draw method. The frames and layers are drawn from right to left and bottom to top to ensure that function tooltips will be above frames to its right.

Exporting: The last JS Slang Context is stored, and toggling printable mode will reuse the current Context and redraw the entire diagram with different colours and the truncated tooltip being used for function objects. Clicking on save will obtain the image data url of the entire konva stage, and save it as multiple images of width ≤ 25000px

## Limitations

- **Testing**: While there is snapshot testing implemented currently, it may not be very comprehensive and complete. It may be possible for wrong/broken layouts to pass the tests. By nature, testing of this tool may ultimately require visual inspection. It is not clear how to programmatically verify the visual 'correctness'.
- **Arrows**: Arrows moving horizontally within an ArrayLevel between array sublevels currently overlap.
- **Garbage Collected Functions**: Over the course of the program's execution, many functions may be created. However, it may so happen that they are no longer referenced in later parts of the program, following which they will be garbage collected. Our tool will hence be unable to visualize such functions.
- **Large Canvas Scrolling**: Our current implementation is slow at handling large canvas such as the environment model of a metacircular evaluator. A possible way to optimise this is to emulate the scrollbars using canvas, to render only the visible portion of the environment model at a time. To get started, you may want to refer to [Large Canvas Scrolling Demo using Konva](https://konvajs.org/docs/sandbox/Canvas_Scrolling.html).

## Testing

Snapshot testing is implemented [here](https://github.com/source-academy/frontend/blob/master/src/features/envVisualizer/__tests__/EnvVisualizer.tsx). It executes some previously problematic or tricky code samples and calculates the layout. It then checks that the general structure of the layout and data in the frames is correct. However, it may be worth noting that this may not be a fully comprehensive test. It aims to prevent glaring errors but subtly wrong visualizations may still pass.
Some automated tests conducted for each sample program includes: checking function object is next to enclosing frame, ensuring svg path of arrows from function object to enclosing frame, and from array unit to array within the same level behaves correctly. More tests can be added to reduce the amount of manual testing needed.

For a more comprehensive test, a manual visual inspection may still be required. We have amassed a collection of code samples to test against.

## Animations
Introducing animations to the current visualiser, particularly focusing on the interactions between the Agenda and Stash, would be a highly advantageous enhancement. At present, the visualiser only provides static snapshots of execution at each step increment, which limits the understanding of data movement between the Agenda and Stash. By incorporating animations, users would have the opportunity to observe dynamic data flow, specifically during pop and push actions in the Agenda and Stash. These animations would offer a clear and visual representation, illustrating how data is processed and transferred, resulting in a better comprehension of complex code execution.

For instance, when items are pushed into the Agenda or popped from it, smooth animations could demonstrate the movement of data, creating seamless transitions between states. Similarly, animations could visually depict data being added to or removed from the Agenda, showcasing the evolving state of the Agenda as the program runs. Moreover, as users step through the code, animations can showcase how the content of the Stash evolves with changes in the Agenda. This can be particularly helpful in visualizing the state of the stash at different points in the program's execution, aiding in debugging efforts.

Incorporating animation principles such as 'Anticipation' and 'Slow in and slow out' from [Disney's 12 principles of animation](https://www.creativebloq.com/advice/understand-the-12-principles-of-animation) would be a suitable enhancement for the visualiser. Presently, the visualiser highlights the AgendaItem that is currently being processed, and adding 'Anticipation' would complement this highlighting feature. By introducing anticipation animation, the visualiser can prepare the user for upcoming actions, drawing their attention to the item that will be processed next. The 'Anticipation' principle involves providing a subtle hint or movement before a significant action takes place. For example, when a new item is about to be moved from the Agenda to the Stash, a slight animation could preview the item's placement or movement direction, creating anticipation for the upcoming event.

Similarly, incorporating 'Slow in and slow out' animation would add a sense of realism and smoothness to the visualiser. When items are added or removed from the Agenda, using slow-in and slow-out animations would make the transitions more visually pleasing and natural. This animation principle involves easing in and easing out of movements, creating a more fluid and dynamic representation of data flow.

### Konva Animations
Given that the visualizer utilizes `KonvaJS`, a suitable approach for incorporating animations would involve using the [`Konva.Tween`](https://konvajs.org/docs/tweens/Linear_Easing.html) and [`Konva.Animation`](https://konvajs.org/docs/animations/Create_an_Animation.html) constructors. To introduce an anticipation effect for the current item being processed, a combination of scaling and highlighting the AgendaItem could be implemented. By using the `Konva.Animation` [scaling](https://konvajs.org/docs/animations/Scaling.html), the AgendaItem could be smoothly scaled up before its execution, creating a visual cue that something significant is about to happen.

The assortment of [easing](https://konvajs.org/docs/tweens/All_Easings.html) functions available through `Konva.Tween` presents an ideal foundation for implementing the 'Slow in and slow out' effect, with a particular emphasis on the `StrongEaseInOut` function. Leveraging the `StrongEaseInOut` easing function in the movement of the AgendaItems would introduce a gradual acceleration and deceleration to the transitions between the Agenda and Stash. This would contribute to a more natural and polished animation, resulting in a visually appealing portrayal of data movement within the visualizer.

Incorporating animations into the visualizer, given the redrawn diagram at each step, may present some challenges. However, a viable approach to overcome this obstacle is by introducing a delay in the redrawing process until the animations are completed. By implementing a delay mechanism, the visualizer can pause the diagram redraw until the animations have finished their execution. This synchronization ensures that  the visualizer can successfully accommodate animations while maintaining a coherent and informative representation of code execution.

## Future Improvements

* ~Solve the limitation of not being able to show all historically created frames as mentioned above (will need changes to `js-slang`)~ _done by SA2122_
* ~Visualisation of arrays~ _done by SA2122_
* ~Representation of functions belonging to the global frame (e.g. const x = pair) should be implemented~ _done by SA2122_
* ~Improve text formatting in data structures (eliminate the problem of long text being cut off)~ _done by SA2122_
* ~Allow arrows to be hovered over individually instead of all at once (this involves coding each arrow as its own object with its own properties)~ _done by SA2122_
* Downloading visualizations
* Large Canvas Scrolling (see above)
* Toggle between 'show all frames created' and 'show current frames only'
* Store previous visualizations and add buttons to go back and forth
* Show array indexes
* Animations (see above)
* Arrows (see above)
* Testing (see above)
* Garbage Collected Functions (see above) - this should be toggle-able, as no GC may mean performance issues for programs that heavily use TCO for example (fixed in https://github.com/source-academy/frontend/issues/1973, can't reproduce performance issues)
