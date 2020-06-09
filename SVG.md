# SVG

## Requirements to add SVG icons

1. Compress and minify the icon with tools like [SVGOMG](https://jakearchibald.github.io/svgomg/). This remove unnecessary code. Check that this don't visually broke the icon.
2. Remove _width_ and _height_ properties in <svg> element.
3. If the icon can has a variable color, set the value _currentColor_ in _stroke_ or _fill_ properties, it depends how the SVG icon has built.
4. Add `.Icon .Icon-{SVG_NAME}` classes