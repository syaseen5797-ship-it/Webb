OUR LOVE STORY — SETUP GUIDE
=============================

This is a single self-contained website (index.html) that works
by just opening it in a browser or uploading it to GitHub Pages /
Netlify / Vercel. No installs, no build steps.

--------------------------------------------------
1) ADDING YOUR PHOTOS
--------------------------------------------------
- Put your image files inside the "photos" folder next to index.html
  (e.g. photos/us-1.jpg, photos/us-2.jpg)
- Open index.html in any text editor, search for "YOUR PHOTOS GO HERE"
- The gallery has 4 frames set up as: landscape, portrait, landscape,
  portrait — so wide photos look best in frames 1 & 3, and tall
  photos look best in frames 2 & 4.
- For each polaroid you want to fill in, replace this line:

    <div class="placeholder-icon">🖼️</div>

  with:

    <img src="photos/us-1.jpg" alt="Us">

- You can add more polaroid blocks by copy-pasting the
  <div class="polaroid">...</div> pattern.

--------------------------------------------------
2) ADDING A SONG
--------------------------------------------------
- I can't include copyrighted commercial songs (like "Barbaad" from
  Saiyaara) directly — I have no legal way to source or bundle them.
- If you own/have licensed the song file yourself, put it in the
  "songs" folder and name it exactly:  our-song.mp3
- The little 🔇 music button in the top-right corner will then play
  it when tapped (it never autoplays).

--------------------------------------------------
3) NAMES, LETTER, QUESTIONS, COLORS
--------------------------------------------------
- Open index.html, search for "EASY CUSTOMIZATION ZONE" (there are
  two — one in the <style> section for colors, one in the <script>
  section for names/letter/questions).
- Everything is commented so you know exactly what to edit.

--------------------------------------------------
4) DEPLOYING
--------------------------------------------------
- GitHub Pages: create a repo, upload index.html + photos/ + songs/,
  enable Pages in repo settings.
- Netlify / Vercel: drag-and-drop this whole folder into their
  dashboard, done.

Enjoy! 💕
