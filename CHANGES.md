# Changes

## 2026-12-14: phone fix (viewport line)

**What was added:** four lines at the very top of `index.html`, before `<title>`:

```html
<!-- phone-fix (2026-12-14): makes phones use their own screen width. See CHANGES.md. To undo, delete from this line through "end phone-fix". -->
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<!-- end phone-fix -->
```

**Why:** inside claude.ai the artifact viewer supplies these lines itself, so the page never had them. On its own web address (GitHub Pages or effrtlss.one), a phone without the viewport line shows the desktop layout shrunk down instead of the page's own phone layout. The charset line makes sure Mahican letters always display correctly.

Nothing else in the page changed. `<!DOCTYPE html>` was left out on purpose, because it changes how browsers lay out the page and could alter the look.

**How to undo (either one):**
- Delete the four lines above from the top of `index.html`, or
- Revert the commit titled "Phone fix: add viewport and charset lines".
