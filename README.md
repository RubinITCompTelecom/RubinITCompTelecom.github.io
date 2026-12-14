# Rubin IT on GitHub

The project showcase for Rubin IT Computers and Telecom, published with GitHub Pages at
https://rubinitcomptelecom.github.io/

## Adding a project

The grid is drawn from `projects.json`. To add a square, add one entry:

```json
{
  "name": "repo-name",
  "title": "Shown title",
  "blurb": "One plain sentence on what it does for the reader.",
  "group": "Keep files safe",
  "tags": ["PowerShell", "Windows"],
  "icon": "tool",
  "repo": "https://github.com/RubinITCompTelecom/repo-name"
}
```

Add `"group": "A short problem heading"` to put squares under a heading on the home page (squares with the
same group sit together, groups in the order they first appear). Write `blurb` in plain words for someone who
is not technical: what the tool does for them, the same as the first sentence of its README.

On a project page the README is shown as is, except that a `## For technicians` heading and everything after it
are folded behind "More details".

`icon` is one of `usb`, `mail`, `broom`, `globe`, `clock`, `pulse`, `shield`, `tool`, `download`. Only `https://github.com/...` links
are accepted for `repo`.

The site is plain HTML, CSS and JavaScript with no build step. Colours follow rubinit.net: navy `#352D59` and
orange `#E88829`.

Each square with a `repo` opens its own page, `project.html?p=<name>`, with the download, the
latest release notes, and the README (screenshots and instructions). Add `"releases": "owner/repo"` to show
the latest GitHub release there and a Download button on the square.

Leave out `repo` to show a placeholder square ("Coming soon", no link).

Licensed under the MIT license (see `LICENSE`).
