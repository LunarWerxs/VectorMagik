# Changelog

## 1.5.8 (January 1, 2027)

- Buying and licence keys work again.
- An update no longer closes the window over unsaved work or a running conversion: it waits and asks first.
- Phone photos open the right way up.
- SVG and PDF files with extremely deep nesting no longer crash the app.
- Very large PDF pages keep their real size.

## 1.5.7 (December 30, 2026)

- **Leaner browser & desktop tracing:** removed extra copies in the browser WebAssembly pipeline (drops, frames, and pixel buffers) and optimized SVG/PDF path generation with smooth Bezier (`S`/`T`) shorthands and attribute hoisting for `--smallest` output.
- **Smaller release binaries & updated checks:** enabled symbol stripping on release builds, synced `lw-perf`, deduplicated `miniz_oxide`, and added a fast release-profile Windows installer check.

## 1.5.6 (December 27, 2026)

- **Much lower peak memory (desktop & browser):** sized each neural-restore layer's streaming ring buffer to its exact live window and compacted the smooth tracer's adjacency graph, distance buffers, and dead arrays. On a 2816×1536 enlarged illustration, peak RAM drops **76%** on Shaded 2× (`1,315 → 308 MiB`) and **62%** on Blended 2× (`1,315 → 504 MiB`) with byte-identical output and equal or faster speed.

## 1.5.5 (December 27, 2026)

- **Shaded drawing + Enlarge 2×:** fixed pen-stroke and ink detection at 2× resolution so round-capped outlines stay round (no pointy or diamond ends), dark outlines stay flat ink instead of gradients, and tiny stray specks are cleaned up properly.
- **Faster Shaded drawings:** parallelized smoothing, distance transforms, and edge passes across CPU cores (~25% faster on 2× shaded drawings, bit-exact results).

## 1.5.4 (December 27, 2026)

- **Enlarge 2×** now works on **Shaded drawing** pictures as well as blended artwork: runs the smooth 2× neural upscaler first and traces at full resolution while keeping the drawing at its original size, sharpening thin tips, small details, and outlines with zero gradient banding.

## 1.5.3 (December 27, 2026)

- Better built-in cleanup for blurry pictures (1×): ~10% cleaner edges, sharper lettering, and smaller vector files, with no slowdown.
- Much better **Enlarge 2×**: smooth residual upscaling eliminates sky and gradient banding, sharpens text, and produces 14% smaller files.
- Fixed a mismatch where the command-line tool and the desktop/browser app fitted gradients slightly differently on restored pictures, plus a bug when passing `--restore-weights` with an enlarging network.
- Website: added a one-click **Upscale** tool (`/upscale/`) to clean up or enlarge a picture 1×, 2× or 4× and download a PNG right in your browser without running the vector pipeline.

## 1.5.2 (December 25, 2026)

- "Shaded drawing" keeps thin parts at their full width: the trunk of a small tree is no longer pinched between its branches, and there are no more small nicks where a branch meets it.

## 1.5.1 (December 25, 2026)

- "Shaded drawing" follows small shapes more closely: a drop-shaped mark no longer disappears, short bars keep their square ends, a line that thins to a point stays pointed, and a dark shape keeps its own colour beside a darker one.
- "Shaded drawing" keeps soft shadows, such as the one behind a cut-paper shape, and fades them smoothly instead of in rings.

## 1.5.0 (December 25, 2026)

- A new way of tracing drawings with soft shading. Skies, mountains and faces come out as single shapes with smooth gradients, two neighbours share one clean edge with no ghost outline beside it, pen lines have clean ends, and thin tips stay pointed. Auto picks it for large shaded drawings, and "Shaded drawing" is a type you can pick yourself. In an EPS file each shape gets one gradient; in DXF and EMF, one colour.
- Command line and AI tools: `--centerlines on` gives a drawing's strokes instead of its shapes, as circles, arcs and lines with their sizes, saved as SVG, DXF or JSON. Off unless you ask for it.

## 1.4.2 (December 24, 2026)

- An SVG, PDF, Illustrator, EPS or Photoshop file you opened can no longer be saved over by its own conversion, as a picture could not.
- A name with a dot in it keeps it when saved, and a file the Save dialog did not ask about is asked about before it is replaced.
- A converted vector file closes with the close button and Ctrl+W.
- "Update now" on an old version's notice goes on updating when the version check had no answer.
- Opening a large picture takes less memory.
- Tracing is another 15 to 20% quicker on a detailed picture, and draws the same.
- Windows: no console window flashes up at the start.

## 1.4.1 (December 24, 2026)

- The website rests when you do. The open page redrew itself without a pause, even with nothing on it, which kept the graphics card busy and slowed scrolling and conversions.
- "Converting…" and how long it may take show in the browser while it works. They were drawn too late to be seen.
- The website's estimate goes by a browser's speed. It went by the desktop app's, which is quicker, and said 8 seconds for a picture that took 14.
- The cost of a big picture, how long and about how many nodes, shows in the footer before you convert, also in the one-picture view the website opens in.

## 1.4.0 (December 24, 2026)

