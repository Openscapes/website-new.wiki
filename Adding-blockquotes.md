# What are blockquotes?

[blockquotes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/blockquote) are used to indicate text that's quoted from a different source. This is often rendered visually by indentation. 

# How to add blockquotes

Inserting a blockquote in a `.qmd` file is done so using the `>` character ahead of whatever text you'd like included in that blockquote. Normally, that would look something like this:

```
> Here is some quoted text
```

which would render like this:

<img width="291" alt="Screen Shot 2023-06-27 at 1 57 34 PM" src="https://github.com/Openscapes/website-new/assets/43836046/6e8092bc-c6cd-40c8-8aa7-a1ed5da87be9">

The Openscapes website [stylesheet, `styles.scss`](https://github.com/Openscapes/website-new/blob/main/styles.scss) contains some CSS rules for styling blockquotes. 

Let's first look at the following element selector: 

```
blockquote { 
  background: $white;
  border-left: 3px solid $white;//$blue;
  margin: 1.5em 10px;
  padding: 0.5em 10px;
}
```

This changes the default blockquote appearance. A blockquote written like this:

```
> Here is some quoted text
```

will render like this:

<img width="311" alt="Screen Shot 2023-06-27 at 2 02 16 PM" src="https://github.com/Openscapes/website-new/assets/43836046/baf818ff-d62d-4d72-af11-83cbc40f1208">

This change to the default blockquote appearance was done in order to create the speech bubble blockquotes on the website landing page (along with some other CSS styling):

<img width="550" alt="Screen Shot 2023-06-27 at 2 47 06 PM" src="https://github.com/Openscapes/website-new/assets/43836046/eeca76cc-3684-42f3-b2df-8ebabf4e33bd">

An additional CSS class selector, [`.blockquote-blue`](https://github.com/Openscapes/website-new/blob/main/styles.scss#L42C1-L45) is included in `styles.scss` for creating more traditional blockquotes, which are indented following a vertical blue bar. The selector is written like this:

```
.blockquote-blue { 
  background: $white;
  border-left: 3px solid $blue;
}
```

To apply it, use the following syntax in a `.qmd` file:

```
::: {.blockquote-blue}
> Here is some quoted text
:::
```

which will render like this:

<img width="333" alt="Screen Shot 2023-06-27 at 2 52 47 PM" src="https://github.com/Openscapes/website-new/assets/43836046/983bc655-a721-47fb-9a0b-07039b70955f">

Most quotes on the Openscapes website that are styled using `.blockquote-blue` are wrapped in quotes, `""`, italicized, and with a bolded attribution (if one exists). For example:

```
::: {.blockquote-blue}
> *"Here is some quoted text"* **---Sam Csik**
:::
```

which renders like this:

<img width="483" alt="Screen Shot 2023-06-27 at 2 53 05 PM" src="https://github.com/Openscapes/website-new/assets/43836046/221384db-2713-48ce-bd88-3c3cb2257ca5">



