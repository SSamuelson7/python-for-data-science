## Goal

Create a simple, readable implementation for the Interactive California Housing Explorer in the existing `assignment7.ipynb` code cells. The implementation will use Pandas and Matplotlib only, with `draw_california` for the supplied geographic background and `summarize_cells` as the independently testable calculation interface.

## 1. Existing State and Constraints

- `assignment7.ipynb` already loads `california_housing.csv` into `housing` from `Path.cwd()`.
- The CSV has `MedInc`, `HouseAge`, `Latitude`, `Longitude`, and `MedHouseVal`, plus additional columns.
- `MedHouseVal` is stored in units of USD 100,000; every displayed or calculated median must be multiplied by 100,000.
- `draw_california(ax, boundary_path=None)` is already provided and draws the California outline, sets the geographic bounds and aspect, and returns a land `PathPatch` for clipping.
- `california_boundary.json` is a required input to the map.
- The notebook already has placeholders for the calculation function, interface function, and launch cell.
- No files should be created or changed during the implementation plan stage.

## 2. Implementation Approach

### A. `summarize_cells(frame, age_range=None, income_range=None, cell_size=0.25)`

Keep all filtering and grid calculations in the Calculation function cell.

1. Start from a shallow copy of the input to ensure the original frame is never modified.
2. If `age_range` is `None`, use the full `HouseAge` minimum-to-maximum range. Otherwise unpack its inclusive lower and upper values.
3. If `income_range` is `None`, use the full `MedInc` minimum-to-maximum range. Otherwise unpack its inclusive lower and upper values.
4. Filter with both ranges using AND:
   `HouseAge >= age_min & HouseAge <= age_max` and
   `MedInc >= income_min & MedInc <= income_max`.
5. Calculate grid indices with the fixed origin `(-125, 32)`:
   `ix = floor((Longitude - (-125)) / cell_size)`
   `iy = floor((Latitude - 32) / cell_size)`.
6. Retain only observations inside the fixed domain
   `[-125,-114) × [32,42.5)`, while preserving lower-inclusive and upper-exclusive boundaries.
7. Use integer cell indices and group the retained observations by `(ix, iy)`.
8. For each nonempty group, return:
   - `ix`: integer grid-column index
   - `iy`: integer grid-row index
   - `n`: number of observations
   - `median_usd`: median `MedHouseVal * 100000`
9. Return columns exactly `["ix", "iy", "n", "median_usd"]`, including when the filtered selection is empty.
10. Validate `cell_size` only if needed for safe simple behavior; use 0.25 as the default. Do not normalize or mutate the input frame.

### B. `launch_explorer(frame)`

Keep UI setup and callbacks in the Homework Interface cell, while delegating all numerical aggregation to `summarize_cells`.

1. Enable the existing ipympl widget backend before creating the explorer figure.
2. Create a Matplotlib figure with a map axes, a status/details text area or two text annotations, and a right-side colour bar area.
3. Draw the California outline using `draw_california(map_ax)`; keep the returned land patch available.
4. Convert nonempty summarized cells into a rectangular heatmap or a collection of 0.25-degree rectangles.
5. Clip coloured cells to the California land patch so coastal or offshore display cannot extend beyond land.
6. Use a fixed colour normalization across every update:
   - minimum: minimum `MedHouseVal * 100000` in the full, unfiltered dataset
   - maximum: maximum `MedHouseVal * 100000` in the full, unfiltered dataset
7. Leave all empty grid cells uncoloured and label the colour bar `Median housing value (USD)`.
8. Add two Matplotlib `RangeSlider` controls:
   - HouseAge range using the full dataset minimum and maximum
   - MedInc range using the full dataset minimum and maximum, without converting units
9. Add a Reset `Button`.
10. Add a click callback and keep all controls, sliders, figure, axis, and artists alive by returning a small holder object or namespace.

## 3. Required Interactive Behavior

