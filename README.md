# The Shadow Archive (KAGE-E)

Browser games for PSYC343 *Vision: Ways of Seeing*, Session 18 (Krea University).
Five locked chambers plus a bonus, built with jsPsych 8.4 (inlined, so `index.html` is the whole app and works offline once loaded).

| Chamber | What it tests |
|---|---|
| K · The Two Lamps | colour induction by a coloured surround (colour matching) |
| A · The Ball in the Box | cast-shadow motion and perceived depth (Kersten, Mamassian & Knill, 1997) |
| G · The Impossible Room | impossible-shadow detection (Cavanagh, 2005); shape-from-shading search (Ramachandran, 1988) |
| E · Twelve Drawings a Second | drawings per second and smoothness; thaumatrope fusion (flicker warning and skip) |
| E · One Shadow, Many Objects | silhouettes from accidental vs canonical views (Palmer, Rosch & Chase, 1981) |
| + · Bonus | the baby schema (Lorenz, 1943; Glocker et al., 2009) |

## Publish on GitHub Pages

1. Create a public repository named `kage-e` under your GitHub account.
2. Upload `index.html` (and this README) to the root of the default branch.
3. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`. Save.
4. After a minute the Archive is live at `https://<your-username>.github.io/kage-e/`.
   The slides assume `https://rakesh-sengupta.github.io/kage-e/`; if you use another address, change `\gameurl` and `\gameurlshow` in the deck's preamble.

## Passwords

Chambers are unlocked with passwords shown on the slides. Only hashes are stored in `LOCKS` near the end of `index.html`.
Change a password with the hash maker in the Instructor view. The locks pace a class; they are not security.

## Data

Everything stays in the student's browser (saved in localStorage, so a closed tab can resume).
At the end each student copies a short class code; the Instructor view pools the codes and shows class averages. Students can also download their trial-level CSV.
