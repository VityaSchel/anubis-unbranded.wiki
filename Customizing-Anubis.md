**Read [Anubis installation guide](https://anubis.techaro.lol/docs/admin/installation) first. Download [Anubis Unbranded](https://github.com/VityaSchel/anubis-unbranded/releases), BotStopper-only variables listed below are unlocked in this build**.

| Environment variable | Effect                                     |
| :------------------- | :----------------------------------------- |
| `OVERLAY_FOLDER`     | Directory with the files below             |
| `CHALLENGE_TITLE`    | Title of challenge pages in every language |
| `ERROR_TITLE`        | Title of error pages in every language     |

Each release archive includes `overlay-defaults/`, a copy of the built-in templates, images and text to start from.

```text
$OVERLAY_FOLDER
├── footer.html          # HTML replacing the footer's content
├── locales
│   └── en.json          # text overrides
├── templates            # page layouts
│   ├── challenge.tmpl
│   ├── error.tmpl
│   └── impressum.tmpl
└── static               # the only folder served to visitors
    ├── css
    │   └── custom.css   # loaded after the default styles
    └── img
        ├── happy.webp   # challenge passed
        ├── pensive.webp # challenge running
        └── reject.webp  # error or denial
```

`static/` has BotStopper's layout and is served at `BASE_PREFIX` + `/.within.website/x/cmd/anubis/static/`, so reference fonts and other files from `custom.css` with relative URLs such as `url("../fonts/oswald.woff2")`.

## Styles

Most colors and fonts are CSS variables. Values you set apply in light and dark mode alike; unset ones keep their light and dark defaults:

```css
:root {
  --background: #ffffff;
  --text: #1d2021;
  --link-foreground: #0969da;
  --link-background: transparent;
  --preformatted-background: #f0f0f0;
  --body-sans-font: system-ui, sans-serif;
}

#progress {
  outline-color: #0969da;
}

.bar-inner {
  background-color: #0969da;
}
```

When the check finishes, `#progress` can turn into a "continue" button with inline colors; override them with `!important`.

## Text

Files in `locales/` must be named after a built-in language (e.g. `en.json`, `de.json`, `pt-BR.json`, [see all](https://github.com/TecharoHQ/anubis/tree/main/lib/localization/locales)) and set only the [built-in keys](https://github.com/TecharoHQ/anubis/blob/main/lib/localization/locales/en.json) you want to change. To hide the text, set it to empty string (`""`).

```json
{ "making_sure_not_bot": "Checking your browser", "mascot_design": "" }
```

These change server-rendered text and the challenge script's messages. An empty string only hides server-rendered text. `CHALLENGE_TITLE` and `ERROR_TITLE` take precedence over them. A string missing in a language falls back to English. The challenge script receives only the `js_*` and `image_alt_*` strings. A whole `static/locales/<language>.json`, if you provide one, replaces the script's messages for that language.

`image_alt_pensive` and `image_alt_reject` set the alt text of the mascot images. Keys of your own, such as `"powered_by": "Powered by"`, are allowed too: templates print them with `{{ .T "powered_by" }}`.

## Templates

Files in `templates/` replace whole page layouts with Go's [html/template](https://pkg.go.dev/html/template), the engine BotStopper uses. `challenge.tmpl` renders challenge pages and every other page that is not an error or the imprint, `error.tmpl` error pages and `impressum.tmpl` the imprint page. A missing template keeps the built-in layout, and no `USE_TEMPLATES` variable is needed.

| Value                              | Content                                                     |
| :--------------------------------- | :---------------------------------------------------------- |
| `{{ .Lang }}`                      | Page language                                               |
| `{{ .Title }}`                     | Page title                                                  |
| `{{ .Head }}`                      | Built-in `<head>` content; challenge pages need its scripts |
| `{{ .Body }}`                      | Built-in `<body>` content, footer included                  |
| `{{ .Content }}`                   | The same without the `<main>` wrapper and the footer        |
| `{{ .Footer }}`                    | Built-in footer content, or `footer.html`                   |
| `{{ .T "loading" }}`               | A built-in or your own string in the page's language        |
| `{{ Asset "css/site.css" }}`       | URL of a file in `static/`                                  |
| `{{ Select .Content "#image" }}`   | Only the matching elements of a value, in page order        |
| `{{ Without .Content "details" }}` | The value with the matching elements removed                |

The built-in layout:

```html
<!DOCTYPE html>
<html lang="{{ .Lang }}">
  <head>
    {{ .Head }}
  </head>
  <body id="top">
    <main>
      {{ .Content }}
      <footer>
        {{ .Footer }}
      </footer>
    </main>
  </body>
</html>
```

### Rearranging and dropping parts

`Select` outputs only the elements you name and `Without` everything except them, by tag (`"details"`), id (`"#status"`) or class (`".centered-div"`). `Without` never removes your `custom.css` link.

```html
<!DOCTYPE html>
<html lang="{{ .Lang }}">
  <head>
    {{ Without .Head "link" "style" }}
    <link rel="stylesheet" href="{{ Asset "css/site.css" }}" />
  </head>
  <body>
    <header>{{ Select .Content "#image" }}</header>
    <h1 id="title">{{ .Title }}</h1>
    <section>{{ Select .Content "#status" "#progress" }}</section>
    {{ Without .Content "#title" "#image" "#status" "#progress" "details" "noscript" }}
  </body>
</html>
```

Keep the last line: it outputs the scripts and hidden parts the challenge types need. A template that can't be parsed or run, or a `challenge.tmpl` that loses those parts, the scripts of `{{ .Head }}` or the `title`, `status` or `progress` element, is logged at startup, and the built-in layout is used.

A footer of your own can go after `</main>`, translated through `locales/`:

```html
<footer>{{ .T "powered_by" }} <a href="https://example.com/anubis">Anubis</a></footer>
```

## Footer

To replace footer content, create `footer.html`. You can edit version line, any [imprint](https://anubis.techaro.lol/docs/admin/configuration/impressum) text and link. If you configured an imprint, link it yourself at `BASE_PREFIX` + `/.within.website/x/cmd/anubis/api/imprint`. To make the footer empty, keep the file empty.

## Notes

- Restart Anubis after changing `templates`, `footer.html`, `locales` or a title, or adding or removing `custom.css`. Other changes under `static` are served live.
- Browsers revalidate files served from `OVERLAY_FOLDER` on every load, so later edits show up right away. Built-in files are cached for up to a year, so a visitor who already cached a built-in file keeps it after you first override it: images until the next Anubis version, the challenge script's text until the cached copy expires. Test changes in a private window.
- Unreadable files, such as absolute symlinks or symlinks leading outside `OVERLAY_FOLDER`, are logged at startup and skipped.
