# Bhanuprasad S – Design Portfolio (standalone copy)

A static website: no build step, no account needed.

## Open it
Browsers block loading local model files when you double-click index.html, so run a tiny local server:

    cd this-folder
    python -m http.server 8000

Then open http://localhost:8000 in your browser.
(To put it online, upload the whole folder to any static host, e.g. GitHub Pages, Netlify or Vercel.)

## Folder
- index.html  – the whole page (design, profile, skills, viewer)
- libs/       – three.js files used for the 3D viewer (works offline)
- models/     – put your STL / OBJ / GLB files and PNG / JPG / PDF drawings here
  (sample-bracket.stl is only a test file; delete it when you add your own)

## Add a work
Open index.html in a text editor and find the line starting `const SNAP=`. Inside it, `"works":[]` is the list.
Add entries like this (separated by commas):

    {"id":"w1","title":"Shock assembly","soft":"CATIA V5","wb":"Assembly Design",
     "desc":"Assembly with constraints","kind":"bin","ext":"stl","raw":true,"url":"models/shock-assembly.stl"}

    {"id":"w2","title":"Gearbox drawing","soft":"AutoCAD","wb":"Drafting",
     "desc":"Orthographic views with GD&T","kind":"img","ext":"png","url":"models/gearbox.png"}

- kind: "bin" for 3D files (ext: stl, obj or glb), "img" for PNG/JPG, "pdf" for PDF drawings
- soft: CATIA V5, SolidWorks, AutoCAD or Projects
- wb: Part Design, Assembly Design, Generative Shape Design, Sheet Metal Design, Drafting,
  Sketcher / 2D drawing, Knowledge-based design or Other
- Always keep "raw":true for 3D files stored in the models folder.

## Edit your details
In the same `const SNAP=` line, change name, title, about, email, phone, loc, skills, featured, exp and edu.
To show a "Download resume" button, put resume.pdf in this folder and set `"resume":"resume.pdf"`.

## Note
The upload buttons and owner login only exist in the live Claude version. This copy is view-only.
CATIA, SolidWorks and STEP files cannot be previewed; export them as STL / GLB (3D) or PDF / PNG (2D).