- Slider endpoints are inclusive and the same `AND` filtering logic is used for both ranges.
- Each slider update calls `summarize_cells` and redraws existing map artists instead of rerunning a notebook cell.
- The selected observation count is shown from the number of rows satisfying both filters.
- Filter changes clear stale details, as a filter change can invalidate a previous click.
- Pan and zoom remain available on the Matplotlib axes.
- Reset restores both slider ranges to their full bounds, resets the map view to the California domain, clears details, and restores the default unfiltered status and heatmap.

## 4. Click Details

Use lower-inclusive and upper-exclusive grid cells.

1. On an axis click, translate longitude and latitude into `ix` and `iy` using the fixed origin and 0.25-degree cell size.
2. If the click is outside `[-125,-114) × [32,42.5)`, show a clear outside-grid message.
3. If the cell has no summarized record under the current filters, show that the cell is empty and include its longitude/latitude bounds.
4. If it has data, show bounds, observation count, and median price in USD.
5. Maintain detail content only for the latest click and update it after filter changes or clear it before redrawing.

## 5. Edge Cases

- Empty age/income selection: update the status to zero observations and display no coloured cells without raising an exception.
- Empty `summarize_cells` result: return the required four-column empty DataFrame and leave the heatmap clear.
- A click outside the grid or on California-grid whitespace: distinguish both cases clearly.
- Range endpoints at exact integer or floating-point limits: apply inclusive comparisons.
- Upper grid boundary: do not include longitude `-114` or latitude `42.5`.
- Lower grid boundary: include longitude `-125` and latitude `32`.
- Full-dataset colour limits: use the original, unfiltered frame for `vmin` and `vmax`.
- Reset: fully restore ranges, view limits, detail text, status, and heatmap.
- Frame preservation: never assign filtered or index columns back into the caller's frame.
- Invalid slider state or reversed range: if Matplotlib supplies reversed values, normalize them only for display logic or use the slider’s supported range behavior.

## 6. Focused Testing Plan

### Calculation Tests

1. Call `summarize_cells(housing)` and confirm:
   - columns are exactly `ix`, `iy`, `n`, `median_usd`
   - all indices are in valid grid bounds
   - `n` sums to the number of rows within the fixed domain
   - `median_usd` is twice or `100000` times the raw median as expected
   - the input shape and column values are unchanged
2. Test a tiny synthetic frame with points on lower edges and upper boundaries:
   - lower edge `(-125,32)` belongs to cell `(0,0)`
   - longitude `-124.75` starts the next column
   - latitude `32.25` starts the next row
   - upper boundary `-114` or `42.5` is excluded
   - cell median is calculated in dollars
3. Test inclusive and combined filters:
   - single endpoint matches are retained
   - a row requires both filters
   - a filter outside the data range yields an empty four-column result
4. Recompute the full row count and compare it with the filtered `n` sum.

### Interface Tests

1. Launch with widget Matplotlib and verify a live figure appears.
2. Move both sliders and verify the figure updates without rerunning the launch cell.
3. Verify status count equals the number of observations satisfying the two filters.
4. Click a populated cell and confirm bounds, count, and USD median match `summarize_cells`.
5. Click an empty cell, outside the grid, and outside California-grid whitespace; verify clear messages and no stale details.
6. Exercise an empty filter combination and confirm no exception, no old cells, and zero status.
7. Change both sliders, pan or zoom, then Reset and verify full ranges, fixed full-dataset colour scale, full view, and cleared details.

## 7. PNG Snapshot Plan

Create the `outputs/` directory in the notebook workflow before saving.

- Default snapshot:
  - set full dataset ranges
  - update once
  - clear stale details
  - reset view to `[-125,-114] × [32,42.5]`
  - save `outputs/map_default.png`
- Filtered snapshot:
  - set `HouseAge` to `20–40`
  - set `MedInc` to `3–6`
  - update once
  - reset full/filtered map view consistently
  - clear stale details
  - save `outputs/map_filtered.png`
- Save at a useful resolution, for example `dpi=150`, with `bbox_inches="tight"`.
- Preserve colour scale and blank-grid behavior between snapshots.

