Welcome to the jsimgui wiki! This is very WIP.

# Integration
```js
import { ImGui, ImGuiImplWeb } from "@mori2003/jsimgui";

const myCanvas = document.querySelector("#your-canvas");

await ImGuiImplWeb.Init({
    canvas: myCanvas
});

function frame() {
    ImGuiImplWeb.BeginRender();

    ImGui.Begin("New Window");
    ImGui.Text("Hello from JS!");
    ImGui.End();

    // Render your scene...

    ImGuiImplWeb.EndRender();
    requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

# Images

## Load Image using HTMLImageElement
```js
const myId = ImGuiImplWeb.LoadTexture(); // Get an ID
const myImg = new Image();
myImg.src = "..." // Some url to an image
myImg.onload = () => {
    ImGuiImplWeb.LoadTexture(myImg, myId); 
}
```
Then use the id to display it:
```js
ImGui.Image(new ImTextureRef(myId), new ImVec2(100, 100))
```

## Load Image using Array
```js
const myId = ImGuiImplWeb.LoadTexture(
    new Uint8Array([255, 0, 0, 255]),
    { width: 1, height: 1} // Need to be specified if using an array
);
```

# Fonts
TODO!

# API Notes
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