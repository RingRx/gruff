# RingRx fork of Gruff

This is a RingRx fork of [topfunky/gruff](https://github.com/topfunky/gruff),
based on upstream **v0.32.0**.

## Why we forked

Gruff's **0.32 release rewrote the legend renderer**. In that rewrite the legend
became a single floating **vertical column** anchored to one of four corners
(`:top_right`, `:top_left`, `:bottom_right`, `:bottom_left`), drawn *over* the
plot. It no longer reserves vertical space for itself, and it no longer wraps
into multiple columns.

For charts with more than a handful of data series this is a problem:

* The single column grows straight down and **overlaps the plotted data**.
* With enough series the column runs past the legend frame and off the canvas.
* There is no configuration that restores the previous behavior — the wrapping,
  spread-across-the-top legend that earlier Gruff versions (e.g. 0.24) produced
  was simply removed.

RingRx renders operational dashboards (CDR hangup-cause breakdowns, per-day
stats, etc.) where the number of series is **data-driven and unbounded** — a CDR
chart can legitimately have 20+ hangup-cause series. The 0.32 legend makes those
charts unreadable. We need the old "legend spread across the top in columns"
behavior back.

We chose to fork rather than monkey-patch `Gruff::Base#draw_legend` from an
initializer because:

* The change is a clean, reviewable, version-pinned addition rather than a
  runtime override of a private method that can silently break on a gem bump.
* It matches our existing pattern of maintaining RingRx forks for upstream gems
  we depend on behaving a specific way (`couchrest`, `couchrest_model`,
  `tiffkit`).

## What we changed

The fork adds an **opt-in** legend mode and leaves all existing behavior intact.
Nothing changes for callers that don't ask for the new mode.

* `legend_position = :top` — a new accepted value. Lays the legend out as a
  horizontal, centered, **multi-column grid above the plot**, wrapping into as
  many rows as needed, and **reserves vertical space** for it (via
  `setup_top_margin`) so it never overlaps the data — regardless of series count.
  The four original corner positions are unchanged and still produce the stock
  0.32 single-column floating legend.
* `legend_max_columns = N` — optional cap on the number of columns used by the
  `:top` layout. `nil` (default) auto-fits columns to the available width.

All changes live in `lib/gruff/base.rb` and are marked with
`=== RingRx fork extension ===` comments:

* `legend_position=` now also accepts `:top`.
* `attr_writer :legend_max_columns` + its `initialize_attributes` default.
* `draw_legend` early-returns to `draw_legend_top` when `@legend_position == :top`.
* `draw_legend_top` + `legend_top_grid` implement the grid layout/geometry.
* `setup_top_margin` reserves the legend band when `:top` is active.

## Convergence intent

**Goal: upstream this as a PR to `topfunky/gruff`.**

The feature is implemented as a backward-compatible, opt-in addition specifically
so it can be proposed upstream without changing default behavior. If/when an
equivalent capability lands in upstream Gruff (whether this exact API or another
spelling), we should:

1. Switch the engine's `Gemfile` back to the upstream gem.
2. Delete this fork.

Until then this fork is pinned in the consuming app's `Gemfile` via git. When
bumping to a newer upstream Gruff, re-apply the `=== RingRx fork extension ===`
hunks on top of the new base and re-run the legend tests.

## Tracking

* Forked from upstream tag: `v0.32.0`
* Consuming app: `ringrx_engine` (`app/controllers/stats_controller.rb`)
* Upstream PR: _TODO — open and link here once filed_
