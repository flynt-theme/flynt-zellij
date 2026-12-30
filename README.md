# Flynt for Zellij

Warm tones. Zero visual noise. - [Flynt](https://flynt-theme.github.io/flynt) for [Zellij](https://zellij.dev).

Requires Zellij 0.41 or later (component-based KDL theme format).


![Flynt dark and light](assets/screenshot.png)
## Install

### 1. Copy theme files

Copy both variants into your Zellij themes directory:

```sh
mkdir -p ~/.config/zellij/themes
cp themes/flynt-dark.kdl ~/.config/zellij/themes/
cp themes/flynt-light.kdl ~/.config/zellij/themes/
```

### 2. Set the theme

Add the variant you want to `~/.config/zellij/config.kdl`:

```kdl
theme "flynt-dark"
```

Or for the light variant:

```kdl
theme "flynt-light"
```

Zellij reloads theme changes automatically when `config.kdl` is saved.

## Building from source

Themes are generated from [`theme.kdl.tmpl`](theme.kdl.tmpl) using [strike](https://github.com/flynt-theme/strike).

```sh
brew tap flynt-theme/tap && brew install strike
strike build theme.kdl.tmpl --out themes/
```

## License

MIT - [Flynt Theme](https://github.com/flynt-theme)
