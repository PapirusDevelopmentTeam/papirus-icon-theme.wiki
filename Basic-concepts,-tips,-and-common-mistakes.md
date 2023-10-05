## Pixel alignment

This is a basic, and maybe, most important concept of Papirus icon theme. Pixel alignment in icon design refers to the precise arrangement of elements within an icon along the pixel grid. It ensures that the element's edges and details align with the pixels, creating a sharp and clean appearance, especially at smaller sizes. By adhering to pixel alignment, designers can avoid blurry or distorted visuals, resulting in a more polished and professional icon that will be consistent across different screens, with HiDPI and without.

## Objects vs strokes vs paths

Follow these recommendations to choose between objects (rect and circle), strokes, and paths.

1. Do not convert rectangles with rounded corners to paths when it may be avoided.
2. Convert two and more rectangles with the same colors if their corners are sharp.
3. Try to avoid converting circles to paths.
4. Do not convert strokes to paths when it can be avoided.
5. Combine <kbd>Crtl-K</kbd> couple and more strokes with the same colors, and the same stroke-width into one.

## Common tips

1. To avoid shadow overlapping for two or more objects, group them (<kbd>Ctrl+G</kbd>) and set opacity to the group instead of the objects. See shadow under > symbol in [utilities-x-terminal.svg](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme/blob/20230901/Papirus/48x48/apps/utilities-x-terminal.svg) icon.
2. Never use text objects in icons, use symbols from [font.svg](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme/blob/master/tools/work/font.svg) file instead.
3. Never use clipPath in icons.
4. Enable snapping to the grid, and edges to snap objects and anchor points to the nearest pixel. This can help ensure precise alignment and prevent any accidental misalignment.