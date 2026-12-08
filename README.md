# joinery_ar

Cut sequences of timber joints as AR animations for iPhone and iPad.

`make.py` asks anyjoinery for the cut plan of one part of a joint (`cuts.plan`) and writes:

- `<joint>_<part>_cuts.usdz`: the animation, for Apple's AR viewer (AR Quick Look)
- `index.html`: a page whose picture opens the file in AR when tapped in Safari
- `poster.png`: one frame, drawn from the finished file
- `tests/`: three small files to find what the viewer does not take

## Use

    pip install -e path/to/anyjoinery
    pip install usd-core numpy matplotlib
    python make.py SJ11 --part A

## Online

The page has to be served from a web address; a file opened from disk does not start AR.
With GitHub Pages: push this folder to a repository, then Settings, Pages, "Deploy from a branch", `main`, `/ (root)`.

## What is shown

Read from anyjoinery: the two parts, the cuts in their order with kerf, kind, side and stop line,
the waste pieces, which cut frees which piece, and the direction a freed piece comes out along.
Choices of `make.py`: the colours, the white markers that stand for saw and chisel, the durations.

## State

8 Dec 2026: first test with SJ11 part A. The first file opened in a 3D preview on the iPhone
and was refused by the AR viewer ("Objekt konnte nicht geöffnet werden"). The files here are
written in a plainer form (triangles, one normal per vertex); not yet tried on a phone.
