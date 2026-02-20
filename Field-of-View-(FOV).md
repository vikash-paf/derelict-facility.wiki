
# Lecture: Discrete Geometry & The "Lighthouse" Problem

## 1. The Engineering Problem: The Grid vs. The Real World

In the real world, light travels in perfectly straight lines. If you look at a wall, photons travel from the wall to your eye.

In your game, you don't have a "real world." You have a **2D Grid of Memory (`[]Tile`)**.
You have a player at `(X: 10, Y: 10)`.
You have a wall at `(X: 15, Y: 12)`.

**The Problem:** How do you mathematically determine if the player can see the wall?

You need to draw a line between them. But grids don't allow "lines." They only allow stepping from one integer coordinate to the next. You can't be at `X: 10.5`.

## 2. The Solution: Bresenham's Line Algorithm (1962)

Jack Bresenham worked at IBM. He needed to make a mechanical plotter draw a straight line. The plotter could only move strictly Up, Down, Left, or Right. It could not move diagonally in "half steps."

He invented an algorithm that uses **pure integer math** (no slow floating-point numbers) to decide which pixels to fill to approximate a straight line.

### How It Works (The Intuition)

Imagine you are standing at Point A and want to walk to Point B.
Point B is **10 steps to the East** and **2 steps to the North**.

This is a "shallow" slope. You know you need to walk East a lot, and occasionally step North.

Bresenham's algorithm sets up an **"Error Counter"**:
1.  Take a step East.
2.  Add the slope (rise/run) to the Error Counter.
3.  **Check the Error:** Is the error too big? (Did we drift too far away from the ideal line?)
    *   **No:** Keep walking East.
    *   **Yes:** Step North to correct the error, then reset the counter.

By doing this, the computer calculates the "pixels" (or Tiles) that form the straightest possible line between two points on a grid.

---

## 3. Applying This to Field of View (FOV)

To implement Fog of War, we treat the Player like a **Lighthouse**.

We define a **Radius** (e.g., 8 tiles).
We want to illuminate everything within that radius, *unless* a wall blocks the light.

### The Algorithm: "Perimeter Raycasting"

We cannot just cast 360 rays based on angles (using sine/cosine), because as the rays get further away from the player, the gap between them gets bigger than 1 tile. You would get "stripes" of darkness in your room.

Instead, we use a technique called **Perimeter Raycasting**.

**The Steps:**

1.  **Define a Square Box** around the player based on the radius.
    *   Top Edge, Bottom Edge, Left Edge, Right Edge.
2.  **Iterate through every single tile** on that square's perimeter.
3.  **For each tile on the perimeter:**
    *   Calculate a line from the **Player** to that **Target Tile** (using Bresenham's).
    *   Walk along that line, tile by tile.
    *   **Mark the tile as Visible/Explored.**
    *   **Check Collision:** Is this tile a Wall (`Walkable == false`)?
        *   **YES:** Stop! Do not process the rest of the line. The light is blocked.
        *   **NO:** Continue to the next tile in the line.

---

## 4. The Data Model Update

Before we code the math, we need to update our memory to handle this.

In `internal/world/tile.go`, your struct needs to track the state of light.

```go
type Tile struct {
    Type     TileType
    Walkable bool
    
    // Systems Engineering Note: 
    // We separate "Visible" (currently seen) from "Explored" (seen in the past).
    
    Visible  bool // Is the player looking at it RIGHT NOW?
    Explored bool // Did the player see this 5 minutes ago? (Memory)
}
```

---

## 5. Implementation Strategy (The "Bresenham" Helper)

You shouldn't write Bresenham's inside your main loop. You should write a generic helper function.

I recommend putting this in `internal/world/algo.go` or similar.

Here is the **Integer-Only** logic for drawing a line. This is the code you need to understand:

```go
// GetLine returns all points on the grid connecting p0 and p1.
// This is the "Bresenham's Line Algorithm".
func GetLine(x0, y0, x1, y1 int) []Point {
    points := []Point{}

    // Calculate the distance between points
    dx := abs(x1 - x0)
    dy := abs(y1 - y0)
    
    // Determine the direction of the step (+1 or -1)
    sx := -1
    if x0 < x1 {
        sx = 1
    }
    sy := -1
    if y0 < y1 {
        sy = 1
    }

    // "err" tracks how far we are from the ideal line
    err := dx - dy

    for {
        points = append(points, Point{X: x0, Y: y0})

        // If we reached the destination, stop
        if x0 == x1 && y0 == y1 {
            break
        }

        // Calculate error correction
        e2 := 2 * err
        
        // If error is large enough, step in X direction
        if e2 > -dy {
            err -= dy
            x0 += sx
        }
        
        // If error is large enough, step in Y direction
        if e2 < dx {
            err += dx
            y0 += sy
        }
    }
    return points
}

func abs(x int) int {
    if x < 0 { return -x }
    return x
}
```

### Your Mission

1.  **Update your Tile Struct** to include `Visible` and `Explored`.
2.  **Add the Bresenham Helper** (as shown above) to your project.
3.  **Implement `UpdateFOV(radius int)`** on your Engine or Map.
    *   This function first sets all `Visible` to `false` (reset the frame).
    *   Then loops through the perimeter of the box `(PlayerX - Radius)` to `(PlayerX + Radius)`.
    *   Calls `GetLine` for each perimeter point.
    *   Walks the line, setting `Visible = true` and `Explored = true` until it hits a wall.
4.  **Update Rendering:** Change your `Draw` function to check these bools.

Does this concept make sense? Are you ready to implement the "Lighthouse"?