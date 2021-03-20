The child text elements are represented inside the `<textDescriptor>` element.

# Root attributes (at `<textDescriptor>`)
| **Field**                                 |**Valid values**| **Description** |
|:------------------------------------------|:-------:|-----------------|
| `saveName`                                |free text| The name used for display on lib dropdown if in a lib context, or the display name on tab at tabstrip|
| `maxWidth`                                |positive decimal number as `0.000` format | The max allowed length in meters for the text; `0` means no limit.<BR>Text larger than this value will be shrink based on `applyOverflowResizingOnY` value|
| `applyOverflowResizingOnY`                |`true`<BR>`false`|  When overflowing `maxWidth`, if true will reduce also the height on resize, otherwise only will squeeze the width.<br>Ignored if `maxWidth` is `0`|
| `textAlign`                               |`Left`<BR>`Center`<BR>`Right`|  The alignment of the text when not fills the full width, used only if `maxWidth > 0`.|
| `textContent`                             |Depends on type|  The source of the text that will be used. The available options vary by layout type. See specific content to check the valid values.|
| `overrideFont`                            |a font name installed in the font folder|  An override font setting, to be used in this layout case it's currently available. If not, will follow the font fallback resolver path.|
| `fontClass`                               |`Regular`<br>`PublicTransport`<br> `ElectronicBoards`<br> `Stencil`|  Overrides the default font of layout by the chosen preset font, saved locally in savegame. See preset fonts for more details.|
| `allCaps`                                 |`true`<BR>`false`|  If true, capitalize all text resulting from the `textContent`, depending on type. See the `textContent` types page to check the exceptions details.| 
| `applyAbbreviations`                      |`true`<BR>`false`|  If true, will apply the chosen abreviations file rules over the `textContent` result, depending on type.  See the `textContent` types page to check the exceptions details.|
| `prefix`                                  |free text| This value will be concatenated before the text result from `textContent` resolution. Text results only. |
| `suffix`                                  |free text| This value will be concatenated after the text result from `textContent` resolution. Text results only. |

# Element `PlacingSettings`

Inside this element there are settings about the position and instancing of the text item.

## Attributes

| **Field**                               |**Valid values**| **Description** |
|:---------------------------------------|:---------------:|-----------------|
| `clone180DegY`                         |`true`<BR>`false`| Will create a new instance of this text, but rotated 180° in Y axis. Useful for text that appears in both sides of a 2-sided surface.|
| `cloneInvertHorizontalAlign`           |`true`<BR>`false`| Will invert the horizontal align of the clone between `Left` and `Right`. No effect if the `textAlign` is `Center`.|
| `mirrored`                             |`true`<BR>`false`| Will mirror the instance. Useful for creating backface of a text or sprite. |

## Child Elements

### `position`

An `Vector3` field. The attributes `x`, `y` and `z` will be used as X, Y and Z coordinates ingame.

### `rotation`

An `Vector3` field. The attributes `x`, `y` and `z` will be used as X, Y and Z rotation coordinates ingame. Values are in degrees (°).

# Element `ColoringSettings`

Inside this element there are color related settings.

## Attributes
| **Field**          |**Valid values**| **Description** |
|:---------------------------------------|:-------:|-----------------|
| `useContrastColor` |`true`<BR>`false`| When true, will calculate the best contrast color between black or white, based on prop/vehicle current color.|
| `color`            |color `RRGGBB`| Used as text color if `useContrastColor` is disabled.|


# Element `IlluminationSettings`

Inside this element there are parameters for illuminate the text

## Attributes
| **Field**          |**Valid values**| **Description** |
|:---------------------------------------|:-------:|-----------------|
| `type`             |see topic below| Defines the type of illumination that will be applied to the text.|
| `strength`         |between `0.000` and `1.000` | The strength of the illumination. Values above `0.500` will create a glow.|
| `blinkType`        |see topic below| Defines if it will and how it will blink. |
| `requiredFlags`    |integer | Flags required for turn on the light, if type is set to `FLAGS`|
| `forbiddenFlags`    |integer | Flags that will forces the light goes off, if type is set to `FLAGS`|

## Child Element `customBlinkParams`
Used if `blinkType` is set to `Custom`. There are 4 attributes: `w` `x` `y` `z`. The formula used by the game to calculate the blink isn't clear by now.

## Attribute `type` values
|**Value**|**Description**|
|-----------------|-----------------|
|`OPAQUE` | Will not have light effect (default)|
|`DAYNIGHT`| Will follow the day/night cycle, only turning lights on at night |
|`FLAGS`| Will use the `requiredFlags` and `forbiddenFlags` to check if the light shall be on |
|`BRIGHT`| Lights always on |


