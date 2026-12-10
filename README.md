# Lumen Docs

[English](README.md) · [简体中文](README.zh-CN.md)

[![Obsidian downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Freleases.obsidian.md%2Fstats%2Ftheme&query=%24%5B%22Lumen%20Docs%22%5D.download&label=Obsidian%20downloads&color=2563eb&logo=obsidian&logoColor=white&style=flat-square)](https://community.obsidian.md/themes/lumen-docs)

Lumen Docs is a lightweight Obsidian theme for clear, comfortable document reading. Cloud-white surfaces, ink-blue titles, blue chapter headings, and distinct semantic callouts give documents a recognizable visual identity. Dark appearance uses a midnight-blue palette.

The theme supports light and dark appearances in Live Preview and Reading view. It uses native Obsidian CSS variables and needs no additional plugins, downloaded fonts, or network services.

Version: **0.1.6**. Requires **Obsidian 1.13.0 or later**.

Version 0.1.6 adopts One Light / One Dark code block styling (`#F5F6F8` / `#1E1E1E`), prevents double borders with nested code-runner plugins, and improves wrapping and image height limits inside tables. Download the installation files from [Releases](https://github.com/Beta-Zheng/lumen-docs/releases/latest).

## Preview

Captured with Lumen Docs 0.1.3 in Obsidian 1.15.0 using an isolated sample vault. All file names and documents are demonstration content.

### Light

![Lumen Docs 0.1.3 light workspace with near-white sidebars](screenshots/interface-light.png?v=0.1.3-clean)

[Document layout](screenshots/light.png?v=0.1.3-clean) · [Content details](screenshots/details-light.png?v=0.1.3-clean) · [Semantic callouts](screenshots/callouts-light.png?v=0.1.3-clean)

### Dark

![Lumen Docs 0.1.3 dark workspace](screenshots/interface-dark.png?v=0.1.3-clean)

[Document layout](screenshots/dark.png?v=0.1.3-clean) · [Content details](screenshots/details-dark.png?v=0.1.3-clean) · [Semantic callouts](screenshots/callouts-dark.png?v=0.1.3-clean)

## Installation

### Manual installation

1. Download **`theme.css` and `manifest.json`** from the same [GitHub Release](https://github.com/Beta-Zheng/lumen-docs/releases/latest). The source archive is optional; the two files are sufficient to install the theme.
2. Create `.obsidian/themes/Lumen Docs/` inside your vault and copy both files there. If your vault uses a custom configuration folder, use that folder instead of `.obsidian`.
3. Open **Settings → Appearance → Themes** and select **Lumen Docs**. Reopen Settings or restart Obsidian if the theme does not appear immediately.
4. Choose light, dark, or your preferred system appearance.

```text
Your vault/
└─ .obsidian/
   └─ themes/
      └─ Lumen Docs/
         ├─ manifest.json
         └─ theme.css
```

Installation does not require Node.js or community plugins. To update, replace both files. Switching to another theme restores its appearance without modifying your Markdown notes.

## Design

- **Blue identity:** ink-blue titles, deeper blue chapter headings, and slate-blue subheadings establish hierarchy. Chapter headings use their own color rather than sharing the brighter link color; the smallest heading stays at the body text size.
- **Comfortable layout:** the default readable width is 800px and line height is 1.7. Font family and text size follow your Obsidian settings.
- **Purposeful accents:** blue identifies links, checked tasks, and interactive states; amber-yellow marks highlighted text.
- **Clear structure:** thin blue quote rules, blue-tinted table headers, and near-white light sidebars make the document structure visible. Neutral structural borders keep ordinary content from competing for attention.
- **Readable code:** keywords, functions, strings, values, and comments have distinct roles on a neutral background.
- **Consistent details:** tags, note embeds, footnotes, menus, suggestions, and keyboard focus share quiet surfaces and clear blue accents. Optional desktop navigation density changes file and outline row spacing without shrinking note text or mobile targets.
- **Responsive spacing:** narrower screens use smaller page margins, compact callout padding, and wrapping for long titles and tags.
- **Native behavior:** task controls, links, callout folding, custom titles, and nested callouts retain their Obsidian behavior.

Completed tasks remain readable in gray. Selected text uses a clear foreground over a blue selection background.

## Callouts

Routine callouts use a soft semantic background, a solid 3px color bar, and a lighter outline while keeping their body text neutral. Warning and danger types retain a stronger fill and 4px bar so risks stand out from routine context. Information is blue, tips teal, success green, warnings amber, danger red, and examples purple. Titles and icons scale with the callout's text size. Nested filled callouts keep their own background rather than accumulating translucent tints.

Choose **Soft fill** (default), **Strong fill**, or **Outline** in Style Settings. Strong fill retains the more prominent 4px bars and colored borders of the earlier design. All three appearances preserve the semantic title color, custom titles, nesting, and folding. Built-in aliases follow their native type color; custom types can keep their own `--callout-color` and `--callout-icon`. Ordinary blockquotes use readable body text, a thin blue rule, and a quiet blue-gray surface.

For an information block and a collapsible warning:

```markdown
> [!info] Background
> Add context and a source for your note.

> [!warning]- Check before proceeding
> Expand to read the conditions and limitations.
```

For a compact note with its icon and content on the same row:

```markdown
> [!note|compact]
> A short note without a visible title.
```

Compact styling applies only to non-collapsible `note` callouts and visually hides their title. Use `[!note] Your title` for a visible title. Adding the native `+` or `-` folding marker keeps the title and folding control visible.

## Color palette

### Cloud white and blue

| Role | Light | Dark |
| --- | --- | --- |
| Document background | `#FFFFFF` | `#172033` |
| Sidebar background | `#F9FBFD` | `#111A2B` |
| Body text | `#1F2329` | `#E2EAF6` |
| Secondary text | `#596B85` | `#AEBBD0` |
| Document title | `#172554` | `#DBEAFE` |
| Chapter headings | `#1E40AF` | `#93C5FD` |
| Table header background | `#E4EDFF` | `#223D61` |
| Links and text accents | `#1F5ED6` | `#91B9FF` |
| Primary button fill | `#2563EB` | `#3B6ED6` |
| Text highlight background | `#FFE7B8` | `rgb(255 210 138 / 18%)` |

Text accents and button fills are defined separately. Dark appearance uses brighter links while retaining a blue button fill suited to white labels.

### Semantic callout colors

| Role | Common types | Light | Dark |
| --- | --- | --- | --- |
| Information | `note`, `info`, `todo`, `summary` | `#1D4ED8` | `#93C5FD` |
| Tip | `tip`, `hint` | `#0F766E` | `#B6F7D4` |
| Success | `success`, `check`, `done` | `#30612F` | `#A8CBA0` |
| Warning | `warning`, `question` | `#9B5A0E` | `#FFD28A` |
| Danger | `danger`, `error`, `failure`, `bug` | `#A91F54` | `#F9A8C4` |
| Example | `important`, `example` | `#6D43DE` | `#D8C8FF` |
| Quote | `quote`, `cite` | `#4E607A` | `#B3C4DF` |

### Syntax colors

| Syntax role | Light | Dark |
| --- | --- | --- |
| Keywords | `#A626A4` | `#C678DD` |
| Functions | `#4078F2` | `#61AFEF` |
| Strings | `#50A14F` | `#98C379` |
| Values and important tokens | `#986801` / `#C18401` | `#D19A66` / `#E5C07B` |
| Comments | `#8B92A0` | `#7D8799` |
| Operators and punctuation | `#0184BC` / `#383A42` | `#56B6C2` / `#ABB2BF` |

Syntax colors use the native `--code-*` variables. Live Preview and Reading view use different syntax engines, so tokenization and some coloring details may differ by language and view.

## Customization

Set your font and text size in **Settings → Appearance**. Enable the editor's **Readable line length** option to use the theme's document width.

The optional **Style Settings** plugin provides these controls under **Lumen Docs · 清简文档**:

- Document width: 560–1200px, default 800px.
- Line height: 1.4–2.2, default 1.7.
- Paragraph spacing: 0.5–1.2 times the body text size, default 0.8. The spacing follows your text size rather than a heading's size.
- Heading scale: 0.9–1.2, default 1. Scales all six levels together in Live Preview and Reading view.
- Callout style: **Soft fill** (default), **Strong fill**, or **Outline**. Existing `lumen-callout-soft` settings remain valid.
- Interface density: **Comfortable** (default) or **Compact** for desktop file and outline rows. Note typography and native mobile touch spacing are unchanged.
- Alternating table rows: off by default. Enable globally here or use `lumen-striped-tables` for an individual note.

Without that plugin, the default appearance works normally. You can also create `.obsidian/snippets/lumen-custom.css` and enable it in **Settings → Appearance → CSS snippets**:

```css
body {
  --lumen-page-width: 880px;
  --lumen-line-height: 1.8;
  --lumen-paragraph-spacing: 0.9;
  --lumen-heading-scale: 1.05;
}
```

Prefer snippets over editing the installed theme directly, so theme updates can preserve your customizations.

Tables use consistent text size and cell spacing in Live Preview and Reading view. A subtle row hover helps with scanning. Wide tables scroll horizontally inside the reading page, while the editor retains its native column controls and cell selection.

Add these optional classes to a note's **cssclasses** property. You can combine them:

| Class | Effect |
| --- | --- |
| `lumen-wide` | Use a 1100px readable width for tables and technical notes. Requires Readable line length to be enabled. |
| `lumen-compact` | Use tighter paragraphs, a 1.55 line height, and smaller table cell padding. |
| `lumen-striped-tables` | Add alternating row backgrounds to tables in this note. |
| `lumen-image-paper` | Give images a white background, useful for transparent diagrams designed for paper. Image colors are preserved. |

```yaml
---
cssclasses:
  - lumen-wide
  - lumen-compact
  - lumen-striped-tables
---
```

Images keep their authored dimensions and colors. Native image embeds and standalone images use a subtle edge and rounded corners. Add a caption explicitly when useful; alt text is not automatically turned into a visible caption:

```markdown
![[diagram.png|480]]

<div class="lumen-caption">Figure 1 · How the ideas connect.</div>
```

Standard HTML `figure` and `figcaption` elements also have caption styling. Full-note embeds use a quiet card; block references use a lighter quote-style edge. Native links back to the source remain available.

## Notes and support

- The layout is designed for document reading with responsive spacing for narrower screens. Third-party plugins and custom layouts may need their own adjustments.
- This is an appearance theme. It does not provide document synchronization, collaboration, or floating editing tools.
- Other CSS snippets and plugin styles can override theme settings. Temporarily disable conflicting styles when investigating an issue.
- Fonts come from your system and Obsidian settings. The theme does not load remote fonts, images, or scripts.
- When reporting an issue, include your Obsidian version, appearance mode, relevant plugins/snippets, and a screenshot with private information removed.

## License and contributions

Released under the [MIT License](LICENSE). See the [contribution and release guide](CONTRIBUTING.md) for the source layout and publishing instructions.