- Tracing is two to five times quicker on a detailed picture, and as close to it as before: a new way of smoothing the outlines.
- A big, busy photo starts lighter. A game scene that came out with 267,000 nodes now takes about 50,000 and looks the same at its own size. Detail, under the type, has Less, Balanced and Full, each with its nodes and time beside it. A small photo keeps every shade, as before.
- You know before you start: a long conversion says about how long it takes and how many nodes to expect.
- A changed setting that would take long asks first, and keeps the drawing you have if you say no.
- A type or setting put back shows the drawing it had at once.
- Node markers shrink to dots where they crowd, so the picture stays in sight.

## 1.3.3 (December 23, 2026)

- Auto recognizes an illustration with gradients saved as a JPEG. It took one for a photo and traced every speck of JPEG noise: 57,000 nodes where 4,400 draw it closer.
- The Conversion card says what Auto takes a picture for, next to the Auto switch. If it is wrong, pick the right type there: it holds for that picture, and Auto stays on for the next.
- A detailed picture with its nodes shown pans and zooms about three times quicker.
- A small picture grows to fill its card.

## 1.3.2 (December 22, 2026)

- The Mac app is signed by LUNARWERX LLC and notarized by Apple, so it opens without a detour through System Settings.
- Use VectorMagik from ChatGPT: signed-in members get a button for it in the app.
- The anonymous usage counts now include which buttons, settings and file types are used, sent once a day with no install ID. Never a picture, a file name or a setting's value. The switch under Appearance turns them off.
- With that switch off, the start-up check no longer says which system or plan the copy is on.

## 1.3.1 (December 20, 2026)

- Native WebP image support (including lossless and alpha transparency) across the desktop app, CLI, MCP server, and browser app.
- Built-in performance diagnostics (`--lighthouse` and `--perfetto`) backed by local SQLite span recording.

## 1.3.0 (December 19, 2026)

- Smoother linear and radial gradients, including sun and glow gradients partially behind foreground shapes, with fewer redundant gradient stops.
- Automatic de-dithering for ordered-dithered gradients and artwork, producing clean, compact vectors instead of noisy pixel dots.
- Seam-free adjacent shapes: anti-aliased edge slivers and lens artifacts between neighboring shapes are eliminated with zero gaps.
- Straighter collinear baselines and grid lines where shapes meet across charts, frames, and diagrams.
- Sharper small lettering with floating `i` and `j` dots preserved cleanly.
- More accurate automatic category detection (`Auto` mode) and identical output across runs and platforms.

## 1.2.0 (December 18, 2026)

- Faster tracing and lower memory usage across smoothing, fitting, and corner refinement.
- Sign in with Connections inside the License card so your license follows you across devices.
- Updated license to the VectorMagik Software License (free for personal, non-commercial individual use; commercial use requires a license).
- Added native remote configuration support for optional updates and future features.

## 1.1.1 (November 11, 2026)

- Opening an SVG is safe: a picture inside an SVG that points at a file on your computer
  or at a network address is no longer read; only pictures carried inside the SVG itself
  are drawn.
- On Windows, Open, Save as, saving the preview as PNG and choosing a batch's output
  folder use the system's file dialogs directly, so they work on PCs that block scripts.
- Each file of a batch is saved as soon as it is converted.
- The engine over MCP no longer replaces an existing file unless asked to
  (`overwrite: true`), and answers while a conversion runs.
- Usage counts can be switched off in Appearance.
- An installed copy accepts an update only when it is signed by LunarWerx with a
  certificate from the expected issuer that was not revoked.
- The installer writes every file in full before it replaces the old one, and loads
  system libraries only from Windows' own folder.
- A settings save that fails is tried again; a licence key the licence server refuses is
  kept and shown as ended.
- A damaged or hostile PDF or EPS file can no longer make the app run out of memory or
  misread its pictures; a drawing too large to place is refused instead of saved broken
  (PDF, EPS, DXF); a large scan with long straight edges converts with far less memory.
- Saving as PDF is sturdier, and curve fitting does less work.
- The programs no longer carry folder names of the computer that built them; the
  downloads of earlier releases are withdrawn.

## 1.1.0 (November 1, 2026)

- VectorMagik speaks 36 languages: English, Arabic, Bulgarian, Chinese (Simplified and
  Traditional), Croatian, Czech, Danish, Dutch, Filipino, Finnish, French, German, Greek,
  Hebrew, Hindi, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian,
  Persian, Polish, Portuguese (Brazil), Romanian, Russian, Slovak, Slovenian, Spanish,
  Swedish, Thai, Turkish, Ukrainian and Vietnamese. The app starts in your system's
  language (in a browser, your browser's), and Appearance, the half-moon button at the
  top right, switches it; the choice is kept. Every language carries every word of the
  app, counts included in each language's own plural forms, and the letters each one
  needs come with the app, so it reads the same on Windows, macOS, Linux and in the
  browser. The command line and the MCP server stay in English.

## 1.0.2 (October 5, 2026)

- Reducing colors merges the vector's own colors. Colors in the Conversion card (and
  Reduce to in the colors list, and `--colors` on the command line) used to cut the
  picture down to that many colors before tracing, which broke smooth shapes into ragged
  bands with rims round them: a bird logo at 20 colors came out with more shapes than at
  full color. Now the picture is traced as it is and its colors are merged afterwards:
  the colors nearest each other, weighed by how much of the picture they cover, become
  one, a color left on its own keeps its exact value, and shapes side by side that end
  up one color become one shape, so the outlines are the full tracing's. A reduced
  drawing is in flat colors. Choosing another count, or All, merges the same tracing
  again in a moment instead of tracing the picture again.
