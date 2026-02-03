# Installation
## Package Manager

To add the library to your project using your favorite package manager:

```sh
npm add @mori2003/jsimgui
```
```sh
bun add @mori2003/jsimgui
```
```sh
deno add npm:@mori2003/jsimgui
```

Packages are available on:
- [npm](https://www.npmjs.com/package/@mori2003/jsimgui)
- [JSR](https://jsr.io/@mori2003/jsimgui)
- [GitHub Packages](https://github.com/mori2003/jsimgui/pkgs/npm/jsimgui)

## CDN

Alternatively, you can import it directly from a CDN such as [esm.sh](https://esm.sh/) or [esm.run](https://www.jsdelivr.com/esm):

```js
import { ImGui, ImGuiImplWeb } from "https://esm.sh/@mori2003/jsimgui";
```
```js
import { ImGui, ImGuiImplWeb } from "https://esm.run/@mori2003/jsimgui";
```

## Import Alias

> [!TIP]
> You can also use import aliases and maps.
>
> In your `package.json`, add the alias to your `dependencies` and resync the packages:
> ```json
>   "dependencies": {
>     "imgui": "npm:@mori2003/jsimgui"
>   }
> ```
>
> Or, if you are using a CDN, you can add an `importmap` to your HTML:
> ```html
> <script type="importmap">
> {
>     "imports": {
>         "imgui": "https://esm.sh/@mori2003/jsimgui"
>     }
> }
> </script>
> ```
>
> Then you can import it as:
> ```ts
> import { ImGui, ImGuiImplWeb } from "imgui";
> ```

## Setup
### HTML

Dear ImGui renders to a `<canvas>` element.

```html
<!DOCTYPE html>
<html>
    <head>
        <style>
            body {
                margin: 0;
            }

            canvas {
                display: block;
                width: 100vw;
                height: 100vh;
            }
        </style>
        <script type="module" src="main.js"></script>
    </head>
    <body>
        <canvas id="imgui"></canvas>
    </body>
</html>
```

### JavaScript

In your JavaScript, initialize the library and start the render loop.

```js
// main.js
import { ImGui, ImGuiImplWeb } from "@mori2003/jsimgui";

const canvas = document.querySelector("#imgui");

await ImGuiImplWeb.Init({ canvas });

function frame() {
    // Resize canvas to fit window
    canvas.width = canvas.clientWidth;
    canvas.height = canvas.clientHeight;

    ImGuiImplWeb.BeginRender();
    ImGui.Begin("My Window");
    ImGui.Text("Hello World!");
    ImGui.End();

    ImGui.ShowDemoWindow();

    // Draw your scene...

    ImGuiImplWeb.EndRender();
    requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

> [!NOTE]
> `ImGuiImplWeb.Init` supports additional options:
> ```js
> await ImGuiImplWeb.Init({
>   canvas: myCanvas,
>   device: myGpuDevice, // Required for WebGPU
>   backend: "webgl2", // "webgl", "webgl2", or "webgpu"
>   fontLoader: "truetype" // "truetype" or "freetype"
> })
> ```

> [!TIP]
> The examples use `ImGuiImplWeb` helpers (`BeginRender`/`EndRender`).
> For more control, you can use the backend functions directly:
> ```js
> function frame() {
>   ImGuiImplOpenGL3.NewFrame();
>   ImGui.NewFrame();
>
>   // ...
>
>   ImGui.Render();
>   ImGuiImplOpenGL3.RenderDrawData(ImGui.GetDrawData());
> }
> ```