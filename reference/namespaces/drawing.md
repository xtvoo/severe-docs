# Drawing

## Functions

### clear
```lua
function Drawing.clear(): ()
```
Removes all existing drawing objects.

### new
```lua
function Drawing.new(type: string): Object
```
Creates a new drawing object of the specified type and returns it. Valid types are: "Text", "Line", "Quad", "Triangle", "Circle", "Square", "Image", "Polyline".

## Methods

### Remove
```lua
function Object:Remove(): ()
```
Permanently removes the drawing object.

## Properties

### Base
- `Visible`: boolean
- `Color`: Color3
- `ZIndex`: number
- `Opacity`: number

### Text
- `Text`: string
- `Size`: number
- `Center`: boolean
- `Outline`: boolean
- `OutlineColor`: Vector3
- `Position`: Vector2
- `TextBounds`: Vector2
- `Font`: number

### Line
- `Thickness`: number
- `From`: Vector2
- `To`: Vector2

### Circle
- `Thickness`: number
- `NumSides`: number
- `Radius`: number
- `Filled`: boolean
- `Position`: Vector2

### Square
- `Thickness`: number
- `Size`: Vector2
- `Position`: Vector2
- `Filled`: boolean
- `Rounding`: number

### Triangle
- `Transparency`: number
- `Thickness`: number
- `PointA`: Vector2
- `PointB`: Vector2
- `PointC`: Vector2
- `Filled`: boolean

### Image
- `Url`: string
- `Data`: string
- `Gif`: boolean
- `Delay`: number
- `Position`: Vector2
- `Size`: Vector2
- `Rounding`: number
- `ImageSize`: Vector2

### Quad
- `PointA`: Vector2
- `PointB`: Vector2
- `PointC`: Vector2
- `PointD`: Vector2
- `Thickness`: number
- `Filled`: boolean

### Polyline
- `Points`: Array<Vector2>
- `Thickness`: number
- `Filled`: boolean
