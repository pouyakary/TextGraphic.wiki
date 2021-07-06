# TextKit Playground (REPL)

The playground is an interactive REPL with auto-complete suggestions and result previews. 

![Screenshot showing the TextKit Playground](https://user-images.githubusercontent.com/2157285/124616367-425acf00-de8b-11eb-8b0a-a1a3994a61fe.png)

## Box Preview Environment 

## Environment Context

- __The `$` Renderer__<br> Its environment has a constant `$` that represents a local _ANSI Terminal Style Renderer_ as a shortcut for working with the ViewProtocol classes. Also if you use the `$`, the playground previews it for you with some debugging tools (the preview shows the bounds of the view as well as a bullet point that shows the baseline).

- __TextKit Namespace__ <br> What is inside of `TextKit` can be accessed without the `TextKit` namespace inside of the playground. So you write something like `new CanvasView( 20, 10, $ )` and it works. 

- __Math Namespace__ <br> Just like the `TextKit` you can easily access the `Math` functions without the `Math.` in the first of them. So you can write things like `sqrt(abs(floor(-4 / 3)))`


## Commands

- `.exit` gets out of the app
- `.clean` cleans the screen
- `.clear` cleans up and resets the context

## Installation

```shell
% npm run build
% npm link

## in case the linking didn't work use:
% npm run fix-playground-setup

## once installed you can run the app via
% textkit
```