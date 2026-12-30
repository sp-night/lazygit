<p align="center">
  <a href="https://sp-night.github.io">
    <img src="https://raw.githubusercontent.com/sp-night/sp-night.github.io/main/public/logo-noite.svg" width="120" alt="SP Night — the Pico do Jaraguá at dusk, aviation beacon lit, the city's lights at the foot of the range">
  </a>
</p>

<h1 align="center">SP Night for <a href="https://github.com/jesseduffield/lazygit">Lazygit</a></h1>

<p align="center">
  <strong>The sodium lamp turns the whole city this colour.</strong><br>
  A dark colour scheme with São Paulo as its reference — the sodium street lamp,<br>
  exposed concrete, the free span of the MASP, the drizzle before the rain.
</p>

<p align="center">
  <a href="https://sp-night.github.io"><strong>sp-night.github.io</strong></a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/palette">palette</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/spec">spec</a>
  &nbsp;·&nbsp;
  <a href="https://sp-night.github.io/ports">ports</a>
</p>

---

## The flavours

All three are dark, by decision. The previews below are synthetic — drawn from the
palette itself, so they can never drift from what you install.

### Noite Paulista — `sp_night_noite.yml`

The city at 3am. Blue-violet dark, the sodium lamp burning warm on top.

![Lazygit themed with SP Night Noite Paulista](assets/preview-noite.svg)

### Garoa — `sp_night_garoa.yml`

The same window, seen through the drizzle. Flat grey — the garoa does not cool
the city down, it washes it out.

![Lazygit themed with SP Night Garoa](assets/preview-garoa.svg)

### Pico do Jaraguá — `sp_night_jaragua.yml`

The same night, seen from the city's highest point. Near-black surfaces, with
the forest left to the accents — and the red-and-white tower lit at the summit.

![Lazygit themed with SP Night Pico do Jaraguá](assets/preview-jaragua.svg)

## Install

lazygit merges every file listed in `LG_CONFIG_FILE`, so the theme stays apart
from your own `config.yml`.

Grab the flavour you want (or all three):

```sh
mkdir -p ~/.config/lazygit
touch ~/.config/lazygit/config.yml
curl -Lo ~/.config/lazygit/sp_night_noite.yml \
  https://raw.githubusercontent.com/sp-night/lazygit/main/themes/sp_night_noite.yml
```

Then list both in your shell rc, the theme last:

```sh
export LG_CONFIG_FILE="$HOME/.config/lazygit/config.yml,$HOME/.config/lazygit/sp_night_noite.yml"
```

> [!NOTE]
> On macOS lazygit keeps `config.yml` in `~/Library/Application Support/lazygit`
> unless `XDG_CONFIG_HOME` is set. Use the path `lazygit --print-config-dir`
> prints.

## What gets themed

| `gui.theme` key | Role | Meaning |
|---|---|---|
| `activeBorderColor` | `ui.border_active` | the focused panel is lit by the *sódio* lamp |
| `inactiveBorderColor` | `ui.fg_muted` | this colour also writes the panel's title, so it has to be readable |
| `searchingActiveBorderColor` | `ui.match` | a panel being searched turns *táxi*, like the matches |
| `selectedLineBgColor` / `inactiveViewSelectedLineBgColor` | `ui.selection` / `ui.panel` | *vidro* where you are, concrete where you were |
| `optionsTextColor` | `ui.accent_alt` | the key hints along the bottom |
| `cherryPickedCommit*` | `ui.on_accent` / `ui.accent_alt` | commits in your hand, dark text on *marginal* |
| `markedBaseCommit*` | `ui.on_accent` / `diagnostic.warn` | the base of the next rebase is worth a second look |
| `unstagedChangesColor` | `git.modified` | a change not staged yet is modified, not an error |
| `authorColors` | `ui.fg_dim` | one quiet colour for everyone, instead of a random one each |

No hex in this repo was picked by hand. Every value comes from the
[SP Night palette](https://sp-night.github.io/palette) through its role layer,
both published as data:
[`palette.json`](https://sp-night.github.io/palette.json) and
[`roles.json`](https://sp-night.github.io/roles.json). The contrast floors those
colours have to clear are [written down in the spec](https://sp-night.github.io/spec)
and enforced in CI.

## The mapping

[`lazygit.yml.tmpl`](lazygit.yml.tmpl) is the full record of which `gui.theme` key means which
role — the table above in complete form. The files in
[`themes/`](themes) are what it resolves to, one per flavour.

You never need it to use the theme: the shipped files are plain text and final.
It is here so the mapping survives, and so a retuned palette can be rolled
through this port without anyone re-deciding which panel has the focus.

## License

[MIT](LICENSE)
