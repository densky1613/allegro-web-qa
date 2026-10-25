Markdown

\# Bug Reports — Allegro.pl



\## BUG-ALG-001: Main page does not respond to mouse wheel scroll in Google Chrome



\- \*\*Severity:\*\* High

\- \*\*Priority:\*\* High

\- \*\*Environment:\*\* Google Chrome (v122.0.6261.94), Windows 11 x64

\- \*\*Component:\*\* Main Page UI / Layout



\### Description:

When opening the main page (`https://allegro.pl`) in Google Chrome, the page freezes vertically and fails to react to mouse scroll wheel input. Keyboard navigation (Arrow keys, Page Down) works, but mouse wheel events are ignored or blocked by an active overlay/CSS property (`overflow: hidden`).



\### Preconditions:

1\. Browser is Google Chrome (v122.0+).

2\. Clear browser cache and cookies (or open in Incognito Mode).



\### Steps to Reproduce:

1\. Navigate to `https://allegro.pl`.

2\. Accept/Dismiss the initial cookie consent banner (RODO).

3\. Attempt to scroll down the page using the physical mouse scroll wheel.



\### Expected Result:

The page scrolls down smoothly, allowing the user to view featured deals, categories, and footer links.



\### Actual Result:

The page remains completely static. The mouse scroll wheel action triggers no movement.



\### Additional Notes:

\- \*\*Workaround:\*\* Pressing `Page Down` or dragging the browser scrollbar manually works.

\- \*\*Cross-browser check:\*\* Issue does \*\*not\*\* reproduce on Mozilla Firefox (v123.0) — scrolling

