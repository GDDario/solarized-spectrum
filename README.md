# Solarized Spectrum

An accent-forward Solarized theme for [Obsidian](https://obsidian.md). It keeps Ethan Schoonover's canonical Solarized light and dark foundations, then assigns the full palette clear semantic roles instead of reducing the interface to one accent.

> **Status:** early development (`0.1.0`). Test it with your vault and report visual issues before relying on it in a production workflow.

## Color language

| Role | Solarized color | Used for |
| --- | --- | --- |
| Primary interaction | Blue | internal links, selection, active navigation |
| Secondary interaction | Cyan | hover states, top-level headings, inline code |
| Success | Green | completed tasks, success callouts, keywords |
| Information | Blue | note and info callouts |
| Attention | Yellow / orange | highlights, warnings |
| Strong emphasis | Yellow | bold text; intentionally distinct from headings |
| Destructive / unresolved | Red | danger callouts, unresolved links |
| Secondary / metadata | Violet | external links, tags, properties |
| Emphasis | Magenta | lower-level headings and values |

This is deliberately inspired by Tokyo Night's semantic use of accents, but it does **not** reuse Tokyo Night's palette or styling.

## Install locally

1. Copy this directory to `<your-vault>/.obsidian/themes/Solarized Spectrum/`.
2. In Obsidian, open **Settings → Appearance → Themes**.
3. Select **Solarized Spectrum**.
4. To switch light/dark, use Obsidian's appearance setting. Both modes are included in one theme.

During development, leave the directory in your vault's themes folder and reload Obsidian with `Ctrl/Cmd+R` after saving `theme.css`.

## Customize

If the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin is installed, use its **Solarized Spectrum** panel to change the primary accent or disable the active-line highlight. The defaults are Solarized blue and a subtle active-line highlight.

## Project structure

```text
manifest.json  Theme metadata required by Obsidian
theme.css      All palette variables and component styling
```

## Development checklist

- Test both light and dark modes.
- Check readability in editor, reading view, Settings, Canvas, graph view, and Community Plugins.
- Test common plugins that render code, tables, callouts, tags, and Dataview output.
- Use Obsidian's developer tools to inspect components before adding selector-specific rules.
- Keep overrides variable-first; use component selectors only where a variable cannot express the design.

## Attribution and licensing

The Solarized color palette was created by [Ethan Schoonover](https://ethanschoonover.com/solarized/). Solarized Spectrum is a derivative of the [Obsidian Solarized theme](https://github.com/harmtemolder/obsidian-solarized), maintained by [harmtemolder](https://github.com/harmtemolder), whose source license credits Steven Martin. The original theme was used as the base during development with Codex; this project does not claim an independent implementation. GDDario maintains the Spectrum changes described above.

Theme source code is licensed under the [MIT License](LICENSE). Original copyright and license notices are retained alongside the copyright for the Spectrum modifications.

## Community directory status

This theme has not been submitted to or approved for the Obsidian Community directory. Public permission from the upstream maintainer was requested in [upstream issue #49](https://github.com/harmtemolder/obsidian-solarized/issues/49) and is pending. This request does not constitute permission or directory approval. See [the publication checklist](docs/PUBLISHING.md).

## Upstream history

The Git history retains the original Solarized project. Its changelog is preserved in [docs/UPSTREAM_CHANGELOG.md](docs/UPSTREAM_CHANGELOG.md). Spectrum uses `theme.css` directly; the inherited Sass build files and upstream screenshots were removed to avoid overwriting Spectrum changes or displaying previews of the original theme.