## Attribute `blinkType` values
|**Value**|**Description**|
|-----------------|-----------------|
|`None` | No blinking |
|`Blink_050_050`| Blinks each half second |
|`MildFade_0125_0125`| Mild fade the light  |
|`MediumFade_500_500`| Medium fade the light |
|`StrongBlaze_0125_0125`| Provides neon-like effect
|`StrongFade_250_250`| Strongly fade the light |
|`Blink_025_025`| Blinks each quarter second |
|`Custom`| Will use the `customBlinkParams` element value to calculate the fade formula. See above.|


# Element `MultiItemSettings`

This element is used only when the text type have more than one component in the output formula. 
It will tell how the game will distribute the elements through rows and columns (like when you have a list of line symbols and want to list them in a prop).

## Attributes
| **Field**          |**Valid values**| **Description** |
|:---------------------------------------|:-------:|-----------------|
|`subItemsPerRow` | `1` or higher (integer) | Tells how many items the generated table will display per row|
|`subItemsPerColumn` | `1` or higher (integer) | Tells how many items the generated table will display per column|
|`verticalFirst` |`true`<BR>`false`| If true, the distribution will fill the columns then after filling the rows. If false, the rows will be filled first than the columns |
|`verticalAlign` |`Top`<br>`Middle`<br>`Bottom`| Sets the vertical pivot position. |

## Child Element `subItemSpacing`

This is an `Vector2` element with the attributes `x` and `y`. It define the horizontal (x) and vertical (y) spacing between elements in the table.

# Element `BackgroundMeshSettings`

Use this to generate a background mesh for the text.

## Attributes
| **Field**          |**Valid values**| **Description** |
|:---------------------------------------|:-------:|-----------------|
|`color`  |color `RRGGBB`| The color of the background mesh|
|`useFrame`| `true`<BR>`false` | If true, creates a container frame for the text. Useful in vehicle models that don't have a proper spot for the line destination.|

## Child Element `size`

This is an `Vector2` element with the attributes `x` and `y`. It will define the width (x) and height (y) of the background mesh - also be applied to frame, if it's in use.

## Child Element `frame`

This element have properties to draw the text container box around the text's background mesh. It's valid only if `useFrame` is `true`. 


### Attributes
| **Field**          |**Valid values**| **Description** |
|:---------------------------------------|:-------:|-----------------|
|`color` |color `RRGGBB`| The color of the outside of the box. Ignored if `inheritColor` is `true`.|
|`glassColor`|color `RRGGBB`| The emissive color of the glass in front of the text. |
|`inheritColor`|`true`<BR>`false`| If true, get the current color from prop/vehicle to paint the outside of the box |
|`specularLevel`|between `0.000` and `1.000`| Set the specularity level of the box. Same rule from `_s` texture from asset creation |
|`frontDepth` | positive decimal in format `0.000` | The distance from the text position to the glass in front of it |
|`glassTransparency`|between `0.000` and `1.000`| Sets how transparent the glass will be. Values above `0.500` make the glass to generate shadow |
|`glassSpecularLevel`|between `0.000` and `1.000`| Set the specularity level of the glass. Same rule from `_s` texture from asset creation|
|`backDepth`|positive decimal in format `0.000` | Set the distance from the text to the back of the frame box. |
|`frontBorderThickness`|positive decimal in format `0.000`| Sets the border of the glass filled with the same material of other sides of the frame box.|

### Child Element `backSize`

This is an `Vector2` element with the attributes `x` and `y`. This will set the size of the back of the box. A zero value in both will make the back of the box became a pyramid.


### Child Element `backOffset`

This is an `Vector2` element with the attributes `x` and `y`. It modifies the center of the box relative to center of the text, projected by the value of `backDepth` behind of the text itself. 
A zeroed value will make it to be aligned with the center of the text.

# Element `AnimationSettings`

It contains some animation timing settings and alike.
This element is used only for few `textContent` values, like the `ParameterizedGameSpriteIndexed` as example.


## Attributes
| **Field**          |**Valid values**| **Description** |
|:-------------------|:-------:|-----------------|
|`itemCycleFramesDuration`| positive integer | Indicate how many frames of the game every state will be active before switching.<br>*Default: 400*|
|`extraDelayCycleFrames`| positive integer | Adds an offset to the frames counter, use to make not all items in same group have switching at same time.|
