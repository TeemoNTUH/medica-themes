<h3 align="center">Medica Studio</h3>

<p align="center">
  A healthcare-inspired Bootstrap theme
  <br>
  <a href="https://TeemoNTUH.github.io/medica-themes/"><strong>Live Preview »</strong></a>
  <br>
  <br>
  <a href="https://github.com/TeemoNTUH/medica-themes/issues/new">Report bug</a>
  ·
  <a href="https://github.com/TeemoNTUH/medica-themes/issues/new">Request feature</a>
</p>

## About

Medica is a healthcare-inspired Bootstrap theme maintained by **Medica Studio**. This project is based on [Bootswatch](https://github.com/thomaspark/bootswatch) by Thomas Park.

## Usage

### Via Pre-compiled Asset

Download the `bootstrap.min.css` file and replace Bootstrap's default stylesheet. You must still include Bootstrap's JavaScript file for functional dropdowns, modals, etc.

### Via Sass Imports

If you're using [Sass](https://sass-lang.com/) (SCSS) in your project, you can import the `_variables.scss` and `_bootswatch.scss` files for the Medica theme.

```scss
// Your variable overrides go here, e.g.:
// $h1-font-size: 3rem;

@import "~medica-themes/dist/medica/variables";
@import "~bootstrap/scss/bootstrap";
@import "~medica-themes/dist/medica/bootswatch";
```

Make sure to import Bootstrap's `bootstrap.scss` in between `_variables.scss` and `_bootswatch.scss`!

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) and npm

### Building

```bash
npm install
npm run build
```

### Building the docs site

```bash
npm run docs
```

### Local Development Server

```bash
npx grunt
```

Starts a local server at `http://localhost:3000` with live reload.

## Attribution

This project is based on [Bootswatch](https://github.com/thomaspark/bootswatch) by [Thomas Park](https://thomaspark.co/), licensed under the [MIT License](https://github.com/thomaspark/bootswatch/blob/master/LICENSE).

Built on top of [Bootstrap](https://getbootstrap.com/).

## License

Released under the [MIT License](LICENSE).

Copyright (c) 2013 Thomas Park (Bootswatch)
Copyright (c) 2026 Medica Studio
# medica-themes
