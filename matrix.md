# Notebook alternatives, computer graphics, and linear algebra

November 23, 2026


## Cartesian and homogeneous coordinates

**Dan:** What does Cartesian mean?

**Assistant:** Cartesian means “related to René Descartes.” Most often today it points to his *coordinate system*—the x-y grid you plot points on. Sometimes people also use it in philosophy, like Cartesian doubt. But in math or programming, it’s almost always the coordinate grid.

**Dan:** As opposed to what?

**Assistant:** In math, it usually contrasts with other coordinate systems, like polar where you use radius and angle instead of x and y. In philosophy, it would contrast with non-Descartes approaches. But in everyday STEM talk, it’s mostly that x-y versus something else.

**Dan:** What are some more of the something else’s?

**Assistant:** In 2D or 3D math, people also use polar, cylindrical, spherical coordinates. Or more specialized ones like barycentric for triangles, or homogeneous coordinates in computer graphics. Cartesian is just the grid-based one among many choices.

**Dan:** What are homogeneous coordinates in computer graphics?

**Assistant:** They add one extra number, so a 2D point (6, 4) becomes something like (6, 4, 1). You can also write it as (12, 8, 2)—same point once you divide by that last number. The payoff is practical. It lets a graphics engine do translation, rotation, scaling, and even perspective with one matrix operation.

**Dan:** What is that last number for?

**Assistant:** It’s mainly a helper value called *w*. If *w* is 1, it’s a normal point. For any other nonzero *w*, you divide by it to get back to ordinary x-y. That trick lets the transforms be combined in one matrix multiply, and it also lets you express perspective projection.

**Dan:** Um, what do you mean, um, that it lets all the transforms be one matrix multiply?

**Assistant:** It adds a place for “add three to x” inside the matrix math. So you can move, rotate, and scale with one combined matrix, then apply it once per point. Without that extra slot, moving (6, 4) to (9, 4) wouldn’t fit into the same matrix framework.

**Dan:** Okay, what do you mean with the matrix framework?

**Assistant:** Each row tells you how to compute a new coordinate by multiplying and adding the old ones. With just (6, 4), a 2-by-2 matrix can scale or rotate, for example. It can’t say “always add 3” because (0, 0) would stay (0, 0). Add that extra 1, and the matrix can say “plus 3 times that 1,” which moves everything right by 3.

**Dan:** Okay, sticking with this example, show the matrix.

**Assistant:** The three in the top-right corner does the work. The first row takes six and adds three times the final one. The second row keeps the four, and the last row keeps the one. So the point goes from (6, 4) to (9, 4).

```math
\begin{bmatrix}1&0&3\\0&1&0\\0&0&1\end{bmatrix}
\begin{bmatrix}6\\4\\1\end{bmatrix}
=
\begin{bmatrix}
1\cdot6+0\cdot4+3\cdot1\\
0\cdot6+1\cdot4+0\cdot1\\
0\cdot6+0\cdot4+1\cdot1
\end{bmatrix}
=
\begin{bmatrix}9\\4\\1\end{bmatrix}
```


**Dan:** Is it always a 3 by 3 matrix in computer graphics?

**Assistant:** No. In 2D we used 3 by 3 because we added that extra coordinate. In 3D graphics, you usually have 4 by 4 matrices for the same reason. If you’re only rotating or scaling around the origin, you can get away with smaller ones. It’s the extra coordinate that lets you include translation in the same multiply.

## Matrix multiplication in 2D

**Dan:** Okay, let’s just stick with 2D so I can wrap my head around this, ’cause it’s been like 20 years since I took my matrix and computer graphics classes.

**Dan:** But help me remember how this works. Just give me like the, um, super easy basic level of what you learn on the first day in matrix theory.

**Assistant:** A matrix is a box of numbers. Your point (6, 4) is just a tiny column of numbers. To multiply, take one row at a time. Multiply matching spots and add them up. Say the first row is (2, 0). That’s two times six plus zero times four, which is twelve. The second row (0, 1) gives zero times six plus one times four, which is four. So (6, 4) becomes (12, 4). That matrix doubled x and left y alone.

**Dan:** What’s the point of it?

**Assistant:** It’s a way to write down how to move or reshape every point in a picture. For a triangle, you store its three corners as points, run the same matrix on each corner, and the whole triangle stretches, rotates, or moves consistently. You can also combine steps ahead of time, so you do one matrix multiply per point.

**Dan:** Okay, let’s put two points on a graph and start, um, multiplying them by a matrices to see them moving around.

**Assistant:** Let’s keep (6, 4) and add (2, 1). First apply “double x, keep y.” Then apply “add three to x.” Each matrix acts on both points. The second uses the first’s output.

<iframe src="two-points-two-transformations.html" title="Two points, two transformations"></iframe>

