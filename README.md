# joinery_ar

Cut sequences of timber joints, to step through on a phone and to set on a table in AR.

- `index.html`: the page. A 3D view of the part in its blank; play one cut at a time, drag through the
  sequence, take the joint apart, tap a piece to see which cut it belongs to. On an iPhone or iPad the
  cube button shows the current step on the table in Apple's AR viewer (AR Quick Look).
- `make.py`: asks anyjoinery for the cut plan of one part of a joint (`cuts.plan`) and writes what the page
  needs: `scene.json`, the whole sequence as `<joint>_<part>_cuts.usdz`, one short clip per cut in `steps/`,
  and three small test files in `tests/`.

## Use

    pip install -e path/to/anyjoinery
    pip install usd-core numpy matplotlib
    python make.py SJ11 --part A

The page has to be opened from a web address (GitHub Pages, or `python -m http.server` in this folder);
opened as a file from disk it cannot read `scene.json`. three.js is loaded from jsdelivr.

## What is shown

Read from anyjoinery: the two parts, the cuts in their order with kerf, kind, side and stop line, the waste
pieces, which cut frees which piece, the direction a freed piece comes out along, and a free direction for
the other part. Choices of the page and of `make.py`: colours and wood grain, the tool markers and the saw's
stroke, easing and durations.

## graffiti/

`graffiti/index.html` is a page of its own: write on it with a finger, then put the writing on a wall. It is one
file, needs nothing else and has nothing to do with `make.py`.

Lines in eight paints and three widths, with runs of paint if wanted. "on the wall" writes the lines as a flat mesh
into a usdz file, in the browser, and opens it in Apple's AR viewer, anchored to a vertical plane. The longer side
of the writing gets the chosen size (0.3 to 4 m). In AR it can be moved, turned and scaled.

In the file the writing lies in the x-z plane and faces +y, 4 mm off the wall. Strokes of one colour in a row are
one mesh, each mesh 0.6 mm above the last. Triangles, one normal per vertex, no textures, nothing see-through.

## State

8 Dec 2026: SJ11 part A. The page was checked in a desktop browser at phone size. In Apple's AR viewer the
first file was refused ("Objekt konnte nicht geöffnet werden"); the files are now written in a plainer form
and have not been tried on a phone yet. `tests/index.html` has three small files to find what the viewer refuses.

8 Dec 2026: graffiti page written. Tried in Chrome on a desktop: drawing, undo, the file. The file opens with
usd-core, passes its validators, and all triangles face +y. Not yet tried on a phone: whether the AR viewer takes
the file, and whether the writing stands upright on the wall (assumed: +x to the right, -z up).
