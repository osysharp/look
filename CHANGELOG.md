# Osysharp.Look changelog

## 0.41.1
- `ConsoleLineChart` (and `ConsoleChartCard(line: true)`) keeps its value labels apart when two dots are closer than a
  label is tall (PLATFORM-1312, found on Foundry's flow chart: 3 h and 2 h on a plot to 8 h overlapped by 2 px). A label
  goes above its dot; when that would cover a label already placed in its own or a neighbouring column, or leave the
  chart, it goes below its dot; when both are taken, to the nearest place clear of the others inside the plot. In one
  column the labels keep their dots' order, across series too, and the latest points' labels are placed first. No
  signature changes.
- Tests: `/dev/line-chart` gains a two-series "Flow" chart; `Close_points_labels_never_overlap` in
  `tests/LineChart.test.osy` (`Assert.Above`, `Assert.Inside`, `Assert.NoOverflow`, at 1440 and 390, light and dark).

## 0.41.0
- A long `ConsoleTable` paints on an iPhone (PLATFORM-979, FOUNDRY-963). Below a laptop's width the table's far edge was
  faded with `edgeFade:`, a mask over the whole scroller, so a table of a few hundred rows was one masked box 16 000 px
  tall; iPhone Safari painted a row or two of it, left the window blank and lost what it had painted on scrolling back.
  The fade is now a 2rem veil in the panel's ground laid over the scroller's edge, outside it: it looks the same, never
  scrolls and never takes a press. The platform's new `osy lint` rule `ui-edge-fade-over-a-list` names the pattern.
- Tests: `/dev/console-long` in the tests app (a 270-row table and a 270-row tree in the console frame), checked at
  iPhone size in WebKit by `scripts/design/phone-long-page.mjs`; `CompletenessLinterTests.TheLookKit_FadesNoBoxThatHoldsAList`.

## 0.40.0
- `Themed(mode, paper = true) { … }` draws a box and everything in it in a given theme, whatever the page's (PLATFORM-925):
  `Themed("dark")` on a light page is the dark theme inside, `Themed("light")` on a dark page the light one. Every token the
  look themes resolves there to that theme (`Colors.Bg`, which it paints, the ink, lines, accent, tints, the console's
  tokens, shadows); `""` follows the page; boxes nest. Built on the platform's new `Box(theme:)`, so it needs the platform
  release that adds it. A product that wrote the other theme's paper out (`#F4F3F0`, `#121110`) and pinned it with a test
  can draw the box in that theme instead.
- `ConsoleLink(wrap: true)` (PLATFORM-929): a long link wraps onto further lines, breaking a word longer than the line,
  and may be narrower than its words, in the console's accent and hover. A long title in a phone's narrow head no longer
  makes the page wider than the window. One line stays the default.
- Tests: `tests/Themed.test.osy` at `/dev/themed` and `/dev/console-link-wrap`:
  `A_themed_box_draws_its_own_theme_on_a_page_of_the_other` (`Assert.Ground`, `Assert.Readable`, light and dark pages)
  and `A_console_link_that_wraps_keeps_a_phone_page_inside_the_window` (`Assert.WrapsByWords`, `Assert.NoOverflow` at 390).

## 0.39.0
- A field's line under it is its control's description (PLATFORM-861): what a screen reader hears after the control's
  name, and what `Assert.Described` reads. `LookInput`'s and `LookTextArea`'s `message`, a `LookNumberInput`'s refusal,
  `LookSelect`'s `message` and `help`, the `help` of `LookEnumSelect`, `LookRefPicker`, `LookChoiceGroup` and
  `LookCheckbox`, and a console `LookDate`'s help or refusal were drawn beside the control but not tied to it
  (`Assert.Described("Check", …)` said "described by nothing"). Each control now draws its own line and names it with
  `describedBy`, as `ConsoleInput` does; nothing moves on screen.
- Tests: `tests/Described.test.osy` at `/dev/controls/described`: `A_look_fields_line_is_its_description`; and
  `Text_under_a_contents_body_is_on_the_screen` at `/dev/console-contents-body` (`Assert.Visible` under `--pixels` on a page
  whose body is a `Display.Contents` box, PLATFORM-860, which needs the platform release that reads it).

## 0.36.0
- `ConsoleBreadcrumb` is one line and never wraps (PLATFORM-852). A crumb of at most 24 characters keeps its width; a
  longer one gives way, cut with "…" and shown whole on hover (`ClampText`'s "Whole text"). A long trail wrapped and
  its row ran under `ConsoleShell`'s raised cluster.
- `ConsolePageHead`'s top bar keeps `ConsoleClusterRoom()` (new, 400 px) plus 32 px clear at its right on a tablet and
  wider, and `ConsoleShell` never draws the cluster wider than that room: `ConsoleShellBar`'s badge gives way, its
  words ending in "…". A trail that fits draws as before.
- Tests: `tests/ConsoleShell.test.osy` at `/dev/console-shell/long`: `A_long_trail_stays_on_one_line_and_clear_of_the_cluster`
  (`Assert.LeftOf`/`SameHeight` at 1024 and 1440), `A_stage_cell_says_it_is_the_current_stage` (`Assert.Current` on a
  `ConsoleStageCell`, PLATFORM-853) and `Rows_of_three_kinds_stand_on_three_grounds` (`Assert.Ground`/`DifferentGround`,
  PLATFORM-854). These need the platform release that adds those reads.

## 0.27.0
- `ConsoleSearchRow` (the ⌘K dialog's result row) is two lines below Tablet: the title on a line of its own, the row's
  full width, wrapping between words; under it the kind, the key, the product and the badge, a line that wraps itself.
  On one phone line those four (all `shrink: 0`) left the title about 15 px and it was drawn one letter to a line
  (Foundry FXLOOK §2, PLATFORM-204). A tablet and wider is unchanged. It switches on `Viewport.AtLeast(Tablet)`, as its
  dialog does.
- `MoreMenu` and `ChipMenu` hang their menu from the trigger's own bottom plus a gap token, not a fixed distance: a
  console button is 44 high on a phone, and the fixed 38 put the menu over its last 6 px. New tokens on
  `OsyrinLook`: `Space.MenuGap` (6, the look's buttons and chips) and `Space.ConsoleMenuGap` (8, the console's). Every
  menu sits where it did on a tablet and wider.
- Tests: `tests/ConsoleSearch.test.osy` (`Assert.WrapsByWords` at 390 and 1440, page `/dev/console-search`, which now
  also finds conversations), `tests/MoreMenuTrigger.test.osy` (`Assert.Below` at 390 and 1440).

## 0.15.0
- `ConsoleBarChart` / `ConsoleLineChart` (and `ConsoleChartCard(points:)`) show a readout of each point (PLATFORM-709):
  pointing at a bar or point shows a crosshair and a card with its label and each series' value after its name
  ("24 Nov", "CPU 3.2 h"); the plot is one keyboard stop (arrows, Home, End, Escape), and a live region says the same
  words ("24 Nov, CPU 3.2 h"); a tap shows the tapped point, not the first. New parameters: `names` (the series' names
  the readout says) and `per` (what one point covers, "day": the stop is then "<title> by day"). A bar is a list item
  named by its words. A gap reads "not measured".
- Two units: `"ms"` (a duration, said in ms, s, min or h, the axis in round steps of the largest it reaches: 19.5 h
  gives 0–20 h) and `"bytes"` (binary: B, KiB, MiB, GiB, TiB). `ConsoleChartCard` takes `height`.
  Every tick is said in the unit the largest value reaches, the one the ticks are rounded in: 59 min reads 0–60 min,
  not 0, 0.33, 0.67, 1 h (`ChartScaleColumn(most:)`). The Charts kit's `Axis(unit:)` (1.12.0) follows the same rule.
- One readout at a time: the keyboard's (or a tap's) card gives way while the pointer is over the plot. Its band now
  declares a `variants` block, without which the rule hiding that card matched nothing and a click then a point at
  another bar showed two cards.
- `ConsoleBarPoint.Said`: what the readout calls a point when its axis label is too short to stand alone. By the hour the
  axis says "14:00" and the readout "24 Nov, 14:00". Empty, the readout says `Label`, as before.
- `ConsoleBarChart`: when the bars are too narrow for every value (a month of days, a day of hours), the latest bar's
  value stands in the band above the plot, from its bar's edge nearer the middle inward. It no longer runs past the
  plot and the card, nor lies over the taller bars beside it, and with several series it says each value once
  ("1,234 · 3"). In a test it is named "<label> latest value".
- The time axis (`ChartTimeAxis`, both charts): the last label ends flush with the plot's right edge and the first with
  its left, and the others are centred under their columns. Each sat at the left of its box before.
- **Renamed:** the chart series tokens are `Colors.LookSeries1` … `LookSeries7` (were `Series1` … `Series7`). The Charts
  kit declares `Series1` … `Series7` with its own values, so an app importing both kits had two owners for one leaf and a
  Look chart could draw in the Charts kit's colours. An app that named `Colors.SeriesN` for the Look's colour names
  `Colors.LookSeriesN` now; one that declared the seven leaves only to settle that collision can drop them.
- Tests: `tests/BarChart.test.osy`, page `/dev/bar-chart`.

## 0.14.0
- `MoreMenu(console: true, wide:)`: the trigger is the kit's own `ConsoleButton`, so a console header's More matches its
  `ConsoleButton` neighbours in height, line and focus ring (naming as the `console` flag on the dropdowns). Menu 38 below.
  Backdrop, Escape and item-choice closing are unchanged. Tests: `tests/MoreMenuTrigger.test.osy`, page
  `/dev/controls/more-menu-console`.

## 0.13.1
- `MoreMenu`: an open menu now closes on a press anywhere outside it, through `onToggle`, so the page's `open` stays in step.
  It draws the kit's `Backdrop`, the mechanism `LookSelect`, `LookDate` and the shell menus use. Escape (keyboard back on the
  button) and choosing an item (the page's action sets `open = false`) close it as before; all three are tested.
- The trigger is, and stays, a `LookButton` (outlined): a test holds its height equal to a neighbouring outlined button
  closed, and open and focused. Tests: `tests/MoreMenuTrigger.test.osy`, page `/dev/controls/more-menu`.