- Flat-topped letters keep their flat tops. In a soft photo or web copy of a logo, the
  tracing could draw the top of a letter's stem and the corner beside it as one domed
  curve (the top of an M where its diagonal leaves the stem), and the tops of an M, I,
  N or T came out rounded. The corner is now found inside the curve and put back
  square where the picture's pixels show a corner, so the tops are flat again. A curve
  the pixels show round stays round: a circle, a round bend, a small round knob.

## 1.0.1 (October 5, 2026)

- Pixel art and dithers save small with stacked shapes. Stacked shapes (how the app
  saves by default) lay a thin strip of each colour under the edges it shares with the
  next, so no background shows between two colours; in pixel art that was a strip round
  every lone pixel, so a dithered picture's SVG was mostly strips (the 160 by 120 dither
  sample: 231 KB). Where a field's colour can lie under the dots in it, the field is now
  drawn whole beneath them (dots of a colour drawn before the field, a frame's, are
  drawn after it instead), and the strips round lone pixels are drawn as one shape: the
  sample's SVG is 1.1 KB, its EPS 1.4 KB and its PDF 1.2 KB (was 47 KB), and a small
  picture of blue dots in a red field framed in blue went from 21 KB to 0.8 KB. It draws
  the same to the pixel at full size and larger, and at small sizes with fewer pale
  pixels between the dots.

## 1.0.0 (October 5, 2026)

- A Windows installer. VectorMagik-windows-x64-setup.exe installs VectorMagik for you,
  with no administrator rights: into your own user folder, with a Start-menu shortcut (a
  desktop one if you tick it) and an entry in Settings > Apps that uninstalls it. Run a
  newer one to update; if VectorMagik is open, it asks you to close it first. Your
  settings and license stay in AppData through an update or an uninstall. The portable
  zip is still there. For IT: `/S` installs silently and `/D=<folder>` picks the folder.
- The programs carry VectorMagik's logo and its name, version and publisher, in
  Explorer, on the taskbar and in Task Manager.
- In the EU and the rest of the EEA, the UK and Switzerland, VectorMagik asks the first
  time it starts whether it may keep a random ID on your computer, so your next start
  counts as you and not as someone new. Until you say OK it keeps none; No thanks
  deletes any it kept. Elsewhere nothing changes. The website asks the same there, with
  a small banner.
- Corners and points of a cleaned-up picture come out sharp. When a small, blurry
  picture is cleaned up before it is traced, its corners and points are now judged
  against the picture as it came in, so a feather's tip or a sun's ray ends in a point,
  a square keeps its square corners and a letter's bar keeps square ends, where the
  clean-up had rounded them a little.
- Faint shapes keep their corners. The clean-up leaves alone the parts of a picture
  that are only a few shades off their background and far from any strong edge, which
  it used to smooth like noise: a square a few shades lighter than its ground keeps its
  square corners and its straight sides again, and a few soft logos trace with smoother
  outlines.
- A paid license holds on. A firewall's or a proxy's error page during the license
  check no longer reads as a cancelled subscription and no longer removes the key; a
  subscription that has ended keeps working for the time already paid for; and the
  check runs again every hour, so a window or tab left open for weeks renews too.
- License keys paste as they come: spaces and line breaks inside the key (from an
  email that wrapped it) and typographic dashes are forgiven. A computer whose clock
  is wrong is told so, in place of a puzzling refusal.
