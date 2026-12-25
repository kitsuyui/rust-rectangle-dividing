# rust-rectangle-dividing

![Coverage](https://raw.githubusercontent.com/kitsuyui/octocov-central/main/badges/kitsuyui/rust-rectangle-dividing/coverage.svg)

A library of rectangle dividing written in Rust.
It can be compiled to WebAssembly. So you can use it in JavaScript.

## Motivation

I want to divide a rectangle into smaller rectangles by given conditions (weights, aspect ratio, etc.).

Mainly, I want to use this for generating a map for my react-playground
- https://github.com/kitsuyui/react-playground
- https://react-playground.docs.kitsuyui.com/storybook/?path=/docs/base-treemap-introduction--docs

## Usage in JavaScript

### Install

This package is published on NPM [@kitsuyui/rectangle-dividing](https://www.npmjs.com/package/@kitsuyui/rectangle-dividing)

```sh
$ npm install @kitsuyui/rectangle-dividing
# or
$ yarn add @kitsuyui/rectangle-dividing
# or
$ pnpm add @kitsuyui/rectangle-dividing
```

### Example

`node --experimental-wasm-modules` flag is required to use WebAssembly in Node.js

```js
import { dividing } from "@kitsuyui/rectangle-dividing";

const rect = { x: 0, y: 0, w: 900, h: 800 };
const weights: Float64Array = Float64Array.from([4, 4, 1, 1, 1, 1]);
const aspectRatio = 1.5;
const verticalFirst = true;
const boustrophedon = true;
const divided = dividing(rect, weights, aspectRatio, verticalFirst, boustrophedon);
for (const d of divided) {
  console.log(d);
}
```

### Result

```js
{ x: 0, y: 0, w: 600, h: 400 }
{ x: 0, y: 400, w: 600, h: 400 }
{ x: 600, y: 600, w: 300, h: 200 }
{ x: 600, y: 400, w: 300, h: 200 }
{ x: 600, y: 200, w: 300, h: 200 }
{ x: 600, y: 0, w: 300, h: 200 }
```

dividing's arguments are

- `rect`: The rectangle to be divided
- `weights`: The weights of each rectangle (`Float64Array`)
- `aspectRatio`: The aspect ratio threshold (width / height) for grouping rectangles
- `verticalFirst`: The direction of the first division
- `boustrophedon`: When true, alternate each same-level group in snake order.
  This reverses both the group weight order and the produced rectangles order for
  each alternate group.

`dividing` rejects invalid input by throwing an error string:

- `aspectRatio` must be a positive finite number.
- `rect.w` and `rect.h` must both be positive.
- `weights` may contain at most 65536 entries.

Weights are normalized before dividing:

- If the weights sum to zero (for example `[-1, 1]`), they are treated as equal weights.
- Otherwise, negative weights are clamped to zero before normalization, so
  `[-0.5, 1.5]` behaves like `[0, 1]`. If every weight is zero or negative, they
  are treated as equal weights.

## Development

This repository uses [lefthook](https://lefthook.dev/) to run the same checks as CI
locally, so problems surface before they reach CI.

```sh
# Install the Git hooks (once; requires lefthook on your PATH)
lefthook install
```

Once installed, the hooks run automatically:

- **pre-commit**: `cargo fmt --all -- --check` and `cargo clippy -- -D warnings`
- **pre-push**: the above plus `cargo test`

CI still runs the full suite (see `.github/workflows/`); the hooks only bring that
feedback earlier on your machine.

# License

MIT
