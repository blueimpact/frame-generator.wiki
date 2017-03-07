- A: Foreground
- B: Foreground negated
- C: B thicken by Morphology Operations
- D: C flood-filled from the center point
- E: D subtract C
- F: Sample image, applied A as a foreground, E as a mask

A  
![A](https://github.com/blueimpact/frame-generator/wiki/images/A.png)

B  
![B](https://github.com/blueimpact/frame-generator/wiki/images/B.png)

C  
![C](https://github.com/blueimpact/frame-generator/wiki/images/C.png)

D  
![D](https://github.com/blueimpact/frame-generator/wiki/images/D.png)

E  
![E](https://github.com/blueimpact/frame-generator/wiki/images/E.png)

F  
![F](https://github.com/blueimpact/frame-generator/wiki/images/F.png)

### ImageMagick commands

#### Creating mask from foreground
- A: src.png
- B: dst-1.png
- C: dst-2.png
- D: dst-3.png
- E: dst-4.png

```
convert src.png \( +clone -alpha extract \) \( +clone -alpha off -morphology dilate disk:3.0 -blur 2x2 \) \( +clone -fill white -fuzz 50% -draw 'color 300,300 floodfill' \) dst.png
composite dst-3.png -compose minus_dst dst-2.png dst-4.png
```

#### Applying foreground and mask as a frame

- A: foreground.png
- E: mask.png
- F: dst.png
```
convert src.jpg mask.png -alpha off -compose CopyOpacity -composite foreground.png -compose Over -composite dst.png
```