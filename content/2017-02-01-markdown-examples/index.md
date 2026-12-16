+++
title = "Markdown examples"
description = "Headings, blockquotes, tables, lists, code, images and equations."
aliases = ["/advanced-examples/"]

[taxonomies]
tags = ["Markdown", "KaTeX", "Rust"]
categories = ["Writing", "Media"]

[extra]
math = true
+++

![Dawn](dawn.svg)

Markdown lets you write a post in a plain text editor. Use a pair of asterisks for *emphasis*, two pairs for **bold text** and backticks for `inline code`. Here are a few examples of how Contrast displays longer passages.

<!-- more -->

## Headings

### A third-level heading

#### A fourth-level heading

## Blockquotes

> What do you get when you cross an insomniac, an unwilling agnostic and a dyslexic?
>
> You get someone who stays up all night torturing himself mentally over the question of whether or not there’s a dog.
>
> — *Hal Incandenza*

## Tables

| Drink | Coffee | Milk | Foam |
|---|---:|---:|---:|
| Espresso | 30 ml | — | — |
| Cappuccino | 30 ml | 60 ml | 60 ml |
| Latte | 30 ml | 150 ml | 15 ml |

---

## Lists

1. Grind the beans.
2. Heat the water.
3. Brew the coffee.
   - Warm the cup.
   - Pour slowly.

## Code

Put the language name after the opening backticks to enable syntax highlighting.

```javascript
function greet(name) {
  return `Hello, ${name}!`
}
```

## Images

Place an image next to a post’s `index.md` and link to it with `![Swiss Alps](alps.jpg)`. Zola keeps the two files together when it builds your site.

![Swiss Alps](alps.jpg)

## Mathematics

Enable KaTeX for a post by setting `math = true` in the `[extra]` table of its front matter. Use double dollar signs for display equations.

Euler’s formula relates the complex exponential to the trigonometric functions.

$$ e^{i\theta} = \cos(\theta) + i\sin(\theta) $$

The Euler–Lagrange equation describes the stationary points of an action.

$$ \frac{\mathrm{d}}{\mathrm{d}t} \left( \frac{\partial L}{\partial \dot q} \right) = \frac{\partial L}{\partial q} $$

## Syntax highlighting

Add `linenos` after the language name on a fenced code block to show line numbers.

```rust,linenos
fn main() {
    for number in 1..=5 {
        println!("{number} squared is {}", number * number);
    }
}
```
