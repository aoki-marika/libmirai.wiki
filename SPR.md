SPR files are used within Project DIVA games to manage a collection of texture atlases and the individual images within them, called SCRs. Within Project Mirai these exclusively use single-texture [CTPK files](https://3dbrew.org/wiki/CTPK), a well documented format shared among many 3DS games.

# Header

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Signature `0x00000000` |
| `0x4` | `0x4` | Pointer to [CTPKs](#ctpk) array |
| `0x8` | `0x4` | Number of [CTPKs](#ctpk) |
| `0xc` | `0x4` | Pointer to [CTPK](#ctpk) names array (`0x20` length [allocated strings](#allocated-string)) |
| `0x10` | `0x8` | Padding |
| `0x18` | `0x4` | Number of [SCRs](#scr) |
| `0x1c` | `0x4` | Pointer to [SCRs](#scr) array |

# CTPK

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | End-relative pointer to next CTPK |
| `0x4` | `???` | CTPK file |

# SCR

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x1` | [CTPK](#ctpk) index within the containing [SPR](#spr) |
| `0x1` | `0x47` | Name ([allocated string](#allocated-string)) |
| `0x48` | `0x4` | Top left U coordinate float (top-left origin) |
| `0x4c` | `0x4` | Top left V coordinate float (top-left origin) |
| `0x50` | `0x4` | Bottom right U coordinate float (top-left origin) |
| `0x54` | `0x4` | Bottom right V coordinate float (top-left origin) |
| `0x58` | `0x2` | Top left U coordinate in pixels (top-left origin) |
| `0x5a` | `0x2` | Top left V coordinate in pixels (top-left origin) |
| `0x5c` | `0x2` | Width in pixels |
| `0x5e` | `0x2` | Height in pixels |

# Allocated String

Strings with SPR files are stored within a fixed-length allocated space, surrounded by a variable number of terminator characters on either side. For example:

```
0000 0000 0000 0000 5350 525f 4145 5f41  ........SPR_AE_A
4456 5f45 5443 415f 3000 0000 0000 0000  DV_ETCA_0.......
```

The most reliable way to read these is to scan the entire allocated space, and only accept non-terminator characters.