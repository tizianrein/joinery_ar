# joinery_ar

Cut sequences of timber joints, to step through on a phone and to set on a table in AR.

- `index.html`: the page. A 3D view of the part in its blank; play one cut at a time, drag through the
  sequence, take the joint apart, tap a piece to see which cut it belongs to. The cube button sets the same
  scene on the table in AR, with the same controls: one finger turns it, two fingers size it.
- `make.py`: asks anyjoinery for the cut plan of one part of a joint (`cuts.plan`) and writes what the page
  needs: `scene.json`, the whole sequence as `<joint>_<part>_cuts.usdz`, one short clip per cut in `steps/`,
  and three small test files in `tests/`.

## Use

    pip install -e path/to/anyjoinery
    pip install usd-core numpy matplotlib
    python make.py SJ11 --part A

The page has to be opened from a web address (GitHub Pages, or `python -m http.server` in this folder);
opened as a file from disk it cannot read `scene.json`. three.js is loaded from jsdelivr.

## AR

AR in the page needs WebXR. An Android phone (Chrome) and headsets have it. iPhone Safari does not; there the
page runs through Variant Launch (launch.variant3d.com), an App Clip that gives a page WebXR: create a project
there, authorise the page's domain, and put its SDK script tag (with the key) at the top of `index.html`.
Without a key an iPhone opens the USDZ file in Apple's AR viewer, which only plays the sequence.

On a phone with AR the page starts AR by itself, or on the first tap anywhere if the browser wants a touch first.
On an iPhone the App Clip card of Launch comes before that; a launch link or QR code from the Launch dashboard, if
the plan has one, opens that card without the page loading in Safari first.

## What is shown

Read from anyjoinery: the two parts, the cuts in their order with kerf, kind, side and stop line, the waste
pieces, which cut frees which piece, the direction a freed piece comes out along, and a free direction for
the other part. Choices of the page and of `make.py`: colours and wood grain, the tool markers and the saw's
stroke, easing and durations.

## State

8 Dec 2026: SJ11 part A. The page was checked in a desktop browser at phone size, and its AR mode against a
WebXR emulator (iwer): enter, set down, play, turn, move, leave. Not yet tried on a real device with WebXR.
Apple's AR viewer refused the first USDZ file and opens the current form (triangles, one normal per vertex);
whether it plays the animation is not confirmed.
