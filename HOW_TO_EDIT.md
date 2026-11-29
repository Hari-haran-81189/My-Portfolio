# How to edit your portfolio

Open the `portfolio` folder in VS Code (or Notepad). You only need `index.html` for most changes.
After any change: save the file, then refresh the page in your browser (Ctrl + R).

## Change text (About, hero, skills, contact...)
1. Open `index.html`.
2. Press Ctrl + F and search for a few words of the text you want to change.
3. Edit the words. Do not touch the `<tags>` around them.

## Replace the resume
Save your new resume as a PDF, name it exactly `resume.pdf`, and replace the old one in the `portfolio` folder.
The Download button works automatically.

## Replace the photo or a project screenshot
Put the new picture in the `images` folder.
Best: give it the same name as the old one (`hariharan.webp`, `urban-grievance.jpg`) and replace the old file.
Or give it a new name and change the name in `index.html` (search for `images/`).
Tip: keep pictures under about 200 KB so the site loads fast. The photo works best as a square.

## Add or change a project
1. In `index.html`, search for `To add a project`.
2. Copy a whole `<article class="card"> ... </article>` block, paste it next to the others.
3. Change the title, text, tech names and links.
4. To show a screenshot, put it in `images/` and use `<img src="images/yourfile.jpg" alt="Describe the picture" />` inside `<div class="card__image">`.
5. Delete one of the "Coming soon" cards when you add a real project.

## Change links or email
Search for `github.com`, `linkedin.com`, or `mailto:` in `index.html` and edit the address.
The email must be changed in two places: the visible text (`id="emailAddress"`) and the `mailto:` link.

## Change colours
Open `css/style.css`. The colours are at the very top under `:root`. Change one value and the whole site updates.

## Change how the 3D cube behaves
Open `js/hero3d.js`. The settings are at the top, each with a comment.

## After the site is online
Every change has to be uploaded again (GitHub Pages: upload the changed files to your repository).
We'll set this up together in Step 7b.
