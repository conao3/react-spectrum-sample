<p align="center"><img src="docs/assets/banner.png" alt="react-spectrum-sample: A sample React app showing basic Adobe React Spectrum components" width="880"></p>
<p align="center"><strong>A sample React app showing basic Adobe React Spectrum components</strong></p>
<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/react-spectrum-sample" alt="License"></a> <a href="https://github.com/conao3/react-spectrum-sample/stargazers"><img src="https://img.shields.io/github/stars/conao3/react-spectrum-sample?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#quick-start">Quick Start</a> | <a href="#preview">Preview</a> | <a href="#components">Components</a> | <a href="#license">License</a></p>

Evaluating Adobe React Spectrum in a fresh TypeScript project takes a working provider wrapper, theme setup, and bundler configuration before you can inspect real components. `react-spectrum-sample` is a minimal React 19, TypeScript, and Parcel 2 application showcasing basic React Spectrum controls. Clone it to test theming, form inputs, and button variants locally.

## Quick Start

```bash
git clone https://github.com/conao3/react-spectrum-sample.git
cd react-spectrum-sample
npm install
npm start
```

Build a production bundle with:

```bash
npm run build
```

## Preview

![Main](images/main.png)

## Components

- **`Provider` with `defaultTheme`**: configures the root React Spectrum theme and locale context.
- **CTA `Button`**: renders a primary call-to-action button.
- **`TextField`**: demonstrates a labeled Spectrum text input.
- **Standalone `ActionButton`**: shows a compact icon/text action button.
- **Stack**: React 19, TypeScript, and Parcel 2.

## License

Licensed under the [Apache License 2.0](LICENSE).
