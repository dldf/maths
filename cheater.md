# Cheat Sheet

## With lots of Markdown symbols

### Typography
*italic*\
**bold**\
***both***\
~~Strikethrough~~\
&copy; &amp; &times; &mdash; &ndash; &hyphen; 

### Structure

A paragraph.

This line ends with a hard break.\
This line starts directly below it.

> A quotation.
>
> > and a nested quotation.

- A list item
- nested list
  - like
  - this

1. ordered list
1. like this
    1. nested
    1. like this

---


[Read the math notes](matrix.md)

[Go to installation](#LaTeX)

![Scatter plot showing two points moving right](chart.png)


### Code

```
It's called a 'fenced' codeblock like this
```

And this is `inline code`

```python
# python code block
x = 5
print(x)
```

```js
// js code block
x = 'hi'
alert(x)
```



### LaTeX
Inline math: $x^2 + y^2 = r^2$

Block math
$$
A = \pi r^2
$$

Mermaid diagram
```mermaid
flowchart TD
  A[Input] --> B[Transform]
  B --> C[Output]
```

## GitHub Markdown
A detail belongs in a footnote.[^detail]

[^detail]: The extra detail.

> [!TIP]
> Save one example for later.

- [x] Done
- [ ] Still to do

| Name | Centered | Amount |
| :--- | :------: | -----: |
| A    | Yes      |      3 |
| B    | No       |      7 |


> [!NOTE]
> text

> [!TIP]
> text

> [!IMPORTANT]
> text

> [!WARNING]
> text

> [!CAUTION]
> text

[!NOTE]
> text

[!TIP]
> text

[!IMPORTANT]
text

[!WARNING]
text

[!CAUTION]
text