---
name: design-links
description: Use when designing or reviewing in Paper or Figma and reporting back. Hand over clickable frame links that zoom to each screen, with what changed and what you need from the person.
---

# Design links

Every design update is a link, what changed, and what you need from the person. A link to a frame moves their canvas to that frame and zooms to fit it, so one click shows them exactly what you mean.

This works in any design tool whose links point at a frame. Paper and Figma are covered below. Both were tested on 1 January 2027. Paper was tested in more detail, and its links landed a bit better than Figma's.

## Writing the update

- Every screen you mention as new or changed gets its own link, with the screen's name as the link text.
- Say what changed next to each link, in one line, so the person knows what to look for before they click. Example: "[Cart]: moved the total above the button."
- Put a decision on the screens it is about. Give each option its own link and say which you would pick and why. Example: "[Cart A] or [Cart B]? I'd pick A, because the total is visible sooner."
- When a change is big, keep the previous screen beside the new one and link both, so before and after is two clicks. Name the old one so it is clearly the old one, and offer to remove it once the person has chosen.
- Overview: link to the frame that holds everything, never to the page alone.
- A group of screens: link to its group frame or section.
- Never give two names in a list the same link. The second click may not move anything, and it looks broken.
- Take IDs from the tool or from a link the person gave you. Never guess or build an ID from a name.

## Grouping screens so links land well

Do this when a page has more than a handful of screens, and only with the person's agreement if the page is already laid out.

1. Sort the screens into groups by step or topic, such as Find, Product page and Cart.
2. Give each group one container with a name in capitals, and one larger container, ALL SCREENS, around all the groups. How to build the container differs per tool, see below.
3. Arrange the groups so the whole page is roughly as wide as it is tall. One long column becomes too small to read when zoomed out.
4. Don't add separate heading text. The container name is the heading, and extra text overlaps the screen names when zoomed out.

Starting sizes for phone screens (adjust to the file): screens 390 wide with 80 between them. Groups have 120 of space at the sides and bottom, 280 at the top, and 160 between groups.

## Paper

Tested on 1 January 2027 in the Paper app (0.5.21) and in a browser. Paper changes quickly. If a link behaves differently, trust what you see and tell the person.

Format: `https://app.paper.design/file/<fileId>/<pageId>/<nodeId>`

| Link to | What happens |
| --- | --- |
| One screen | Zooms in to fit that screen |
| A large frame | Zooms out to fit the whole frame |
| A page only (no node ID) | In a browser it opened on the whole page. In the app it does nothing if the person is already on that page |
| The frame that is already selected | Nothing moves |

Not tested: clicking the same link again after scrolling away from it. Don't promise that it re-centres.

Groups in Paper: use a background frame behind each group, as a sibling of the screens and not their parent. The screens keep their IDs, so old links still work. Place these frames first in the layer list, with ALL SCREENS at the very top. That puts them behind the screens, and the person can click their names to jump between groups. Fill the group frames with `#8C8C8C` at 12% and ALL SCREENS with the same grey at 4%.

To open a link from a terminal on macOS, replace `https://app.paper.design/` with `paper://`:

```bash
open -g "paper://file/<fileId>/<pageId>/<nodeId>"
```

## Figma

Tested on 1 January 2027 with links to a section that holds everything, a section with two screens, and single screens. All of them landed on the right node.

Format: `https://www.figma.com/design/<fileKey>/<fileName>?node-id=<nodeId>`

- In the link, the node ID uses a dash, such as `12-345`. Figma's tools and API return it with a colon, `12:345`. Convert the colon to a dash when you write the link.
- On a branch, the link is `figma.com/design/<fileKey>/branch/<branchKey>/<fileName>?node-id=<nodeId>`.
- The link opens the file on that node's page and zooms to the node. Not tested: what happens when the node is already selected, and whether it behaves the same in the desktop app and the browser.

Groups in Figma: use sections, which are Figma's own way to group frames on the canvas, in place of background frames. Name them the same way and link to the section. Sections can sit inside an ALL SCREENS section. Moving existing screens into a section keeps their node IDs, so old links still work.

## Check before sending

Before you reply, confirm with the tool that every frame you link to still exists. One dead link makes the person stop trusting the rest. Frames you deleted, replaced or rebuilt during the work have new IDs.

Where you can, also open each link once with the file already open. If you could not open a link, say which ones you opened and which you did not.

## Before a link leaves the team

A design link can expose more than the one screen. A Paper link opened without a login and showed every page in the file, including earlier versions, on a file whose name said it was private. A Figma link follows the file's share settings, which may be set to anyone with the link. Before the person shares links with anyone else, remind them once to check the file's share settings, or suggest a separate file that holds only the final screens. Don't paste design links into public places yourself.