## 8. Verification, Kernel, and Interpreter

Before submission:

1. Record and verify `sys.executable` and `sys.version` in the notebook.
2. Confirm Pandas, NumPy, Matplotlib, ipympl, and JSON support are importable by the kernel.
3. Confirm the notebook kernel interpreter is the intended project interpreter used by PyCharm.
4. Confirm `ipympl` widget mode is active where the live controls are tested.
5. Restart the kernel and run all cells from top to bottom.
6. Confirm `california_housing.csv` and `california_boundary.json` resolve correctly from `Path.cwd()`.
7. Confirm no `NotImplementedError` remains in the notebook launch path.
8. Confirm the notebook and both PNG files are present and readable.
9. Verify `med_house_value` values are displayed in dollars, not raw 100,000-unit values.

## 9. Submission and Plan Log

After implementation:

1. Preserve this initial implementation plan in `outputs/InteractiveMapPlan.md`.
2. Append a short implementation summary describing changed cells and verification performed.
3. Record remaining limitations and any environment-specific behavior, especially widget limitations.
4. Save `assignment7.ipynb` and produce:
   - `outputs/InteractiveMapPlan.md`
   - `outputs/map_default.png`
   - `outputs/map_filtered.png`
5. Restart the kernel and run all cells immediately before submission.


## Reviewed implementation notes

- Median housing values must always be multiplied by exactly 100000 to convert them to USD.
- The reviewed initial plan must be saved before implementing any code.
- Map click callbacks must not interfere with active pan/zoom tools.
- Tests will be reported as passed only after they are actually performed.

## Implementation progress

- Implemented `launch_explorer(frame)` in the designated HOMEWORK INTERFACE cell. It uses `draw_california()` and `summarize_cells()`, displays clipped 0.25-degree cells with a full-dataset USD colour scale, and adds HouseAge/MedInc range sliders, a Reset button, selected-observation status, and cell-click details.
- Click handling ignores events while a Matplotlib pan or zoom tool is active. Filter changes refresh the existing collection and clear old details.
- Automated checks actually performed: notebook JSON parsing; Python syntax parsing for both homework function cells; confirmation that the calculation signature and demonstration placeholder remain unchanged; CSV calculation counts of 20,640 observations in 518 cells without filters and 5,775 observations in 250 cells for HouseAge 20–40 and MedInc 3–6.
- Interactive widget behavior, clipping appearance, pan/zoom interaction, and reset behavior have not been manually tested. Matplotlib and ipympl are unavailable in the current Python interpreter, and no packages were installed.
- PNG snapshots have not been generated. Before submission, run the notebook in its intended Jupyter interpreter with ipympl available, manually exercise the controls and click behaviors, then save the required default and filtered snapshots and record the actual results.

## Follow-up corrections

- Both range sliders explicitly initialize to their full dataset ranges with `valinit`, so the initial map includes all observations.
- Map clicks anywhere inside the rectangular grid now report that cell's bounds and its current filtered median, or an empty-cell message. The heatmap remains visually clipped to the California land outline.

## Final implementation and verification summary

- Moved the Reset button above the MedInc slider row in `assignment7.ipynb`; no calculation logic, slider callbacks, or reset behavior were changed. The button's new position is `[0.81, 0.205, 0.14, 0.055]`.
- **Verified before this layout correction (reported by the user):** the notebook ran in PyCharm with ipympl installed; default and filtered maps showed 20,640 and 5,775 observations, respectively; both sliders and Reset worked; land clipping and the consistent colour scale looked correct; both PNG snapshots were generated.
- **Verified in this editing session:** inspected the existing UI cell and changed only the Reset axes position. The new position is above the MedInc slider row and does not alter any callbacks or calculation code.
- **Not yet verified after the layout correction:** visual confirmation that the button no longer overlaps MedInc values, and rerunning the notebook or regenerating the PNG snapshots. The user plans to rerun the notebook for those checks. No other functionality was newly tested in this session.
