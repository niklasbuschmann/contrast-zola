+++
title = "Welcome to Zola"
description = "Write your first post and preview it locally."

[taxonomies]
tags = ["Zola"]
categories = ["Getting started"]
+++

You’ll find this post in the `content` directory. Run `zola serve`, open the local address in your browser and try changing this paragraph. Zola rebuilds the site and refreshes the page each time you save.

<!-- more -->

## Your first post

Create a file named `content/2017-04-01-hello.md`. Zola reads the date and slug from the filename. The title goes between the two lines of plus signs.

```markdown
+++
title = "Hello"
description = "My first post."
+++

This paragraph appears on the home page.

<!-- more -->

The rest of the article starts here.
```

Use the [Markdown examples](@/2017-02-01-markdown-examples/index.md) to try a table or a blockquote. The [advanced examples](@/2017-01-01-advanced-examples/index.md) show how to include equations, images and highlighted code.

## Publishing

Set `base_url` in `zola.toml` to the public address of your blog, including any subdirectory. Run `zola build` and upload the contents of `public/` to your web host.
