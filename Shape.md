# Api to shape module

Import it like this:
```go
import (
    "github.com/dimkauzh/webzen/src/webzen/draw"
)
```

## Structs
```go
type Rect struct {
  x float64
  y float64
  width float64
  height float64
  color [4]int

}
```

## Functions
```go
func NewRect(x, y, width, height float64, color [4]int) -> Rect
func (r *Rect) Draw()
```