- What VectorMagik sends is said where it starts: your pictures never leave your
  computer, and the app counts its use anonymously (that it started, and the type of
  each file saved). The welcome screen and the License card link the new
  [privacy](https://vectormagik.lunarwerx.com/privacy/) and
  [terms](https://vectormagik.lunarwerx.com/terms/) pages.
- Updates in one click. Once VectorMagik finds a newer version out on starting, it
  offers it beside the version number at the bottom of the panel. In a copy the
  installer put on Windows, Update now downloads the new installer, checks that it is
  signed by LUNARWERX LLC (it runs nothing else), closes VectorMagik, installs the update
  and opens it again; save your work first. Cancel stops the download, and a download
  that fails changes nothing. A portable copy links to the download page.
  `VECTORMAGIK_NO_UPDATE_CHECK=1` turns the check off.
- Pixel art with a checker dither (two colours alternating pixel by pixel) converts
  again. Such a picture stopped with an error about its path data under the usual
  settings, and where it did convert, half of the checker came out in the other
  colour. Every pixel of the checker now comes back as it is, and a lone pixel where
  other colours meet it at its corners keeps its square instead of turning into a
  triangle.
- Dotted dithers keep their dots in the saved file. Where the dots' colour also
  appears higher up in the picture (a frame or a title above a dotted area), the saved
  SVG, PDF, EPS, EMF and DXF painted over the dots in the colour around them.
- A package for Debian, Ubuntu and their kin: VectorMagik-linux-x64.deb installs
  VectorMagik with `sudo apt install ./VectorMagik-linux-x64.deb` (or by opening it),
  with an entry and its icon in the applications menu and `vectormagik` and
  `vectormagik-cli` on the command line; `sudo apt remove vectormagik` takes it away.
  The portable archive is still there.
- Damaged or deliberately odd files can no longer close VectorMagik or keep it busy
  for good. An EPS or AI file whose error handler fails as it handles, whose colour
  functions are nested many levels deep, or whose preview claims billions of pixels; an
  SVG whose pattern covers a vast area; a Photoshop layer said to be billions of pixels
  wide: each is now read, or refused in plain words, at once.
- Illustrator files saved without their procedure set keep their RGB fill colours,
  which came out black, and a rectangle a PostScript file fills with a pattern keeps
  the pattern.
- An SVG shape filled with a dither pattern is laid out as tiles only when it is a
  rectangle: a triangle filled with one was filled out to its whole box.
- Settings and the license key are saved through a file beside them, so a computer that
  loses power, or a USB stick pulled, during a save keeps them; a save that fails is
  tried again.
- An update that cannot replace one of VectorMagik's files (one a virus scanner is
  reading) leaves the installed copy as it was, where it left it half updated.
- The MCP tool never writes over an SVG named with a capital .SVG: its tracing goes
  beside it, as name-traced.svg.
- Several files dropped while VectorMagik is busy are all counted in the note that says
  so, not just the first.
- In the browser: a session that has used over 2 GB of memory no longer stops the app,
  and a slow connection that takes over 30 seconds to bring the app no longer ends on a
  blank page. On the website, a tap opens the menu (it closed again at once), and a
  license choice made in another tab, or with storage blocked, shows everywhere.

## 0.5.19 (October 1, 2026)

- Small, blurry pictures are cleaned up before they are traced. A soft JPEG logo or
  cartoon (enlarged, blurred, saved with its color at half resolution) is first restored
  by a small learned network, VectorMagik's own, that takes out the blur, the color
  bleeding at edges and the JPEG's 8 x 8 blocks, at the picture's own size; the tracing
  then follows the crisp picture. On a bird logo that came out with notches in its wing, a
  grey patch at its neck and a dark rim in its tail, all three are gone, and soft logos
  and cartoons trace closer to the clean pictures they were made from. It runs on artwork
  in color whose edges are soft; crisp pictures, lettering in one ink and photographs are
  left as they are. It is on by default (Conversion, More options, Clean up blurry
  pictures) and adds a fraction of a second in the desktop app, two to three seconds in a
  browser. The cleaned-up picture is a third picture to look at beside the original and
  the vector: Cleaned up in the picture's heading, or the C key (B and V show the other
  two).
- Enlarge: the cleanup can also make the picture two or four times larger, sharp, and
  trace that (Conversion, More options, Enlarge, under Clean up blurry pictures; off
  unless chosen). Tiny details such as small lettering come out crisper, but it takes
  about three (2x) or seven (4x) times as long, curves wave a little more and files grow;
  for most pictures the plain cleanup gives as good a drawing. Cleaned up shows the
  enlarged picture, and Save picture keeps it as a PNG for anyone who only wants the
  bigger, sharper picture.
- Reduce nodes: the Curves card has a slider that takes nodes away, with the count beside it.
  Up to its middle the look stays the same; further right, corners and circles round off
  too, and at the far end every shape is a blob. Where three colors meet stays put, so
  colors never part; a many-colored picture keeps its shape longest, lettering goes first.
- The edges of a JPEG that was sharpened for the web trace as smooth lines. Such sharpening
  leaves a thin dark rim along one side of every edge and a light halo on the other, and
  they came out as small bumps, spikes, slivers and steps along a logo's edges; the
  cleanup now takes them out first.
- Gradient logos come out as gradients. Bands of color that trace one smooth ramp (a
  logo's orange-to-pink feather, say) are drawn as one shape filled with a real gradient
  taken from the picture, where that matches the picture at least as well as the bands.
  They showed as patchy bands with wandering borders before. It is on by default (Curves,
  Gradient fills). SVG, PDF, Illustrator and EPS keep the gradients; DXF and EMF draw each
  in its middle color. Each gradient runs to the ends of its shape, so where two meet the
  seam is softer. And the bands are joined before the shape's outline is traced, so it is
  one clean outline: no more notches in the edge where two bands met it, and files a fifth
  to a half smaller.
- Where two colors meet an outline, they now meet it exactly: zoomed in, the background no
  longer shows through as a light hairline along the last pixel of the border between them,
  and no sliver of color pokes past the outline as a sharp little tick (also where a shape
  narrows to a thin point).
- A cartoon or line drawing with photographs in it is traced as artwork: Auto called it a
  photograph and its ink lines came out as strings of grey blots. Such a picture takes
  longer to convert (about 20 seconds in the desktop app for a 1334 x 616 frame, about a
  minute in a browser).
- Artwork converts faster in the desktop app, which now shares the work between all of the
  computer's cores: typically two to three times, up to four (that frame took about 80
  seconds before). The result is exactly the same, to the byte.
- In the browser, the tracing shares its heaviest work between the computer's cores too
  (Chrome, Edge and Firefox; Safari keeps to one): a quarter to a third faster on a logo,
  about twice as fast on a detailed cartoon. The result is exactly the same, to the byte.
