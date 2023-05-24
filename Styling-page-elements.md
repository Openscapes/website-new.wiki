WORK IN PROGRESS!

# Styling webpage elements 

Styling elements on the Openscapes website is accomplished using a mix of markdown syntax, Sass variables, and CSS rules. Read on for more information on conventions and some introductory tutorials.

# A quick introduction to Sass & CSS

[CSS](https://www.w3.org/Style/CSS/Overview.en.html) (Cascading styles sheets) is a rules-based language, meaning that it allows you to define groups of styles that should be applied to particular elements or groups of elements on a web page.

[Sass](https://sass-lang.com/) stands for Syntactically Awesome Stylesheets and is an extension to CSS

# Conventions

It's easy to mix and match syntaxes throughout (and totally allowed) -- for consistency, we try to stick to the following conventions:

## Use markdown syntax for bolding/italicizing text & defining headers: 
- **bolded text**: `**bolded text**`
- *italicized text*: `*italicized text*`
- define headers (levels 1 - 6) with pound symbols, `#` (e.g. `# level 1 header`, `## level 2 header`, `### level 3 header`, etc.)

## Use Quarto's Sass variables for ___:

## Use divs (`:::{} :::`) to apply css selectors for all other styling:

All other element styling is done by writing CSS rules in the stylesheet ([`styles.scss`](https://github.com/Openscapes/website-new/blob/main/styles.scss)), then applying those selectors in the body of webpage documents using divs. If you're familiar with HTML tags and CSS selectors, here's a comparison:

**Using HTML tags & css selectors:**
```
<p class="blue-underline">This text will be underlined blue</p>
<p class="blue-underline center-text">This text will be underlined blue and centered on the page</p>
```

**Versus using Quarto `divs`:**
```
::: {.blue-underline}
This text will be underlined blue
:::

::: {.blue-underline .center-text}
This text will be underlined blue and centered on the page
:::
```

# [`styles.scss`]((https://github.com/Openscapes/website-new/blob/main/styles.scss))

This is the Openscapes stylesheet -- it contains both Sass variables and CSS rules which can be used for styling elements. We apply our stylesheet to our site in the [`_quarto.yml` file](https://github.com/Openscapes/website-new/blob/main/_quarto.yml) under the `format` section:

```
format:
  html:
    page-layout: full
    theme: 
      - styles.scss # this is our stylesheet! you can add more than one stylesheet
    mainfont: Sen # NOTE: we apply our website's main font here (Google font must be imported in styles.scss for this to work)
```

## Sass variables

- (adding new ones, updating those used in css rules)

## using CSS classes

Here's an example `.qmd` file with text styled with some of our css class selectors (defined in [`styles.scss`](https://github.com/Openscapes/website-new/blob/main/styles.scss))

### **`.qmd` file:**

```
---
title: ""
---

This is text that does not have any styling applied

::: {.blue-underline}
This text will be underlined in blue
:::

::: {.blue-underline .center-text}
This text will be underlined in blue and centered on the page
:::

<br> <!-- add a "break" to create space between elements on the page -->

'''{r}  
#| eval: true
#| echo: false
#| out-width: "20%"
#| fig-align: "center"
#| fig-alt: "An orange fox wearing a purple baseball cap with the orange Openscapes logo on the front holds a white flag that says, 'Welcome!' in its outstretched arm." 
knitr::include_graphics("images/minis/fox_hat.png")
'''

::: {.caption-text .center-text}
*This is caption text, which has a font size of 15px and font color gray. We also center it by adding the `.center-text` class selector. Bounding this text with single asterisks italicizes it.*
:::

::: {.yellow-bg}
Everything inside the `.yellow-bg` fences will fall within a yellow block to draw attention

::: {.medium-body-text .center-text}
We can nest divs within divs -- this text is larger and centered
:::

::: {.medium-gray1-text}
This text is gray
:::

:::
```

### **Rendered page:**

<img width="600" alt="Screen Shot 2023-05-23 at 8 02 07 PM" src="https://github.com/Openscapes/website-new/assets/43836046/42b2c62c-9d39-400e-8c86-deeb729634e7">


## adding new CSS classes

# Additional Resources
- [Customizing Quarto Websites](https://ucsb-meds.github.io/customizing-quarto-websites/#/title-slide) [workshop slides], by Sam Csik
- [HTML Theming](https://quarto.org/docs/output-formats/html-themes.html#overview) [Quarto documentation]
