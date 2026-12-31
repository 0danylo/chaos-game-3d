# Chaos game in 3D

The chaos game played with the corners of a solid: pick a corner at random, move part of the way
to it, leave a dot, and repeat. Live at https://0danylo.github.io/chaos-game-3d/. The 2D version
is https://github.com/0danylo/chaos-game.

`index.html` is the whole page; open it directly, no server needed. It requires WebGL 2.

- **Shapes:** tetrahedron, cube, octahedron, dodecahedron, icosahedron, square pyramid,
  cuboctahedron, truncated tetrahedron, truncated cube and icosidodecahedron, with extra points at
  edge midpoints, face centers or the center. The Mosely snowflake is a cube cut into 27 without
  its 8 corners: a fixed set of 19 points, so it takes no extra ones. Each move goes 1/jump of the way. A cube with edge
  midpoints at jump 1.5 is the Menger sponge. The icosahedron flake's jump is the golden ratio and
  the dodecahedron flake's 1 / (1 - 1 / (2 + golden ratio)), not rounded; a link that gives one of
  them rounded (like 1.618) opens the example. The truncated cube's (2 - 1/sqrt(2)) and the
  icosidodecahedron's (golden ratio squared over 2) are exact too. A typed jump keeps every digit. Its box is wider
  than the others, always shows its arrows, and widens for up to 10 decimals; the arrows step by
  0.0001.
- **Rules:** any vertex, no repeats, or no neighbors (never a vertex at the shortest distance from
  the last one).
- **Looks:** Dots draws every point as a small round dot; where dots overlap the brightest
  shows, which with depth shading is the nearest. Glow counts the points in each square of a grid
  (the picture's size on the screen when the page opens, in device pixels, by default, or that
  times 1/2, 3/4, 3/2 or 2, within 200 to 3000 squares), with linear or log brightness, then
  scales the grid to the screen. Depth shading dims points toward the back in both.
- **Outlines** (Dots only): the nearest dot wins each pixel, and a pixel turns black where the
  pixels around it show points well in front of it (15 pixel widths or more in depth), so edges
  and holes get a thin black line. Pixels with nearer points most of the way around are gaps
  between the points of a surface and take their color instead.
- **Points:** 1 to 50 million (10 million at first, 5 million on phones). If the graphics card
  runs out of memory, it steps down to fewer.
- **Show edges and vertices:** the solid's edges, plus a dot at every vertex the game picks from,
  added ones included.
- **View:** drag to turn, shift or right drag (or two fingers) to move, scroll or pinch to zoom
  (up to x1,000,000), arrows, +, − and 0 on the keyboard. The shape's center stays within 0.2 of
  the view's middle (1 is the edge); zoomed in, it may go as far as keeps the shape over the
  middle, so it never moves off screen. Spin is off at first.
- **Rotation:** turns the picture about the middle of the view, by a slider, typed degrees
  (clockwise), or twisting two fingers, which starts after 15 degrees so that a plain pinch does
  not turn it. Drags and arrow keys still turn the shape the way they point on the screen.
- **Typing a number:** the picture follows each digit. An unfinished number or one out of range
  waits until Enter is pressed or the box is left. However long it takes, it is one undo step.
- **Typing on a phone:** the picture is held at the top of the page. While a number is typed it is
  small, so the box fits between it and the keyboard; on a phone held sideways only the box does.
  Return or touching a slider closes the keyboard.
- **Seed:** the random seed, typed in or replaced with a random one by New seed.
- **Undo:** Ctrl+Z (Cmd+Z on a Mac) undoes the last change of settings or of the view,
  Ctrl+Shift+Z or Ctrl+Y redoes it. A drag, a burst of scrolling, a key press, Reset view or
  dragging a slider is one change. Spin is not undone.
- **Links:** the address follows the settings as they change, so it can be shared or bookmarked,
  and settings can be given in it, as the Home page does when you click its picture. Keys: `shape` (the solid's name in one
  lowercase word, `pyramid` for the square pyramid and `mosely` for the Mosely snowflake), `mid`, `faces`, `center` (0 or 1), `rule` (any,
  norepeat or noneighbor), `jump`, `seed`, the angles `yaw`, `pitch` and `roll` in radians (turn
  about the vertical axis, then tilt toward the viewer, then turn about the line of sight), and
  for drawing `look` (dots or glow), `points`, `color` (white or vertex), `res` (200 to 3000),
  `scale` (linear or log), `exposure` (0.25 to 6), and `spin`, `edges`, `depth`, `outline` (0 or
  1). Anything left out or unreadable keeps its usual value. The address the page writes has the
  shape and the seed, and drawing settings only when changed; of the view it has only the rotation (`roll`).

## Drawing

A fractal that fills more of space puts fewer points on its near side, so the dots grow with the
fractal's dimension (log of the number of copies over log of 1/scale, with the rules counted
through the growth rate of allowed sequences), from 1 pixel up. 10 million points take under a
second to make. Drawing them is the slow part, so while the view moves only as many points as
keep it smooth are drawn, with bigger dots so it covers about as much, and all of them once it
stops. Bigger dots alone made the moving picture up to 30% darker or 20% brighter depending on
the shape, so once the view is still the page also draws it off screen with the number of
points a moving frame would use, compares the two, and scales the moving frames to the same
brightness (within 4% in tests, 10% for the tetrahedron with outlines at x20). Glow, which
scales to the brightest square, was 30% darker and is now within 16%.

Changing the number of points keeps the ones there: fewer are the first of the same set, and more
are added to it. Zooming in and back out also reuses points already on the graphics card.

## Zoom

Zoomed in past x1.5, the points are made again for each view once it stops moving, all of them
in view, as in the 2D explorer. Every move is "go 1/jump of the way to vertex j", so the point
after the next L moves is `r^L * q + c_w`, where `q` is the point now, `r = 1 - 1/jump`, and
`c_w` depends only on the list `w` of those L picks. The page lists the small copies of the shape
whose bounding spheres reach into the view (a cone through the whole depth of the shape), and
each step of the game moves its point into one of them, picked with the chance the rule gives it.
Points of a view are stored as 16-bit numbers across a box that follows the view's slant: x
and y are measured from the line through the middle of the view, so the box is about one view
wide however far the view is moved off center. (A straight box around an off-center view grows
with the move times the shape's depth; at x3000 that left about 80 steps across the view, and the
points sat on a visible grid.) While the
view moves, a few million points of the whole shape are drawn behind the last view's points, so
no part of it is left empty. In my tests, 10 million points in view took 1.3 to 3 seconds,
x10,000 included. Zooming by 10 at a time to x1,000,000 stayed sharp; the tetrahedron, the
dodecahedron flake and an octahedron took 1.2 to 3 seconds at every step, and the Menger sponge
grew from 4 seconds at x10,000 to 12 at x1,000,000, as the view's thin cone passes through more
of its copies.
