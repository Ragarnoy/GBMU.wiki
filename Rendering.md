# Rendering  

## Tile Data
Pixels values are stored in the vram, in `0x8000-0x97FF`. A pixel value is defined on 2 bits (so between 0 and 3). A couple of bytes defines 8 pixels values. The bits of the first byte are the least significant bits of the pixels values, and the bits of the second byte are the most significant bits of the pixels values. In both bytes, bit 7 represents the leftmost pixel, and bit 0 the rightmost.   

### example
`0x3366` -> `00110011` `01100110`
| hexa | bin |
| ------- | ------------ |
| `0x33` | `00110011` |
| `0x66` | `01100110` |

Pixels values:   
| Index | 1st bit | 2nd bit | Value |
| - | - | - | - |
| **0** | 0 | 0 | 0 |
| **1** | 0 | 1 | 2 |
| **2** | 1 | 1 | 3 |
| **3** | 1 | 0 | 1 |
| **4** | 0 | 0 | 0 |
| **5** | 0 | 1 | 2 |
| **6** | 1 | 1 | 3 |
| **7** | 1 | 0 | 1 |

 which gives the following line of pixels: 13201320 

## Tile Map

Tile map values are 1 byte index of the tile.  

### Map positions  
The tile maps are stored in `0x9800-0x9BFF` and/or in `0x9C00-0x9FFF`.  
The Background map adress is defined by the value of the register LCDC bit 3:
 - **bit is 0**: background map is in `0x9800-0x9BFF`.  
 - **bit is 0**: background map is in `0x9C00-0x9FFF`.  

The Window map adress is defined by the value of the register LCDC bit 6:
 - **bit is 0**: window map is in `0x9800-0x9BFF`.  
 - **bit is 0**: window map is in `0x9C00-0x9FFF`.  

### Tile sheet block
Depending on the value of the register LCDC bit 4, the tile index can point to a different block of the tile sheet:
 - **bit is 0**: index from the map start from `0x8000` in the tile sheet. The index is an unsigned byte so the tiles are stored in `0x8000-0x8FFF`.
 - **bit is 1**: index from the map start from `0x9000` in the tile sheet. The index is a signed byte so the tiles are stored in `0x8800-0x97FF`.

| block | obj index | bg/win index if LCDC.4==0 | bg/win index if LCDC.4==1 |
|---|---|---|---|
| `0x8000-0x87FF`| 0 - 127 | 0 - 127 |  |
| `0x8800-0x8FFF`  | 128 - 255 | 128 - 255 | -128 - -1|
| `0x9000-0x97FF` |  |  | 0 - 127 |