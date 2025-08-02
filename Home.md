# QR Code bar code symbology specification

**Work-in-progress**

QR Code, iQR Code SQRC and FrameQR are registered trademarks of DENSO WAVE INCORPORATED in Japan and in other countries.

## Introduction

QR Codes can be distinguished by four closely related — but technically different — specifications:
1. QR Code Model 1, the original specification described in AIM ITS 97-001;
2. QR Code Model 2, an enhanced iteration described in the first edition of ISO/IEC 18004;
3. QR Code (current edition of ISO/IEC 18004) is closely similar to the latter, with added reflectance reversal and alternative character sets.
4. Micro QR Code is a variant of the above with a reduced number of modules.

**WARNING:** Model 1 QR Code symbols _(1)_ should not be used in open system applications. QR Code _(3)_ is the recommended model for new, open systems application. Model 2 QR Code symbols _(2)_ are fully compatible with reading equipment complying with ISO/IEC 18004.

## Terms and definitions

**character count indicator** — bit sequence which defines the data string length in a mode.

**data masking** — process of XORing the bit pattern in the encoding region with a data mask pattern to provide a symbol
with more evenly balanced numbers of dark and light modules, and reduced occurrence of patterns
which would interfere with fast processing of the image.

**data mask pattern reference** — three-bit identifier of the data masking patterns applied to the symbol.

**encoding region** — region of the symbol not occupied by function patterns and available for encoding of data and error
correction codewords, and for Version and format information.

**exclusive subset** — subset of characters within the character set of a mode which are not shared with the more restricted
character set of another mode.

**extension pattern** — function pattern in Model 1 symbols, which does not encode data.

**format information** — encoded pattern containing information on symbol characteristics essential to enable the remainder of
the encoding region to be decoded.

**QR Code** — pertaining to QR Code symbols identified as versions 1 to 40, as distinct from Micro QR Code symbols.

**function pattern** — overhead component of the symbol (finder, separator, timing patterns, and alignment patterns) required
for location of the symbol or identification of its characteristics to assist in decoding.

**masking** — process of XORing the bit pattern in an area of the symbol with a mask pattern to reduce the occurrence
of patterns which would interfere with fast processing of the image.

**micro** — pertaining to Micro QR Code symbols identified as versions M1 to M4, as distinct from QR Code symbols.

**mode** — method of representing a defined character set as a bit string.

**mode indicator** — four-bit identifier indicating in which mode the following data sequence is encoded.

**padding bit** — zero bit, not representing data, used to fill empty positions of the final codeword after the terminator in
a data bit string.

**remainder bit** — zero bit, not representing data, used to fill empty positions of the symbol encoding region after the final
symbol character, where the area of the encoding region available for symbol characters does not divide
exactly into 8-bit symbol characters.

**remainder codeword** — pad codeword, placed after the error correction codewords, used to fill empty codeword positions to
complete the symbol if the total number of data and error correction codewords does not exactly fill its
nominal capacity.

**segment** — sequence of data encoded according to the rules of one ECI or encoding mode.

**separator** — function pattern of all light modules, one module wide, separating the finder patterns from the rest of
the symbol.

**symbol number** — three-bit field indicating the symbol version and error correction level applied, used as part of the format
information in Micro QR Code symbols.

**terminator** — bit pattern of defined number (depending on symbol) of all zero bits used to end the bit string representing
data.

**timing pattern** — alternating sequence of dark and light modules enabling module coordinates in the symbol to be
determined.

**version** — size of the symbol represented in terms of its position in the sequence of permissible sizes for Micro
QR Code symbols from 11 x 11 modules (version M1) to 17 x 17 modules (version M4) or, for QR Code
symbols, from 21 x 21 modules (version 1) to 177 x 177 (version 40) modules.

**version information** — encoded pattern in certain QR Code symbols containing information on the symbol version together
with error correction bits for this data.

## Conventions

For ease of reference, module positions are defined by their row and column coordinates in the symbol,
in the form (`i`, `j`) where `i` designates the row (counting from the top downwards) and `j` the column
(counting from left to right) in which the module is located, with counting commencing at 0. Module (`0`,
`0`) is therefore located at the upper left corner of the symbol.

For QR Code symbols, symbol versions are referred to in the form Version V-E where V identifies the
version number (1 to 40) and E indicates the error correction level (L, M, Q, H).

For Micro QR Code symbols, symbol versions are referred to in the form Version MV-E where the letter
M indicates the Micro QR Code format and V (with a range of 1 to 4) and E (with values L, M and Q) have
the meanings defined above.

## Symbol description

QR Code is a matrix symbology with the following characteristics:

**Encodable character set:**
1. numeric data (digits 0-9);
2. alphanumeric data (digits 0-9; upper case letters A-Z; nine other characters: space, `$ % * + - . / :`);
3. byte data (default as ISO/IEC 8859-1; or other sets as otherwise defined);
4. Kanji characters. Kanji characters in QR Code can be compacted into 13 bits.

**Representation of data:** A dark module is nominally a binary one and a light module is nominally a binary zero.

**Symbol size (not including quiet zone):**
1. Micro QR Code symbols: 11x11 modules to 17x17 modules (Versions M1 to M4, increasing in
steps of two modules per side);
2. QR Code symbols: 21x21 modules to 177x177 modules (Versions 1 to 40, increasing in steps
of four modules per side).

**Selectable error correction:** Four levels of Reed-Solomon error correction (referred to as L, M, Q and H in increasing order of
capacity) allowing recovery of: 7%, 15%, 25%, and 30% of the symbol codewords, respectively. For Micro QR Code symbols, error correction
level H is not available. For Version M1 Micro QR Code symbols, the RS capacity is limited to error detection only.

