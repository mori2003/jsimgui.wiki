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

# Integration

You have to call `ImGuiImplWeb.Init(...)` before using any other functions.


```js
import { ImGui, ImGuiImplWeb } from "@mori2003/jsimgui";

await ImGuiImplWeb.Init({
    canvas: myCanvas,
    // device: myGPUDevice, // Required for WebGPU
});

function render() {
    ImGuiImplWeb.BeginRender();

    ImGui.Begin("My Window");
    ImGui.Text("Hello, world!");
    ImGui.End();

    // Render your scene...

    ImGuiImplWeb.EndRender();
    // ImGuiImplWeb.EndRender(myPassEncoder); passing a GPURenderPassEncoder is required for WebGPU


    requestAnimationFrame(render);
}

requestAnimationFrame(render);
```

You can specify a few options in the `Init` function.

```js
await ImGuiImplWeb.Init({
    canvas: myCanvas,
    device: myGPUDevice, // Required for WebGPU
    backend: "webgl", // (optional) this is most likely already inferred from the canvas
    fontLoader: "truetype", // (optional) you can choose between `truetype` and `freetype`
    loaderPath: "...", // (optional) you can specify a custom path to the emscripten loader script.
});
```