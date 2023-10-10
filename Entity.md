# Api to entity

Import it like this:

```go
import (
    "github.com/dimkauzh/webzen/src/webzen/entity"
)
```

## Structs

```go
type Entity struct {
  x      int
  y      int
  width  int
  height int
  image  image.Image
  rect   rect.Rect
}
```

## Functions

```go
NewEntity(x int, y int, width int, height int) -> Entity 
(e *Entity) SetImage(image image.Image)
(e *Entity) SetRect(rect rect.Rect)
```