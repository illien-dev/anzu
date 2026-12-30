# Typefaces of the web demo

Cuts of the fonts of the app, and of the Hack that egui carries, for `crates/anzu-web`:
Latin-1 and the punctuation of the interface. A character outside them needs a new cut.

```sh
U="U+0020-007E,U+00A0-00FF,U+0131,U+0152-0153,U+2010-2015,U+2018-201E,U+2020-2022,U+2026,U+2030,U+2039-203A,U+20AC,U+2122,U+2190-2193,U+2212"
F="kern,calt,liga,ccmp,locl,mark,mkmk,tnum"
for f in Inter-Regular.otf Inter-SemiBold.otf SpaceGrotesk-Bold.ttf; do
  pyftsubset ../$f --unicodes=$U --layout-features=$F --name-IDs='*' --notdef-outline --output-file=$f
done
# Hack-Regular.ttf comes from the fonts folder of the epaint_default_fonts crate.
pyftsubset Hack-Regular.ttf --unicodes=$U --layout-features= --notdef-outline --output-file=Hack-Regular.ttf
```

Inter and Space Grotesk are under the licenses beside them, one folder up. Hack is under the
MIT license and the Bitstream Vera license: https://github.com/source-foundry/Hack
