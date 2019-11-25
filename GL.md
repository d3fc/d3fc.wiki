- Use of `let` and `const` in d3fc-series for WebGL when creating variables for the gl implementations, see https://github.com/d3fc/d3fc/pull/1338#discussion_r348577454
    - PR: https://github.com/d3fc/d3fc/pull/1342
- Remove `getAccessors` if we're not supporting orientation.
- Move `uScreen` into program e.g. https://github.com/d3fc/d3fc/pull/1331/files#diff-71058d46b837d05cf773b67db48b4c6eR37
- Rename to `lineWidth` everywhere. 
- WebGL here be dragons warning
- WebGL general intro section
- WebGL decorate section
- Per-series changes
    - Standard "The XXX implementation does not support this property." (Also change the seriesCanvasXXX to seriesXXX)

- Concept of rect set of shaders 
    - (+ve) Simplify shader code
    - (-ve) More complexity for JS 
    - Shader-heavy (line, area, point) / JS-heavy (bar, candlestick, ohlc, errorbar, boxplot)
- Bar Orientation support

- Line Interpolation (supporting step* could be done, others more challenging)
- Not-bar Orientation support
- Candlestick support fill/no-fill