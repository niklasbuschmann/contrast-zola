+++
title = "Advanced examples"
description = "Images, equations and syntax highlighting."

[taxonomies]
tags = ["KaTeX", "Rust"]
categories = ["Media"]

[extra]
math = true
+++

![Swiss Alps](alps.jpg)

<!-- more -->

## Images

Place an image next to a post’s `index.md` and link to it with `![Swiss Alps](alps.jpg)`. Zola keeps the two files together when it builds your site.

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