- A long conversion says so as it starts: the picture reads, for example, "A detailed
  picture: this can take about a minute." In a browser it adds that the desktop app is
  faster (several times, where the browser keeps to one core).
- Black-and-white photographs, and a portrait or other photograph on a plain background,
  are traced as photographs: they were traced as artwork, much slower and posterized.
- The color list opens at once and scrolls normally with thousands of colors, and it takes
  a number: type how many colors to keep next to "Reduce to" and the picture converts
  again with that many.
- In the browser on a phone or tablet, pinch with two fingers to zoom the result, and move
  two fingers to pan. Pinching did nothing before.

## 0.5.18 (September 28, 2026)

- The drop box says what it takes: images, and PDF, Illustrator, EPS, SVG and Photoshop
  files, one or several at once ("Browse for files").
- A converted design file shows its name at the top of the window; the box there still
  read "Pick an image".
- The command-line program in each download is named vectormagik-cli now. An AI assistant
  set up to run it over MCP needs the new name in its setting (for example
  `claude mcp add vectormagik -- /path/to/vectormagik-cli --mcp`).
- The command line's statistics line (--stats) leaves out two fields that never changed,
  "backend" and "original_code".

## 0.5.17 (September 28, 2026)

- Faster, with every drawing exactly as before. In the browser, squaring the corners of an
  enlarged or blurry picture takes a third to under half the time it did (56% less on
  enlarged lettering, 70% less on an enlarged logo), a logo converts nearly twice as fast and
  a photograph 20 to 27% sooner. Editing is quicker too: moving, deleting or rounding a node
  no longer works out the straight lines and circles again, so a node settles 4 to 7 times
  sooner on a logo. In the app, a conversion takes 12 to 25% less time.
- Pick the page of a PDF or Illustrator file with several pages: the question about a
  vector file has a page picker. Only the first page could be opened before.
- Save an SVG at 0 to 3 decimals, or as the smallest file that draws the same, and copy
  the SVG code straight to the clipboard from the Save popup. A PNG saves on white or
  clear.
- Convert a whole batch: drop or open several files at once and they convert together with
  the current settings, pictures traced and vector files kept as they are. The app saves
  them into a folder you pick; the browser downloads one zip.
- Vector files keep how they look when converted as they are: a PDF, Illustrator or EPS
  file keeps its text (as outlines, from the fonts it carries), pictures, gradients,
  clipping and blend modes, and an SVG its text, gradients, clip paths, masks and
  pictures. They used to come through as flat shapes only, with text and pictures left
  out and gradients in one colour. Saved as PDF, AI or EPS they keep all of it too.
- A Photoshop file converted as it is keeps every visible layer: shapes stay vectors in
  their colours, gradients, patterns and strokes; photos, text and smart objects stay as
  their pixels, through their masks and clipping. Only its shape layers came through
  before.
- The command line: --page picks a PDF's page, --svg-decimals, --svg-smallest and
  --png-background save as the Save popup does.

## 0.5.16 (September 28, 2026)

- In the browser, a drawing no longer changes a moment after it appears: a sharp picture's
  corners were squared a fraction of a second after its drawing showed. It shows once now,
  finished; only an enlarged or blurry picture, whose corners take seconds, shows first and
  says it is squaring corners, with its nodes waiting until it is done.
- Convert shows that it is working: the vector dims under a turning spinner and
  "Converting...", the Convert button reads "Converting..." until the result is there, and
  the pointer shows progress. In the browser the page sat still with no sign of work until
  the result appeared. In the app the time and a Cancel button sit under the spinner.
- The settings panel shows only what you need: each feature shows its switch, and what an
  automatic setting picked, the amounts, sliders, colors and node counts sit under More
  options until you open it. How to edit nodes is the switch's tooltip, and the Sticker card
  offers Cut out background only when the picture's edge needs it.
- A settings card lights up edge to edge under the pointer, in its own shape: a folded card
  all over, an open card across its top with room below it, and all of that lit area folds
  it. It was a small pill floating inside the card, with a gap all around and a "Click to
  show" tip, which is gone.
