<!-- Project Link References -->

[ci status]: https://github.com/csqrl/colour-utils/actions
[latest release]: https://github.com/csqrl/colour-utils/releases/latest
[library url]: https://www.roblox.com/library/6573728888
[npm package]: https://npmjs.com/package/@rbxts/colour-utils
[rojo]: https://rojo.space
[roblox-ts]: https://roblox-ts.com
[wally]: https://github.com/upliftgames/wally

<!-- Articles -->

[w3c contrast]: https://www.w3.org/TR/2008/REC-WCAG20-20081211/#visual-audio-contrast-contrast
[wcag contrast ratio]: https://www.w3.org/TR/WCAG20-TECHS/G17.html#G17-tests
[colorblendy]: https://github.com/shazow/colorblendy
[w3c perceived brightness]: https://www.w3.org/TR/AERT/#color-contrast

<!-- Images -->

[shield ci]: https://github.com/csqrl/colour-utils/actions/workflows/unit-tests.yml/badge.svg
[shield gh release]: https://img.shields.io/github/v/release/csqrl/colour-utils?label=latest+release&style=flat
[shield npm release]: https://img.shields.io/npm/v/@rbxts/colour-utils?style=flat
[shield wally release]: https://img.shields.io/endpoint?url=https://runkit.io/clockworksquirrel/wally-version-shield/branches/master/csqrl/colour-utils&color=blue&label=wally&style=flat

ColourUtils provides handy methods for manipulating colours for your UI in Roblox.

## Installation

[![CI][shield ci]][ci status]
[![GitHub release (latest by date)][shield gh release]][latest release]
[![NPM release (latest)][shield npm release]][npm package]
[![Wally release (latest)][shield wally release]][latest release]

### Rojo

You can use git submodules to clone this repo into your project's packages directory:

```sh
$ git submodule add https://github.com/csqrl/colour-utils packages/colour-utils
```

Once added, simply sync into Studio using the [Rojo][rojo] plugin.

#### 0.5.x

Download/clone this repo on to your device, and copy the `/src` directory into your packages directory.

### [Roblox-TS][roblox-ts]

Install the [`@rbxts/colour-utils`][npm package] package using npm or yarn.

```sh
$ npm i @rbxts/colour-utils
$ yarn add @rbxts/colour-utils
$ pnpm i @rbxts/colour-utils
```

### [Wally][wally]

Add `colour-utils` to your `wally.toml` and run `wally install`

```toml
[package]
name = "user/repo"
description = "My awesome Roblox project"
version = "1.0.0"
license = "MIT"
authors = ["You (https://github.com/you)"]
registry = "https://github.com/UpliftGames/wally-index"
realm = "shared"

[dependencies]
ColourUtils = "csqrl/colour-utils@^1.1.0"
```

```sh
$ wally install
```

### Manual Installation

Grab a copy [from the Roblox Library (Toolbox)][library url], or download the latest `.rbxm/.rbxmx` file from [the releases page][latest release] and drop it into Studio.
