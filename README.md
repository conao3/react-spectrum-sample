<p align="center"><img src="docs/assets/banner.png" alt="react-spectrum-sample: A sample React app showing basic Adobe React Spectrum components" width="880"></p>

<p align="center"><strong>A sample React app showing basic Adobe React Spectrum components</strong></p>

<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/react-spectrum-sample" alt="License"></a> <a href="https://github.com/conao3/react-spectrum-sample/stargazers"><img src="https://img.shields.io/github/stars/conao3/react-spectrum-sample?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#installation">Installation</a> | <a href="#usage">Usage</a> | <a href="#license">License</a></p>

<h1>react-spectrum-sample</h1>

A sample project demonstrating [Adobe React Spectrum](https://react-spectrum.adobe.com/react-spectrum/), a collection of libraries and tools that help you build adaptive, accessible, and robust user experiences.

## Overview

This project showcases basic React Spectrum components including:

- **Provider** - Theme provider for React Spectrum applications
- **Button** - Standard button with CTA variant
- **TextField** - Text input with label support
- **ActionButton** - Action button for form submissions

## Prerequisites

- Node.js (v14 or higher recommended)
- npm or yarn

## Installation

```bash
git clone https://github.com/conao3/react-spectrum-sample.git
cd react-spectrum-sample
npm install
```

## Usage

Start the development server:

```bash
npm start
```

![Main screen with a button, a name text field with help text, and a submit button](images/main.png)

The screenshot shows the sample in its initial state in the light theme.

Build for production:

```bash
npm run build
```

## Project Structure

```
react-spectrum-sample/
├── src/
│   └── index.tsx    # Main application entry point
├── package.json
└── README.md
```

## Tech Stack

- [React](https://reactjs.org/) - UI library
- [React Spectrum](https://react-spectrum.adobe.com/react-spectrum/) - Adobe's design system
- [Parcel](https://parceljs.org/) - Web application bundler
- [TypeScript](https://www.typescriptlang.org/) - Type-safe JavaScript

## Contributing

Contributions are welcome. Feel free to open issues or submit pull requests.

## License

Apache License 2.0 - see [LICENSE](LICENSE) for details.

## Author

Naoya Yamashita ([@conao3](https://github.com/conao3))
