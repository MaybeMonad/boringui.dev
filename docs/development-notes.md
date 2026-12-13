# Development notes

Short records of decisions that are easy to lose in a commit message. Each note starts with something to try, then explains what changed, why, and what to verify. They are not a changelog, and they do not claim that every example below lives in this repository.

## Expanding a table without losing your place

Try the [37-row DataTable sample](https://boringui.dev/docs/datatable/?preset=tl2Gn2W). It shows 10 rows per page. Go to page 3, remember the first row, then expand the preview. The page size becomes 20. Which page should that first row land on?

Our first version put a separate button in the sidebar that opened its own dialog. Comparing it with the original preview made the problem clear: the user clicked **Expand** on the table in front of them. Opening a second table forces them to re-establish filters, selection, and reading position. We moved the control back into the preview header, kept one table state across expand and collapse, and let the settings rail scroll independently.

The pagination approach is adapted from [Fluid Functionalism's preview implementation](https://github.com/mickadesign/fluid-functionalism/blob/d26eb157fa690d337a4a481f628d90c402b575c8/lib/docs/playgrounds/data-table.tsx#L1481-L1506): before changing page size, remember the first visible row and calculate its new page. Page 3 starts at row 21, so with 20 rows per page it belongs on page 2. If the reader deliberately chose 5 rows per page, expanding respects that choice.

There is a useful boundary case. From page 4, row 31 also lands on page 2 after expanding. Collapsing immediately recalculates from the expanded page's first row — row 21 — and lands on page 3. **Keeping the current first row visible on each switch is not the same promise as returning to the original page after a round trip.** That distinction is the lesson worth testing.

This logic belongs to the site's preview container. Installing [DataTable](https://boringui.dev/r/datatable.json) alone does not include the expand button; bring the preview state handling with it if you want the same behavior.

## When empty code is still code

The old CodeBlock carried its own line-by-line streaming sample. Later work adapted [Fluid Functionalism's CodeBlock](https://github.com/mickadesign/fluid-functionalism/blob/d26eb157fa690d337a4a481f628d90c402b575c8/registry/default/code-block.tsx#L33-L53) so real command output could use the same surface.

The easy mistake is treating an empty string as "nothing supplied." For a stream that has not produced its first character yet, `code=""` is deliberate content. It should render blank. Omitting `code` altogether is what preserves the original sample.

Try `<CodeBlock />` beside `<CodeBlock code="" />`, then pass indented code with line numbers and wrapping enabled. Copy the result into a plain-text editor: visual line numbers and soft wraps should not leak into the copied text. When highlighted markup is supplied without its raw text, there is nothing honest to copy, so the copy button stays hidden. A successful copy still returns the original string through `onCopy`. See the [CodeBlock example](https://boringui.dev/docs/code-block/) and its [installable source](https://boringui.dev/r/code-block.json).

## Why did the plus end up above the text?

Put an icon and the word "Import" inside a Button. The outer button is already a row, yet the icon can still stack above the label. Tailwind's preflight makes SVG block-level, and the element actually wrapping the icon and text needs its own row contract.

The fix gives that inner label wrapper the same `inline-flex`, nowrap, and non-shrinking icon rules as the root. Loading reserves the same one-line placeholder, and a tight toolbar wraps whole controls instead of squeezing a label into two lines.

To verify, place the button before a neighbor and try inline children, the icon props, compact size, and loading state. The icon should stay on the text line, and the neighboring button should not move. The correction ships in both the [Radix](https://boringui.dev/r/radix/button.json) and [Base UI](https://boringui.dev/r/base/button.json) installable sources. The pressed-state idea behind them — contract the surface by 1px per side instead of scaling the whole button — can be read in the [upstream Button](https://github.com/mickadesign/fluid-functionalism/blob/d26eb157fa690d337a4a481f628d90c402b575c8/registry/radix/button.tsx#L120-L125).

## How to add a note

Keep future notes this short:

1. The visible action a reader can repeat.
2. What the first version got wrong, or the tradeoff that forced a choice.
3. The upstream source, local change, and license where they apply.
4. The states to check before calling it done.