- Deleting or restoring a shape is several times quicker, most of all in the browser, the
  first time after Convert too: it no longer redoes the corner step for the whole drawing (a
  logo's delete 0.4 s to 0.07 s on a desktop, seconds in a busy browser tab), and every other
  outline stays as it was.
- The Convert button has room around "Converting..." and its spinner, which sat close to its
  edges on the website.
- More room at the window's sides: the toolbar, the settings, the pictures and the status bar
  sit 20 pixels from the edges instead of 12 (12 still on a phone). In the narrowest window
  the logo steps aside so the toolbar's buttons never overlap.

## 0.5.15 (September 28, 2026)

- Slight dips along a straight-looking edge stay: the step that makes edges truly straight
  could flatten a small dip in a small icon's edge (the top of a lips icon at 48 pixels),
  drawing it almost a pixel off. It checks the picture's pixels first now and keeps the dip.
- Small round ends stay round: in a sharp picture, a short stroke with rounded ends (an
  accent over a letter at 48 pixels) could be redrawn as a rectangle with square corners.
  It keeps the round ends now.

## 0.5.14 (September 27, 2026)

- Tiny dots stay: at medium quality, which the app picks for pictures 48 to 160 pixels
  across, a dot or a hole a pixel or two wide could vanish, drawn as an outline with no
  area. It stays now, and photographs come out a little smoother and smaller.
- A corner the picture cuts or rounds stays that way: the step that redraws an outline as
  a true shape could turn a rectangle with one corner cut off or rounded into a plain
  rectangle, squaring that corner. It keeps such a corner now, and draws a rectangle whose
  corners differ with each corner as the picture shows it.
- Busy enlarged pictures lose their grey blur: an enlarged icon with thin strokes close
  together could be mistaken for a sharp picture, so the blur between its shapes was drawn
  as grey bands. It is recognized now and sharpened like any other enlarged picture.
- Points and slots stay sharp at medium quality, which the app picks for pictures 48 to
  160 pixels across: its smoothing rounded off narrow points and V-shaped slots and merged
  small details. Sharp pictures there now keep them.
- Thin gaps and lines in enlarged pictures come back crisp: in a black-and-white (or any
  two-colour) picture that was enlarged or blurred, a gap or a line narrower than the blur
  used to come out as a grey band wider than itself, and nearby shapes merged into grey
  patches. The app now works out the sharp picture whose blur it is, so such gaps come back
  white and such lines come back as thin solid strokes.
- Tiny holes and slivers stay in small pictures: in a sharp two-colour picture, a hole two
  pixels wide or a thin sliver between two shapes could be merged away, and small details
  could come out as a grey patch. They are drawn back from the pixels now.
- A long curved edge between two squared corners stays in place: when the square-corner
  step squared both ends of one long curved edge (the lower lip of an enlarged lips icon),
  each end was fitted as if the other had not moved, and together they bowed the edge
  about a pixel past the picture's. It keeps to the picture now.

## 0.5.13 (September 27, 2026)

- Corners come back inside small lettering that was enlarged: the tracing draws the
  inside of such a letter as a long chain of short pieces, and the square-corner step
  used to skip chains that long, so the cut end of an enlarged "a" stayed rounded. It now
  finds the corners inside them, and a round shape (a scalloped edge, a round shoulder)
  stays round.
- Corners that are alike come out alike: on a blurred icon with two mirror-image inner
  corners, one could come out square and the other round. Both come out square now.

## 0.5.12 (September 27, 2026)

- In a browser tab the drawing shows right away: the tab used to stay blank while it
  squared up corners (about 11 seconds for an enlarged line of lettering); it now shows
  the drawing first and squares the corners just after, saying so meanwhile. The
  finished drawing is the same.
- Moving a node, straightening, the Shapes card and the sticker no longer redo the corner
  step, in the app and in the browser.

## 0.5.11 (September 27, 2026)

- Sharp points stay sharp: where a crisp picture has a thin sharp point, the tracing
  could round it off into a small cap and the corner step then pushed the cap into a
  bulge past the point (on a GitHub logo, one of the two alike points at the neck came
  out as a hook). Both come out as corners where the picture has them: the corner step
  no longer moves the outline where it cannot see the picture, and the square-corner
  step now works on crisp pictures as well as enlarged ones.

## 0.5.10 (September 27, 2026)

- Square corners stay square in a soft or enlarged picture: where the blur had rounded a
  corner off, the app finds the corners the pixels show under their blur and draws them
  sharp, so an enlarged M's stem has a flat top and square corners instead of a dome, and
  the narrow V between two strokes is one clean line to its tip instead of a small white
  step. A shape the picture has round stays round, and a crisp picture traces as before.
- The version in the browser draws a soft picture exactly as the app does (0.5.9 drew two
  of its five soft test pictures slightly differently).

## 0.5.9 (September 27, 2026)

- No grey rim around shapes in a soft or enlarged picture: the app measures how blurred
  the picture's edges are and, past an ordinary screenshot's, sharpens them back to one
  pixel before tracing, so a dark logo on white comes out dark on white, not with a grey
  band round every shape and grey filling its narrow gaps. A crisp picture traces exactly
  as before.

## 0.5.8 (September 27, 2026)

- No thin spikes where a soft picture has a rounded corner or a gentle curve: the corner
  step no longer draws a curve that runs back over itself or curls into a spike beside the
  corner (0.5.7 drew such a thorn on 20 of 900 test icons).

## 0.5.7 (September 27, 2026)

- Corners the tracing rounded off are put back where the picture has them: where a
  GitHub logo's ear meets its head, the outline no longer dips before it climbs the ear.

## 0.5.6 (September 26, 2026)

- A hover tip over the picture no longer draws two thin streaks off its lower corners: tips
  get a smaller shadow, one they are tall enough to carry.
- A node's menu says what its delete does: Delete, keep the shape.

## 0.5.5 (September 26, 2026)

- Try a sample opens a small, visibly blocky picture (the SVG logo at 96 pixels), so the
  original and the vector look different at a glance.
- The Save popup says what PDF and EPS are for.
- `vectormagik-preview --scale 2` draws the same window at twice the pixels.

## 0.5.4 (September 26, 2026)

- A small picture comes up a whole number of times bigger, to about half the space (two or
  three times on a big screen), instead of at its own size in the middle.
- 1x, 2x and 3x beside Fit for a small picture, and the 2 and 3 keys.
- The logo, window icon and Mac icon in the app's blue and greys.

## 0.5.3 (September 26, 2026)

- A picture is shown at most at its own size: a small one is no longer blown up to fill
  the window.
- The picture cards are sized to the picture, grow out of the welcome card when it opens
  and fold back into it when it closes.
- In the browser, the drop zone lights up while a file is dragged over it (it lit for one
  frame).
- The browser version's loading screen and menu in the app's own colours, not the site's
  teal.
- No scroll bars around a picture that fits its card (a hair of one showed under the
  pointer).
- Hold: the original stays for as long as its button is held (it let go after a moment),
  and the Original and Vector buttons no longer shift when pressed.
- In the browser, a file dropped outside the drop zone does nothing instead of replacing
  the app, and the Save panel's file card shows a pointing hand, not a grab.

## 0.5.1 (September 26, 2026)

- Before a picture: one compact welcome card (drop, click, Browse for an image or Try a
  sample) instead of two full-height cards; the toolbar says Pick an image and hides what
  has nothing to act on.
- Controls answer: the picture box lights up and dips when clicked; card headings and More
  options (now a disclosure row) highlight under the pointer; switches ease their colour;
  the empty Vector card offers Convert and shows a conversion's progress.
- Rows slide in and out instead of popping: Auto settings off, the photo and background
  options, the Shapes card's tools, DXF curves, the licence key and the phone's settings
  sheet.
- Convert is lit while there is something to convert, then Save; a Save or Download button
  in the Save panel; Undo and Redo buttons.
- Plainer words: Artwork, Pixel art, Photo; Amount; "Click to hide"; one-line tooltips; the
  version in the settings' footer and in Appearance.

## 0.5.0 (September 26, 2026)

- For AI assistants: `vectormagik-cli --mcp` is an MCP server, so Claude, Cursor and
  other assistants can trace pictures on your computer: vectorize (the app's Auto settings
  unless asked otherwise, with a picture of the result), inspect (what a file is and what
  Auto would choose) and view (any picture or vector file as an image).
- The engine alone: a download per system with just the command-line program, for an
  assistant or a script that does not need the window.

## 0.4.6 (September 26, 2026)

- Try a sample: the empty window opens and converts a sample logo in one click.
- Works on a phone: in a narrow window the settings open as a sheet from a gear in the
  toolbar, and Convert shrinks to its icon.
- Curve nodes stay hidden until you turn them on, and the app remembers. The license
  question's free choice is the prominent one. The Save panel shows format and size; the
  layering options sit under More options. The Advanced card says Off until used.
- Hint text is brighter in both themes; Keyboard shortcuts opens with a click.
- In the browser: Shift+Tab leaves the app, a browser without WebGL2 says so instead of
  showing a blank page, and the page's light or dark follows the app's choice and the
  device's.
- Rounding many corners on a large picture no longer holds hundreds of megabytes.

## 0.4.5 (September 25, 2026)

- One look: Glass, with the cards a little lighter than a flat near-black in the dark
  (no light or gradient behind them) and frosted white in the light. Appearance chooses
  light, dark or the system's, in the browser too, where the page follows the app's
  choice. On the website's app page the menu dropped the License badge and the theme
  switch, and Download sits at its far right.

## 0.4.4 (September 25, 2026)

- A calmer window. The toolbar shows the picture's name as its title beside Open, Convert,
  Save and Close (the typed path field and the window-snapshot button are gone; the
  snapshot keeps its shortcut). The sidebar opens with Conversion and Curves only, the
  other cards fold to one line, and the switches most pictures never need sit under More
  options; no switch carries an explanation line any more (hover for it). The footer
  dropped the segments chip, the zoom slider and 1:1 (click the zoom figure for 1:1).
- Studio is the default look and Classic is gone (a saved Classic opens as Studio).
  Glass is plain grey glass, without the purple and blue light behind it, and the cards'
  shadows are no longer cut off at the sidebar's edges and under the header.
- In the browser, the site's menu folds up out of the app's way: point at the window's
  top edge (or tap the handle there) to bring it down.

## 0.4.3 (September 25, 2026)

- Every rounded corner gets two nodes. On a large rounded square one corner could come
  out with three, because the tracer stopped the straight edge a little before the
  corner's curve began and joined them with a short extra piece; that piece now goes into
  the edge and the curve beside it, so the corner is one curve. Every other sample of the
  quality check draws exactly as before.
- Delete node keeps the shape: the two curves meeting at the node become one curve fitted
  to the outline they drew. The plain delete that kept the old handles, which bent a
  rounded corner, is gone, and with it the second menu entry its tooltip used to hide.

## 0.4.2 (September 25, 2026)

- VectorMagik runs on Mac and Linux. A universal Mac app for Apple Silicon and Intel
  (macOS 11 or newer, not notarized yet: right-click it and choose Open the first time)
  and a Linux build for X11 and Wayland (Ubuntu 22.04, Debian 12 or newer), each with the
  command line beside it. Their Open and Save dialogs are the system's (AppleScript's on
  a Mac, zenity's or kdialog's on Linux); dragging a result out of the window stays
  Windows-only for now.