## Additional features

The use of the following additional features is optional in QR Code:

**Structured append** — This allows files of data to be represented logically and continuously in up to 16 QR Code symbols.
These may be scanned in any sequence to enable the original data to be correctly reconstructed.
Structured Append is not available with Micro QR Code symbols.

**Extended Channel Interpretations** — This mechanism enables data using character sets other than the default encodable set (e.g. Arabic,
Cyrillic, Greek) and other data interpretations (e.g. compacted data using defined compression
schemes) or other industry-specific requirements to be encoded. Extended Channel Interpretations
other than the default interpretation are not available in Micro QR Code symbols.

**Reflectance reversal** — Symbols are intended to be read when marked so that the image is either dark on light or light on dark.
The specifications in this International Standard are based on dark images on
a light background, therefore in the case of symbols produced with reflectance reversal references
to dark or light modules should be taken as references to light or dark modules respectively.

**Mirror imaging** — The arrangement of modules defined in this International Standard represents the “normal”
orientation of the symbol. It is, however, possible to achieve a valid decode of a symbol in which the
arrangement of the modules has been laterally transposed. When viewed with the finder patterns
at the top left, top right and bottom left corners of the symbol, the effect of mirror imaging is to
interchange the row and column positions of the modules.

## Symbol structure

![QR Code structure](https://github.com/oAGoulart/qrcode/blob/master/assets/qrcode-structure.png)

### Finder pattern

There are three identical Finder Patterns located at the upper left, upper right and lower left corners of the
symbol respectively. The ratio of module widths in each finder pattern is 1:1:3:1:1.

For Micro QR Code, a single finder pattern is located at the upper left corner of the symbol.

### Separator

A one-module wide separator, constructed of all light modules, is placed between each finder pattern
and the Encoding Region.

### Timing pattern

The horizontal and vertical timing patterns respectively consist of a one module wide row or column
of alternating dark and light modules, commencing and ending with a dark module.

In QR Code symbols, the horizontal timing pattern runs across row 6 of the symbol between the
separators for the upper finder patterns; the vertical timing pattern similarly runs down column 6 of
the symbol between the separators for the left-hand finder patterns.

In Micro QR Code symbols, the horizontal timing pattern runs across row 0 of the symbol on the right
side of the separator to the right hand edge of the symbol; the vertical Timing Pattern similarly runs
down column 0 of the symbol below the separator to the bottom edge of the symbol.

### Alignment patterns

Alignment patterns are present only in QR Code symbols of version 2 or larger. Each alignment pattern’
may be viewed as three superimposed concentric squares and is constructed of dark 5 x 5 modules,
light 3 x 3 modules and a single central dark module. The number of alignment patterns depends on:
the symbol version and they shall be placed in all symbols of Version 2 or larger.

### Encoding region

This region shall contain the symbol characters representing data, those representing error correction
codewords, the format information and, where appropriate, the version information.

### Quiet zone

This is a region which shall be free of all other markings, surrounding the symbol on all four sides. Its
nominal reflectance value shall be equal to that of the light modules.

For QR Code symbols its width shall be 4X.

For Micro QR Code symbols its width shall be 2X.

## Table A.1 — Generator polynomials for Reed-Solomon error correction codewords

Table A.1 shows the exponents of α from the generator polynomials for error correction codes.
Here, α is is the primitive element 2 under GF(2<sup>8</sup>).

|Number of error<br>correction codewords | Generator's exponents of α |
|:--------------------------------------:|----------------------------|
| 2 | `0, 25, 1` |
| 5 | `0, 113, 164, 166, 119, 10` |
| 6 | `0, 166, 0, 134, 5, 176, 15` |
| 7 | `0, 87, 229, 146, 149, 238, 102, 21` |
| 8 | `0, 175, 238, 208, 249, 215, 252, 196, 28` |
| 10 | `0, 251, 67, 46, 61, 118, 70, 64, 94, 32, 45` |
| 13 | `0, 74, 152, 176, 100, 86, 100, 106, 104, 130, 218, 206, 140, 78` |
| 14 | `0, 199, 249, 155, 48, 190, 124, 218, 137, 216, 87, 207, 59, 22, 91` |
| 15 | `0, 8, 183, 61, 91, 202, 37, 51, 58, 58, 237, 140, 124, 5, 99, 105` |
| 16 | `0, 120, 104, 107, 109, 102, 161, 76, 3, 91, 191, 147, 169, 182, 194, 255, 120` |
| 17 | `0, 43, 139, 206, 78, 43, 239, 123, 206, 214, 147, 24, 99, 150, 39, 243, 163, 136` |
| 18 | `0, 215, 234, 158, 94, 184, 97, 118, 170, 79, 187, 152, 148, 252, 179, 5, 98, 96, 153` |
| 20 | `0, 17, 60, 79, 50, 61, 163, 26, 187, 202, 180, 221, 225, 83, 239, 156, 164, 212, 212, 188, 190` |
| 22 | `0, 210, 171, 247, 242, 93, 230, 14, 109, 221, 53, 200, 74, 8, 172, 98, 80, 219, 134, 160, 105, 165, 231` |
| 24 | `0, 229, 121, 135, 48, 211, 117, 251, 126, 159, 180, 169, 152, 192, 226, 228, 218, 111, 0, 117, 232, 87, 96, 227, 21` |
| 26 | `0, 173, 125, 158, 2, 103, 182, 118, 17, 145, 201, 111, 28, 165, 53, 161, 21, 245, 142, 13, 102, 48, 227, 153, 145, 218, 70` |