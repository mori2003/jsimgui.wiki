> [!NOTE]
> If you feel this wiki is incomplete or could be improved, feel free to open an issue!

# Getting Started
## Installation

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

Alternatively, you can import it directly from a CDN such as [esm.sh](https://esm.sh/) or [esm.run](https://www.jsdelivr.com/esm):

```js
import { ImGui, ImGuiImplWeb } from "https://esm.sh/@mori2003/jsimgui";
```
```js
import { ImGui, ImGuiImplWeb } from "https://esm.run/@mori2003/jsimgui";
```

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

## Integration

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
# Usage
## Images

Image loading and updating is done using the `ImGuiImplWeb.LoadTexture()` function. There are multiple ways to use this:

```js
const myRef = ImGuiImplWeb.LoadTexture(); // Simply get an ImTextureRef. This will load an `invisible` texture.

const myRef = ImGuiImplWeb.LoadTexture(myHtmlImg);

const myRef = ImGuiImplWeb.LoadTexture(myU8Array, { width: ..., height: ...});
```

Then you can display the image like so:

```js
ImGui.Image(myRef, new ImVec2(100, 100));
```

For updating an existing image/texture, you simply pass the same `ImTextureRef` to the `LoadTexture` function:

```js
ImGuiImplWeb.LoadTexture(myNewImg, { ref: myRef });
```

## Load Image using HTMLImageElement

To load an image from an `HTMLImageElement`:

```js
const myRef = ImGuiImplWeb.LoadTexture(); // Get an ID

const myImg = new Image();
myImg.src = "..." // Some URL to an image
myImg.onload = () => {
    // When our image is loaded, we simply update our texture
    ImGuiImplWeb.LoadTexture(myImg, { ref: myRef });
}
```

### Load Image using Array

You can also pass an `Uint8Array` to the `LoadTexture` function:

```js
const myRef = ImGuiImplWeb.LoadTexture(
    new Uint8Array([255, 0, 0, 255]),
    { width: 1, height: 1} // Need to be specified if using an array
);
```

### Custom Image loading

If desired it's also possible to use a custom image loading function. Use this if you require additional processing/filtering. Here an example with using linear filtering in WebGL:

```js
ImGuiImplWeb.LoadTexture(myImg, {
    ref: myRef,
    processFn: (data, options) => {
        const gl = context;
        const texture = ImGuiImplWeb.GetEmscriptenExports().GL.textures[options.id];
        gl.bindTexture(gl.TEXTURE_2D, texture);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MIN_FILTER, gl.LINEAR);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_MAG_FILTER, gl.LINEAR);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_S, gl.CLAMP_TO_EDGE);
        gl.texParameteri(gl.TEXTURE_2D, gl.TEXTURE_WRAP_T, gl.CLAMP_TO_EDGE);
        gl.texImage2D(gl.TEXTURE_2D, 0, gl.RGBA, gl.RGBA, gl.UNSIGNED_BYTE, data);

        return texture;
    },
});
```

<img width="123" height="142" alt="Bildschirmfoto 2025-08-16 um 13 00 58" src="https://github.com/user-attachments/assets/12850d21-d82d-4deb-b46f-6cff8ac7c171" />


## Fonts

also see: https://github.com/ocornut/imgui/blob/master/docs/FONTS.md

To load a new font (.ttf or .otf supported):

```js
const fontBuf = await (await fetch("./NotoSansCJKjp-Medium.otf")).arrayBuffer();

ImGuiImplWeb.LoadFont('NotoSansCJKjp-Medium.otf', new Uint8Array(fontBuf));
ImGui.GetIO().Fonts.AddFontFromFileTTF('NotoSansCJKjp-Medium.otf');
```

```js
ImGui.Begin("Font")
ImGui.Text("こんにちは！テスト");
ImGui.End();
```

<img width="196" height="115" alt="image" src="https://github.com/user-attachments/assets/331eebe3-bcc7-4b0a-adf6-7cb9d338f2d1" />

For colored emojis, you need to use the freetype font loader.

```js
await ImGuiImplWeb.Init({
    canvas,
    fontLoader: "freetype",
    // ...
});

const fontBuf = await (await fetch("./seguiemj-1.35-flat.ttf")).arrayBuffer();

ImGuiImplWeb.LoadFont('seguiemj-1.35-flat.ttf', new Uint8Array(fontBuf));
const fontConfig = ImFontConfig.New();
fontConfig.FontDataOwnedByAtlas = true;
fontConfig.OversampleH = 0;
fontConfig.OversampleV = 0;
fontConfig.GlyphMaxAdvanceX = Number.MAX_VALUE;
fontConfig.RasterizerMultiply = 1.0;
fontConfig.RasterizerDensity = 1.0;
fontConfig.EllipsisChar = 0;
fontConfig.SizePixels = 12.0;
fontConfig.FontLoaderFlags = ImGui.FreeTypeLoaderFlags.LoadColor; // Load font with color support
ImGui.GetIO().Fonts.AddFontFromFileTTF('seguiemj-1.35-flat.ttf', 0.0, fontConfig);
```

```js
ImGui.Begin("Font")
ImGui.Text("😀🥪🍇✏️");
ImGui.End();
```

<img width="196" height="115" alt="image" src="https://github.com/user-attachments/assets/90b0fc30-ec81-47a0-820b-5f488a9f8adf" />


## INI Settings


You can set callbacks for saving and loading the Dear ImGui INI settings via `ImGuiImplWeb.SetSaveIniSettingsFn` and `ImGuiImplWeb.SetLoadIniSettingsFn`. The save function will be called automatically whenever Dear ImGui wants to save changes (window resizing, closing, etc.). The load function will be called by `ImGuiImplWeb.Init`, so it should be set before that. Alternatively you can use the normal `ImGui.SaveIniSettingsToMemory` and `ImGui.LoadIniSettingsFromMemory` functions at any time.

A short example saving to browsers local storage:

```js
ImGuiImplWeb.SetSaveIniSettingsFn((iniData) => {
    localStorage.setItem("imgui-ini", iniData);
});

ImGuiImplWeb.SetLoadIniSettingsFn(() => {
    return localStorage.getItem("imgui-ini");
});

await ImGuiImplWeb.Init(...);
```

## API Notes

### Arrays

Arrays are modified in-place when passed as arguments. Single-sized arrays are also used for references:

```js
const color = [0.2, 0.8, 0.5];
ImGui.ColorEdit3("BackgroundColor", color); // Modifies the color array.
const isVisible = [true];
ImGui.Checkbox("Show Window", isVisible); // Modifies isVisible[0].
```

### Enums

Enums names have been shortened, e.g. `ImGuiWindowFlags_None` as `ImGui.WindowFlags.None`. They are accessible in the exported `ImGui` object.

```js
ImGui.SetNextWindowPos(new ImVec2(10, 10), ImGui.Cond.Once);
```
