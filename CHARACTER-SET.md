# The character set -- everything the lens is known to draw

**GENERATED from `server/src/state/codepoints.ts`**, the source of truth. If the two disagree
the code is right and this file is stale. Regenerate with:

```bash
node scripts/make-character-doc.mjs
```

**21756 characters, 2694 of them seen on real hardware.** Anything not on this page is
STRIPPED by the sanitiser, with a `sanitise.hit` line naming it -- so a mistake in your
direction is noisy, not silent. A `†` marks an entry that rests on a documentation table and
has never been observed.

---

## 0. What the evidence is

**An unsupported glyph renders as NOTHING** -- no box, no question mark, no gap you would notice
(`research/00` :286, :403). A sentence simply loses a word. That asymmetry decides everything
here: a character wrongly excluded costs a log line and a five-minute fix, one wrongly included costs
a silent blank on someone's face with nothing anywhere to tell you.

**E-12 ran on hardware, 2026-08-17.** 226 candidates went on a real G2 and were read off the lens:
**199 drew, 27 came back blank.** That is the first evidence in this project that is not a table, and
where it disagreed with a document the document lost -- in both directions.

| the claim | its source | what the device did |
|---|---|---|
| `▒` does not render | `research/08` :898, first-hand | **it renders** -- it had been removed that morning on this line |
| `▄` does not render | same line | **it renders** |
| `░ ▓ ▀ ▐`, double-box corners | same line | correctly absent; that line was right 7 times in 9 |
| rounded corners, stars, six triangles | official, `design-guidelines.md` :65 | **all render** -- all had been excluded |
| the euro | nobody had ever tested it | **renders**, though the lira `₤` does not |
| fullwidth Latin and digits | `research/03` :537 | **all render, and they are monospaced** |

**The placeholder question is settled, and the conservative answer won.** Thai, Hebrew, Arabic,
Runic, a snowman and U+FFFD itself all drew NOTHING. Unsupported glyphs really are dropped silently
on this firmware: `display.md` :169 is right, the simulator changelog describes something
else, and the asymmetry above stands exactly as stated.

**A range is a claim about its interior.** E-12 tested points, not intervals. The first attempt to
fold in its results used tidy ranges and thereby admitted 21 code points nobody had put on a screen
-- the same failure this file was narrowed to fix in 2026-08-08 (D-30). Every range in
`codepoints.ts` is now one whose every interior point was probed; partial results are singles.

## 1. Basic Latin -- 94 characters

The overwhelming majority of everything you will write. Includes the space.