- Icons that drew as empty boxes now draw: the Advanced settings card's icon everywhere,
  and the cards' fold arrows and the arrow in texts in the browser.
- Small print keeps its ink along the line: a line of pale text on a dark background
  no longer comes out with some letters white and others lilac, and letters the tracer
  had run together are drawn apart from their pixels, in the line's colour.
- Pixel-edged artwork is traced from its pixels: a screenshot's text, an aliased logo or
  an icon, drawn without anti-aliasing in exact colours, keeps its letters and lines
  instead of being smoothed like a photograph. Small pixel-edged text is much closer to
  the true letters (at a 10 px cap the & keeps its loop and "tt" no longer reads "(t"),
  1 px diagonals stay whole and straight, and a straight side is one line. Such a picture
  skips true lines, Auto straighten and Auto's stronger simplify, which bent what the
  tracer drew.
- Dithered pixel art saves small: an area whose pixels repeat a small pattern (a checker,
  an ordered dither) is written as one shape filled with that pattern in SVG, PDF, AI and
  EPS, instead of a square per pixel (a 96 px checker: 207 KB of SVG before). The picture
  is the same pixel for pixel, and the app opens its own saved files back as the squares.
- DXF and EMF save dithered areas small too. A DXF draws the repeating pattern once and
  places it as an AutoCAD array (the dither sample: 1 MB of DXF down to 45 KB, the same
  outlines once exploded); an EMF writes the area's squares as one polygon record, about a
  third of the size, the same pixels in Windows.
