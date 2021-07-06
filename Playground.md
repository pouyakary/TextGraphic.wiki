The playground is an interactive REPL with auto-complete suggestions and result previews that you can use to play around with TextKit and test your ideas in. It is always loaded with TextKit and shortcuts and provides some good debugging views for you so that you can easily see what is going right or wrong.

![Screenshot showing the TextKit Playground](https://user-images.githubusercontent.com/2157285/124616367-425acf00-de8b-11eb-8b0a-a1a3994a61fe.png)

<br>

## Box Preview Environment 

The playground previews the results of your inputs right away. The value is mostly rendered in bold format whereas the type is indicated after a slash. For class instances the type is instance and the value becomes the name of the class:

![An screenshot of Playground that renders different types along the value](https://user-images.githubusercontent.com/2157285/124649656-05540400-deae-11eb-8f2c-bc086d89a52f.png)

<br>

## Environment Context

- __The `$` Renderer__<br> Its environment has a constant `$` that represents a local _ANSI Terminal Style Renderer_ as a shortcut for working with the ViewProtocol classes. Also if you use the `$`, the playground previews it for you with some debugging tools (the preview shows the bounds of the view as well as a bullet point that shows the baseline).

- __TextKit Namespace__ <br> What is inside of `TextKit` can be accessed without the `TextKit` namespace inside of the playground. So you write something like `new CanvasView( 20, 10, $ )` and it works. 


- __Math Namespace__ <br> Just like the `TextKit` you can easily access the `Math` functions without the `Math.` in the first of them. So you can write things like `sqrt(abs(floor(-4 / 3)))`

<br>

## Commands

- `.exit` gets out of the app
- `.clean` cleans the screen
- `.clear` cleans up and resets the context

<br>

## Installation

```shell
% npm run build
% npm link

## in case the linking didn't work use:
% npm run fix-playground-setup

## once installed you can run the app via
% textkit
```

__NOTE__ <br> Keep in mind that the environment is also for testing the development of the TextKit itself. So if you have the TypeScript compiler at the watch mode, then each time you enter into the playground you'll get the latest build.
