# Commentary HTML Layout Fixture Branch

This branch changes generated report-like HTML so reviewers can validate anchor persistence:

- the Billing section moves and receives a nearby text edit
- the Legacy support section is removed
- the Launch plan section keeps its core card while nearby text changes

Expected Commentary behavior:

- comments on recognizable moved sections reattach as exact, degraded, or fuzzy matches depending on confidence
- removed sections remain visible as unresolved comments
- generic div-heavy cards still produce useful rendered block targets without special Commentary attributes
- low-confidence matches are not silently attached to unrelated content

Commentary URLs after publishing:

- PR review: `/review/github/commentary-dev/commentary-html-layout-fixtures/pull/1?file=reports%2Fdashboard.html`
- Direct document: `/review/github/commentary-dev/commentary-html-layout-fixtures/document?branch=fixture%2Flayout-reanchor&file=reports%2Fdashboard.html`
- Div-heavy report: `/review/github/commentary-dev/commentary-html-layout-fixtures/document?branch=fixture%2Flayout-reanchor&file=reports%2Fdiv-heavy.html`
