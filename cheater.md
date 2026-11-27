# Cheat Sheet

## Basics

### Typography
*italic*\
**bold**\
***both***\
~~strikeout~~\
&copy; &amp; &times; &mdash; &ndash; &hyphen;

### Links, Images
[Another file](matrix.md)

[Jump around in this doc](#structure)

[New York Times website]()

![An image](mountain.png)

### Structure

A paragraph.

This line ends with a hard break.\
This line starts directly below it.

> A block quote.
>
> > and nested quotation.

- Unordered list
- nested list
  - like
  - this

1. ordered list
1. nested
    1. like
    1. this


| Name | Centered | Amount |
| :--- | :------: | -----: |
| A    | Yes      |      3 |
| B    | No       |      7 |

Table : This will be a caption when Pandoc converts to HTML

|Column 1|Col 2|3|
|--|--|--|
|row|data|data|
|row 2|more data|more|


Horizontal lines
***
---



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
  A[Input] --> C[Output] 
```

- [x] Done
- [ ] Still to do

## GitHub Markdown

A detail belongs in a footnote.[^detail]

[^detail]: The extra detail.

> [!TIP]
> Save one example for later.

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

## Pandoc Markdown