*94 of 94 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| ` ` U+0020 | `!` U+0021 | `"` U+0022 | `#` U+0023 | `$` U+0024 | `%` U+0025 |
| `&` U+0026 | `'` U+0027 | `(` U+0028 | `)` U+0029 | `*` U+002A | `+` U+002B |
| `,` U+002C | `-` U+002D | `.` U+002E | `/` U+002F | `0` U+0030 | `1` U+0031 |
| `2` U+0032 | `3` U+0033 | `4` U+0034 | `5` U+0035 | `6` U+0036 | `7` U+0037 |
| `8` U+0038 | `9` U+0039 | `:` U+003A | `;` U+003B | `<` U+003C | `=` U+003D |
| `>` U+003E | `?` U+003F | `@` U+0040 | `A` U+0041 | `B` U+0042 | `C` U+0043 |
| `D` U+0044 | `E` U+0045 | `F` U+0046 | `G` U+0047 | `H` U+0048 | `I` U+0049 |
| `J` U+004A | `K` U+004B | `L` U+004C | `M` U+004D | `N` U+004E | `O` U+004F |
| `P` U+0050 | `Q` U+0051 | `R` U+0052 | `S` U+0053 | `T` U+0054 | `U` U+0055 |
| `V` U+0056 | `W` U+0057 | `X` U+0058 | `Y` U+0059 | `Z` U+005A | `[` U+005B |
| `\` U+005C | `]` U+005D | `^` U+005E | `_` U+005F | `a` U+0061 | `b` U+0062 |
| `c` U+0063 | `d` U+0064 | `e` U+0065 | `f` U+0066 | `g` U+0067 | `h` U+0068 |
| `i` U+0069 | `j` U+006A | `k` U+006B | `l` U+006C | `m` U+006D | `n` U+006E |
| `o` U+006F | `p` U+0070 | `q` U+0071 | `r` U+0072 | `s` U+0073 | `t` U+0074 |
| `u` U+0075 | `v` U+0076 | `w` U+0077 | `x` U+0078 | `y` U+0079 | `z` U+007A |
| `{` U+007B | `|` U+007C | `}` U+007D | `~` U+007E |  |  |

## 2. Latin-1 Supplement -- 91 characters

Accented letters -- **load-bearing for Portuguese place names.** Absent until 2026-08-16, which rendered `Sao Bento` as `So Bento`: a letter silently deleted from a word. Five are missing (`research/03` :576) -- U+00A8, U+00AF, U+00B4, U+00B5, U+00B8 -- all punctuation, no letters.

*91 of 91 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| ` ` U+00A0 | `¡` U+00A1 | `¢` U+00A2 | `£` U+00A3 | `¤` U+00A4 | `¥` U+00A5 |
| `¦` U+00A6 | `§` U+00A7 | `©` U+00A9 | `ª` U+00AA | `«` U+00AB | `¬` U+00AC |
| `­` U+00AD | `®` U+00AE | `°` U+00B0 | `±` U+00B1 | `²` U+00B2 | `³` U+00B3 |
| `¶` U+00B6 | `·` U+00B7 | `¹` U+00B9 | `º` U+00BA | `»` U+00BB | `¼` U+00BC |
| `½` U+00BD | `¾` U+00BE | `¿` U+00BF | `À` U+00C0 | `Á` U+00C1 | `Â` U+00C2 |
| `Ã` U+00C3 | `Ä` U+00C4 | `Å` U+00C5 | `Æ` U+00C6 | `Ç` U+00C7 | `È` U+00C8 |
| `É` U+00C9 | `Ê` U+00CA | `Ë` U+00CB | `Ì` U+00CC | `Í` U+00CD | `Î` U+00CE |
| `Ï` U+00CF | `Ð` U+00D0 | `Ñ` U+00D1 | `Ò` U+00D2 | `Ó` U+00D3 | `Ô` U+00D4 |
| `Õ` U+00D5 | `Ö` U+00D6 | `×` U+00D7 | `Ø` U+00D8 | `Ù` U+00D9 | `Ú` U+00DA |
| `Û` U+00DB | `Ü` U+00DC | `Ý` U+00DD | `Þ` U+00DE | `ß` U+00DF | `à` U+00E0 |
| `á` U+00E1 | `â` U+00E2 | `ã` U+00E3 | `ä` U+00E4 | `å` U+00E5 | `æ` U+00E6 |
| `ç` U+00E7 | `è` U+00E8 | `é` U+00E9 | `ê` U+00EA | `ë` U+00EB | `ì` U+00EC |
| `í` U+00ED | `î` U+00EE | `ï` U+00EF | `ð` U+00F0 | `ñ` U+00F1 | `ò` U+00F2 |
| `ó` U+00F3 | `ô` U+00F4 | `õ` U+00F5 | `ö` U+00F6 | `÷` U+00F7 | `ø` U+00F8 |
| `ù` U+00F9 | `ú` U+00FA | `û` U+00FB | `ü` U+00FC | `ý` U+00FD | `þ` U+00FE |
| `ÿ` U+00FF |  |  |  |  |  |

## 3. Greek -- 73 characters

**Every one of the 73 the font declares drew.** No absences at all.

*73 of 73 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `;` U+037E | `Ά` U+0386 | `·` U+0387 | `Έ` U+0388 | `Ή` U+0389 | `Ί` U+038A |
| `Ό` U+038C | `Ύ` U+038E | `Ώ` U+038F | `ΐ` U+0390 | `Α` U+0391 | `Β` U+0392 |
| `Γ` U+0393 | `Δ` U+0394 | `Ε` U+0395 | `Ζ` U+0396 | `Η` U+0397 | `Θ` U+0398 |
| `Ι` U+0399 | `Κ` U+039A | `Λ` U+039B | `Μ` U+039C | `Ν` U+039D | `Ξ` U+039E |
| `Ο` U+039F | `Π` U+03A0 | `Ρ` U+03A1 | `Σ` U+03A3 | `Τ` U+03A4 | `Υ` U+03A5 |
| `Φ` U+03A6 | `Χ` U+03A7 | `Ψ` U+03A8 | `Ω` U+03A9 | `Ϊ` U+03AA | `Ϋ` U+03AB |
| `ά` U+03AC | `έ` U+03AD | `ή` U+03AE | `ί` U+03AF | `ΰ` U+03B0 | `α` U+03B1 |
| `β` U+03B2 | `γ` U+03B3 | `δ` U+03B4 | `ε` U+03B5 | `ζ` U+03B6 | `η` U+03B7 |
| `θ` U+03B8 | `ι` U+03B9 | `κ` U+03BA | `λ` U+03BB | `μ` U+03BC | `ν` U+03BD |
| `ξ` U+03BE | `ο` U+03BF | `π` U+03C0 | `ρ` U+03C1 | `ς` U+03C2 | `σ` U+03C3 |
| `τ` U+03C4 | `υ` U+03C5 | `φ` U+03C6 | `χ` U+03C7 | `ψ` U+03C8 | `ω` U+03C9 |
| `ϊ` U+03CA | `ϋ` U+03CB | `ό` U+03CC | `ύ` U+03CD | `ώ` U+03CE | `Ϗ` U+03CF |
| `ϗ` U+03D7 |  |  |  |  |  |

## 4. Cyrillic -- 94 characters

**All 94 drew.** No document in this project has ever mentioned Cyrillic -- the display renders Russian, and nobody knew.

*94 of 94 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `Ё` U+0401 | `Ђ` U+0402 | `Ѓ` U+0403 | `Є` U+0404 | `Ѕ` U+0405 | `І` U+0406 |
| `Ї` U+0407 | `Ј` U+0408 | `Љ` U+0409 | `Њ` U+040A | `Ћ` U+040B | `Ќ` U+040C |
| `Ў` U+040E | `Џ` U+040F | `А` U+0410 | `Б` U+0411 | `В` U+0412 | `Г` U+0413 |
| `Д` U+0414 | `Е` U+0415 | `Ж` U+0416 | `З` U+0417 | `И` U+0418 | `Й` U+0419 |
| `К` U+041A | `Л` U+041B | `М` U+041C | `Н` U+041D | `О` U+041E | `П` U+041F |
| `Р` U+0420 | `С` U+0421 | `Т` U+0422 | `У` U+0423 | `Ф` U+0424 | `Х` U+0425 |
| `Ц` U+0426 | `Ч` U+0427 | `Ш` U+0428 | `Щ` U+0429 | `Ъ` U+042A | `Ы` U+042B |
| `Ь` U+042C | `Э` U+042D | `Ю` U+042E | `Я` U+042F | `а` U+0430 | `б` U+0431 |
| `в` U+0432 | `г` U+0433 | `д` U+0434 | `е` U+0435 | `ж` U+0436 | `з` U+0437 |
| `и` U+0438 | `й` U+0439 | `к` U+043A | `л` U+043B | `м` U+043C | `н` U+043D |
| `о` U+043E | `п` U+043F | `р` U+0440 | `с` U+0441 | `т` U+0442 | `у` U+0443 |
| `ф` U+0444 | `х` U+0445 | `ц` U+0446 | `ч` U+0447 | `ш` U+0448 | `щ` U+0449 |
| `ъ` U+044A | `ы` U+044B | `ь` U+044C | `э` U+044D | `ю` U+044E | `я` U+044F |
| `ё` U+0451 | `ђ` U+0452 | `ѓ` U+0453 | `є` U+0454 | `ѕ` U+0455 | `і` U+0456 |
| `ї` U+0457 | `ј` U+0458 | `љ` U+0459 | `њ` U+045A | `ћ` U+045B | `ќ` U+045C |
| `ў` U+045E | `џ` U+045F | `Ґ` U+0490 | `ґ` U+0491 |  |  |

## 5. General Punctuation -- 24 characters

Em dash, en dash, ellipsis, bullet, curly quotes. **Nobody had tested this block before E-12** -- the community sweep never opened it.

*24 of 24 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `‐` U+2010 | `–` U+2013 | `—` U+2014 | `―` U+2015 | `‖` U+2016 | `‘` U+2018 |
| `’` U+2019 | `‚` U+201A | `“` U+201C | `”` U+201D | `„` U+201E | `†` U+2020 |
| `‡` U+2021 | `•` U+2022 | `‥` U+2025 | `…` U+2026 | `‰` U+2030 | `′` U+2032 |
| `″` U+2033 | `‵` U+2035 | `‹` U+2039 | `›` U+203A | `※` U+203B | `⁄` U+2044 |

## 6. Currency Symbols -- 3 characters

The euro renders. The lira U+20A4 does not.

*3 of 3 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `₩` U+20A9 | `€` U+20AC | `₿` U+20BF |  |  |  |

## 7. Letterlike Symbols -- 9 characters

*9 of 9 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `℃` U+2103 | `℅` U+2105 | `℉` U+2109 | `ℓ` U+2113 | `№` U+2116 | `℡` U+2121 |
| `™` U+2122 | `Ω` U+2126 | `Å` U+212B |  |  |  |

## 8. Arrows -- 12 characters

Twelve, from the community table. **E-12 did not probe these**, so they still rest on a document.

*12 of 12 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `←` U+2190 | `↑` U+2191 | `→` U+2192 | `↓` U+2193 | `↔` U+2194 | `↕` U+2195 |
| `↖` U+2196 | `↗` U+2197 | `↘` U+2198 | `↙` U+2199 | `⇒` U+21D2 | `⇔` U+21D4 |

## 9. Mathematical Operators -- 48 characters

Five, probed. The other 251 code points in the block are untested.

*48 of 48 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `∀` U+2200 | `∂` U+2202 | `∃` U+2203 | `∇` U+2207 | `∈` U+2208 | `∋` U+220B |
| `∏` U+220F | `∑` U+2211 | `−` U+2212 | `√` U+221A | `∝` U+221D | `∞` U+221E |
| `∟` U+221F | `∠` U+2220 | `∣` U+2223 | `∥` U+2225 | `∧` U+2227 | `∨` U+2228 |
| `∩` U+2229 | `∪` U+222A | `∫` U+222B | `∬` U+222C | `∮` U+222E | `∴` U+2234 |
| `∵` U+2235 | `∶` U+2236 | `∷` U+2237 | `∽` U+223D | `≈` U+2248 | `≌` U+224C |
| `≒` U+2252 | `≠` U+2260 | `≡` U+2261 | `≤` U+2264 | `≥` U+2265 | `≦` U+2266 |
| `≧` U+2267 | `≪` U+226A | `≫` U+226B | `≮` U+226E | `≯` U+226F | `⊂` U+2282 |
| `⊃` U+2283 | `⊆` U+2286 | `⊇` U+2287 | `⊙` U+2299 | `⊥` U+22A5 | `⊿` U+22BF |

## 10. Box Drawing -- 79 characters

Light single-line, plus the double-line pieces E-12 confirmed -- including the rounded corners this file once called "given up deliberately". **Absent:** the dashed and dotted set U+2504-U+250B, the double-line corners U+2554/2557/255A/255D, and U+2551.

*79 of 79 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `─` U+2500 | `━` U+2501 | `│` U+2502 | `┃` U+2503 | `┌` U+250C | `┍` U+250D |
| `┎` U+250E | `┏` U+250F | `┐` U+2510 | `┑` U+2511 | `┒` U+2512 | `┓` U+2513 |
| `└` U+2514 | `┕` U+2515 | `┖` U+2516 | `┗` U+2517 | `┘` U+2518 | `┙` U+2519 |
| `┚` U+251A | `┛` U+251B | `├` U+251C | `┝` U+251D | `┞` U+251E | `┟` U+251F |
| `┠` U+2520 | `┡` U+2521 | `┢` U+2522 | `┣` U+2523 | `┤` U+2524 | `┥` U+2525 |
| `┦` U+2526 | `┧` U+2527 | `┨` U+2528 | `┩` U+2529 | `┪` U+252A | `┫` U+252B |
| `┬` U+252C | `┭` U+252D | `┮` U+252E | `┯` U+252F | `┰` U+2530 | `┱` U+2531 |
| `┲` U+2532 | `┳` U+2533 | `┴` U+2534 | `┵` U+2535 | `┶` U+2536 | `┷` U+2537 |
| `┸` U+2538 | `┹` U+2539 | `┺` U+253A | `┻` U+253B | `┼` U+253C | `┽` U+253D |
| `┾` U+253E | `┿` U+253F | `╀` U+2540 | `╁` U+2541 | `╂` U+2542 | `╃` U+2543 |
| `╄` U+2544 | `╅` U+2545 | `╆` U+2546 | `╇` U+2547 | `╈` U+2548 | `╉` U+2549 |
| `╊` U+254A | `╋` U+254B | `═` U+2550 | `╞` U+255E | `╡` U+2561 | `╪` U+256A |
| `╭` U+256D | `╮` U+256E | `╯` U+256F | `╰` U+2570 | `╱` U+2571 | `╲` U+2572 |
| `╳` U+2573 |  |  |  |  |  |

## 11. Block Elements -- 18 characters

Both ladders. `▒` renders; `░` `▓` `▀` `▐` do not, so the four-step ramp does not exist -- you have two levels of fill.

*18 of 18 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `▁` U+2581 | `▂` U+2582 | `▃` U+2583 | `▄` U+2584 | `▅` U+2585 | `▆` U+2586 |
| `▇` U+2587 | `█` U+2588 | `▉` U+2589 | `▊` U+258A | `▋` U+258B | `▌` U+258C |
| `▍` U+258D | `▎` U+258E | `▏` U+258F | `▒` U+2592 | `▔` U+2594 | `▕` U+2595 |

## 12. Geometric Shapes -- 32 characters

The official navigation triangles, both stars, squares, circles, diamonds. The SMALL variants U+25AA, U+25B4 and U+25B8 are absent -- use the large ones.

*32 of 32 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `■` U+25A0 | `□` U+25A1 | `▣` U+25A3 | `▤` U+25A4 | `▥` U+25A5 | `▦` U+25A6 |
| `▧` U+25A7 | `▨` U+25A8 | `▩` U+25A9 | `▲` U+25B2 | `△` U+25B3 | `▶` U+25B6 |
| `▷` U+25B7 | `▼` U+25BC | `▽` U+25BD | `◀` U+25C0 | `◁` U+25C1 | `◆` U+25C6 |
| `◇` U+25C7 | `◈` U+25C8 | `◊` U+25CA | `○` U+25CB | `◌` U+25CC | `◎` U+25CE |
| `●` U+25CF | `◐` U+25D0 | `◑` U+25D1 | `◢` U+25E2 | `◣` U+25E3 | `◤` U+25E4 |
| `◥` U+25E5 | `◯` U+25EF |  |  |  |  |

## 13. Miscellaneous Symbols -- 23 characters

Spade, club and heart render; **the diamond U+2666 does not**, which settles a documented conflict against the official table. The eighth note renders, the beamed pair does not.

*23 of 23 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `★` U+2605 | `☆` U+2606 | `☉` U+2609 | `☎` U+260E | `☏` U+260F | `☜` U+261C |
| `☞` U+261E | `☺` U+263A | `♀` U+2640 | `♁` U+2641 | `♂` U+2642 | `♠` U+2660 |
| `♡` U+2661 | `♣` U+2663 | `♤` U+2664 | `♥` U+2665 | `♧` U+2667 | `♨` U+2668 |
| `♩` U+2669 | `♪` U+266A | `♬` U+266C | `♭` U+266D | `♯` U+266F |  |

## 14. CJK Symbols and Punctuation -- 34 characters

U+3000 is the IDEOGRAPHIC SPACE. `research/03` :548 specifies it for empty cells in a monospaced grid -- not a regular space, and not `□`.

*34 of 34 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `　` U+3000 | `、` U+3001 | `。` U+3002 | `〃` U+3003 | `々` U+3005 | `〆` U+3006 |
| `〇` U+3007 | `〈` U+3008 | `〉` U+3009 | `《` U+300A | `》` U+300B | `「` U+300C |
| `」` U+300D | `『` U+300E | `』` U+300F | `【` U+3010 | `】` U+3011 | `〒` U+3012 |
| `〓` U+3013 | `〔` U+3014 | `〕` U+3015 | `〖` U+3016 | `〗` U+3017 | `〝` U+301D |
| `〞` U+301E | `〡` U+3021 | `〢` U+3022 | `〣` U+3023 | `〤` U+3024 | `〥` U+3025 |
| `〦` U+3026 | `〧` U+3027 | `〨` U+3028 | `〩` U+3029 |  |  |

## 15. Bopomofo -- 37 characters

From `MONO_CHARS`. Only the letters that set names; the gaps between them were never probed.

*37 of 37 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `ㄅ` U+3105 | `ㄆ` U+3106 | `ㄇ` U+3107 | `ㄈ` U+3108 | `ㄉ` U+3109 | `ㄊ` U+310A |
| `ㄋ` U+310B | `ㄌ` U+310C | `ㄍ` U+310D | `ㄎ` U+310E | `ㄏ` U+310F | `ㄐ` U+3110 |
| `ㄑ` U+3111 | `ㄒ` U+3112 | `ㄓ` U+3113 | `ㄔ` U+3114 | `ㄕ` U+3115 | `ㄖ` U+3116 |
| `ㄗ` U+3117 | `ㄘ` U+3118 | `ㄙ` U+3119 | `ㄚ` U+311A | `ㄛ` U+311B | `ㄜ` U+311C |
| `ㄝ` U+311D | `ㄞ` U+311E | `ㄟ` U+311F | `ㄠ` U+3120 | `ㄡ` U+3121 | `ㄢ` U+3122 |
| `ㄣ` U+3123 | `ㄤ` U+3124 | `ㄥ` U+3125 | `ㄦ` U+3126 | `ㄧ` U+3127 | `ㄨ` U+3128 |
| `ㄩ` U+3129 |  |  |  |  |  |

## 16. CJK Unified Ideographs -- 16917 characters

The `MONO_CHARS` set from the third-party `eventrix` project -- days, elements, directions, time units.

*608 of 16917 seen on hardware.*

Too many to list here: U+4E01-U+9FCF, admitted from the font's own tables. See section 0.

## 17. Dingbats -- 2 characters

Two, and the useful ones are absent: `✓` and `✗` both drew nothing.

*2 of 2 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `✨` U+2728 | `❤` U+2764 |  |  |  |  |

## 18. Emoji -- 55 characters

**`faq.md` says emoji cannot be rendered at all. 55 drew.** It is also where the font tables failed: 95 were declared and 40 did not draw, so the tables OVER-DECLARE here by 42% while being perfect for Greek and Cyrillic.

*55 of 55 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `🌹` U+1F339 | `🎂` U+1F382 | `🎈` U+1F388 | `🎉` U+1F389 | `👀` U+1F440 | `👉` U+1F449 |
| `👌` U+1F44C | `👍` U+1F44D | `👏` U+1F44F | `💕` U+1F495 | `💖` U+1F496 | `💗` U+1F497 |
| `💙` U+1F499 | `💚` U+1F49A | `💛` U+1F49B | `💜` U+1F49C | `💞` U+1F49E | `💪` U+1F4AA |
| `💯` U+1F4AF | `🔥` U+1F525 | `🖤` U+1F5A4 | `😀` U+1F600 | `😁` U+1F601 | `😂` U+1F602 |
| `😄` U+1F604 | `😅` U+1F605 | `😆` U+1F606 | `😉` U+1F609 | `😊` U+1F60A | `😋` U+1F60B |
| `😍` U+1F60D | `😎` U+1F60E | `😏` U+1F60F | `😐` U+1F610 | `😒` U+1F612 | `😔` U+1F614 |
| `😘` U+1F618 | `😚` U+1F61A | `😢` U+1F622 | `😩` U+1F629 | `😭` U+1F62D | `😳` U+1F633 |
| `🙂` U+1F642 | `🙄` U+1F644 | `🙏` U+1F64F | `🤍` U+1F90D | `🤎` U+1F90E | `🤔` U+1F914 |
| `🤗` U+1F917 | `🤣` U+1F923 | `🤦` U+1F926 | `🤷` U+1F937 | `🥰` U+1F970 | `🥳` U+1F973 |
| `🥺` U+1F97A |  |  |  |  |  |

## 19. Halfwidth and Fullwidth Forms -- 94 characters

**The most useful block on this display.** `research/03` :537 records these as MONOSPACED and every one drew. See the layout section.

*94 of 94 seen on hardware.*

| &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; | &nbsp; |
|---|---|---|---|---|---|
| `！` U+FF01 | `＂` U+FF02 | `＃` U+FF03 | `＄` U+FF04 | `％` U+FF05 | `＆` U+FF06 |
| `＇` U+FF07 | `（` U+FF08 | `）` U+FF09 | `＊` U+FF0A | `＋` U+FF0B | `，` U+FF0C |
| `－` U+FF0D | `．` U+FF0E | `／` U+FF0F | `０` U+FF10 | `１` U+FF11 | `２` U+FF12 |
| `３` U+FF13 | `４` U+FF14 | `５` U+FF15 | `６` U+FF16 | `７` U+FF17 | `８` U+FF18 |
| `９` U+FF19 | `：` U+FF1A | `；` U+FF1B | `＜` U+FF1C | `＝` U+FF1D | `＞` U+FF1E |
| `？` U+FF1F | `＠` U+FF20 | `Ａ` U+FF21 | `Ｂ` U+FF22 | `Ｃ` U+FF23 | `Ｄ` U+FF24 |
| `Ｅ` U+FF25 | `Ｆ` U+FF26 | `Ｇ` U+FF27 | `Ｈ` U+FF28 | `Ｉ` U+FF29 | `Ｊ` U+FF2A |
| `Ｋ` U+FF2B | `Ｌ` U+FF2C | `Ｍ` U+FF2D | `Ｎ` U+FF2E | `Ｏ` U+FF2F | `Ｐ` U+FF30 |
| `Ｑ` U+FF31 | `Ｒ` U+FF32 | `Ｓ` U+FF33 | `Ｔ` U+FF34 | `Ｕ` U+FF35 | `Ｖ` U+FF36 |
| `Ｗ` U+FF37 | `Ｘ` U+FF38 | `Ｙ` U+FF39 | `Ｚ` U+FF3A | `［` U+FF3B | `＼` U+FF3C |
| `］` U+FF3D | `＾` U+FF3E | `＿` U+FF3F | `｀` U+FF40 | `ａ` U+FF41 | `ｂ` U+FF42 |
| `ｃ` U+FF43 | `ｄ` U+FF44 | `ｅ` U+FF45 | `ｆ` U+FF46 | `ｇ` U+FF47 | `ｈ` U+FF48 |
| `ｉ` U+FF49 | `ｊ` U+FF4A | `ｋ` U+FF4B | `ｌ` U+FF4C | `ｍ` U+FF4D | `ｎ` U+FF4E |
| `ｏ` U+FF4F | `ｐ` U+FF50 | `ｑ` U+FF51 | `ｒ` U+FF52 | `ｓ` U+FF53 | `ｔ` U+FF54 |
| `ｕ` U+FF55 | `ｖ` U+FF56 | `ｗ` U+FF57 | `ｘ` U+FF58 | `ｙ` U+FF59 | `ｚ` U+FF5A |
| `｛` U+FF5B | `｜` U+FF5C | `｝` U+FF5D | `～` U+FF5E |  |  |

## 20. Everything else -- 4017 characters in 1903 runs

Extended Latin, Vietnamese, kana, jamo, ideographs and Hangul syllables: the long tail of the font's coverage, given as ranges because 4017 rows would not be readable. **None has been individually observed** -- section 0 says what that is worth.

| from | to | count |
|---|---|---|
| U+010B | U+0113 | 9 |
| U+0139 | U+0148 | 16 |
| U+0150 | U+015B | 12 |
| U+015E | U+016B | 14 |
| U+016E | U+017E | 17 |
| U+1EA0 | U+1EF9 | 90 |
| U+2080 | U+2089 | 10 |
| U+2160 | U+216B | 12 |
| U+2170 | U+2179 | 10 |
| U+2460 | U+246E | 15 |
| U+2474 | U+24B5 | 66 |
| U+24D0 | U+24E9 | 26 |
| U+3041 | U+3094 | 84 |
| U+30A1 | U+30FE | 94 |
| U+3131 | U+318E | 94 |
| U+3200 | U+321C | 29 |
| U+3220 | U+3229 | 10 |
| U+3260 | U+327B | 28 |
| U+3388 | U+33CA | 67 |
| U+F900 | U+FA2D | 302 |
| U+FE33 | U+FE44 | 18 |
| U+FE59 | U+FE66 | 14 |


---

## SYMBOL VOCABULARY -- shapes that happen to be letters

Confirmed on hardware in round 5: present, and legible both in a grid and beside a word. They are
CJK and Hangul forms chosen for their shape rather than their meaning, which is what makes them
usable as icons on a display that has almost none.

| glyph | use | why it is here |
|---|---|---|
| `三` | menu | three even horizontal bars |
| `川` | signal | three verticals |
| `山` | signal, ascending | |
| `目` | a list of rows | |
| `田` | 2x2 grid | |
| `品` | three-up grid | |
| `井` | hash, or a grid rule | |
| `口` `囗` | box / stop, two weights | |
| `回` | nested box | |
| `十` | plus, add | |
| `凸` `凹` | raised / recessed -- a two-state toggle | |
| `卅` `卌` | tally, 30 and 40 | |
| `メ` | **close, dismiss** | **the only X this display has.** `✓` and `✗` both drew nothing |
| `ㅇ` `ㅁ` | circle and square | the cleanest pure geometry in the set, from Hangul jamo |
| `ㄱ` `ㅅ` | corner, peak | |
| `コ` `匚` `冂` | brackets, three weights | |
| `丨` `ノ` `彡` | bar, slash, strokes | |

**The cross is the find.** Nothing in this font draws a check or a cross -- U+2713, U+2717, U+2714
and U+2718 all came back blank in round 1 -- so a status marker had no negative form at all. U+30E1
is legible at size and beside a label, which closes a gap that had no other answer.

**They are East Asian WIDE.** Each occupies roughly two Latin character widths. That is fine after a
number and fine in a cursor column of its own, but it is not a drop-in replacement for a one-column
ASCII marker: the launcher's cursor column would need widening.

---

## 21. Whitespace

- **Space** U+0020 -- in Basic Latin above.
- **Ideographic space** U+3000 -- the empty cell for a monospaced grid.
- **Newline** -- **CONTENT on this display, not formatting.** A slot's text may contain it, and that
  is how a whole multi-row list lives inside one container, which is what lets the capture slot
  scroll it natively.
- **Tab is DENIED**, with carriage return, vertical tab, form feed and NUL. Column behaviour with a
  proportional font is undefined, and a tab that renders as nothing is exactly the silent corruption
  this list exists to prevent.

---

## 22. Not available

- **Emoji** -- astral or outside every range, so no emoji-specific rule is needed. `faq.md`
  says they cannot be rendered at all.
- **The four-step shade ramp** -- `░` and `▓` are absent. You have `▒` and
  `█`.
- **Check and cross** -- `✓ ✗ ✔ ✘` all drew nothing, a real loss for status markers. Use
  `●`/`○` or `▲`/`▼`.
- **The card diamond** `♦`, alone among the four suits.
- **Small geometric variants** U+25AA, U+25B4, U+25B8.
- **Anything not on this page.** The sanitiser strips it and logs it. To add one, probe it on
  hardware with `?exp=glyphs` and widen `codepoints.ts` with the observation -- never
  widen and hope.

---

## 23. Three layout facts that constrain how you use any of it

- **The font is proportional with no metrics -- EXCEPT the fullwidth forms.** You cannot align
  columns by padding with spaces, which is why the launcher's cursor lives in its own container
  rather than being prefixed to each name. **But U+FF10-U+FF5A are MONOSPACED**
  (`research/03` :537) and every one drew on hardware. They read as ASCII and are fixed-width,
  so a genuinely aligned table is possible using them, with U+3000 as the empty cell. It is the only
  way to build one on this display.
- **No container has a fill.** Overlapping text draws through overlapping text; `zOrderIndex`
  cannot make one container hide another. Anything that moves must own its whole track.
- **One capture slot per scene, and only it scrolls.** Two scrollable panes side by side is not
  expressible -- `capture` is a single slot id on the wire.

---

## 24. Re-running the probe

```bash
npx evenhub qr --url "http://172.29.8.36:3000/?exp=glyphs"
```

Four parts, `&p=2` through `&p=4`, each a full-screen list scrolled natively. Every
candidate is numbered and the number is ASCII so it always draws -- a glyph rendering as nothing
still shows its label, which is what makes a blank attributable to a code point. Each group carries
controls known to render: **if a control is blank, that group did not draw and nothing in it
counts.**

To test something new, add its code point to `PAGES` in `client/src/exp/glyphs.ts`.
This document reads that list, so a candidate cannot be probed without appearing here.
