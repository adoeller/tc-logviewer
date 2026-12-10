# LogViewer Standalone

## Interface Language

The UTF-8 catalogs in `lang/` must be next to the executable.
Choose **Options > View > Language** and confirm with **OK**. The main
window updates immediately, and dialogs use the selected language the next
time they open. LogViewer saves the choice as `[View] Language` in its INI.

- `auto`: use the Windows regional language.
- `zh` or `zh_CN`: use Simplified Chinese. The region catalog inherits
  missing entries from the base Chinese catalog.
- `en` (default): use the English catalog; built-in text is the fallback.
- `de`: use the German catalog.
- `da`: use the [Danish catalog](https://tcmd.madsenworld.dk/LogViewer1220_da.zip).

To add a language, place a UTF-8 `<locale>.lng` in `lang/`. The filename
without `.lng` is the language code. Add a `LanguageName` line followed by
a tab and the display name (for example, `LanguageName<TAB>Dansk`). If
the name is omitted, the selector shows the filename without `.lng`.
The toolbar measures translated captions at the current DPI before deciding
which controls to compact. The LogViewer context menu uses the active catalog.
In compact mode, Tail and Follow use the first character of their translations.

Language selection does not change log content, format detection, or level
tokens.

Native Windows application built with Lazarus/LCL. This is separate from the
WLX plugin in ../wlx_logviewer.

## Color Rules

- Rules match case-insensitive substrings. Disabled and empty rules are ignored;
  the first matching enabled rule wins, including color-only rules.
- Enable Use level to apply a rule's severity to colors, E/W/I counters and latest
  timestamps, severity filtering, and next/previous navigation. Plain color rules
  only override colors.
- Use user rules only (disable default levels) ignores parsed severity classes.
  Only matching Use level rules assign a severity; other rows use Custom.
  Parsing and timestamps are preserved. This option defaults to off and is
  saved under [ColorRules] DisableDefaultLevels in LogViewer.ini.
- Toggling Enabled immediately updates the selected rule and list entry,
  preserving selection. Add/Update/Delete and all other dialog edits remain
  local until OK; Cancel discards them.
- Matches are cached per source row and reused for foreground/background colors,
  statistics and navigation. Tail prepares only new rows. Rule edits and full
  reload reset the cache. Without active Use level rules, counters and navigation
  do not search for keywords.

LogViewer_default.ini documents the defaults and is not read at runtime.
The application manages LogViewer.ini next to its executable.

## Toolbar

When the window narrows, the toolbar hides `Options`, shortens `Tail` and
`Follow` to `T` and `F`, then hides the `Filter:` label and narrows the
filter field. In very narrow windows, controls wrap onto additional rows.
Widening the window reverses these changes without resetting any controls.
`Options` remains available at the bottom of the log's context menu.

## Tailing

- `Tail` checks the open file for changes. When new lines are appended,
  `Follow` keeps the newest visible line in view.
- Scrolling vertically with the mouse wheel, scrollbar or navigation keys
  pauses `Follow` without stopping `Tail`. Recheck `Follow` to jump back
  to the newest visible line.
- With `Follow` off, appends preserve the scroll position and selection.
  A full reload, such as after truncation, is separate.

## Status Statistics

The E/W/I field sizes itself from the actual text and font metrics, including
bold emphasis, DPI-scaled padding and the status bar resize grip. Measurements
are cached and refreshed when counts, dates, emphasis, font or DPI change.
Resizing uses that width and gives statistics priority over the filename. If
the whole window is too narrow, an ellipsis is used; the full text is available
in the status bar hint.

```ini
[View]
StatusShowDate=0
```

- `0`: `00:10:00` (standalone default, preserving existing behavior).
- `1`: `2026-09-30 00:10:00`. Missing timestamps remain `-`.
- `-1`: counters only, e.g. `E: 79  W: 0  I: 1892`, without timestamps or parentheses (including the status hint).

Optional custom status timestamp format (same in WLX and standalone):

```ini
[View]
StatusTimestampFormat=dd.mm.yy hh:nn:ss.zzz
```

- Empty or missing: keep the standard selected by StatusShowDate.
- Nonempty: override the timestamp format for both StatusShowDate=0 and 1.
  StatusShowDate=-1 still hides timestamps and parentheses entirely.
- Pascal FormatDateTime tokens: yy/yyyy = year, m/mm = month, d/dd = day,
  h/hh = hour, n/nn = minute, s/ss = second, zzz = milliseconds.
  Use n/nn for minutes to avoid confusion with months.
- Quote literal text, e.g. `"time" hh:nn`. Do not quote the entire INI value.
  Named months/days and locale separator tokens follow the Windows locale;
  numeric patterns with literal punctuation avoid locale-dependent names.
- Invalid patterns (including unclosed quotes) fall back to the standard.
  Missing timestamps remain `-`. Field widths adapt to the formatted text.

The setting is INI-only and affects status text, not log parsing or timestamps.
The WLX plugin supports the same key with default `1`.

## Build and Verification

- lazbuild -B --bm="Default 64" LogViewer.lpi produces LogViewer.exe.
- lazbuild -B --bm="Default 32" LogViewer.lpi produces LogViewer32.exe.
- tests/standalone_rules_test.pas is an LCL regression test. Compile with
  -dLOGVIEWER_TEST and the same LCL/DateTimeCtrls unit paths as the application.
  Run from an isolated output directory so save/load tests use a temporary INI.
- The regression covers real modal OK/Cancel, auto-update on Enabled, persistence
  in both themes, fixed/wrapped views, counts, latest timestamps, colors, filters,
  navigation, tail, Unicode matching, cache reuse and reload.
