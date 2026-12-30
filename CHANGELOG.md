# Changelog

Notable changes to Dynamic Web Extended (DWE) are recorded here.

## Version 0.3.13 — December 2026

### Privacy and data security
- Removed the developer Notes Review page (`notesreview.html`), which could contain notes excluded by the website's export settings.
- Added automatic removal of obsolete Notes Review files when regenerating an existing website.
- Removed the absolute local filesystem path from the GEDCOM file header used by the Tree Viewer.
- Added automatic removal of obsolete JavaScript database files when regenerating an existing website.
- Added error notifications when obsolete files cannot be removed.

### Fixes
- Removed unintended citation markers displayed against tracked relatives on the Home page.

### Documentation
- Updated the Privacy and Data Security chapter of the User Guide.
- Clarified the handling of original media paths, repository contact details, Internet records and attributes.
- Expanded guidance on regenerating and replacing published websites, including the handling of obsolete media files and thumbnails.
- Added guidance on publishing information imported from untrusted sources.
- Discontinued distribution of the PDF User Guide in favour of the searchable online and downloadable offline HTML User Guides, reducing the addon package size and simplifying documentation updates.

### Important

Website creators who have generated websites using earlier versions of DWE should upgrade to this release, regenerate their websites and ensure that any copies of `notesreview.html` are removed from published websites and previously distributed website archives.

When privacy or filtering options become more restrictive, it is strongly recommended that the website be generated in a new or empty output directory. Previously copied media files and thumbnails may remain in an existing output directory.

When updating a published website, ensure that obsolete files are removed from the web server. Simply uploading newly generated files may not remove files from earlier generations.

## Version 0.3.12 — December 2026

### Privacy and data security
- Updated GEDCOM generation for the Tree Viewer to respect the website creator's options for excluding notes, sources, addresses and media.
- Restricted the exported GEDCOM to records referenced by the included data, reducing the inclusion of unnecessary records.
- Changed the default living people option to exclude living people when configuring a new DWE report.
- Bundled the Vega, Vega-Lite and Vega-Embed libraries locally, eliminating the need to retrieve these libraries from external servers.
- Bundled the existing OpenLayers JavaScript and CSS files locally. External requests to map tile providers remain necessary when displaying online maps.
- Removed the unused Google Charts dependency.
- Clarified in the Tree Viewer option help that the exported GEDCOM file is accessible to website visitors.
- Removed stale GENDEX files when regenerating a website with the GENDEX option disabled.

### Tree Viewer
- Upgraded the bundled Topola Tree Viewer to use Topola 4.1.1.
- Updated the underlying viewer implementation and dependencies while retaining DWE-specific functionality.
- Bundled the Tree Viewer fonts locally, removing the need to retrieve fonts from external servers.
- Improved the visibility of the focused person highlight.
- Retained support for configurable generation limits, branch expansion and collapse, navigation between the Tree Viewer and Individual pages, and SVG, PNG and PDF chart exports.

### Improvements
- Improved the generated website file inventory to include theme and Quick Guide resources.
- Reorganised Python imports for improved code maintainability.
- Added automated regression tests for GEDCOM data exclusions and record filtering.

### Fixes
- Corrected the initialisation of GEDCOM media record processing to improve reliability.

### Documentation
- Updated the User Guide to reflect the privacy improvements and upgraded Tree Viewer.
- Consolidated guidance on privacy and data security, including GEDCOM accessibility and external network requests.
- Updated the third-party licence documentation for Topola Viewer and added licence documentation for the locally bundled Vega and OpenLayers libraries.
- Added a local development deployment script and updated the development, testing, building and release instructions.

### Important
Website creators who previously generated websites with the Tree Viewer enabled and selected options to exclude notes, sources, addresses or media should regenerate their websites using this release and replace the previously published files.

The Tree Viewer requires an exported GEDCOM file, which remains accessible to website visitors. Website creators should review their data inclusion and privacy settings before publishing a website.

## Version 0.3.11 — December 2026

### New features
- Added inline display of PDF documents on Media pages, with controls to expand and restore the PDF viewer and a link to open the document in a new browser tab.
- Upgraded the Topola Tree Viewer to use Topola 3.12.0.
  - Added controls to expand and collapse individual branches of the tree.
  - Added configurable limits for the number of ancestor and descendant generations displayed in the Tree Viewer.
  - Added controls to expand or collapse all branches within the selected generation limits.
  - Added options to display occupations and titles in the Tree Viewer.
  - Added vector PDF export of tree charts.

