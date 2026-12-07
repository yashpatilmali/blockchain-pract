# Computer Graphics Lab – Experiments 1 to 10

- **College:** Shri Sant Gajanan Maharaj College of Engineering, Shegaon
- **Laboratory:** Computer Graphics Lab (Semester VIII)
- **Lab Manual No.:** SSGMCE/WI/CSE/02/7KS06

All programs are written in **C language** using the **`graphics.h`** library.

## Index

| Exp. | Experiment | CO |
|:----:|------------|:--:|
| 1 | [DDA Line Drawing Algorithm](#experiment-1-dda-line-drawing-algorithm) | CO1 |
| 2 | [Bresenham's Line Drawing Algorithm](#experiment-2-bresenhams-line-drawing-algorithm) | CO1 |
| 3 | [2-D Transformations](#experiment-3-2-d-transformations) | CO2 |
| 4 | [3-D Transformations](#experiment-4-3-d-transformations) | CO3 |
| 5 | [Polygon Fill using Scan Line Algorithm](#experiment-5-polygon-fill-using-scan-line-algorithm) | CO4 |
| 6 | [Bresenham's Circle Drawing Algorithm](#experiment-6-bresenhams-circle-drawing-algorithm) | CO1 |
| 7 | [Hilbert's Curve](#experiment-7-hilberts-curve) | CO3 |
| 8 | [Moving a Circle in Forward Direction](#experiment-8-moving-a-circle-in-forward-direction) | CO4 |
| 9 | [Fill Colour in a Rectangle](#experiment-9-fill-colour-in-a-rectangle) | CO4 |
| 10 | [Moving a Cycle](#experiment-10-moving-a-cycle) | CO4 |

CO1 – Basic graphics primitives · CO2 – 2-D transformations · CO3 – 3-D transformations, curves, projections · CO4 – Visible surface detection and animation

---

## Common Facilities

| Item | Details |
|------|---------|
| Hardware | Computer / Laptop |
| Operating System | Windows |
| Language | C |
| Software | Turbo C++ 3.0 **or** Code::Blocks / Dev-C++ with WinBGIm (`graphics.h`) |

### How to run
- **Turbo C++:** Open the file, check the BGI folder path in `initgraph()` (for example `C:\TURBOC3\BGI`, written as `"C:\\TURBOC3\\BGI"` in code), then press **Ctrl + F9**.
- **Code::Blocks / Dev-C++ (WinBGIm):** Add these linker options, then build and run:
  `-lbgi -lgdi32 -lcomdlg32 -luuid -loleaut32 -lole32`
- In WinBGIm the path in `initgraph()` is ignored, so the same code works in both.
- `delay()` is in `dos.h` in Turbo C++ and already inside `graphics.h` in WinBGIm. That is why `dos.h` is included in the programs that use `delay()`.
- If the graphics window does not open, the BGI path (Turbo C++) or the linker options (Code::Blocks) are usually wrong.

### Screen coordinates
- The top-left corner of the screen is (0, 0).
- X increases to the **right**. Y increases **downwards**.
- A normal graphics screen is 640 × 480 pixels.

### Graphics functions used

| Function | What it does |
|----------|--------------|
| `initgraph(&gd, &gm, path)` | Starts graphics mode (opens the graphics screen) |
| `closegraph()` | Closes graphics mode |
| `putpixel(x, y, color)` | Lights one pixel |
| `line(x1, y1, x2, y2)` | Draws a line between two points |
| `moveto(x, y)` / `lineto(x, y)` | Moves the pen / draws a line from the pen to (x, y) |
| `circle(x, y, r)` | Draws a circle |
| `rectangle(left, top, right, bottom)` | Draws a rectangle |
| `setcolor(c)` | Sets the drawing colour |
| `setfillstyle(style, c)` | Sets the fill pattern and fill colour |
| `floodfill(x, y, border)` | Fills a closed area |
| `fillellipse(x, y, rx, ry)` | Draws a filled ellipse (a circle if rx = ry) |
| `cleardevice()` | Clears the screen |
| `delay(ms)` | Waits for some milliseconds |
| `getmaxx()` / `getmaxy()` | Gives the largest x / y of the screen |
| `outtextxy(x, y, "text")` | Writes text on the graphics screen |
| `getch()` | Waits for a key press |

---

## Experiment 1: DDA Line Drawing Algorithm

### Aim
Write a program to draw line using DDA algorithm.

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `putpixel()`, `abs()`, `getch()`

### Theory
A computer screen is made of tiny dots called **pixels**. To draw a line, we switch ON the pixels that are closest to the real straight line.

**DDA (Digital Differential Analyzer)** starts at the first point and moves towards the second point in small equal steps. It adds the same amount to x and y every time.

**Formulas**
```text
dx    = x2 - x1
dy    = y2 - y1
steps = bigger of abs(dx) and abs(dy)
xinc  = dx / steps
yinc  = dy / steps
```

**Algorithm**
1. Read the end points (x1, y1) and (x2, y2).
2. Find dx, dy and steps.
3. Find xinc and yinc.
4. Start with x = x1, y = y1 and plot the first pixel.
5. Repeat `steps` times: x = x + xinc, y = y + yinc, then plot (round(x), round(y)).

**Example:** (2, 2) to (8, 5) gives dx = 6, dy = 3, steps = 6, xinc = 1, yinc = 0.5

| x | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|
| y (exact) | 2 | 2.5 | 3 | 3.5 | 4 | 4.5 | 5 |
| y (rounded) | 2 | 3 | 3 | 4 | 4 | 5 | 5 |

- Advantage: very simple and easy to understand.
- Disadvantage: uses decimal (float) numbers and rounding, so it is slower than Bresenham's algorithm.

### Code
```c
/* Experiment 1 : Line drawing using DDA algorithm */
#include <stdio.h>
#include <stdlib.h>
#include <graphics.h>
#include <conio.h>

int main()
{
    int gd = DETECT, gm;
    int x1, y1, x2, y2;
    int dx, dy, steps, i;
    float x, y, xinc, yinc;

    printf("Enter first point (x1 y1): ");
    scanf("%d %d", &x1, &y1);
    printf("Enter second point (x2 y2): ");
    scanf("%d %d", &x2, &y2);

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    dx = x2 - x1;
    dy = y2 - y1;

    /* steps = bigger of abs(dx) and abs(dy) */
    if (abs(dx) > abs(dy))
        steps = abs(dx);
    else
        steps = abs(dy);

    xinc = (float)dx / steps;      /* increase in x for each step */
    yinc = (float)dy / steps;      /* increase in y for each step */

    x = x1;
    y = y1;

    for (i = 0; i <= steps; i++)
    {
        putpixel((int)(x + 0.5), (int)(y + 0.5), WHITE);   /* round and plot */
        x = x + xinc;
        y = y + yinc;
    }

    getch();
    closegraph();
    return 0;
}
```

### Result
Sample input:
```text
Enter first point (x1 y1): 100 100
Enter second point (x2 y2): 400 250
```
A straight white line is drawn from (100, 100) to (400, 250) on the graphics screen.

<!-- Add your output screenshot: ![Exp 1 output](images/exp1.png) -->

✅ **Conclusion:** A line was successfully drawn using the DDA algorithm.

---

## Experiment 2: Bresenham's Line Drawing Algorithm

### Aim
Write a program to draw line using Bresenham's algorithm

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `putpixel()`, `abs()`, `getch()`

### Theory
Bresenham's algorithm draws a line using only **whole-number (integer) addition and subtraction**. So it is faster and more accurate than DDA.

At every step the next pixel can be one of two choices: the pixel in the **same row**, or the pixel **one row up/down**. A number called the **decision parameter (p)** tells us which pixel is nearer to the real line.

For a gentle line (dx ≥ dy), x moves by 1 in every step:

```text
dx = abs(x2 - x1)        dy = abs(y2 - y1)
p  = 2*dy - dx           (starting value)

if p < 0   : stay in the same row         ->  p = p + 2*dy
if p >= 0  : move one row up/down         ->  p = p + 2*dy - 2*dx
```

For a steep line (dy > dx) the work of x and y is swapped. The program also handles lines that go left or up by using `sx` and `sy` (each is +1 or -1).

**Example:** (2, 2) to (8, 5) gives dx = 6, dy = 3, p = 0.
Pixels plotted: (2,2) (3,3) (4,3) (5,4) (6,4) (7,5) (8,5). This is the same as DDA, but without any decimal number.

- Advantage: only integer calculation, so it is fast and accurate.
- Disadvantage: a little harder to understand than DDA.

### Code
```c
/* Experiment 2 : Line drawing using Bresenham's algorithm */
#include <stdio.h>
#include <stdlib.h>
#include <graphics.h>
#include <conio.h>

int main()
{
    int gd = DETECT, gm;
    int x1, y1, x2, y2;
    int dx, dy, sx, sy, p, x, y, i;

    printf("Enter first point (x1 y1): ");
    scanf("%d %d", &x1, &y1);
    printf("Enter second point (x2 y2): ");
    scanf("%d %d", &x2, &y2);

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    dx = abs(x2 - x1);
    dy = abs(y2 - y1);
    sx = (x2 >= x1) ? 1 : -1;      /* direction to move in x */
    sy = (y2 >= y1) ? 1 : -1;      /* direction to move in y */
    x = x1;
    y = y1;

    if (dx >= dy)                  /* gentle line : x moves 1 step every time */
    {
        p = 2 * dy - dx;
        for (i = 0; i <= dx; i++)
        {
            putpixel(x, y, WHITE);
            if (p >= 0)
            {
                y = y + sy;
                p = p + 2 * (dy - dx);
            }
            else
                p = p + 2 * dy;
            x = x + sx;
        }
    }
    else                           /* steep line : y moves 1 step every time */
    {
        p = 2 * dx - dy;
        for (i = 0; i <= dy; i++)
        {
            putpixel(x, y, WHITE);
            if (p >= 0)
            {
                x = x + sx;
                p = p + 2 * (dx - dy);
            }
            else
                p = p + 2 * dx;
            y = y + sy;
        }
    }

    getch();
    closegraph();
    return 0;
}
```

### Result
Sample input:
```text
Enter first point (x1 y1): 100 100
Enter second point (x2 y2): 400 250
```
A straight white line is drawn from (100, 100) to (400, 250). It looks the same as the DDA line, but it was made with integer calculation only.

<!-- Add your output screenshot: ![Exp 2 output](images/exp2.png) -->

✅ **Conclusion:** A line was successfully drawn using Bresenham's algorithm.

---

## Experiment 3: 2-D Transformations

### Aim
Write a program for 2-D transformations, a) Scaling b) Translation c) Rotation

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `line()`, `setcolor()`, `outtextxy()`, `sin()`, `cos()`

### Theory
A **transformation** changes the position, size or direction of a shape by changing the coordinates of its points.

| Transformation | What it does | Formula |
|----------------|--------------|---------|
| Translation | Moves the shape | x' = x + tx, y' = y + ty |
| Scaling | Makes the shape bigger or smaller | x' = x × sx, y' = y × sy |
| Rotation | Turns the shape by angle θ about the origin | x' = x·cosθ − y·sinθ, y' = x·sinθ + y·cosθ |

- `tx`, `ty` = how far to move in the x and y directions.
- `sx`, `sy` = scale factors. More than 1 makes it bigger, less than 1 makes it smaller.
- A positive angle turns the shape **anticlockwise**.
- Scaling and rotation are done about the origin (0, 0). If the shape is not at the origin, it also shifts.

**Matrix form (homogeneous coordinates)**
```text
Translation          Scaling             Rotation
| 1  0  tx |         | sx  0   0 |       | cosθ  -sinθ  0 |
| 0  1  ty |         | 0   sy  0 |       | sinθ   cosθ  0 |
| 0  0  1  |         | 0   0   1 |       |  0      0    1 |
```

**In the program:** the origin (0, 0) is placed at the **centre of the screen** and Y points **up**, like graph paper. So screen x = cx + x and screen y = cy − y. The original triangle is drawn in white and the new triangle in yellow.

### Code
```c
/* Experiment 3 : 2-D transformations (Scaling, Translation, Rotation) */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>
#include <math.h>

#define PI 3.14159265

int cx, cy;                        /* centre of the screen = origin (0,0) */

/* draw a triangle. Points are in graph coordinates (Y upwards) */
void drawTriangle(float p[3][2], int color)
{
    int i, j;

    setcolor(color);
    for (i = 0; i < 3; i++)
    {
        j = (i + 1) % 3;
        line(cx + (int)p[i][0], cy - (int)p[i][1],
             cx + (int)p[j][0], cy - (int)p[j][1]);
    }
}

int main()
{
    int gd = DETECT, gm;
    int i, choice;
    float p[3][2], q[3][2];        /* p = original points, q = new points */
    float sx, sy, tx, ty, angle, rad;

    printf("Enter the 3 corners of the triangle (x y) from the screen centre:\n");
    for (i = 0; i < 3; i++)
    {
        printf("Point %d : ", i + 1);
        scanf("%f %f", &p[i][0], &p[i][1]);
    }

    printf("\n1. Scaling\n2. Translation\n3. Rotation\n");
    printf("Enter your choice: ");
    scanf("%d", &choice);

    switch (choice)
    {
    case 1:                                    /* scaling */
        printf("Enter scaling factors sx sy: ");
        scanf("%f %f", &sx, &sy);
        for (i = 0; i < 3; i++)
        {
            q[i][0] = p[i][0] * sx;
            q[i][1] = p[i][1] * sy;
        }
        break;

    case 2:                                    /* translation */
        printf("Enter translation distances tx ty: ");
        scanf("%f %f", &tx, &ty);
        for (i = 0; i < 3; i++)
        {
            q[i][0] = p[i][0] + tx;
            q[i][1] = p[i][1] + ty;
        }
        break;

    case 3:                                    /* rotation */
        printf("Enter rotation angle (in degrees): ");
        scanf("%f", &angle);
        rad = angle * PI / 180.0;              /* degrees to radians */
        for (i = 0; i < 3; i++)
        {
            q[i][0] = p[i][0] * cos(rad) - p[i][1] * sin(rad);
            q[i][1] = p[i][0] * sin(rad) + p[i][1] * cos(rad);
        }
        break;

    default:
        printf("Wrong choice!");
        getch();
        return 0;
    }

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");
    cx = getmaxx() / 2;
    cy = getmaxy() / 2;

    setcolor(DARKGRAY);                        /* X axis and Y axis */
    line(0, cy, getmaxx(), cy);
    line(cx, 0, cx, getmaxy());

    drawTriangle(p, WHITE);                    /* original triangle */
    drawTriangle(q, YELLOW);                   /* triangle after transformation */

    setcolor(WHITE);
    outtextxy(10, 10, "White = Original, Yellow = After transformation");

    getch();
    closegraph();
    return 0;
}
```

### Result
Triangle used in all runs:
```text
Point 1 : 20 20
Point 2 : 80 20
Point 3 : 50 70
```

| Choice | Input | What you see on the screen |
|--------|-------|----------------------------|
| 1 – Scaling | `2 2` | Yellow triangle is 2 times bigger and farther from the centre |
| 2 – Translation | `100 50` | Yellow triangle moves 100 units right and 50 units up |
| 3 – Rotation | `45` | Yellow triangle is turned 45° anticlockwise about the centre |

<!-- Add your output screenshot: ![Exp 3 output](images/exp3.png) -->

✅ **Conclusion:** Scaling, translation and rotation of a 2-D object were done successfully.

---

## Experiment 4: 3-D Transformations

### Aim
Write a program for 3-D transformations, a) Scaling b) Translation c) Rotation

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `line()`, `setcolor()`, `outtextxy()`, `sin()`, `cos()`

### Theory
A 3-D point has three values (x, y, z). The ideas are the same as in 2-D, with one extra value z.

| Transformation | Formula |
|----------------|---------|
| Translation | x' = x + tx, y' = y + ty, z' = z + tz |
| Scaling | x' = x × sx, y' = y × sy, z' = z × sz |
| Rotation about Z axis | x' = x·cosθ − y·sinθ, y' = x·sinθ + y·cosθ, z' = z |
| Rotation about X axis | y' = y·cosθ − z·sinθ, z' = y·sinθ + z·cosθ, x' = x |
| Rotation about Y axis | x' = x·cosθ + z·sinθ, z' = −x·sinθ + z·cosθ, y' = y |

**Matrix form (4 × 4)**
```text
Translation              Scaling
| 1  0  0  tx |          | sx  0   0   0 |
| 0  1  0  ty |          | 0   sy  0   0 |
| 0  0  1  tz |          | 0   0   sz  0 |
| 0  0  0  1  |          | 0   0   0   1 |
```

**Showing 3-D on a 2-D screen (projection):** the screen is flat, so every 3-D point is converted to a 2-D point. This program uses a simple **oblique projection**:

```text
screen x = x - 0.35 * z
screen y = y - 0.35 * z
```

**Object:** a cube with 8 corners and 12 edges, side 80, placed at the origin. The original cube is drawn in white and the transformed cube in yellow.

### Code
```c
/* Experiment 4 : 3-D transformations (Scaling, Translation, Rotation) */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>
#include <math.h>

#define PI 3.14159265

int cx, cy;                           /* centre of screen = origin */

/* a cube has 8 corners (0 to 7) and 12 edges; each edge joins 2 corners */
int edge[12][2] = {
    {0,1}, {1,2}, {2,3}, {3,0},       /* back face  */
    {4,5}, {5,6}, {6,7}, {7,4},       /* front face */
    {0,4}, {1,5}, {2,6}, {3,7}        /* side edges */
};

/* change 3-D point (x,y,z) into 2-D screen point (*sx, *sy) */
void project(float x, float y, float z, int *sx, int *sy)
{
    *sx = cx + (int)(x - 0.35 * z);
    *sy = cy - (int)(y - 0.35 * z);
}

void drawCube(float v[8][3], int color)
{
    int i, a, b, x1, y1, x2, y2;

    setcolor(color);
    for (i = 0; i < 12; i++)
    {
        a = edge[i][0];
        b = edge[i][1];
        project(v[a][0], v[a][1], v[a][2], &x1, &y1);
        project(v[b][0], v[b][1], v[b][2], &x2, &y2);
        line(x1, y1, x2, y2);
    }
}

int main()
{
    int gd = DETECT, gm;
    int i, choice, axis;
    float x, y, z;
    float sx, sy, sz, tx, ty, tz, angle, rad;
    float p[8][3] = {                                          /* original cube */
        {-40,-40,-40}, {40,-40,-40}, {40,40,-40}, {-40,40,-40},   /* back  */
        {-40,-40, 40}, {40,-40, 40}, {40,40, 40}, {-40,40, 40}    /* front */
    };
    float q[8][3];                                             /* new cube */

    printf("1. Scaling\n2. Translation\n3. Rotation\n");
    printf("Enter your choice: ");
    scanf("%d", &choice);

    switch (choice)
    {
    case 1:                                        /* scaling */
        printf("Enter scaling factors sx sy sz: ");
        scanf("%f %f %f", &sx, &sy, &sz);
        for (i = 0; i < 8; i++)
        {
            q[i][0] = p[i][0] * sx;
            q[i][1] = p[i][1] * sy;
            q[i][2] = p[i][2] * sz;
        }
        break;

    case 2:                                        /* translation */
        printf("Enter translation distances tx ty tz: ");
        scanf("%f %f %f", &tx, &ty, &tz);
        for (i = 0; i < 8; i++)
        {
            q[i][0] = p[i][0] + tx;
            q[i][1] = p[i][1] + ty;
            q[i][2] = p[i][2] + tz;
        }
        break;

    case 3:                                        /* rotation */
        printf("Rotate about which axis? (1 = X, 2 = Y, 3 = Z): ");
        scanf("%d", &axis);
        printf("Enter angle in degrees: ");
        scanf("%f", &angle);
        rad = angle * PI / 180.0;
        for (i = 0; i < 8; i++)
        {
            x = p[i][0];
            y = p[i][1];
            z = p[i][2];
            if (axis == 1)                         /* about X axis */
            {
                q[i][0] = x;
                q[i][1] = y * cos(rad) - z * sin(rad);
                q[i][2] = y * sin(rad) + z * cos(rad);
            }
            else if (axis == 2)                    /* about Y axis */
            {
                q[i][0] = x * cos(rad) + z * sin(rad);
                q[i][1] = y;
                q[i][2] = -x * sin(rad) + z * cos(rad);
            }
            else                                   /* about Z axis */
            {
                q[i][0] = x * cos(rad) - y * sin(rad);
                q[i][1] = x * sin(rad) + y * cos(rad);
                q[i][2] = z;
            }
        }
        break;

    default:
        printf("Wrong choice!");
        getch();
        return 0;
    }

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");
    cx = getmaxx() / 2;
    cy = getmaxy() / 2;

    setcolor(DARKGRAY);                            /* X axis and Y axis */
    line(0, cy, getmaxx(), cy);
    line(cx, 0, cx, getmaxy());

    drawCube(p, WHITE);                            /* original cube */
    drawCube(q, YELLOW);                           /* cube after transformation */

    setcolor(WHITE);
    outtextxy(10, 10, "White = Original, Yellow = After transformation");

    getch();
    closegraph();
    return 0;
}
```

### Result

| Choice | Input | What you see on the screen |
|--------|-------|----------------------------|
| 1 – Scaling | `1.5 1.5 1.5` | Yellow cube is 1.5 times bigger than the white cube |
| 2 – Translation | `100 50 0` | Yellow cube moves 100 units right and 50 units up |
| 3 – Rotation | axis `2`, angle `30` | Yellow cube is turned 30° about the Y axis |

<!-- Add your output screenshot: ![Exp 4 output](images/exp4.png) -->

✅ **Conclusion:** Scaling, translation and rotation of a 3-D object (cube) were done successfully.

---

## Experiment 5: Polygon Fill using Scan Line Algorithm

### Aim
Write program to fill polygon using scan line algorithm.

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `line()`, `setcolor()`, `delay()`

### Theory
Imagine a horizontal line called a **scan line** moving from the top of the polygon to the bottom. For every scan line we do three things:

1. Find the points where the scan line cuts the edges of the polygon.
2. Sort these x values from left to right.
3. Fill (draw a line) between the 1st and 2nd point, the 3rd and 4th point, and so on. This is the **odd-even rule**: the part between the 1st and 2nd cut is inside the polygon, between the 2nd and 3rd is outside, between the 3rd and 4th is inside again.

**Where does the scan line cut an edge?** For an edge from (x1, y1) to (x2, y2):
```text
x = x1 + (y - y1) * (x2 - x1) / (y2 - y1)
```

**Special cases**
- Horizontal edges are skipped.
- At a corner where two edges meet, the cut would be counted twice. So an edge is counted only when `y1 <= y < y2` (its upper end is counted, its lower end is not).

### Code
```c
/* Experiment 5 : Polygon filling using scan line algorithm */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>
#include <dos.h>

/* draw the border of the polygon */
void drawPolygon(int px[], int py[], int n)
{
    int i, j;

    for (i = 0; i < n; i++)
    {
        j = (i + 1) % n;                 /* next corner (last joins first) */
        line(px[i], py[i], px[j], py[j]);
    }
}

int main()
{
    int gd = DETECT, gm;
    int px[20], py[20];                  /* corners of the polygon */
    int xint[20];                        /* x values where the scan line cuts edges */
    int n, i, j, y, ymin, ymax, count, temp;
    int x1, y1, x2, y2;

    printf("Enter number of corners (3 to 15): ");
    scanf("%d", &n);
    for (i = 0; i < n; i++)
    {
        printf("Enter x y of corner %d: ", i + 1);
        scanf("%d %d", &px[i], &py[i]);
    }

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    setcolor(WHITE);
    drawPolygon(px, py, n);

    /* find the top-most and bottom-most y */
    ymin = ymax = py[0];
    for (i = 1; i < n; i++)
    {
        if (py[i] < ymin) ymin = py[i];
        if (py[i] > ymax) ymax = py[i];
    }

    setcolor(YELLOW);
    for (y = ymin; y <= ymax; y++)       /* move the scan line down */
    {
        count = 0;

        /* step 1 : find where this scan line cuts each edge */
        for (i = 0; i < n; i++)
        {
            j = (i + 1) % n;
            x1 = px[i];  y1 = py[i];
            x2 = px[j];  y2 = py[j];

            if (y1 == y2)                /* skip horizontal edge */
                continue;

            if (y1 > y2)                 /* make (x1,y1) the upper end of the edge */
            {
                temp = x1;  x1 = x2;  x2 = temp;
                temp = y1;  y1 = y2;  y2 = temp;
            }

            if (y >= y1 && y < y2)       /* does the edge cross this scan line? */
            {
                xint[count] = (int)(x1 + (float)(y - y1) * (x2 - x1) / (y2 - y1) + 0.5);
                count++;
            }
        }

        /* step 2 : sort the x values (small to big) */
        for (i = 0; i < count - 1; i++)
            for (j = 0; j < count - 1 - i; j++)
                if (xint[j] > xint[j + 1])
                {
                    temp = xint[j];
                    xint[j] = xint[j + 1];
                    xint[j + 1] = temp;
                }

        /* step 3 : fill between pairs of x values */
        for (i = 0; i + 1 < count; i += 2)
            line(xint[i], y, xint[i + 1], y);

        delay(10);                       /* small wait so we can watch the filling */
    }

    setcolor(WHITE);
    drawPolygon(px, py, n);              /* draw the border again on top */

    getch();
    closegraph();
    return 0;
}
```

### Result
Sample input (a pentagon):
```text
Enter number of corners (3 to 15): 5
Enter x y of corner 1: 200 80
Enter x y of corner 2: 320 160
Enter x y of corner 3: 280 300
Enter x y of corner 4: 120 300
Enter x y of corner 5: 80 160
```
The polygon border is drawn in white. Then it is filled with yellow lines, one scan line at a time from top to bottom.

<!-- Add your output screenshot: ![Exp 5 output](images/exp5.png) -->

✅ **Conclusion:** The polygon was successfully filled using the scan line algorithm.

---

## Experiment 6: Bresenham's Circle Drawing Algorithm

### Aim
Write a program to draw circle using Bresenham's algorithm.

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `putpixel()`, `getch()`

### Theory
A circle is the set of all points that are at the same distance **r** (radius) from the centre (xc, yc).

Bresenham's circle algorithm uses only integer calculation. It also uses **8-way symmetry**. We calculate points for only one-eighth of the circle (from the top, where x = 0, until x = y). The other 7 points come from symmetry:

```text
(x, y)  (-x, y)  (x, -y)  (-x, -y)  (y, x)  (-y, x)  (y, -x)  (-y, -x)
(each of these is added to the centre (xc, yc) before plotting)
```

**Algorithm**
1. Read the centre (xc, yc) and the radius r.
2. Start at x = 0, y = r and set the decision parameter d = 3 − 2r.
3. Plot the 8 symmetric points.
4. Update d and the points:
```text
if d < 0 :  d = d + 4*x + 6                    (y stays the same)
else     :  d = d + 4*(x - y) + 10 , y = y - 1
then x = x + 1
```
5. Repeat steps 3 and 4 while x ≤ y.

### Code
```c
/* Experiment 6 : Circle drawing using Bresenham's algorithm */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>

/* plot the 8 symmetric points of the circle */
void plot8(int xc, int yc, int x, int y)
{
    putpixel(xc + x, yc + y, WHITE);
    putpixel(xc - x, yc + y, WHITE);
    putpixel(xc + x, yc - y, WHITE);
    putpixel(xc - x, yc - y, WHITE);
    putpixel(xc + y, yc + x, WHITE);
    putpixel(xc - y, yc + x, WHITE);
    putpixel(xc + y, yc - x, WHITE);
    putpixel(xc - y, yc - x, WHITE);
}

int main()
{
    int gd = DETECT, gm;
    int xc, yc, r, x, y, d;

    printf("Enter centre of circle (xc yc): ");
    scanf("%d %d", &xc, &yc);
    printf("Enter radius: ");
    scanf("%d", &r);

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    x = 0;
    y = r;
    d = 3 - 2 * r;                   /* first decision parameter */

    while (x <= y)
    {
        plot8(xc, yc, x, y);

        if (d < 0)
            d = d + 4 * x + 6;
        else
        {
            d = d + 4 * (x - y) + 10;
            y--;
        }
        x++;
    }

    getch();
    closegraph();
    return 0;
}
```

### Result
Sample input:
```text
Enter centre of circle (xc yc): 320 240
Enter radius: 100
```
A white circle of radius 100 is drawn at the centre of the screen.

<!-- Add your output screenshot: ![Exp 6 output](images/exp6.png) -->

✅ **Conclusion:** A circle was successfully drawn using Bresenham's algorithm.

---

## Experiment 7: Hilbert's Curve

### Aim
Write a program to draw following type of curve-Hilbert's Curve.

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `moveto()`, `lineto()`, `setcolor()`, `getch()`

### Theory
The **Hilbert curve** is a famous **fractal** curve. It was given by the mathematician David Hilbert. It passes through every cell of a 2ⁿ × 2ⁿ grid exactly once, and it never crosses itself.

**How it is built**
- **Order 1** is a simple "U" shape (3 lines):
```text
S ──┐
    │
E ──┘      S = start, E = end
```
- **Order n** is made of **four copies of order n−1**, joined by 3 lines. The 1st and the 4th copies are turned (flipped) and the middle two copies are in the same direction.

| Order | Lines drawn |
|:-----:|:-----------:|
| 1 | 3 |
| 2 | 15 |
| 3 | 63 |
| n | 4ⁿ − 1 |

**How the program works** (recursion)
- `drawStep(j)` moves the pen one step in direction j (1 = up, 2 = right, 3 = down, 4 = left) and draws a line.
- `hilbert(rt, dn, lf, up, i)` draws a curve of order `i`. It calls itself 4 times for order `i-1` and draws 3 joining lines: right, down, left.
- For the 1st and 4th small curves the direction names are swapped. This is how those curves get turned.
- Step length `h = 400 / (2^n - 1)` so that the whole curve fits on the screen.

### Code
```c
/* Experiment 7 : Hilbert's curve */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>

int x, y, h;                  /* pen position (x, y) and length of one step h */

/* move the pen one step and draw a line
   1 = up, 2 = right, 3 = down, 4 = left */
void drawStep(int j)
{
    if (j == 1) y = y - h;
    if (j == 2) x = x + h;
    if (j == 3) y = y + h;
    if (j == 4) x = x - h;
    lineto(x, y);
}

/* rt, dn, lf, up = which direction is "right", "down", "left", "up" for this curve
   i = order of the curve */
void hilbert(int rt, int dn, int lf, int up, int i)
{
    if (i > 0)
    {
        hilbert(dn, rt, up, lf, i - 1);     /* 1st small curve (turned) */
        drawStep(rt);
        hilbert(rt, dn, lf, up, i - 1);     /* 2nd small curve */
        drawStep(dn);
        hilbert(rt, dn, lf, up, i - 1);     /* 3rd small curve */
        drawStep(lf);
        hilbert(up, lf, dn, rt, i - 1);     /* 4th small curve (turned) */
    }
}

int main()
{
    int gd = DETECT, gm;
    int n, i, parts;

    printf("Enter order of the Hilbert curve (1 to 7): ");
    scanf("%d", &n);
    if (n < 1 || n > 7)
    {
        printf("Please enter a number from 1 to 7.");
        getch();
        return 0;
    }

    parts = 1;
    for (i = 0; i < n; i++)
        parts = parts * 2;                  /* parts = 2^n */

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    h = 400 / (parts - 1);                  /* step length so the curve fits the screen */
    x = 120;                                /* starting point (top-left of the curve) */
    y = 40;

    setcolor(YELLOW);
    moveto(x, y);
    hilbert(2, 3, 4, 1, n);                 /* right=2, down=3, left=4, up=1 */

    getch();
    closegraph();
    return 0;
}
```

### Result
Sample input:
```text
Enter order of the Hilbert curve (1 to 7): 3
```
A yellow Hilbert curve of order 3 (63 lines) is drawn. It starts at the top-left corner, fills the whole square without crossing itself, and ends at the bottom-left corner. Try order 1, 2, 4 and 5 to see how the pattern grows.

<!-- Add your output screenshot: ![Exp 7 output](images/exp7.png) -->

✅ **Conclusion:** Hilbert's curve was successfully drawn using recursion.

---

## Experiment 8: Moving a Circle in Forward Direction

### Aim
Write a program to move circle to forward direction.

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `fillellipse()`, `setfillstyle()`, `cleardevice()`, `delay()`

### Theory
**Animation** means showing many pictures one after another very quickly. Each picture is a little different from the previous one, so our eyes see smooth movement.

**Steps to move the circle**
1. Draw the circle at position x.
2. Wait for a short time (`delay`).
3. Clear the screen.
4. Increase x by 5 and go to step 1. Stop when the circle reaches the right edge.

Moving an object is a **translation**: new x = old x + dx, and y stays the same, so the circle moves forward (to the right).

`fillellipse(x, y, r, r)` draws an ellipse with equal radii, which is a circle, and fills it with the colour chosen by `setfillstyle()`.

### Code
```c
/* Experiment 8 : Move a circle in forward direction */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>
#include <dos.h>

int main()
{
    int gd = DETECT, gm;
    int x, y, r;

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    r = 30;                                   /* radius of the circle */
    y = getmaxy() / 2;                        /* circle moves along the middle of the screen */

    for (x = r; x <= getmaxx() - r; x = x + 5)
    {
        cleardevice();                        /* clear the old picture */

        setcolor(WHITE);
        line(0, y + r, getmaxx(), y + r);     /* ground line */

        setfillstyle(SOLID_FILL, RED);
        fillellipse(x, y, r, r);              /* circle at the new position */

        delay(30);                            /* wait 30 milliseconds */
    }

    getch();
    closegraph();
    return 0;
}
```

### Result
A red circle starts at the left side of the screen and moves smoothly to the right on a white ground line. It stops at the right edge. A little flicker is normal because the screen is cleared for every picture.

<!-- Add your output screenshot: ![Exp 8 output](images/exp8.png) -->

✅ **Conclusion:** A circle was successfully moved in the forward direction.

---

## Experiment 9: Fill Colour in a Rectangle

### Aim
Write a program to fill colour in rectangle.

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `rectangle()`, `setfillstyle()`, `floodfill()`

### Theory
- `rectangle(left, top, right, bottom)` draws a rectangle. (left, top) is the upper-left corner and (right, bottom) is the lower-right corner.
- `setfillstyle(pattern, colour)` chooses how the area will be filled.
- `floodfill(x, y, border)` fills a closed area. It starts from a point (x, y) **inside** the shape and spreads to the neighbouring pixels until it reaches the **border colour**. So the border colour given to `floodfill()` must be the same as the colour used to draw the rectangle.
- Another way is `bar(left, top, right, bottom)`, which draws a ready-filled rectangle.

**Colour numbers**

| No. | Colour | No. | Colour |
|:---:|--------|:---:|--------|
| 0 | BLACK | 8 | DARKGRAY |
| 1 | BLUE | 9 | LIGHTBLUE |
| 2 | GREEN | 10 | LIGHTGREEN |
| 3 | CYAN | 11 | LIGHTCYAN |
| 4 | RED | 12 | LIGHTRED |
| 5 | MAGENTA | 13 | LIGHTMAGENTA |
| 6 | BROWN | 14 | YELLOW |
| 7 | LIGHTGRAY | 15 | WHITE |

**Fill patterns:** `SOLID_FILL` (full colour), `LINE_FILL` (horizontal lines), `SLASH_FILL` (slanting lines), `HATCH_FILL` (light hatch), `XHATCH_FILL` (cross hatch). Change `SOLID_FILL` in the program to try them.

### Code
```c
/* Experiment 9 : Fill colour in a rectangle */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>

int main()
{
    int gd = DETECT, gm;
    int left, top, right, bottom, color;

    printf("Enter left, top, right, bottom of the rectangle: ");
    scanf("%d %d %d %d", &left, &top, &right, &bottom);
    printf("Enter fill colour number (1 to 14): ");
    scanf("%d", &color);

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    setcolor(WHITE);                               /* border colour */
    rectangle(left, top, right, bottom);

    setfillstyle(SOLID_FILL, color);               /* fill pattern and fill colour */
    floodfill((left + right) / 2, (top + bottom) / 2, WHITE);   /* start from the centre */

    getch();
    closegraph();
    return 0;
}
```

### Result
Sample input:
```text
Enter left, top, right, bottom of the rectangle: 100 100 300 200
Enter fill colour number (1 to 14): 4
```
A rectangle with a white border is drawn and completely filled with **red** colour.

<!-- Add your output screenshot: ![Exp 9 output](images/exp9.png) -->

✅ **Conclusion:** The rectangle was successfully filled with colour.

---

## Experiment 10: Moving a Cycle

### Aim
Write a program for moving a cycle

### Facilities
- Computer with Turbo C++ / Code::Blocks (`graphics.h`)
- Functions used: `circle()`, `line()`, `cleardevice()`, `delay()`, `sin()`, `cos()`

### Theory
A cycle is made of simple shapes:
- 2 **circles** for the wheels
- **lines** for the frame, seat, handle, spokes and pedal

**Drawing:** the whole cycle is drawn by one function `cycle(x, y, angle)`. Every part is placed **relative to (x, y)**, the centre of the back wheel. So if we change x, the whole cycle moves.

**Moving:** the idea is the same as Experiment 8.
1. Draw the cycle at x.
2. Wait (`delay`).
3. Clear the screen.
4. Increase x and draw again.

**Rolling wheels:** the `angle` is increased a little in every picture, so the spokes and the pedal turn while the cycle moves. A spoke end point is calculated as:
```text
(cx + r*cos(a), cy + r*sin(a))     and     (cx - r*cos(a), cy - r*sin(a))
```

### Code
```c
/* Experiment 10 : Moving cycle */
#include <stdio.h>
#include <graphics.h>
#include <conio.h>
#include <math.h>
#include <dos.h>

#define PI 3.14159265

/* draw one wheel : tyre, hub and 6 spokes. 'angle' turns the spokes */
void wheel(int cx, int cy, int r, int angle)
{
    int i;
    float a;

    circle(cx, cy, r);                      /* tyre */
    circle(cx, cy, 3);                      /* hub  */
    for (i = 0; i < 3; i++)                 /* 3 lines = 6 spokes */
    {
        a = (angle + i * 60) * PI / 180.0;
        line(cx - (int)(r * cos(a)), cy - (int)(r * sin(a)),
             cx + (int)(r * cos(a)), cy + (int)(r * sin(a)));
    }
}

/* draw the full cycle. (x, y) = centre of the back wheel */
void cycle(int x, int y, int angle)
{
    int r = 30;                             /* wheel radius */
    float a;

    setcolor(WHITE);
    wheel(x, y, r, angle);                  /* back wheel  */
    wheel(x + 90, y, r, angle);             /* front wheel */

    setcolor(YELLOW);
    line(x, y, x + 42, y + 4);              /* back wheel to pedal */
    line(x, y, x + 30, y - 48);             /* seat stay           */
    line(x + 42, y + 4, x + 30, y - 48);    /* seat tube           */
    line(x + 30, y - 48, x + 78, y - 50);   /* top tube            */
    line(x + 42, y + 4, x + 78, y - 50);    /* down tube           */
    line(x + 90, y, x + 78, y - 50);        /* front fork          */

    line(x + 22, y - 50, x + 38, y - 50);   /* seat                */
    line(x + 78, y - 50, x + 74, y - 60);   /* handle stem         */
    line(x + 74, y - 60, x + 86, y - 60);   /* handle bar          */

    a = angle * PI / 180.0;                 /* pedal turns with the wheel */
    line(x + 42, y + 4,
         x + 42 + (int)(10 * cos(a)), y + 4 + (int)(10 * sin(a)));
}

int main()
{
    int gd = DETECT, gm;
    int x, y, angle;

    initgraph(&gd, &gm, "C:\\TURBOC3\\BGI");

    y = getmaxy() / 2;
    angle = 0;

    for (x = 30; x < getmaxx() - 130; x = x + 4)
    {
        cleardevice();                          /* clear old picture */
        setcolor(WHITE);
        line(0, y + 31, getmaxx(), y + 31);     /* road */
        cycle(x, y, angle);                     /* cycle at new position */
        angle = angle + 8;                      /* turn wheels a little */
        delay(40);
    }

    getch();
    closegraph();
    return 0;
}
```

### Result
A cycle with a yellow frame and white wheels starts at the left side of the screen and rides to the right along a road line. The spokes and the pedal keep turning, so the wheels look like they are rolling. It stops near the right edge.

<!-- Add your output screenshot: ![Exp 10 output](images/exp10.png) -->

✅ **Conclusion:** A moving cycle was successfully created using basic shapes and animation.