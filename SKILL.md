---
name: pindou-pattern
description: "Convert images or pattern sheets into editable 拼豆/perler bead charts with bead counts and printable 1:1 pegboard sizing. Use for bead-pattern creation, cleanup, resizing, or printing."
---

# 拼豆 / Perler-Bead Pattern Maker

按请求交付图纸、材料清单或可编辑工具。未指定时，完整制图默认包含三项。只问尺寸或统计时直接回答。
生成图纸需检查预览、图案完整性、颜色统计与打印中心距，按实际问题调整。不要改变用户指定的底板参数。

## Board physics

`pitch_mm = span_mm / (dots − 1)`. Standard board: **dots = 52, span = 140mm → pitch = 2.745mm**
(`140 ÷ 51`). The board pitch is a property of the *board*, independent of how many cells the
design uses. Default to a 52×52 board; place smaller designs centred inside it.

Check board dots, span, grid and print scaling. The
PDF always carries a 100mm calibration line — tell the user to print at **100% / actual size**
(not "fit to page") and measure that line.

## Environment

- Python with Pillow + numpy. Run scripts from `scripts/` (they import `pindou_lib.py`).
- The PDF needs a CJK font for Chinese text; `make_pdf.py` finds Noto Sans CJK automatically. If
  absent, codes/counts still print (Chinese names may not).
- All work happens locally on the user's files.

---

## Path A — Image → pattern (vision-driven, iterate)

Use when the user gives a photo/illustration/sticker to convert.

1. **Look at the image.** Identify the subject, a sensible square crop, roughly how many colours,
   and whether it has clear dark outlines (cartoons do; photos don't). Decide background handling:
   `transparent` (bead only the subject — usually best for a board), `cream` (soft filled
   background), or `keep`.

2. **Convert and preview:**
   ```bash
   python scripts/image_to_pattern.py INPUT.png --out grid.json --preview prev.png \
       --cells 52 --bg transparent
   ```
   Useful flags: `--crop X0 Y0 X1 Y1` to override the auto subject-crop (pass the pixel box you
   judged); `--outline 0.26` for a thicker black outline, higher (e.g. `0.40`) or `--no-strengthen`
   for a softer block look.

3. **View `prev.png`** with the available image-inspection tool. Judge it like a human: Is the subject framed well? Are outlines continuous?
   Colours right? Stray specks? Re-run with adjusted `--crop` / `--outline` / `--bg` until it reads
   cleanly. Stop when the preview meets the requested criteria.

4. When happy, **finalize** (place into the board, build deliverables): see "Deliverables" below.
   The output of step 2 is already 52×52 if `--cells 52`, so it can go straight to PDF/tool. If you
   converted at a smaller `--cells`, centre it first (see Deliverables).

## Path B — Existing pattern sheet → cleaned chart

Use when the user gives an already-made pattern image (rows of coloured cells with code labels and
a legend, often watermarked).

1. **Look at the sheet** and read off the geometry from the numbered axes: the grid size
   (`--rows`, `--cols`) and the **pixel rectangle of the cell area** — top-left corner of cell
   (1,1) to bottom-right corner of the last cell. Watch for a row/column of axis *numbers* that
   isn't part of the pattern; exclude it from the rectangle (the script also auto-drops obvious
   lavender/orange border lines).

2. **Parse and preview:**
   ```bash
   python scripts/parse_sheet.py SHEET.png --rows 52 --cols 52 \
       --bounds X0 Y0 X1 Y1 --out grid.json --preview prev.png
   ```
   Colours are auto-clustered from the cells; the light border-connected colour becomes empty
   (no bead). Critical detail handled for you: cells are sampled on an **edge ring**, avoiding the
   centre code text.

3. **View `prev.png`** and compare to the sheet. If it's shifted or shows a stray border strip,
   your `--bounds`/size are slightly off — re-read the axes and rerun. A correct parse reproduces
   the picture and its colour counts closely.

4. **Finalize** as below. Existing sheets are often already 52×52; if smaller, centre into the board.

---

## Deliverables by request

Use only the requested outputs. The following commands illustrate the default board. Preserve other requested dimensions and pitch.

1. **Place into the board if needed.** For a smaller design on the default 52×52 board, centre it:
   ```python
   import json, sys; sys.path.insert(0,"scripts"); from pindou_lib import place_centered, save_grid
   save_grid(place_centered(json.load(open("grid.json")), 52), "grid52.json")
   ```

2. **1:1 PDF:**
   ```bash
   python scripts/make_pdf.py grid52.json --out 拼豆图纸_52x52.pdf --dots 52 --span 140
   ```
   (Pass `--names names.json` with `{hex: "名称"}` to label the materials list; `--title "..."` to
   customize.)

3. **Editable HTML tool (pre-loaded):**
   ```bash
   python scripts/build_tool.py grid52.json --out 拼豆工具.html
   ```

4. Report only generated outputs. For PDF printing use 100% actual size and check the calibration line.

## Tips & troubleshooting

- Outlines came out grey/broken → lower `--outline` (e.g. 0.26) so more dark cells read as solid
  black; strengthening then bridges gaps.
- Background bled into the subject → the outline has a gap; lower `--outline` to close the ring, or
  switch `--bg keep` and clean by hand in the tool.
- Sheet parse shows a thin coloured strip at an edge → an axis number column got included; tighten
  `--bounds`.
- Colours look off after parsing a sheet → that sheet uses its own brand palette; clustering keeps
  the actual colours, which is what you want for fidelity.
- More palette/values and rationale: see `references/workflow.md`.

The in-browser "上传图片" button in the generated tool runs a lightweight version of Path A as a convenience,
but it can't apply your visual judgement — for anything beyond a clean single subject, do the
conversion here (vision + code) rather than relying on that button.
