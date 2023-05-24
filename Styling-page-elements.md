WORK IN PROGRESS (currently a unorganized brain dump)!

# Styling webpage elements 

Styling elements on the Openscapes website is accomplished using a mix of markdown syntax, [Sass](https://sass-lang.com/) variables, and [CSS](https://www.w3.org/Style/CSS/Overview.en.html) rules. Sass variables and CSS rules are written in [`styles.scss`](https://github.com/Openscapes/website-new/blob/main/styles.scss) (aka our "stylesheet"). A stylesheet(s) is applied to the site in the [`_quarto.yml` file](https://github.com/Openscapes/website-new/blob/main/_quarto.yml) under the `format` section:

```
format:
  html:
    page-layout: full
    theme: 
      - styles.scss # this is our stylesheet! you can add more than one stylesheet
    mainfont: Sen # NOTE: we apply our website's main font here (Google font must be imported in styles.scss for this to work)
```

Read on for more information on conventions and some introductory tutorials (**Note:** for more background on Sass & CSS, check out [these workshop slides](https://ucsb-meds.github.io/customizing-quarto-websites/#/title-slide)).

# Website conventions

It's easy to mix and match syntaxes throughout (and totally allowed) -- for consistency, we try to stick to the following conventions:

## Use markdown syntax for bolding/italicizing text & defining headers: 
- **bolded text**: `**bolded text**`
- *italicized text*: `*italicized text*`
- define headers (levels 1 - 6) with pound symbols, `#` (e.g. `# level 1 header`, `## level 2 header`, `### level 3 header`, etc.)

## Define colors using Sass variables

Sass variables make it easy to name hex color codes and reuse them throughout our stylesheet. Sass variables have the syntax `$varName: value;` and should be defined in [`styles.scss`](https://github.com/Openscapes/website-new/blob/main/styles.scss) beneath the `/*-- scss:defaults --*/` heading (all sass variables must live beneath this heading). The Openscapes website currently uses the following colors (which have been defined as Sass variables):

```
$white: #FFFFFF;
$light-gray1: #EEEEEE; 
$light-gray2: #DBDBDA; 
$medium-gray1: #999999;
$medium-gray2: #555555; 
$dark-gray: #333333; 
$blue: #38A7BB;
$light-blue: #53C9DF;
$light-yellow: #FFF6E1;
```

Define additional colors by adding to this list, or update existing color variables by changing the hex code values.

## Use Quarto's Sass variables, where possible, to customize the website theme:

Quarto provides a number of [Sass variables](https://quarto.org/docs/output-formats/html-themes.html#sass-variables) which make it easy to update the website's overall theme (e.g. page background color, navbar/footer colors, hyperlink color, appearance of code blocks, etc.). These Sass variables should also be defined in [`styles.scss`](https://github.com/Openscapes/website-new/blob/main/styles.scss) under the `/*-- scss:defaults --*/` heading (all sass variables must live beneath this heading). Our stylesheet currently defines the following Quarto Sass variables:

(**note:** `//` is used to denote a code comment in a `.scss` file)

```
$navbar-bg: $white; // navbar background color
$navbar-fg: $dark-gray; // navbar foreground elements color (e.g. text)
$navbar-hl: $dark-gray; // highlight color for navbar links
$body-bg: $white; // page color background
$body-color: $dark-gray; // page text color
$footer-bg: $medium-gray2; // footer background color
$link-color: $blue; // hyperlink color
```

## Define CSS rules for finer-tuned control over the appearance of elements

## Apply css selectors to style page elements using divs and spans 

Apply styles to sections of text using divs or spans:

### Div, `:::{.selector} text :::`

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

### Span, `[text]{.selector}`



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
This text is mostly gray but the last word is colored [blue]{.blue-text}
:::

:::
```

### **Rendered page:**

<img width="600" alt="Screen Shot 2023-05-23 at 10 36 50 PM" src="https://github.com/Openscapes/website-new/assets/43836046/44aaae65-afa2-4571-8260-01b38179eed9">

## adding new CSS classes
