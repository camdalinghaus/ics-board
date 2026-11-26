# ICS board

Drag-and-drop ICS organization chart for building sample scenarios. Roles only,
no names of people. One file, `index.html`, no build step, no server, no
dependencies. Host it by putting that file on any static host.

Idea note: `Vault/ideas/ics-structure-drag-and-drop-scenario-app.md`.
Design directions considered: `../working/ics-board/design-directions.html`
(direction A, the chart, was chosen by Cam on 2026-11-25).

## What is sourced and what is not

| Item | Status |
|---|---|
| Position titles and what reports to what | From ICS Canada, *Incident Command System Operational Description* (21 Feb 2012), read 2026-11-25. Table 1; Figures 5, 11, 13. |
| Position descriptions (the info cards) | Summarized by Claude from the same document, 2026-11-25. Not reviewed by an ICS instructor. Eight positions are named in the document but not described (the three air base managers, the two air coordinators, both Logistics Branch Directors in part); their cards say so instead of filling the gap. No descriptions are written for Nation roles or partners. |
| Environmental Unit | In the document as an example of a technical unit in Planning, not one of the four primary units. Offered, not in any preset. |
| Intelligence/Investigations | In the document as an optional function. **Not built.** |
| Section colours | **Unconfirmed.** The Operational Description defines no colours. Used: Command green, Command Staff red, Operations orange, Planning blue, Logistics yellow, Finance/Administration grey, the vest convention sold in Canada as "ICS Canada recommended". Not checked against an ICS Canada document. Confirm with Bruce or Geoff. |
| Span of control alert at more than 7 | Cam's threshold, 2026-11-25. The ICS Canada document recommends 1:5. Deputies are not counted. |
| Size presets (small, expanded, full) | **Claude's proposal**, not from a source. |
| Chief and council as an ordinary piece | Cam's decision, 2026-11-25. ICS Canada Figure 4 shows Agency Administrators/Executives and the EOC outside the incident organization. |

## Colours for Nations and partners

Generic hues that belong to no one. Checked on 2026-11-25 against the logo
colour table in `llm-context/nanwakolas/deliverables/document-format.md`:

| Nation | Board colour | Colours recorded in its own mark |
|---|---|---|
| Mamalilikulla First Nation | brown `#8A5A2B` | pale blues |
| Tlowitsis Nation | purple `#6B3FA0` | red-orange, deep teal-green, gold |
| Wei Wai Kum First Nation | turquoise `#0E8FA3` | none, greyscale mark |
| We Wai Kai Nation | magenta `#B8327D` | greens, some red-brown |
| K'ómoks First Nation | indigo `#3949AB` | sage green-grey, red-brown, yellow |

No Nation is given its own colour or another Nation's main colour. Two near
misses remain: the turquoise is in the same broad family as the Tlowitsis
teal-green, and the indigo is a blue, as the Mamalilikulla mark is. The brown
is near the red-brown that is minor in two marks. **No Nation has been asked
about its board colour.**

Partner colours overlap the section colours and some Nation mark hues. Twelve
pieces cannot all have unmistakable hues, so partner pieces are outlined
rather than filled, and every piece carries its name in words.

All of this is in the constants at the top of the script in `index.html`.

## Not done

- Fonts are the system font, not the Council web faces, so the page and the
  exported image need no font files.
- Keyboard-only use covers the add-position spaces and menus, not dragging.
- Drag and drop was tested with scripted pointer events in headless Edge, not
  on a physical tablet.
