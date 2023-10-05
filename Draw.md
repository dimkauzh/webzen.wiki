# Api to draw module

Import it like this:
```go
import (
    "github.com/dimkauzh/webzen/src/webzen/draw"
)
```

## Functions
```go

draw.FillBackground(color [4]int)
draw.DrawText(text string, size, x, y int)
draw.DrawRect(width, height, x, y float64, color [4]int)
draw.SetPixel(x, y float64, color [4]int)

```