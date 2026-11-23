# Notebook alternatives, computer graphics, and linear algebra

November 23, 2026

This export follows the conversation in order. The opening notebook questions are available as history excerpts only, so their replies are marked unavailable. Spoken punctuation is lightly normalized. The chart is represented by its exact coordinates, and the matrices are included as Markdown math.

## Notebook alternatives

**Dan:** Is there something like a Python notebook for other languages? Like JS or Java?

*The assistant’s reply is unavailable in the conversation context.*

**Dan:** Where do I get Observable?

*The assistant’s reply is unavailable in the conversation context.*

## Cartesian and homogeneous coordinates

**Dan:** What is Cartesian mean?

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

$$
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
$$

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
