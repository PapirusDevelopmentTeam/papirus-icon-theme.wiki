## Pixel alignment

This is a basic and the most important concept of the Papirus icon theme. Pixel alignment in icon design refers to the precise arrangement of elements within an icon along the pixel grid (<kbd>Shift-3</kbd> or <kbd>#</kbd> in Inkscape). It ensures that the edges and details of the elements align with the physical pixels on a monitor, creating a sharp and clean appearance, especially at smaller sizes. By aligning pixels to the grid, designers can avoid blurry or distorted visuals. This results in a more polished and more professional icon that will look good regardless of the screen it is displayed on, HiDPI or not.

Here is an example of how the icon will be rendered with pixel alignment:

[[/assets/pixel_alignment_ok.png|alt=Pixel alignment is OK]]

and without it:

[[/assets/pixel_alignment_missing.png|alt=Pixel alignment is missing]]

## Multiple icon sizes

You maybe heard that SVG is a vector graphic format and that it perfectly scales to any size. The latter is more of a myth. It's true when an SVG file has a scale of 2x, 3x, 4x, etc., but not when it has a scale such as 1.5x or 0.75x.

Here is an example of how the 16px icon will be rendered for 12px, 16px, 24px, and 32px:

[[/assets/svg_scaling_example.png|alt=SVG scaling example]]

As you can see, only 1x and 2x scaling looks great. Other values look blurry because they lack [pixel alignment](#pixel-alignment).

## Recommended steps for creating a set of icons

```mermaid
flowchart TD
	48(("48px")) ==>|"1: Group all objects [Ctrl+a] then [Ctrl+g]<br/>2: Scale the group and margins down 2 times to the edge<br/>3: Resize SVG to 24x24 [Ctrl+Shift+D]<br/>4: Ungroup it [Ctrl+Shift+G]<br/>5: Fix the size of the objects and align them to the 20x20 pixel grid with 2px margins (ignoring the bottom shadow)<br/>6: Save it as 24px"| 24(("24px"))
	24 ==>|"1: Group all objects [Ctrl+a] then [Ctrl+g]<br/>2: Move the group 1px up and 1px left [Up] then [Left]<br/>3: Resize SVG to 22x22 [Ctrl+Shift+D] so that it has 1px margins<br/>4: Save it as 22px"| 22(("22px"))
	24 ==>|"1: Resize SVG to 32x32 [Ctrl+Shift+D]<br/>2: Resize the objects to fit the 28x28 pixel grid with 2px margins<br/>3: Recreate all light outlines and shadows in 1px height<br/>4: Save it as 32px"| 32(("32px"))
	32 ==>|"1: Resize SVG to 64x64 [Ctrl+Shift+D]<br/>2: Group all objects [Ctrl+a] then [Ctrl+g]<br/>3: Scale the group and margins up 2 times to fit the 56x56 pixel grid with 4px margins<br/>4: Ungroup it [Ctrl+Shift+G]<br/>5: Recreate all light outlines and shadows in 1px height<br/>6: Save it as 64px"| 64(("64px"))
	24 ==>|"1: Resize SVG to 16x16 [Ctrl+Shift+D]<br/>2: Simplify the icon by removing the light outlines and shadows<br/>3: Resize all objects to fit the 16x16 pixel grid with no margins<br/>4: Save it as 16px"| 16(("16px"))
```

## Objects vs strokes vs paths

Follow these recommendations to choose between objects (rectangles, circles, etc.), strokes, and paths.

1. Do not convert rectangles with rounded corners to paths when it can be avoided.
2. Convert two and more rectangles with the same colours if their corners are sharp.
3. Try to avoid converting circles to paths.
4. Do not convert strokes to paths when it can be avoided.
5. Combine <kbd>Ctrl+K</kbd> strokes with the same colours and stroke-width.

## Common tips

1. To prevent shadows/outlines from overlapping, group <kbd>Ctrl+G</kbd> them and set opacity to the whole group, not the individual objects. See shadow under > symbol in [utilities-x-terminal.svg](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme/blob/20230901/Papirus/48x48/apps/utilities-x-terminal.svg) icon.
2. Never use text objects in icons, use symbols from [font.svg](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme/blob/master/tools/work/font.svg) file instead.
3. Never use clipPath in icons.
4. Enable snapping to the grid and edges to snap objects and anchor points to the nearest pixel. It can help to achieve precise pixel alignment and prevents any accidental misalignment.