<!doctype html>
<html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Two points, two transformations</title>
<style>
body {font: 16px system-ui; max-width: 52rem; margin: 2rem auto; padding: 0 1rem}
svg {width: 100%; height: auto} path {stroke: #ccd4df} text {text-anchor:middle; font-size:14px}
circle:focus, circle:hover {stroke:#182338;stroke-width:3;outline:none}
#tip {min-height:1.5em;font-weight:600}
</style>
<h1>Two points, two transformations</h1>
<p>Follow each row from left to right. Hover over a point or use Tab to read its coordinates.</p>
<p><b style="color:#1764a0">Start</b> · <b style="color:#8542a6">Double x</b> · <b style="color:#a74714">Add 3 to x</b></p>
<svg viewBox="0 0 760 315" role="group" aria-label="Interactive Cartesian scatter plot">
<path d="M65 55V255"/><text x="65" y="277">0</text><path d="M105 55V255"/><text x="105" y="277">1</text><path d="M145 55V255"/><text x="145" y="277">2</text><path d="M185 55V255"/><text x="185" y="277">3</text><path d="M225 55V255"/><text x="225" y="277">4</text><path d="M265 55V255"/><text x="265" y="277">5</text><path d="M305 55V255"/><text x="305" y="277">6</text><path d="M345 55V255"/><text x="345" y="277">7</text><path d="M385 55V255"/><text x="385" y="277">8</text><path d="M425 55V255"/><text x="425" y="277">9</text><path d="M465 55V255"/><text x="465" y="277">10</text><path d="M505 55V255"/><text x="505" y="277">11</text><path d="M545 55V255"/><text x="545" y="277">12</text><path d="M585 55V255"/><text x="585" y="277">13</text><path d="M625 55V255"/><text x="625" y="277">14</text><path d="M665 55V255"/><text x="665" y="277">15</text><path d="M705 55V255"/><text x="705" y="277">16</text><path d="M65 255H705"/><text x="40" y="260">0</text><path d="M65 215H705"/><text x="40" y="220">1</text><path d="M65 175H705"/><text x="40" y="180">2</text><path d="M65 135H705"/><text x="40" y="140">3</text><path d="M65 95H705"/><text x="40" y="100">4</text><path d="M65 55H705"/><text x="40" y="60">5</text><text x="385" y="306">x</text><text x="16" y="155">y</text><circle tabindex="0" aria-label="A · Start · (6, 4)" cx="305" cy="95" r="8" fill="#1764a0"><title>A · Start · (6, 4)</title></circle>
<circle tabindex="0" aria-label="A · Double x · (12, 4)" cx="545" cy="95" r="8" fill="#8542a6"><title>A · Double x · (12, 4)</title></circle>
<circle tabindex="0" aria-label="A · Add 3 to x · (15, 4)" cx="665" cy="95" r="8" fill="#a74714"><title>A · Add 3 to x · (15, 4)</title></circle>
<circle tabindex="0" aria-label="B · Start · (2, 1)" cx="145" cy="215" r="8" fill="#1764a0"><title>B · Start · (2, 1)</title></circle>
<circle tabindex="0" aria-label="B · Double x · (4, 1)" cx="225" cy="215" r="8" fill="#8542a6"><title>B · Double x · (4, 1)</title></circle>
<circle tabindex="0" aria-label="B · Add 3 to x · (7, 1)" cx="345" cy="215" r="8" fill="#a74714"><title>B · Add 3 to x · (7, 1)</title></circle>

</svg>
<p id="tip" role="status"></p>
<script>
const tip = document.querySelector('#tip');
for (const point of document.querySelectorAll('circle')) {
  const show = () => { tip.textContent = point.getAttribute('aria-label'); };
  point.addEventListener('pointerenter', show);
  point.addEventListener('focus', show);
}
</script></html>

| Point | Start | Double x | Add 3 to x |
| --- | --- | --- | --- |
| A | (6, 4) | (12, 4) | (15, 4) |
| B | (2, 1) | (4, 1) | (7, 1) |

$$
\underbrace{\begin{bmatrix}2&0&0\\0&1&0\\0&0&1\end{bmatrix}}_{\text{Double }x}
\qquad
\underbrace{\begin{bmatrix}1&0&3\\0&1&0\\0&0&1\end{bmatrix}}_{\text{Add 3 to }x}
$$

**Dan:** Is this the same as linear algebra?

**Assistant:** Yes. Multiplying a matrix by a vector is one of the core moves. “Double x, keep y” is a linear transformation. “Add three to x” is technically an affine transformation. The extra coordinate lets us do that move with matrix multiplication too.

## Solving two equations

**Dan:** Remind me how linear algebra works. Like, what—what is it you don’t know the value of x or y, but something like that, you know, some other info and you have a way to solve?

**Assistant:** You’re thinking of solving a system of linear equations. Say the sum of x and y is 10 and x minus y is 2. Add those and y cancels. You get two x is 12, so x is 6. Then y is 4. On a graph, each clue is a line. (6, 4) is where they cross. Same point as earlier, just worked backward from the clues.

**Dan:** Wait, show me that right now, like, I don’t understand from your description.

**Assistant:** Look at the y terms stacked. One is plus y, the other minus y. When you add, they cancel, leaving two x equals 12.

$$
\begin{array}{rcrcr}
x&+&y&=&10\\
x&-&y&=&2\\
\hline
2x&&&=&12
\end{array}
$$

Divide by two to get $x=6$. Plug that into the first line to get $6+y=10$, so $y=4$. Check both clues. $6+4=10$ and $6-4=2$.

**Dan:** All right, now I remember doing linear algebra, but with matrices. So how would that work? Use the same example.

**Assistant:** It’s the same addition you just saw. Each row is one equation. The first two columns hold the coefficients of x and y. The last column is the number after the equals sign. This is called an **augmented matrix**.

$$
\begin{aligned}
x+y&=10\\
x-y&=2
\end{aligned}
\qquad\longrightarrow\qquad
\left[\begin{array}{rr|r}1&1&10\\1&-1&2\end{array}\right]
$$

Add the first row to the second. The y column becomes zero, and the second row now says two x equals twelve.

$$
\left[\begin{array}{rr|r}1&1&10\\2&0&12\end{array}\right]
$$

Divide the second row by 2, then subtract it from the first row.

$$
\left[\begin{array}{rr|r}1&1&10\\1&0&6\end{array}\right]
\quad\longrightarrow\quad
\left[\begin{array}{rr|r}0&1&4\\1&0&6\end{array}\right]
$$

The first row says $y=4$, and the second says $x=6$.

If you want, I can also trim it down to only the math part.

Or adjust the formatting if
