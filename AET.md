AET files are used within Project DIVA games to manage Auth 2D (the 2D subsystem) through a generic interface. This includes both layout and animations of [SCRs](https://github.com/aoki-marika/libmirai/wiki/spr#scr), among other things.

As AET is directly tied to [Adobe After Effects](https://en.wikipedia.org/wiki/Adobe_After_Effects), the terminology for it is used within this document.

# Name

The "AE" is almost guaranteed to stand for **A**fter **E**ffects, however the "T" is unknown, likely being related to the "P" in **A**fter **E**ffects **P**roject files.

# Header

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Header size, self-inclusive |
| `0x4` | `0x4` | Pointer to [Compositions](#composition) pointer table |
| `0x8` | `0x4` | Pointer to [Composition](#composition) names pointer table |
| `0xc` | `0x4` | Pointer to [Composition SCR Names](#composition-scr-names) array |
| `0x10` | `[0x0] - 0x10` | Padding |
| `[0x0]` | `0x4` | Number of [Compositions](#composition) |

# Composition SCR Names

[Compositions](#composition) use a table of names to refer to the different [SCRs](https://github.com/aoki-marika/libmirai/wiki/spr#scr) that [Sprites](#sprite) within them use to define their contents, where each [Sprite](#sprite) refers to an index within this table.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Pointer to first used name pointer table entry |
| `0x4` | `0x4` | Pointer to last used name pointer table entry |

# Composition

Compositions are used to define a self-contained timeline and set of [Layers](#layer).
 - [Adobe After Effects User Guide](https://helpx.adobe.com/ca/after-effects/using/composition-basics.html)

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Timeline start frame number float |
| `0x4` | `0x4` | Timeline end frame number float |
| `0x8` | `0x4` | Timeline frames per second float |
| `0xc` | `0x4` | Unknown float, typically `0` |
| `0x10` | `0x4` | Width, in pixels |
| `0x14` | `0x4` | Height, in pixels |
| `0x18` | `0x4` | Padding |
| `0x1c` | `0x4` | Number of [Layer Groups](#layer-group) |
| `0x20` | `0x4` | Pointer to [Layer Groups](#layer-group) array |
| `0x24` | `0x4` | Number of [Sprite Groups](#sprite-group) |
| `0x28` | `0x4` | Pointer to [Sprite Group](#sprite-group) array |
| `0x2c` | `0x5` | Padding |

 - Width is always one of the following:
    - `320` (3DS bottom screen width)
    - `400` (3DS top screen width)
    - `1200` (exclusive to PV lines)
 - Height is always one of the following:
    - `240` (3DS top and bottom screen height)
    - `720` (exclusive to PV lines)

# Layer Group

Layer Groups are used to group [Layers](#layer) at the root of a [Composition](#composition). It's not entirely clear what these are used for and they have no equivalent type in After Effects, all that is consistent is that the last Layer Group within a [Composition](#composition) contains every [Layer](#layer).

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Number of [Layer](#layer) |
| `0x4` | `0x4` | Pointer to [Layer](#layer) array |

# Layer

Layers are used to define the contents of a [Composition](#composition).
 - [Adobe After Effects User Guide](https://helpx.adobe.com/ca/after-effects/using/creating-layers.html)

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Name pointer |
| `0x4` | `0x4` | Timeline start frame number float |
| `0x8` | `0x4` | Timeline end frame number float |
| `0xc` | `0x4` | Unknown float, whole numbers, typically `0.0` |
| `0x10` | `0x4` | Timeline playback speed float |
| `0x14` | `0x2` | Unknown, flags? |
| `0x16` | `0x1` | Unknown, only ever `0x02` and `0x03` |
| `0x17` | `0x1` | [Type](#layer-type) |
| `0x18` | `0x4` | Contents pointer |
| `0x1c` | `0x4` | Parent Layer pointer |
| `0x20` | `0x4` | Number of [Markers](#marker) |
| `0x24` | `0x4` | [Markers](#marker) array pointer |
| `0x28` | `0x4` | [Properties](#layer-properties) pointer |
| `0x2c` | `0x4` | Padding |

The animation timeline frame numbers are relative to the containing [Scene's](#scene) timeline, including start frame and frame rate.

## Layer Type

Layer Types are used to define what a single [Layer](#layer) contains.

| Value | Type |
| --- | --- |
| `0x01` | Footage, contains a [Sprite Group](#sprite-group) |
| `0x03` | Null object, contains [Layer Children](#layer-children) |

## Layer Children

[Layers](#node) can contain children if they are a null object, in which case the children use their parent's [Properties](#node-properties) as a base. For example, if a child has an opacity of `0.5`, and the parent has an opacity of `0.5`, then the child would be drawn at opacity `0.25`.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Number of child [Layers](#layer) |
| `0x4` | `0x4` | Child [Layers](#layer) array pointer |

The draw order and rules are equivalent to that of After Effects:
 - Children are drawn over their parent.
 - Children are drawn from back to front, with the last child being drawn first, and the first child being drawn last.
 - Child positions are relative to their parent's anchor point.
 - Child scales are relative to their parent's scale.

## Layer Properties

Layer Properties are used to contain the different temporal properties of a [Layer](#layer), and their keyframes or static values.
 - [Adobe After Effects User Guide](https://helpx.adobe.com/after-effects/using/layer-properties.html-7e16a)

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Unknown, typically `0x03000000` |
| `0x4` | `0x4` | Number of anchor point X values |
| `0x8` | `0x4` | Anchor point X data array pointer |
| `0xc` | `0x4` | Number of anchor point Y values |
| `0x10` | `0x4` | Anchor point Y data array pointer |
| `0x14` | `0x4` | Number of position X values |
| `0x18` | `0x4` | Position X data array pointer |
| `0x1c` | `0x4` | Number of position Y values |
| `0x20` | `0x4` | Position Y data array pointer |
| `0x24` | `0x4` | Number of rotation values | 
| `0x28` | `0x4` | Rotation data array pointer |
| `0x2c` | `0x4` | Number of scale X values | 
| `0x30` | `0x4` | Scale X data array pointer |
| `0x34` | `0x4` | Number of scale Y values | 
| `0x38` | `0x4` | Scale Y data array pointer |
| `0x3c` | `0x4` | Number of opacity values | 
| `0x40` | `0x4` | Opacity data array pointer |
| `0x44` | `0x4` | Unknown pointer, sometimes `0x00000000` |

The anchor point is used to define the base point, relative to the [Layer](#layer), for transforms. For example, the scale and rotation properties use the anchor point as the center point for their transforms.

 - Scale is in percentage.
 - Rotation is in clockwise degrees.

Note that the anchor point is relative to the scale of the [Layer](#layer), but the position is in absolute pixels.

---

The values within a single property's data array can vary depending on the length:
 - **One value**: The only value in the array is the final value of the property.
 - **More than one item**: Where `array` is the given property's array, `l` is the number of values within said array, and `n` is any index within it:
    - Note that `l` is the length described before the data array pointer, but in this case of there being more than one value, the data array is actually three times this length.

| Index | Description |
| --- | --- |
| `n` | Frame number within the containing [Layer's](#layer) timeline at which Value `n` is set |
| `l + (n * 2)` | Value `n` |
| `l + (n * 2) + 1` | Unknown `n` |

The values within a single property's data array can vary depending on the length:
 - **One item**: The only value in the array is the final value of the property.
 - **More than one item**: Where `array` is a given property's array, `l` is the number of values within said array, and `n` is any index within it:
    - Note that `l` is the length described before the data array pointer, but in this case of there being more than one value, the data array is actually three times this length.
    - Note that the frame number is relative to the containing [Node's](#node) timeline.

| Index | Description |
| --- | --- |
| `n` | Frame number at which Value `n` is set. |
| `l + (n * 2)` | Value `n` |
| `l + (n * 2) + 1` | Unknown `n` |

 - These are the only two cases as a property **never** has zero values.

# Marker

Markers are used within [Layers](#layer) to mark points or events within their timeline.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Frame number float |
| `0x4` | `0x4` | Name pointer |

A Marker is almost always named one of the following:
 - `ST_IN`: Start point of the in transition animation.
 - `ED_IN`: End point of the in transition animation.
 - `ST_LP`: Start point of the loop animation.
 - `ED_LP`: End point of the loop animation.
 - `ST_OUT`: Start point of the out transition animation.
 - `ED_OUT`: End point of the out transition animation.
 - `ST_SP`: Start point of the press animation.
 - `ED_SP`: End point of the press animation.
 - `X`: Unknown, only seen twice in PV lines, could be a typo.
 - `X1`: Unknown, only seen in PV lines, possibly scoring related.
 - `X3`: See above.
 - `X6`: See above.
 - `BPMNNN`: Where `NNN` is any three digit number, used in PV lines to mark BPM changes.
 - `N`: Where `N` is any single digit number, unknown, maybe sprite swapping animation related?
 - `CUTNN`: Where `N` is any two digit number, unknown, maybe masking related?

The remaining markers have either empty or broken names from invalid pointers (e.g. `\211\346\226ʃM\203C\203Y` and `\210ȑO\202̃T\203F\201[\203H\210ʒU`.) It is unclear whether libmirai is reading this incorrectly, or if the names are simply broken.

Note that the frame number is relative to the containing [Node's](#node) timeline.

# Sprite Group

As the name implies, Sprite Groups are used to group [Sprites](#sprite). These very rarely contain more than one [Sprite](#sprite), but in such cases are used to create "flip book" style animations.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x3` | Multiply colour? Typically `0xffffff` where it could be `0xRRGGBB` |
| `0x3` | `0x1` | Padding |
| `0x4` | `0x2` | Width, in pixels |
| `0x6` | `0x2` | Height, in pixels |
| `0x8` | `0x4` | Unknown float, always `0.0` or `1.0` |
| `0xc` | `0x4` | Number of [Sprites](#sprite)  |
| `0x10` | `0x4` | Pointer to [Sprite](#sprite) array |

# Sprite

Sprites are used to describe an [SCR](https://github.com/aoki-marika/libmirai/wiki/spr#scr) that can be drawn by a [Node](#node).

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Index of [SCR](https://github.com/aoki-marika/libmirai/wiki/spr#scr) name within the containing [Scene](#scene) |
| `0x4` | `0x8` | Padding |
| `0xc` | `0x4` | Unknown float, always `1.0` |
| `0x10` | `0x4` | Unknown float, always `1.0` |

Occasionally the [SCR](https://github.com/aoki-marika/libmirai/wiki/spr#scr) name index will point to the last name within the containing [Scene](#scene), which is always ` `.