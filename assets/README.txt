HOW TO ADD YOUR PHOTO AND RESUME
=================================

This "assets" folder sits next to index.html. The page is already
wired to look for two files here:

1. profile.jpg
   - Your headshot. Square-ish photos work best (the frame crops to
     square automatically).
   - Just name the file exactly "profile.jpg" and drop it in this
     folder. No code changes needed.
   - If this file is missing, the site shows your initials "AM" in
     the photo frame instead of breaking — but add the real photo
     before you send this to recruiters.

2. anselm-munango-resume.pdf
   - Your PDF resume/CV. The "Résumé ↓" button in the top nav links
     directly to this file.
   - Name it exactly "anselm-munango-resume.pdf" and drop it here.

WHEN YOU DEPLOY TO GITHUB PAGES (f-anselm88.github.io):
- Keep this "assets" folder in the same repo, at the same level as
  index.html, and commit both files (profile.jpg and the resume PDF)
  into it. GitHub Pages will serve them automatically at:
  https://f-anselm88.github.io/assets/profile.jpg
  https://f-anselm88.github.io/assets/anselm-munango-resume.pdf