- Small lettering (a cap height around 10 px) is drawn from its pixels: letters come out
  as letters instead of wedges, an i keeps its dot, and the curves are as smooth as the
  engine's own, at about 17% more bytes for such pictures.
- Pale small print on dark backgrounds keeps its colour: lilac and mint text no longer come
  out white and grey, and yellow and pink are no longer dulled; slightly bolder small print
  (13 and 14 px) is drawn from its pixels too.
- Pixel art keeps its single pixels on the picture's edge. A dot touching the border (a
  dither's outer row, a sprite's last pixel) was dropped; it now comes back like any other.

## 0.4.1 (September 24, 2026)

- DXF files open in Adobe Illustrator and other AutoCAD-based readers: the "lines" modes no
  longer carry a color code their DXF version lacks, and the "spline curves" mode gives
  every layer the plot style AutoCAD expects. The "lines" modes pick colors from AutoCAD's
  own palette.
- Shapes grouped by color stay grouped when a PDF or AI file is opened in Illustrator.
- Not sure yet? The first-run question offers commercial use free for 24 hours, no key and
  no payment; afterwards the app asks once more.

## 0.4.0 (September 24, 2026)

- Photoshop PSD and PSB open and are traced like any picture, as TIFF and TGA do. SVG, PDF,
  Illustrator AI and EPS files are read as vector artwork: trace them from pixels or convert
  them as they are, with what was left out (text, images) named.
- Export to SVG, PDF, EPS, AI, DXF, EMF and PNG; shapes
  stacked, cut out, or cut out and grouped by color; stroke shape boundaries; DXF as spline
  curves or as lines.
- Two previews of a new design, chosen from the Appearance button: Glass (floating
  translucent panes over soft color, after Apple's Liquid Glass) and Studio (a gray
  sidebar and toolbar in system blue). Classic stays the default.
- Light or dark in every look, or Windows' own setting; the browser version follows the
  site's light and dark switch.
- Portable: the C runtime is linked in, and the window keeps its settings beside itself
  when its folder takes files. Both programs are signed by LUNARWERX LLC.
- Commercial licenses, US$9 a month per seat: the app asks once whether it is for
  personal or commercial use, and a license key is checked once online, then offline.

## 0.3.0 (September 24, 2026)

- The browser version is the Windows app itself, compiled to WebAssembly and drawn on a
  canvas, with the same tracing, node editing, shapes, stickers, undo and saving.
- Simplify, set by hand, smooths the small kinks it keeps (a bend under 20 degrees, within
  the tolerance); Auto's tolerance draws exactly as before.
- Delete a node from its right-click menu, plainly (its two curves joined, keeping their
  outer handles) or keeping the shape (one curve refitted to the outline they drew).
- Node markers are hollow, so the edge a node sits on shows through them.
- The zoomed vector is drawn in the display's own pixels, sharp on screens scaled to 150%
  or 200%; in the browser, a zoom or pan renders it once the view rests.

## 0.2.0 (September 23, 2026): first public release

- The tracing engine, written in Rust.
- Improved defaults, each measured: better tracing settings for artwork and photographs,
  true lines and circles, shapes drawn as circles, ellipses and rounded rectangles,
  straightening, Auto simplification, fills taken from the pixels, pixel art traced on its
  pixel edges.
- The desktop editor: Auto settings, overlay and side-by-side views with Hold to compare,
  curve nodes you can round, move and put back, shape selection (delete, merge), color
  limits and backgrounds, die-cut stickers, undo and redo, convert automatically, and
  saving as SVG, PDF or EPS at any size or by dragging the file out.
- A command line that runs the desktop's chain without a window.
