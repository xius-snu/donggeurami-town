# Donggeurami Town: website

The support page, the terms of use and the privacy policy of 동그라미타운
(Donggeurami Town), served by GitHub Pages from this repository's `main`
branch.

- `index.html`: the front page
- `support.html`: how to reach us, and how to delete an account
  (`support.html#delete-account` is the link Google Play asks for)
- `terms.html`, `terms-ko.html`: the terms of use, in English and in Korean
- `privacy.html`, `privacy-ko.html`: the privacy policy, in English and in
  Korean
- `style.css`, `icon.jpg`, `favicon.png`, `apple-touch-icon.png`

Plain HTML and one stylesheet: no build step, no scripts, nothing loaded
from anywhere else. To change a page, edit its file and push.

When the game changes what it keeps about players, change `privacy.html`
and `privacy-ko.html`, and the date at the top of both, with it. The English
and the Korean page of each pair say the same: change one, change the other.
