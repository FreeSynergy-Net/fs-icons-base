# Checklist fs-icons-base

- [x] 2026-12-16 The pair `view-sort-ascending` / `view-sort-descending` of the set freesynergy-theme has distinct direction glyphs: one arrow up, one arrow down (the table head of fs-components-lists draws one icon per sorted column). The status stays `draft-colour` until the glyphs are reviewed at 12-16 px.
- [ ] breeze-fill: take all names of the set from ONE Breeze version (today `view-sort-ascending` is from 6.33.0, the rest from 6.32.0; the origin line says so); re-import the whole set from one version at the next Breeze update.
- [ ] 21.12. 661 of 670 SVG resource files have git mode 755 instead of 644 · Fix the file mode in the icon resource repo; the program-no-code gate reports executable files otherwise.
- [ ] 21.12. Alias names without an icon file · Eight alias names have no icon file
- [ ] 21.12. Canvas toolbar icons by freedesktop name from the icon set · Same as the toolbar card above; the icon set side is this repository.
- [ ] 21.12. Capture icon uses the freedesktop name camera-photo · no program-specific icon exists; the standard name is used
- [ ] 21.12. Designer's own icon list as work order · The designer's own icon list lives in fs-icons as her work order; later fs-models-*
- [ ] 21.12. Document -x on Windows · The -x flag on Windows is documented
- [ ] 21.12. Drifted icon names · Seven pairs show the same picture under two names; keep the standard name
- [ ] 21.12. endeavouros-linux.svg may return with proper attribution in NOTICE · Only if someone needs it.
- [ ] 21.12. Fill large file icons with content instead of strokes · Large file icons get filled content (filled folder, light page with depth, colored filled type mark, real thumbnails, text preview); stroke icons only for toolbars and small sizes
- [ ] 21.12. Icon branches classed obsolete · eleven icon research and program-icon branches are proposed as obsolete; the owner has not deleted them
- [ ] 21.12. Icon counter-test for app-id name kind · Counter-test for the name kind app-id in fs-icons
- [ ] 21.12. Icon names the code asks for are missing from the set · About two dozen names the code asks for have no icon in the set
- [ ] 21.12. Icon order list for the default icon set · Icons to order: duplicate, history, presence, sample, split-horizontal, split-vertical and detach, plus missing names in the default set.
- [ ] 21.12. Icon program IC-1 to IC-3 after tag · icon trait proposal and code after tasks 0.0.16 tag; IC-0 stock done
- [ ] 21.12. Icon set index.theme package · Package card for index.theme in fs-icons, a prerequisite for the icon-set port (LR-1); repo has no CHECKLIST.md
- [ ] 21.12. Icon sets license review and fs-icons-base · license finding: We10X removed; homarrlabs has two CC files; icon set main 2caae8af landed; homarrlabs repo fs-icons-homarrlabs still to create (decision needed)
- [ ] 21.12. Icon-set port (LR-1) · Port of the icon set after the index.theme package
- [ ] 21.12. Icons in packages (user 24.11): only our own icons, never a foreign logo; there is no hicolor icon, no desktop file in deb or rpm, no AppStream metainfo, no MSI icon and no exe icon resource; the placeholder icon is named as placeholder; no owner logo yet (question 54)
- [ ] 21.12. Looks icons release path missing · icons background waits on CI run 48147321188; no release path (card)
- [ ] 21.12. Missing icons become cards at fs-icons
- [ ] 21.12. NoDisplay for AppImage and desktop file · NoDisplay=true in the AppImage and .desktop file (decision 9f)
- [ ] 21.12. Old program icon of fs-draw (MIT, from tag v0.0.2) moves into the icon set, not back into the program repository
- [ ] 21.12. One Breeze version for the whole icon set · Take all names of the set from one Breeze icon version (one name is from 6.33.0, the rest from 6.32.0); re-import the whole set at the next update
- [ ] 21.12. Release text names the two excluded files · Question 86 (NO rewrite): earlier icon packages stay, and the next release text names the two files and their real licences
- [ ] 21.12. Rename fs-icons to fs-icons-base · Icon repo renamed like the theme base; part of the icon package cleanup
- [ ] 21.12. Repo fs-icons holds only our own set · 61 SVGs plus export with index.theme; homarrlabs is removed (licence read first, removal as its own reviewed commit); check the set on origin; IC-1: the set is pinned into fs-components, not copied. (started)
- [ ] 21.12. Scan all icon SVGs for embedded licences · Not all 2757 SVGs were checked for embedded licence text; one scan tool must run before any icon package is built
- [ ] 21.12. Bring the finished icon set to main · The finished icon set has been on a separate branch since 13.11.2026; it is not recorded as having reached main.
- [ ] 21.12. Names of icon sets · The names of the icon sets are still to be decided. (decision needed)

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Capture (08.12.)
- [ ] Find why the fs-draw canvas toolbar shows the same file icon for all six tools: check icon-name lookup against the fs-icons set.

### Checks before V1 (8b)
- [ ] Before V1: finish the six icon follow-ups S1 to S6 (app-id test, prepare.sh docs, aarch64 job, NoDisplay, Windows -x, AI line).

### Rules and decisions of 27.11. (8a)
- [ ] Fix the Git mode of 661 of 670 SVG resource files in fs-icons from 755 to 644, so the program-no-code gate stops flagging executables.

### Scaffold and blueprint (2)
- [ ] Make icons and styles data: an icon is a name (freedesktop Icon Naming), one shipped icon set, five shipped style sets; remove Glyph, IconKind and StyleId.
- [ ] Keep only our own icon set in fs-icons (61 SVGs, index.theme); remove the homarrlabs set as its own reviewed commit after reading its licences.
- [ ] Return endeavouros-linux.svg to NOTICE with proper attribution, if anyone needs it.
- [ ] After v0.0.16, scan the homarrlabs SVGs for embedded licence notes, then move them to repo fs-icons-homarrlabs (the owner creates the repo).
- [ ] Add the missing icons to the FreeSynergy set: freesynergy-duplicate, -history, -presence, -sample, -split-horizontal, -split-vertical, -detach, and missing S names.
