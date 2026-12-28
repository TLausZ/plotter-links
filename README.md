```
██████╗ ██╗      ██████╗ ████████╗████████╗███████╗██████╗   ██████████████▓▒░
██╔══██╗██║     ██╔═══██╗╚══██╔══╝╚══██╔══╝██╔════╝██╔══██╗  ███████████▓▒░
██████╔╝██║     ██║   ██║   ██║      ██║   █████╗  ██████╔╝  ████████▓▒░
██╔═══╝ ██║     ██║   ██║   ██║      ██║   ██╔══╝  ██╔══██╗  █████▓▒░
██║     ███████╗╚██████╔╝   ██║      ██║   ███████╗██║  ██║  ██▓▒░
╚═╝     ╚══════╝ ╚═════╝    ╚═╝      ╚═╝   ╚══════╝╚═╝  ╚═╝

  ╞════ a short(ish) list of plotter resources ════╡
```

# Plotter links

Software, code, machines and people for drawing with a pen plotter or a laser.
Kept short on purpose: every entry here is something I would open again.

**[Software and tools](#software-and-tools)**: [Preparing the file](#preparing-the-file) · [Image to plotter art](#image-to-plotter-art) · [Drivers and firmware](#drivers-and-firmware)<br>
**[Generative art and code](#generative-art-and-code)**: [Maps](#maps)<br>
**[Machines and materials](#machines-and-materials)**: [Ready made](#ready-made) · [Open source and self built](#open-source-and-self-built) · [Pens, paper and reference](#pens-paper-and-reference)<br>
**[Community and inspiration](#community-and-inspiration)**

## Start here

If you have never plotted anything, the shortest path runs through three of the
links below. Draw the artwork in [p5.js](https://p5js.org) and export it with
[p5.js-svg](https://github.com/zenozeng/p5.js-svg). Run the file through
[vpype](https://github.com/abey79/vpype) once, which sorts the paths, drops the
duplicates and scales the drawing to your paper. Then send it to the machine
with [saxi](https://github.com/alexrudd2/saxi) if you own an AxiDraw, or with
[juicy-gcode](https://github.com/domoszlai/juicy-gcode) and a GRBL sender if you
built your own. Everything else on this page is a detour worth taking later.

## Software and tools

### Preparing the file

<table>
<tr><td><a href="https://github.com/TLausZ/contour-drawing">contour-drawing</a> — my own tool, turns a photo into contour lines and writes plotter ready SVG, forked from <a href="https://github.com/krummrey/contour-drawing">krummrey</a>, by <a href="https://github.com/TLausZ">TLausZ</a></td><td width="300"><img src="https://raw.githubusercontent.com/TLausZ/contour-drawing/main/example/warhol.svg" width="300" alt="Andy Warhol portrait as a contour drawing"></td></tr>
<tr><td><a href="https://tlausz.github.io/image-lines/">image-lines</a> — my browser port of <a href="https://github.com/cfloutier/image_lines">cfloutier/image_lines</a>, samples parallel lines, circles or sine waves against pixel brightness and keeps only the segments above a threshold, exports SVG to paper size, <a href="https://github.com/TLausZ/image-lines">GitHub</a>, by <a href="https://github.com/TLausZ">TLausZ</a></td><td width="300"><img src="images/image-lines.webp" width="300" alt="Andy Warhol portrait drawn as interrupted diagonal lines"></td></tr>
<tr><td><a href="https://github.com/abey79/vpype">vpype</a> — CLI pipeline that cleans, sorts, scales and merges SVG before it goes to the machine, by <a href="https://github.com/abey79">Antoine Beyeler</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/abey79/vsketch">vsketch</a> — sketching framework on top of vpype, live reload and parameter sliders, by <a href="https://github.com/abey79">Antoine Beyeler</a></td><td width="300"></td></tr>
<tr><td><a href="https://inkscape.org">Inkscape</a> — the editor most plotter extensions plug into, <a href="https://gitlab.com/inkscape/inkscape">GitLab</a></td><td width="300"></td></tr>
<tr><td><a href="https://drawingbotv3.com/">DrawingBotV3</a> — turns photos into line drawings with dozens of pen and hatching styles, my favourite of the paid tools. Its author teaches it on <a href="https://www.youtube.com/@drawingbotv3">YouTube</a>: start with the <a href="https://www.youtube.com/playlist?list=PLDPNDW2dqMA0sAHhvuDRd27tcy28PWU8Z">beginner series</a>, then the <a href="https://www.youtube.com/playlist?list=PLDPNDW2dqMA2AiuVd0tzcL3Fd5FdHKqNj">feature spotlights</a>, by <a href="https://www.instagram.com/drawingbotv3/">Ollie Lansdell</a></td><td width="300"><img src="images/drawingbot.webp" width="300" alt="Dancer in a swirling dress drawn in coloured pen strokes"></td></tr>
<tr><td><a href="https://github.com/inconvergent/svgsort">svgsort</a> — reorders paths to cut down pen travel, by <a href="https://github.com/inconvergent">Anders Hoff</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/domoszlai/juicy-gcode">juicy-gcode</a> — SVG to G-code with proper curve fitting, for GRBL machines, by <a href="https://github.com/domoszlai">dlacko</a></td><td width="300"></td></tr>
<tr><td><a href="https://www.gcode.pro/">GTracker</a> — browser based G-code generator for images and vectors, no install, by Samuele Coppedè</td><td width="300"></td></tr>
<tr><td><a href="https://boxy-svg.com/">Boxy SVG</a> — lightweight SVG editor in the browser, quick fixes without opening Inkscape</td><td width="300"></td></tr>
<tr><td><a href="https://graphite.rs/">Graphite</a> — open source vector editor with a procedural node graph, still alpha but runs in the browser, <a href="https://github.com/GraphiteEditor/Graphite">GitHub</a>, by <a href="https://github.com/Keavon">Keavon Chambers</a> and contributors</td><td width="300"></td></tr>
<tr><td><a href="https://github.com/golanlevin/p5-single-line-font-resources">p5-single-line-font-resources</a> — <a href="https://github.com/golanlevin">Golan Levin</a>'s archive of single line fonts with p5.js code to render them, the way to put text on a plot</td><td width="300"></td></tr>
<tr><td><a href="https://github.com/davebollinger/SLF63">SLF63</a> — single line fonts for clean text at small sizes, from sans and serif to handwriting, stored as plain polylines in JSON with p5.js sample code, by <a href="https://github.com/davebollinger">David Bollinger</a></td><td width="300"><img src="https://raw.githubusercontent.com/davebollinger/SLF63/main/SLF63_example.png" width="300" alt="Specimen sheet of the SLF63 single line fonts with styles and sizes"></td></tr>
</table>

### Image to plotter art

<table>
<tr><td><a href="https://github.com/ehufsted/HalftonePAL">HalftonePAL</a> — halftones a photo into packed circles or dots and can join them into one line: Hilbert curve, greedy path, spanning tree, Voronoi or Delaunay, then optimizes the pen path, open source with a <a href="https://ehufsted.itch.io/HalftonePAL">download on itch.io</a>, by <a href="https://github.com/ehufsted">Esteban Hufstedler</a></td><td width="300"><img src="images/halftonepal.webp" width="300" alt="Rhino photo rendered as circle packing halftone"></td></tr>
<tr><td><a href="https://muffinman.io/vertigo/">Vertigo</a> — browser tool that turns an image into halftone dots, lines or waves and exports SVG, <a href="https://github.com/Stanko/vertigo">GitHub</a>, by <a href="https://github.com/Stanko">Stanko Tadić</a></td><td width="300"><img src="images/vertigo.webp" width="300" alt="HELLO lettering as a halftone of white dots in a black circle"></td></tr>
<tr><td><a href="https://grbl-plotter.de/plotterfun-color/">Plotterfun color</a> — browser tool that turns an image into spirals, squiggles or hatching, this fork splits colours into separate layers for multi pen plots, <a href="https://github.com/mitxela/plotterfun">original on GitHub</a>, by <a href="https://github.com/mitxela">mitxela</a>, colour fork by <a href="https://github.com/svenhb">Sven Hasemann</a></td><td width="300"><img src="images/plotterfun-color.webp" width="300" alt="Plotter model drawn as squiggle lines split into cyan, magenta, yellow and black"></td></tr>
<tr><td><a href="https://plotterlens.terrapen.xyz/">plotterLens</a> — point your phone camera at something and get plotter line art live, over 20 styles from waves and spirals to Voronoi, hatching and two pen duotone, saves SVG, <a href="https://terrapen.xyz/pages/plotterlens">project page</a> at Terrapen, <a href="https://github.com/warderoid-ctrl/plotterLens">GitHub</a>, by <a href="https://github.com/warderoid-ctrl">Edward Ward</a></td><td width="300"><img src="images/terralens.webp" width="300" alt="The same camera scene rendered in nine styles: waves, spiral, contour, flow, blobs, Voronoi, hatch, duotone and engrave"></td></tr>
<tr><td><a href="https://fbourke.github.io/engrave-drawing/">Engrave Drawing</a> — turns a photo into stipple and hatch line art, the hatching follows a flow field around the forms, runs in the browser and exports SVG, <a href="https://github.com/fbourke/engrave-drawing">GitHub</a>, also has a Python CLI, by <a href="https://github.com/fbourke">Forrest Bourke</a></td><td width="300"><img src="images/engrave-drawing.webp" width="300" alt="Migrant Mother photograph rendered as stipple and hatch engraving"></td></tr>
<!-- outdated 2026-12-28 <tr><td><a href="https://javier.xyz/pintr">PINTR</a> — free browser tool that draws a photo as one continuous scribbled line, exports SVG, by <a href="https://github.com/javierbyte">Javier Bórquez</a></td><td width="300"><img src="images/pintr.webp" width="300" alt="Portrait drawn as one dense scribbled line"></td></tr> -->
<!-- offline 2026-12-28 <tr><td><a href="https://tissagestudio.etienne.design/">Tissage Studio</a> — turns an image into diagonal line bands of varying weight, browser based with a sample gallery</td><td width="300"><img src="images/tissage-studio.webp" width="300" alt="Duckling photo next to its line band rendering"></td></tr> -->
<tr><td><a href="https://pixel-me.tokyo/">PixelMe</a> — free tool that reduces a photo to pixel art, a coarse grid to plot as filled or hatched cells, by <a href="https://x.com/sato_neet">SatoApps</a></td><td width="300"><img src="images/pixelme.webp" width="300" alt="Portrait reduced to coarse pixel art"></td></tr>
<tr><td><a href="https://ai-draw.tokyo/en/">AI Draw</a> — online photo to contour line art, downloads SVG</td><td width="300"><img src="images/ai-draw.webp" width="300" alt="Portrait drawn in tangled sketch lines"></td></tr>
<tr><td><a href="https://online.rapidresizer.com/tracer.php">RapidResizer</a> — free online tracer and <a href="https://online.rapidresizer.com/photograph-to-pattern.php">stencil maker</a>, no login, good enough for quick outlines, by Patrick Roberts</td><td width="300"></td></tr>
<tr><td><a href="https://github.com/shunyagatha/Vecline">Vecline</a> — open source raster to SVG tracer with centerline mode, bit-exact on flat artwork and measured against potrace and vtracer, also writes DXF and G-code, runs in the browser at <a href="https://vecline.xyz">vecline.xyz</a>, by <a href="https://github.com/shunyagatha">Vecline Studio</a></td><td width="300"><img src="images/vecline.webp" width="300" alt="Vecline banner with a before and after trace of its logo"></td></tr>
<tr><td><a href="https://www.luban3d.com/">LuBan</a> — paid software that slices 3D models into layered cut files and turns photos into line and halftone art, not the free Snapmaker Luban, by Lujie Chen and Larry Sass</td><td width="300"></td></tr>
</table>

### Drivers and firmware

<table>
<tr><td><a href="https://github.com/TLausZ/plotter-studio">Plotter Studio</a> — my own Inkscape extension with a local web UI that walks through connect, paper, pen, speed and plot, built for the UUNA TEK iDraw with AxiDraw and GRBL support, simulation mode without a device and control from an iPad, still alpha and untested on real hardware, see the <a href="https://tlausz.github.io/plotter-studio/MANUAL.html">manual</a>, by <a href="https://github.com/TLausZ">TLausZ</a></td><td width="300"><img src="images/plotter-studio.webp" width="300" alt="Plotter Studio web UI plotting the iDraw A3 test sheet in the simulator"></td></tr>
<tr><td><a href="https://github.com/alexrudd2/saxi">saxi</a> — fast AxiDraw driver with a browser UI, plans motion better than the stock software; this fork is the one still being maintained, by <a href="https://github.com/nornagon">Jeremy Rose</a>, fork by <a href="https://github.com/alexrudd2">alexrudd2</a></td><td width="300"></td></tr>
<tr><td><a href="https://axidraw.com/doc/cli_api/">AxiDraw CLI and Python API</a> — the official way to drive an AxiDraw from a script</td><td width="300"></td></tr>
<tr><td><a href="https://github.com/Klipper3d/klipper">Klipper</a> — firmware that moves the kinematics onto a host computer, worth it for a large or fast self built machine, by <a href="https://github.com/KevinOConnor">Kevin O'Connor</a> and contributors</td><td width="300"></td></tr>
<tr><td><a href="https://github.com/tatarize/meerk40t">MeerK40t</a> — open source control for K40 and other diode lasers, by <a href="https://github.com/tatarize">tatarize</a></td><td width="300"></td></tr>
<tr><td><a href="https://lightburnsoftware.com">LightBurn</a> — the paid standard for laser cutting and engraving, worth it if you burn often</td><td width="300"></td></tr>
<tr><td><a href="https://bernie.websolutis.com/">Bernie</a> — free laser engraving and cutting software for desktop, tablet, phone and browser, opens LightBurn projects, SVG, DXF and G-code, previews the job line by line and also drives pen plotters and vinyl cutters, closed source, by <a href="https://websolutis.com/">Web Solutis</a></td><td width="300"><img src="images/bernie.webp" width="300" alt="Bernie previewing a laser job for a workshop sign with logo, text and QR code"></td></tr>
<tr><td><a href="https://lasergrbl.com">LaserGRBL</a> — free GRBL sender for Windows, good starting point before buying LightBurn, <a href="https://github.com/arkypita/LaserGRBL">GitHub</a>, by <a href="https://github.com/arkypita">Diego Settimi</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/svenhb/GRBL-Plotter">GRBL-Plotter</a> — Windows sender for GRBL machines that imports SVG, DXF and HPGL directly and handles pen changes, by <a href="https://github.com/svenhb">Sven Hasemann</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/theworkisthework/terraForge">terraForge</a> — desktop app for FluidNC pen plotters such as the TerraPen, imports SVG and PDF, places it on the bed, writes optimised G-code per layer for pen changes and streams it over Wi-Fi or USB, by <a href="https://github.com/MarkJB">Mark Benson</a></td><td width="300"></td></tr>
<tr><td><a href="https://www.codelv.com/projects/inkcut/">Inkcut</a> — open source Inkscape extension that drives vinyl cutters and HPGL plotters directly, <a href="https://github.com/inkcut/inkcut">GitHub</a>, by <a href="https://github.com/frmdstryr">Jairus Martin</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/DalessandroJ/iDraw_GH">iDraw_GH</a> — Grasshopper component that streams G-code from Rhino straight to an iDraw or any GRBL plotter, by <a href="https://github.com/DalessandroJ">DalessandroJ</a></td><td width="300"></td></tr>
</table>

## Generative art and code

<table>
<tr><td><a href="https://tlausz.github.io/krbn-web/">krbn pencil render</a> — my web app around Krbn, loads an STL or OBJ, rotates it with a live point cloud and exports pencil-style SVG to paper size, <a href="https://github.com/TLausZ/krbn-web">GitHub</a>, by <a href="https://github.com/TLausZ">TLausZ</a></td><td width="300"><img src="https://raw.githubusercontent.com/TLausZ/krbn-web/main/screenshot.png" width="300" alt="Trefoil knot drawn as pencil strokes with hatching"></td></tr>
<tr><td><a href="https://tlausz.github.io/Playground/sliced-Portrait/">Sliced Portrait</a> — my own experiment: mirror an image, cut it into strips, turn and stack them, twice, until the face dissolves into a symmetric tile pattern, after the paper and scalpel work of tete.au.carre, exports raster at any size and SVG when the source is SVG, every cell a clipped reference to the original, <a href="https://github.com/TLausZ/Playground/tree/main/sliced-Portrait">GitHub</a>, by <a href="https://github.com/TLausZ">TLausZ</a></td><td width="300"><img src="images/sliced-portrait.webp" width="300" alt="Mirrored portrait next to its sliced and restacked tile pattern"></td></tr>
<tr><td><a href="https://atlas-toolkit.org/">Atlas Toolkit</a> — free desktop app for Windows, Linux and macOS that turns 3D models, photos and terrain into line drawings with hidden lines removed, also twists, melts or shatters the model first and cleans the SVG for the plotter, tools chain into visual workflows, <a href="https://github.com/atlas-toolkit-org/AtlasToolkit">GitHub</a>, by <a href="https://github.com/joaofgoncalves">João Gonçalves</a></td><td width="300"><img src="https://raw.githubusercontent.com/atlas-toolkit-org/AtlasToolkit/main/docs/images/readme/hero.webp" width="300" alt="Four plots in a row: a sketched bust, a twisted head in cross-hatching, a head peeled open like a plant and a hatched bridge"></td></tr>
<tr><td><a href="https://p5js.org">p5.js</a> — easiest path from an idea to an SVG you can plot, <a href="https://github.com/processing/p5.js">GitHub</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/zenozeng/p5.js-svg">p5.js-svg</a> — SVG renderer for p5.js, saves the sketch as paths instead of pixels, by <a href="https://github.com/zenozeng">Zeno Zeng</a></td><td width="300"></td></tr>
<tr><td><a href="https://processing.org">Processing</a> — the Java original, still the best for heavy sketches, <a href="https://github.com/processing/processing4">GitHub</a>, by Ben Fry and Casey Reas</td><td width="300"></td></tr>
<tr><td><a href="https://paperjs.org">Paper.js</a> — vector library with boolean operations, useful for hidden line removal, <a href="https://github.com/paperjs/paper.js">GitHub</a>, by Jürg Lehni and Jonathan Puckey</td><td width="300"></td></tr>
<tr><td><a href="https://turtletoy.net">Turtletoy</a> — turtle graphics in the browser, every sketch exports plotter ready SVG, by <a href="https://github.com/reindernijhoff">Reinder Nijhoff</a></td><td width="300"><img src="images/turtletoy.webp" width="300" alt="Perforated sphere shaded with flowing hatch lines"></td></tr>
<tr><td><a href="https://akademiksoft.github.io/imdekom/">ImDeKom</a> — free browser studio with a growing set of generators for cities, plants, landscapes and ornamental tiles, every result reproducible from its seed, optimizes the pen path and exports SVG with one layer per pen colour, <a href="https://github.com/akademiksoft/imdekom">GitHub</a>, by <a href="https://github.com/akademiksoft">Akademik Soft</a></td><td width="300"><img src="https://raw.githubusercontent.com/akademiksoft/imdekom/main/preview.png" width="300" alt="Three generated plots: a winter landscape, flowers on a tile pattern and a colourful hatched town"></td></tr>
<tr><td><a href="https://github.com/vpalos/Krbn">Krbn</a> — renders 3D scenes as pencil strokes, hidden lines and hatching solved analytically, by <a href="https://github.com/vpalos">Valeriu Paloş</a></td><td width="300"><img src="https://raw.githubusercontent.com/vpalos/Krbn/main/examples/gallery/16-gravity-well.svg" width="300" alt="A sphere resting in a gravity well, drawn in hatching"></td></tr>
<tr><td><a href="https://github.com/fogleman/ln">ln</a> — 3D scene renderer that outputs line art instead of pixels, by <a href="https://github.com/fogleman">Michael Fogleman</a></td><td width="300"><img src="images/ln.webp" width="300" alt="Spheres covered in concentric circles, rendered as line art with hidden lines removed"></td></tr>
<tr><td><a href="https://plotter.vision/">plotter.vision</a> — STL to SVG in the browser with hidden line removal, wireframes that look right on paper, <a href="https://github.com/osresearch/plotter-vision">GitHub</a>, by <a href="https://trmm.net/Plotter-Vision/">Trammell Hudson</a></td><td width="300"><img src="images/plotter-vision.webp" width="300" alt="Stanford bunny as a white triangle wireframe on black"></td></tr>
<tr><td><a href="https://docs.blender.org/manual/en/3.6/addons/render/render_freestyle_svg.html">Blender Freestyle SVG export</a> — the Freestyle SVG Exporter add-on writes Blender's non-photorealistic line rendering straight to SVG, contour lines and hidden line removal for any 3D scene, bundled with Blender up to 4.1</td><td width="300"><img src="images/blender-freestyle.webp" width="300" alt="Two Stanford bunnies sliced into horizontal contour lines"></td></tr>
<tr><td><a href="https://msurguy.github.io/streamline-loops/?preset=Cosine%20Weave&tr=0.004&lw=0.004&lc=%2331d4e2&bg=%239effb6&cm=blender%20path&pj=orthographic&os=3&ls=30">Streamline Loops</a> — <a href="https://github.com/msurguy">Maksim Surguy</a>'s browser tool that traces streamlines through formula-defined 3D vector fields and renders them as looping orbit animations, the flat meshline mode looks like a plot, exports MP4 or PNG frames but no SVG, <a href="https://github.com/msurguy/streamline-loops">GitHub</a></td><td width="300"><img src="images/streamline-loops.webp" width="300" alt="Sphere of wavy teal streamlines rotating on a mint background"></td></tr>
<tr><td><a href="https://manimgx.academa.ai/">ManimGX</a> — Manim compatible math and 3D animation engine on a Rust GPU core, renders MP4 but no SVG, <a href="https://github.com/academa-labs/manimgx">GitHub</a>, by Abdullah Geduk and Sina Atalay at Academa</td><td width="300"><img src="images/manimgx.webp" width="300" alt="Lorenz attractor traced in coloured lines on a dark background"></td></tr>
<tr><td><a href="https://github.com/cadin/generative-noodles">generative-noodles</a> — Processing sketch that grows tangled noodle shapes and saves them as plotter ready SVG, by <a href="https://github.com/cadin">Cadin Batrack</a></td><td width="300"><img src="https://raw.githubusercontent.com/cadin/generative-noodles/main/banner.png" width="300" alt="Tangled noodle shapes drawn with a plotter"></td></tr>
<tr><td><a href="https://github.com/cadin/plotter-postcard">plotter-postcard</a> — Processing sketch that lays out the back of a postcard with caption, message and address in a hand-lettered font, made for the #ptpx postcard exchange, saves one SVG per pen size, by <a href="https://github.com/cadin">Cadin Batrack</a></td><td width="300"><img src="https://raw.githubusercontent.com/cadin/plotter-postcard/main/Preview.gif" width="300" alt="Postcard back with caption, message and address in hand-lettered capitals"></td></tr>
<tr><td><a href="https://github.com/cadin/plotter-text">plotter-text</a> — single stroke text for Processing sketches, the class behind plotter-postcard, comes with fonts and an editor for positions and kerning of your own SVG letters, see the <a href="https://youtu.be/gfdROgQhm8M">video walkthrough</a>, by <a href="https://github.com/cadin">Cadin Batrack</a></td><td width="300"><img src="https://raw.githubusercontent.com/cadin/plotter-text/main/banner.jpg" width="300" alt="Pen plotter writing lines of hand-lettered capitals in black ink"></td></tr>
<tr><td><a href="https://unglitch.netlify.app/fishdraw/">fishdraw</a> — <a href="https://github.com/LingDong-">Lingdong Huang</a>'s procedurally generated fish, exports SVG, <a href="https://github.com/LingDong-/fishdraw">GitHub</a></td><td width="300"><img src="images/fishdraw.webp" width="300" alt="Generated striped fish drawn in black line art"></td></tr>
<tr><td><a href="https://github.com/LingDong-/shan-shui-inf">shan-shui-inf</a> — <a href="https://github.com/LingDong-">Lingdong Huang</a>'s endless Chinese landscape scrolls, exports SVG</td><td width="300"><img src="images/shan-shui-inf.webp" width="300" alt="Generated Chinese landscape with pines, rocks and distant mountains"></td></tr>
<tr><td><a href="https://swazara.github.io/truchet-web-generator/">Truchet Mosaic Generator</a> — Truchet tiles in the browser with swappable tile sets, exports SVG, <a href="https://github.com/swazara/truchet-web-generator">GitHub</a>, by <a href="https://github.com/swazara">Santiago Wilders Azara</a></td><td width="300"><img src="images/truchet.webp" width="300" alt="Truchet tile pattern of interlocking curves"></td></tr>
<tr><td><a href="https://www.bookofshapes.com/">Book of Shapes</a> — Nikolaj Sokolowski's collection of minimal generative patterns, each one tweakable in the browser and exported as SVG</td><td width="300"><img src="images/book-of-shapes.webp" width="300" alt="Flowing lines bending around four vortex points"></td></tr>
<tr><td><a href="https://geopatternlab.com/">GeoPatternLab</a> — over 50 browser tools for kaleidoscopes, mandalas, op art, tilings and Islamic geometry, the vector ones export SVG and every setting sits in the URL</td><td width="300"><img src="images/geopatternlab.webp" width="300" alt="Interlocking star and polygon pattern in gold lines"></td></tr>
<tr><td><a href="https://morphingtiling.wordpress.com/2010/12/24/hello-world/">Morphing Tilings</a> — free TrueType fonts where each uppercase letter is a Truchet or morphing tile, type a block of text and convert the outlines to paths</td><td width="300"></td></tr>
<tr><td><a href="https://www.atypography.com/">Atypography</a> — browser tool that bends type into generative line patterns, exports SVG, see the <a href="https://www.atypography.com/manual">manual</a></td><td width="300"></td></tr>
<tr><td><a href="https://constraint.systems/">Constraint Systems</a> — Grant Custer's experimental browser tools for drawing and text, several export SVG</td><td width="300"></td></tr>
<tr><td><a href="https://www.generativeartistry.com">Generative Artistry</a> — tutorials that rebuild classic plotter works step by step, <a href="https://github.com/tholman/generative-artistry">GitHub</a>, by <a href="https://github.com/tholman">Tim Holman</a></td><td width="300"></td></tr>
<tr><td><a href="https://observablehq.com/@mbostock">Mike Bostock on Observable</a> — the D3 author's notebooks, hundreds of live examples for Voronoi, contours, hexbins and force layouts, all runnable in the browser</td><td width="300"></td></tr>
<tr><td><a href="https://sighack.com">Sighack</a> — Manohar Vanga on fills, hatching and space filling curves, with code</td><td width="300"></td></tr>
<tr><td><a href="https://inconvergent.net/generative/">Inconvergent</a> — Anders Hoff's writings on the algorithms behind his plots</td><td width="300"></td></tr>
<tr><td><a href="https://thecodingtrain.com">The Coding Train</a> — video course for everything from noise fields to L-systems, by <a href="https://github.com/shiffman">Dan Shiffman</a></td><td width="300"></td></tr>
</table>

### Maps

<table>
<tr><td><a href="https://anvaka.github.io/city-roads/">city-roads</a> — draws every road of a city from OpenStreetMap and exports SVG, <a href="https://github.com/anvaka/city-roads">GitHub</a>, by <a href="https://github.com/anvaka">Andrei Kashcha</a></td><td width="300"><img src="images/city-roads-zurich.webp" width="300" alt="All roads of Zürich drawn as thin lines"></td></tr>
<tr><td><a href="https://anvaka.github.io/peak-map/">Peak map</a> — ridgeline drawing of the elevation of any region, exports SVG, <a href="https://github.com/anvaka/peak-map">GitHub</a>, by <a href="https://github.com/anvaka">Andrei Kashcha</a></td><td width="300"><img src="images/peak-map.webp" width="300" alt="Ridgeline drawing of a mountain range"></td></tr>
<tr><td><a href="https://qgis.org/">QGIS</a> — open source GIS, the heavy tool for contour lines and coastlines from real data, exports SVG, <a href="https://github.com/qgis/QGIS">GitHub</a></td><td width="300"></td></tr>
<tr><td><a href="https://boundlessmaps.com/">Boundless Maps</a> — paid vector maps of cities and regions, delivered as SVG ready to plot</td><td width="300"></td></tr>
</table>

## Machines and materials

### Ready made

<table>
<tr><td><a href="https://axidraw.com">AxiDraw</a> — the reference pen plotter, holds almost any pen</td><td width="300"></td></tr>
<tr><td><a href="https://bantamtools.com/products/bantam-tools-nextdraw">NextDraw</a> — successor built by Bantam Tools, faster and quieter</td><td width="300"></td></tr>
<tr><td><a href="https://www.uunatek.com">UUNA TEK iDraw</a> — the cheaper AxiDraw style machine, same working principle</td><td width="300"></td></tr>
<tr><td><a href="https://www.line-us.com">Line-us</a> — small robot arm, cheap way to find out whether plotting is for you</td><td width="300"></td></tr>
<tr><td><a href="https://www.silhouetteamerica.com">Silhouette</a> — cutting machines that take a pen holder, a common way in for people who already own one</td><td width="300"></td></tr>
</table>

### Open source and self built

<table>
<tr><td><a href="https://www.brachiograph.art">BrachioGraph</a> — two servos and a clothes peg, the cheapest machine that draws, <a href="https://github.com/evildmp/BrachioGraph">GitHub</a>, by <a href="https://github.com/evildmp">Daniele Procida</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/MarginallyClever/Makelangelo-software">Makelangelo</a> — wall hanging polargraph, software and firmware are open, the Java app prepares art for other plotters too and has a node editor for generative drawings, kits are sold by <a href="https://www.marginallyclever.com">Marginally Clever</a>, by <a href="https://github.com/i-make-robots">Dan Royer</a></td><td width="300"><img src="https://raw.githubusercontent.com/MarginallyClever/Makelangelo-software/master/screenshot.jpg" width="300" alt="Node editor in Makelangelo turning a portrait photo into a pattern of lines with varying weight"></td></tr>
<tr><td><a href="https://github.com/euphy/polargraph">Polargraph</a> — long running hanging plotter project, firmware plus the controller software, by <a href="https://github.com/euphy">Sandy Noble</a></td><td width="300"></td></tr>
<tr><td><a href="https://github.com/evil-mad/EggBot">EggBot</a> — for drawing on eggs, bulbs and other spherical objects, by <a href="https://github.com/evil-mad">Evil Mad Scientist</a></td><td width="300"></td></tr>
<!-- offline 2026-12-28 <tr><td><a href="https://openbuilds.com/builds/openbuilds-acro-system.5416/">OpenBuilds ACRO</a> — extrusion gantry sold as a kit, the usual base for a large self built plotter</td><td width="300"></td></tr> -->
<tr><td><a href="https://github.com/evil-mad/axidraw">AxiDraw sources</a> — the control software of a commercial machine, published openly and useful to read, by <a href="https://github.com/evil-mad">Evil Mad Scientist</a></td><td width="300"></td></tr>
</table>

### Pens, paper and reference

<table>
<tr><td><a href="https://piterpasma.nl/articles/line-test">Line test</a> — Piter Pasma's SVG that fans lines apart from 0 to 5 mm, plot it once per pen and read off the real line width for your stroke-width settings</td><td width="300"></td></tr>
<tr><td><a href="https://laserpilot.github.io/Pen-Plotter-Calibration/">Pen Plotter Calibration</a> — browser tool that builds per pen test sheets for spacing, hatching and stippling, plus an analyzer that flags and nudges apart lines in your SVG that sit too close, <a href="https://github.com/laserpilot/Pen-Plotter-Calibration">GitHub</a>, by <a href="https://github.com/laserpilot">Blair Neal</a></td><td width="300"></td></tr>
<tr><td><a href="https://wiki.evilmadscientist.com/AxiDraw">AxiDraw wiki</a> — manuals, pen holder mods, troubleshooting</td><td width="300"></td></tr>
<tr><td><a href="https://shop.evilmadscientist.com/productsmenu/968">Evil Mad Scientist pen shop</a> — pens tested to work in a plotter</td><td width="300"></td></tr>
<tr><td><a href="https://www.youtube.com/@SarahRenaeClark">Sarah Renae Clark</a> — YouTube channel with side by side pen tests, colour swatches and paper comparisons for fineliners, markers and gel pens</td><td width="300"></td></tr>
<tr><td><a href="https://www.hpmuseum.net">HP Computer Museum</a> — documentation for vintage HP pen plotters still in use</td><td width="300"></td></tr>
</table>

## Community and inspiration

<table>
<tr><td><a href="https://github.com/beardicus/awesome-plotters">awesome-plotters</a> — the big list, go there when this one is too short, by <a href="https://github.com/beardicus">Brian Boucheron</a></td><td width="300"></td></tr>
<tr><td><a href="https://drawingbots.net">DrawingBots</a> — hub with software comparisons and an active Discord, see the <a href="https://drawingbots.com/knowledge/tools/">tools page</a> and the <a href="https://drawingbots.com/algorithms/">algorithms overview</a>, by <a href="https://github.com/msurguy">Maksim Surguy</a></td><td width="300"></td></tr>
<tr><td><a href="https://www.reddit.com/r/PlotterArt/">r/PlotterArt</a> — daily plots, and a <a href="https://www.reddit.com/r/PlotterArt/wiki/index">wiki</a> with pen and paper recommendations</td><td width="300"></td></tr>
<tr><td><a href="https://www.reddit.com/r/plotters/">r/plotters</a> — the hardware side, repairs and vintage machines</td><td width="300"></td></tr>
<tr><td><a href="https://www.reddit.com/r/proceduralgeneration/">r/proceduralgeneration</a> — algorithms first, plenty of it ends up on paper</td><td width="300"></td></tr>
<tr><td><a href="https://www.generativehut.com">Generative Hut</a> — interviews and tutorials from plotter artists</td><td width="300"></td></tr>
<tr><td><a href="https://genuary.art">Genuary</a> — one generative prompt a day every January</td><td width="300"></td></tr>
<tr><td><a href="https://www.tylerxhobbs.com/words">Tyler Hobbs</a> — essays on generative work, start with <a href="https://tylerxhobbs.com/essays/2020/flow-fields">flow fields</a></td><td width="300"></td></tr>
<tr><td><a href="https://www.amygoodchild.com/blog">Amy Goodchild</a> — clear write-ups of her own plotter projects</td><td width="300"></td></tr>
<tr><td><a href="https://www.eyesofpanda.com/project/painting_with_plotters/">Painting With Plotters</a> — Licia He on plotting with brushes and watercolour instead of pens, including the rig for dipping and rinsing</td><td width="300"></td></tr>
<tr><td><a href="https://scenery.io/">Scenery</a> — community site for Cavalry, the motion design app whose procedural scenes export as SVG, hundreds of downloadable scene files to pick apart</td><td width="300"></td></tr>
<tr><td><a href="https://scenery.io/@mariodemeyer/">Mario De Meyer on Scenery</a> — parametric plotter sketches you can tweak in the browser and export as SVG</td><td width="300"></td></tr>
<!-- offline 2026-12-28 <tr><td><a href="https://plotterfiles.com/artwork">PlotterFiles</a> — free SVG files made for plotters, handy for testing a new machine or pen</td><td width="300"><img src="images/plotterfiles.webp" width="300" alt="Wigeon duck filled with meandering lines"></td></tr> -->
<tr><td><a href="https://qc20.github.io/Emergent-Loops/">Emergent Loops</a> — layered noise in polar and cartesian coordinates, looping striations rendered live in WebGL, <a href="https://github.com/QC20/Emergent-Loops">GitHub</a>, by <a href="https://github.com/QC20">QC20</a></td><td width="300"><img src="images/emergent-loops.webp" width="300" alt="Animated black and white striations swirling around a centre"></td></tr>
<tr><td><a href="https://openprocessing.org/discover/#/generativeart">OpenProcessing, Generative Art</a> — curated p5.js sketches that run in the browser, every one with its code open to fork</td><td width="300"><img src="images/openprocessing.webp" width="300" alt="Four featured sketches: a warped greyscale grid, coloured circles, gradient blobs on black and a dense black and white doodle"></td></tr>
<tr><td><a href="https://www.instagram.com/explore/tags/plottertwitter/">#plottertwitter</a> — the tag survived the move off Twitter</td><td width="300"></td></tr>
</table>

## Contributing

Open an issue or a pull request. One line per link, say what it is good for.

## License

[CC0](LICENSE). Do whatever you want with this list.
