## Pixel alignment

This is a basic, and maybe, most important concept of Papirus icon theme. Pixel alignment in icon design refers to the precise arrangement of elements within an icon along the pixel grid (<kbd>Shift-3</kbd> in Inkscape). It ensures that the element's edges and details align with the pixels, creating a sharp and clean appearance, especially at smaller sizes. By adhering to pixel alignment, designers can avoid blurry or distorted visuals, resulting in a more polished and professional icon that will be consistent across different screens, with HiDPI and without.

Here is an example how the icon will be rendered with pixel alignment:

[[/assets/pixel_alignment_ok.png|alt=Pixel alignment is OK]]

and without:

[[/assets/pixel_alignment_missing.png|alt=Pixel alignment is missing]]

## Multiple icon sizes

You maybe heard that SVG is a vector graphic format, and it's perfectly scaling to any size. The second part is more of a myth. It remains true when SVG is scaled 2x, 3x, or more times, but not 1.5x, or 0.75x times.

Here is an example how the 16px icon will be rendered for 12px, 16px, 24px, and 32px:

[[/assets/svg_scaling_example.png|alt=SVG scaling example]]

As you can see, only 1x and 2x scaling looks great. Others look blurry because of lack of [pixel alignment](#pixel-alignment).

## Recommended steps for creating an icon set

```mermaid
flowchart TD
	48(("48px")) ==>|"1. Group all objects [Ctrl+a] then [Ctrl+g]\n2. Scale down by 2 times the group and margins to edge\n3. Resize SVG to 24x24 [Ctrl+Shift+D]\n4. Ungroup it [Ctrl+Shift+G]\n5. Fix size of objects and align them to the pixel grid\n6. Save it as 24px"| 24(("24px"))
	24 ==>|"1. Group all objects [Ctrl+a] then [Ctrl+g]\n2. Move the group 1px up and 1px left [Up] then [Left]\n3. Resize SVG to 22x22 [Ctrl+Shift+D]\n4. Save it as 22px"| 22(("22px"))
	24 ==>|"1. Resize SVG to 32x32 [Ctrl+Shift+D]\n2. Resize objects with pixel grid to fill 28x28px canvas\n3. Recreate all light outlines and shadows in 1px height\n4. Save it as 32px"| 32(("32px"))
	32 ==>|"1. Group all objects [Ctrl+a] then [Ctrl+g]\n2. Scale up by 2 times the group and margins to edge\n3. Resize SVG to 64x64 [Ctrl+Shift+D]\n4. Ungroup it [Ctrl+Shift+G]\n5. Recreate all light outlines and shadows in 1px height\n6. Save it as 64px"| 64(("64px"))
	24 ==>|"1. Resize SVG to 16x16 [Ctrl+Shift+D]\n2. Simplify the icon by removing the light outlines and shadows\n3. Resize all objects to fit them to canvas\n4. Save it as 16px"| =16(("16px"))
```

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