### Improvements
- Set initial Tree Viewer generation limits to three ancestor and three descendant generations to reduce the risk of excessive chart sizes.
- Improved report-generation progress allocations to better reflect the work performed during each stage.
- Added detailed progress reporting during the calculation of Notable Records.
- Improved GUI responsiveness during report generation.
- Improved the internal handling of report-relative media paths in the Tree Viewer.
- Updated Topola Viewer dependencies to address security vulnerabilities.

### Fixes
- Fixed an issue where the PDF viewer expansion button could fail on Media pages containing citations.
- Improved the reliability of the original image button and PDF viewer expansion button by using delegated event handlers.

### Documentation
- Updated the User Guide to describe the new Tree Viewer settings and branch controls, including guidance on displaying large trees.
- Added a screenshot illustrating the Tree Viewer branch controls for Plugin Manager Plus.
- Added consolidated licence and third-party attribution documentation for the bundled Topola Viewer, its dependencies, fonts and icons.
- Updated the build instructions and Topola Viewer integration documentation.

## Version 0.3.10 — November 2026

### New features
- Added an optional searchable and sortable table for citations on the individual Citations tab, with columns for Citation, Source, Cited in and Details.
- Added citation context descriptions and links from the table back to the corresponding references on the Individual's page.
- Added a Configuration checkbox allowing visitors to choose between the original list and the searchable table.
- Added an optional creator-selected Citations information note, displayed in an initially collapsed About panel on the Citations tab.

### Fixes
- Fixed missing citations attached directly to event references (EventRefs).
- Improved the collection and display of citations associated with media objects and media references.
- Corrected media file paths in the GEDCOM used by the Topola Tree Viewer when media files are copied into the report. The no-copy option is unchanged.
- Corrected the ordering of media items in galleries to preserve their order in Gramps.

### Improvements
- Relabeled the individual Sources tab to Citations to better describe its content and function.
- Added Gramps citation IDs to the Citations display, respecting the existing option to suppress Gramps IDs.
- Added searching by selected column in the Citations table.
- Improved the presentation and positioning of citation markers in media galleries.
- Added translation labels for citation contexts and Citations table controls.
- Improved table styling, including compatibility with the Enhanced borders option.

### Documentation
- Updated the User Guide to describe Citations, display options, citation navigation and optional About note.

## Version 0.3.9 — November 2026

### New features
- Added a Calendar page displaying birthdays, marriage anniversaries and death anniversaries.
- Added Calendar options for event types, year range, first day of the week and surname display for married women.
- Added an optional Calendar information note.
- Added a visitor filter for displaying events for living people only or all included people.
- Added event details through popovers and dialogs, with support for month-only dates and February 29.
- Integrated Calendar styling with the selected website theme.

### Improvements
- Simplified internal parent–child relationship phrase handling by removing the built-in default phrase table. The existing relationship note format is unchanged, so existing notes do not need to be modified.
- Centralized report-generation progress allocations.
- Added separate progress stages and timing measurements for Calendar and Notable Records.
- Added a diagnostic confirming completion of all progress units.

### Documentation
- Updated the User Guide with Calendar instructions and examples.
- Added Calendar screenshots.
- Updated the report-generation timing example.

## Version 0.3.8 — October 2026

### New features
- Added an option to include or exclude Statistics from the generated website.
- Added the Notable Records feature, displaying records such as ages, marriages and family sizes, with selectable record counts.

### Corrections
- Corrected GEDCOM generation for the Topola Tree Viewer to respect the selected Person filter, including custom filters.
- Corrected Lifespans diagrams to exclude individuals omitted by the Person filter.
- Improved compatibility with custom filters that depend on the active person.

### Important
Users who previously generated websites using Person filters to exclude particular individuals should regenerate their websites with this release to ensure the exported GEDCOM applies those restrictions.

## Version 0.3.7 — October 2026

### New features and improvements
- Added expandable individual details.
- Added additional website themes.
- Improved individual and family event maps.
- Added nickname support to individual searches.
- Added persistent tabbed-panel preferences.
- Renamed Visitor Guide to Quick Guide.
- Improved documentation and help links.