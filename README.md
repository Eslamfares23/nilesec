# NileSec — cybersecurity company site

A static marketing site for a fictional security engineering firm in Cairo, built with
HTML and CSS only. No JavaScript, no frameworks, no build step.

**Live:** https://eslamfares23.github.io/nilesec/

## Pages and sections

Single page, six sections: hero, services, approach, coverage (two data tables), team,
briefings (audio notes and a narrated video), contact form, plus a references block.

## What it demonstrates

- Semantic structure: `header`, `nav`, `main`, `section`, `article`, `figure`, `footer`,
  skip link, `aria-label`s and a hidden label for the table's second header row.
- Lists: navigation and footer lists, nested lists inside the service cards, an ordered
  list with `type="I"` for the delivery phases and a nested `type="a"` list of deliverables.
- Tables: a coverage matrix with `caption`, `colgroup`, `colspan` on the tier header and
  `rowspan` row groups for the service lines, plus a response-time table.
- Media: three narrated threat notes as separate `<audio>` players and one `<video>` with a
  poster frame, all self-hosted in `assets/`.
- Forms: a contact form with labels, a select and a textarea.
- Links: in-page anchors, `mailto:`, and external reference links opened with
  `target="_blank" rel="noopener noreferrer"`.
- CSS: custom properties for the palette, a two-column grid that collapses on small
  screens, sticky header with blur, focus states on every input, print-safe defaults.

## Files

```
index.html                  markup for the whole site
style.css                   all styling, organised by section
assets/soc.jpg              operations centre photograph (hero)
assets/mark.svg             shield logo, also used as the favicon
assets/threat-note-*.mp3    three short narrated threat notes
assets/alert-to-containment.mp4  57-second narrated SOC walkthrough
assets/video-poster.jpg     poster frame for the video
```

## Notes

NileSec is a fictional company created for a front-end portfolio. A portfolio-demo label
sits above the hero heading, and the performance figures and coverage tables are marked as
illustrative. Names, figures and clients are illustrative. The contact form opens the
visitor's mail client; nothing is submitted to a server.
