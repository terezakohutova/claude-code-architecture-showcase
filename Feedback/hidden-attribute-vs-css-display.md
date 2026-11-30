---
name: hidden-attribute-vs-css-display
description: The HTML hidden attribute loses to a CSS display:flex or display:grid rule, so a "closed" overlay can sit invisibly over the page and swallow every click. Every page with overlays gets [hidden]{display:none!important}, and every check clicks the main button instead of only looking at a screenshot.
metadata:
  type: feedback
---

A rule like `.drawer { display: flex }` beats the `hidden` attribute on the
same element. The drawer looks closed because it is empty or transparent,
but it still covers the page with `pointer-events` on, and every click
lands on it. Nothing in a screenshot shows it.

**Why:** It happened in the real workspace this repo is modelled on: the
Approve button on an internal one-page dashboard did nothing, and a
screenshot looked fine. A browser check that asked the page which element
sits under the button (`document.elementFromPoint`) answered with the hidden
drawer, not the button. A screenshot answers "does it look right", a click
answers "does it work", and only the second one was the question.

**How to apply:** Put `[hidden] { display: none !important; }` in the styles
of every page that has a drawer, modal, tooltip or any other overlay. After
a change to such a page, check it by clicking its main button (in a browser
agent, or `elementFromPoint` at the button's centre), not only by taking a
screenshot. Related: [[blind-verify-before-publishing]], the same idea for
anything published as proof that something works.
