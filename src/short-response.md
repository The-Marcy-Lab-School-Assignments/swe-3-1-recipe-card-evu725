# Short Response Questions

Answer the following questions in your own words. Each response should be 2-4 sentences.

## Question 1: HTML Structure

What is the difference between the `<head>` and `<body>` sections of an HTML document? What kind of content goes in each?

**Your Answer:**
The `<head>` section is the metadata where it includes any meta elements and title, but are not displayed in the web browser. The `<body>` content is the main content of the document. It includes text, image, videos, and other elements that will be displayed in the web browser. 

## Question 2: Semantic HTML

Why should we use semantic elements like `<header>`, `<main>`, and `<footer>` instead of using `<div>` tags for everything?

**Your Answer:**
Semantic elements having a purpose and a meaning of the web browser and the developer. Overuse of `<div>` tags can affect accessibility and SEO.

## Question 3: CSS Selectors

Given the following HTML:

```html
<ul>
  <li class="vegetable">Carrots</li>
  <li class="vegetable">Broccoli</li>
  <li class="fruit" id="favorite">Mango</li>
</ul>
```

Write THREE different CSS rules:
1. One that makes ALL list items have a `yellow` background
2. One that makes only the vegetables have `green` text color
3. One that makes only the Mango `bold`

**Your Answer:**

```css
li {
  background-color: yellow;
}

.vegetable {
  color: green;
}

#favorite {
  font-weight: bold
}
```


## Question 4: The Box Model

In your own words, explain the four parts of the CSS box model (content, padding, border, margin). What is the purpose of each part?

**Your Answer:**
**Content** is the text, image, and other element shown in web browser. **Padding** is the space between the content and the border. **Border** is the line that surrounds the padding and content. **Margin** is the space outside the border.

## Question 5: Box-Sizing

What problem does `box-sizing: border-box` solve? Why do we include it in a CSS reset at the top of our CSS files?

**Your Answer:**
It makes sure that the assigned width is maintained and that the content does not shrink. This allows you to know the exact width of your element based on the value set in CSS. A CSS reset at the top of the CSS files ensures that your styles appear consistently across all browsers. It helps prevent the browser default styles from affecting your custom style.

## Question 6: Display Property

What is the difference between `display: block`, `display: inline`, and `display: inline-block`? Give an example of when you might use `inline-block`.

**Your Answer:**

