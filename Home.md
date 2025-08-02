# QR Code bar code symbology

QR Code, iQR Code SQRC and FrameQR are registered trademarks of DENSO WAVE INCORPORATED in Japan and in other countries.

QR Codes can be distinguished by four closely related — but technically different — specifications:
1. QR Code Model 1, the original specification described in AIM ITS 97-001;
2. QR Code Model 2, an enhanced iteration described in the first edition of ISO/IEC 18004;
3. QR Code (current edition of ISO/IEC 18004) is closely similar to the latter, with added reflectance reversal and alternative character sets.
4. Micro QR Code is a variant of the above with a reduced number of modules.

**WARNING:** Model 1 QR Code symbols _(1)_ should not be used in open system applications. QR Code _(3)_ is the recommended model for new, open systems application. Model 2 QR Code symbols _(2)_ are fully compatible with reading equipment complying with ISO/IEC 18004.

## Symbol structure

![QR Code structure](https://github.com/oAGoulart/qrcode/blob/master/assets/qrcode-structure.png)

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