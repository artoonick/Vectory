# Third-party notices

Vectory bundles the following third-party software and data. Each keeps its own licence. The original copyright and licence notices are kept inside `index.html` and `eps.js` where the code is embedded.

| Component | Used for | Licence |
| --- | --- | --- |
| PDF.js (Mozilla Foundation) | Reading PDF files | Apache-2.0 |
| PDFKit (Devon Govett) | Writing PDF files | MIT |
| fontkit, restructure, unicode-trie, linebreak, dfa, png-js, brotli.js | Font and image handling inside PDFKit | MIT |
| pako (Vitaly Puzrin, Andrey Tupitsin), based on zlib (Jean-loup Gailly, Mark Adler) | Compression | MIT and zlib |
| crypto-js, including RIPEMD-160 (Cédric Mesnil) | PDF security handlers | MIT and BSD |
| buffer and ieee754 (Feross Aboukhadijeh), Node.js core modules (Joyent, Inc. and other Node contributors) | Runtime helpers inside PDFKit | MIT and BSD-3-Clause |
| tslib (Microsoft Corporation) | Runtime helpers | Apache-2.0 |
| Brotli decoder (Google Inc.) | Font decompression | Apache-2.0 |
| pdf-lib | PDF editing helpers | MIT |
| opentype.js | Reading font outlines | MIT |
| Standard 14 font metrics (Adobe Systems Incorporated) | Metrics of the standard PDF fonts | Adobe AFM notice, kept in the file |
| Paper.js (Jürg Lehni, Jonathan Puckey) | Path operations | MIT |
| Clipper (Angus Johnson) | Polygon clipping and offsetting | Boost Software License 1.0 |
| jsbn (Tom Wu) | Big number arithmetic used by Clipper | BSD-style, see notice in the file |
| three.js r170 and its loaders (three.js authors) | 3D engine | MIT |
| cannon-es (cannon.js, Stefan Hedman, and the cannon-es contributors) | 3D collisions | MIT |
| mp4-muxer | MP4 export | MIT |
| gifenc | GIF export | MIT |
| Liberation Sans Bold, outlines of the digits only (Google Corporation, Red Hat, Inc.) | Numbers on 3D charts | SIL Open Font License 1.1 |
| 100STYLE dataset (Ian Mason, Sebastian Starke, Taku Komura) | Source data for the built-in walk and run cycles | CC BY 4.0 |
| Ghostscript / GhostPDL (Artifex Software) in `eps.js` | EPS and PostScript import | AGPL-3.0 |

If you find a component that is missing from this list, please open an issue so it can be added.
