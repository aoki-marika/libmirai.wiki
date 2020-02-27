AET files are used within Project DIVA games to manage Auth 2D (the 2D subsystem) through a generic interface. This includes both layout and animations of [SCRs](https://github.com/aoki-marika/libmirai/wiki/spr#scr), among other things.

# Name

It's unclear what exactly AET stands for, but the "AE" likely refers to [Adobe After Effects](https://en.wikipedia.org/wiki/Adobe_After_Effects), as that seems to be what SEGA use to create these.

# Header

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Header size, self-inclusive |
| `0x4` | `0x4` | Pointer to [Scenes](#scene) pointer table |
| `0x8` | `0x4` | Pointer to [Scene](#scene) names pointer table |
| `0xc` | `0x4` | Pointer to [Scene SCR Names](#scene-scr-names) array |
| `0x10` | `[0x0] - 0x10` | Padding |
| `[0x0]` | `0x4` | Number of [Scenes](#scene) |

# Scene SCR Names

[Scenes](#scene) use a table of names to refer to the different [SCRs](https://github.com/aoki-marika/libmirai/wiki/spr#scr) that their child [Sprites](#sprite) use to define their contents, where each [Sprite](#sprite) refers to an index within this table.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Pointer to first used name pointer table entry |
| `0x4` | `0x4` | Pointer to last used name pointer table entry |

# Scene

Scenes are used to define a single, self-contained scene graph, such as a help screen or the title card animation within a PV.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Animation timeline start frame number |
| `0x4` | `0x4` | Animation timeline end frame number |
| `0x8` | `0x4` | Animation timeline frame rate |
| `0xc` | `0x4` | Unknown float, typically `0` |
| `0x10` | `0x4` | Width, in pixels |
| `0x14` | `0x4` | Height, in pixels |
| `0x18` | `0x4` | Padding |
| `0x1c` | `0x4` | Number of [Node Groups](#node-group) |
| `0x20` | `0x4` | Pointer to [Node Groups](#node-group) array |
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

The animation timeline start and end frame numbers are used to describe the entire timeline of the Scene, of which [Nodes](#node) within the Scene then place their individual timelines on.

# Node Group

Node Groups are used to group [Nodes](#node) at the root of a [Scene](#scene).

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Number of [Nodes](#node) |
| `0x4` | `0x4` | Pointer to [Nodes](#node) array |

# Node

Nodes are used to define the [scene graph](https://en.wikipedia.org/wiki/Scene_graph) and everything within it.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Name pointer |
| `0x4` | `0x4` | Animation timeline start frame number |
| `0x8` | `0x4` | Animation timeline end frame number |
| `0xc` | `0x4` | Unknown float, whole numbers, typically `0.0` |
| `0x10` | `0x4` | Animation timeline playback speed |
| `0x14` | `0x2` | Unknown, flags? |
| `0x16` | `0x1` | Unknown, only ever `0x02` and `0x03` |
| `0x17` | `0x1` | [Contents Type](#node-contents-type) |
| `0x18` | `0x4` | Contents pointer |
| `0x1c` | `0x4` | Parent Node pointer |
| `0x20` | `0x4` | Number of [Markers](#marker) |
| `0x24` | `0x4` | [Markers](#marker) array pointer |
| `0x28` | `0x4` | [Properties](#node-properties) pointer |
| `0x2c` | `0x4` | Padding |

The animation timeline frame numbers are relative to the containing [Scene's](#scene) timeline, including start frame and frame rate.

## Node Contents Type

Contents Types are used to define what a single [Node](#node) does, whether it be display a [Sprite Group](#sprite-group) or contain [Children](#node-children)

| Value | Type |
| --- | --- |
| `0x01` | [Sprite Group](#sprite-group) |
| `0x03` | [Node Children](#node-children) |

## Node Children

[Nodes](#node) can contain children, in which case they use their parent's [Properties](#node-properties) as their base. For example, if a child has an opacity of `0.5`, and the parent has an opacity of `0.5`, then the child would be drawn at opacity `0.25`.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Number of child [Nodes](#node) |
| `0x4` | `0x4` | Child [Nodes](#node) array pointer |

Children are drawn above their parent, and an array of children are drawn front to back (last child is drawn first.) Child positions are relative to their parent's origin, and scale is relative to their parent's scale.

## Node Properties

Node Properties are used to define the different properties of a [Node](#node), such as position, rotation, etc., along with the animation frames for them.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Unknown, typically `0x03000000` |
| `0x4` | `0x4` | Number of origin X values |
| `0x8` | `0x4` | Origin X data array pointer |
| `0xc` | `0x4` | Number of origin Y values |
| `0x10` | `0x4` | Origin Y data array pointer |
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

 - The position properties do not scale with the scale properties, but the origin properties do.
 - The rotation properties are in clockwise degrees, and rotate around the origin.
 - The scale properties are normalized, and scale from the origin.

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

Markers are used within [Nodes](#node) to mark points or events within their animation timeline.

| Offset | Length | Description |
| --- | --- | --- |
| `0x0` | `0x4` | Frame number float, fraction is ignored |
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