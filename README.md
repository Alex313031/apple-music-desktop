# Apple Music Desktop &nbsp;<img src="./Logo.png" width="48">

An [Electron](https://www.electronjs.org/) app that provides a native Apple Music experience for Linux & Windows

It has many usefule menu items, and a tray icon which you can use to focus the app or minimize it to the tray. It aims to be minimal and to the point.

## Screenshot
![Screenshot](assets/screenshot.png)

## Installation

See the [Releases](https://github.com/Alex313031/apple-music-desktop/releases).

## Building

Requires nodejs 22 or newer (the Electron 43 npm package needs Node >= 22.12). It is recommended to use [nvm](https://github.com/nvm-sh/nvm) for installing/managing node versions.
Yarn can also be used.

```bash
git clone https://github.com/Alex313031/apple-music-desktop.git
cd apple-music-desktop
nvm install # Only use if you are using nvm
npm install # Install needed npm deps
npm run start # Run the app
npm run dev # Run the app in development mode
```

## TODO

See [TODO.md](TODO.md)

### License

Repo licensed under the [BSD-3 Clause License](LICENSE.md).
