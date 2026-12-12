<p align="center">
  <img src=".github/rift-r.png" alt="Rift logo" width="160">
</p>

<h1 align="center">ts2</h1>

<p align="center">The language for Rift game interfaces.</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@playrift/ts2-compiler">npm</a> //
  <a href="https://playrift.co/docs/ts2/">Docs</a> //
  <a href="https://playrift.co">Website</a>
</p>

<p align="center">
  <a href="https://discord.playrift.co"><img src=".github/discord.svg" alt="Join us on Discord" width="224"></a>
</p>

**ts2** is the language you write [Rift](https://playrift.co) game interfaces in: shop windows, inventory grids, quest
logs, health bars, menus, HUDs and anything else the player clicks on. It is a small, statically typed language with
markup built in. The ts2 compiler turns your `.ts2` code into the scripts and interface definitions the Rift game
client loads.

This repository publishes the ts2 release notes. The packages themselves are on npm:

| Package | What it is |
| --- | --- |
| [`@playrift/ts2-compiler`](https://www.npmjs.com/package/@playrift/ts2-compiler) | The ts2 compiler and the `ts2` command. |
| [`@playrift/ts2-test-kit`](https://www.npmjs.com/package/@playrift/ts2-test-kit) | Test your interfaces headlessly: open an interface, read and click its components, call its scripts, and check what it sent, all by name. |
| [`@playrift/ts2-web-runtime`](https://www.npmjs.com/package/@playrift/ts2-web-runtime) | The runtime the test kit runs on. You don't install it yourself. |

## Who it's for

Anyone building a game, a plugin or a custom interface for Rift. Components are functions that return markup, state
lives in hooks, and the compiler checks your types before anything reaches the game.

## Install

Node 20 or later.

```sh
npm install --save-dev @playrift/ts2-compiler
```

To test your interfaces as well:

```sh
npm install --save-dev @playrift/ts2-compiler @playrift/ts2-test-kit
```

The compiler installs the right native assembler for your platform automatically (macOS on Apple silicon or Intel,
Linux x64 or arm64, Windows x64).

## A first build

```
ui/
  ts2.config.json
  my_panel.ts2
```

```sh
npx ts2 ui
```

## Documentation

- [Getting started with ts2](https://playrift.co/docs/ts2/)
- [Quick start: most of the ts2 you'll use every day, on one page](https://playrift.co/docs/ts2/quick-start/)
- [The `ts2` command](https://playrift.co/docs/ts2/reference/cli/)

## Releases

Each [release](../../releases) lists the versions published together, with links to npm and each package's integrity
hash. Release notes describe what changed for people writing ts2.

## License

Free to use in Rift games; no redistribution. See each package's `LICENSE.txt`.

## Support

Questions, feedback and bug reports: [join us on Discord](https://discord.playrift.co).
