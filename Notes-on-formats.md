The main focus of the tool is to support 5D's Tag Force 6, but very similar card info formats are present for other games. May be supported in the future.

# Yu-Gi-Oh! Saikyo Card Battle, 2016, 3DS

- NSUI can be used to extract and repack a `.cia`
- `.bin` files in `RomFS/duel/card`
- No Huffman encoding
- No Dictionary
- UTF-16LE

# Yu-Gi-Oh! Rush Duel: Dawn of the Battle Royale, 2021, Switch

- `.ab` UnityFS can be extracted with [UABE](https://github.com/SeriousCache/UABE)
- No Huffman encoding
- No Dictionary
- UTF-8

# Bundle formats

## `.ehp`

A custom bundle format, there are multiple extraction and repackers that have been made available. `ogy` also now support extracting and updating the file directly. Documentation on the bundle format is available as a [Kaitai Structure](https://github.com/exsilium/ogy/blob/master/doc/ehp.ksy)