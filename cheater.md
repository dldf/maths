# Cheat Sheet

## With lots of Markdown symbols

### Typography
*italic*\
**bold**\
***both***\
~~strikeout~~\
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


| Name | Centered | Amount |
| :--- | :------: | -----: |
| A    | Yes      |      3 |
| B    | No       |      7 |

Table : This will be a caption when Pandoc converts to HTML

|Column 1|Col 2|3|
|--|--|--|
|row|data|data|
|row 2|more data|more|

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
==mark==, H~2~O, x^2^

A detail belongs in a footnote.[^detail]

[^detail]: The extra detail.

> [!TIP]
> Save one example for later.

- [x] Done
- [ ] Still to do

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


