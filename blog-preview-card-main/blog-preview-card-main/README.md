# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://frontendmentor.io). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](assets/images/blog_preview_screenshot.png)

### Links

- Solution URL: [GitHub repository URL](https://github.com/DA-IsaacUdofia/frontendmentor)
- Live Site URL: [Live site URL](https://da-isaacudofia.github.io/frontendmentor/blog-preview-card-main/blog-preview-card-main)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<time>`, `<footer>`)
- CSS Grid & Flexbox
- Mobile-first workflow
- Responsive typography ( / media queries)
- [Google Fonts - Figtree](https://fonts.google.com/specimen/Figtree)

### What I learned

Through this challenge, I practiced choosing the right HTML grouping elements based on semantic meaning rather than relying solely on `<div>` tags—such as using `<article>` for the standalone card and `<span>` or `<p>` for text elements, while reserving `<div>` containers for Flexbox alignment (like centering the author avatar and name).

I also learned how to import external Google Fonts properly using `<link>` tags with `preconnect` and how to style interactive anchor states (`:hover` and `:focus-visible`) inside headings.

```html
<article class="card">
  <img class="card-image" src="assets/images/illustration-article.svg" alt="Abstract illustration" />
  <div class="card-content">
    <span class="category">Learning</span>
    <p class="publishing-date">Published <time datetime="2023-12-21">21 Dec 2023</time></p>
    <h1 class="card-title"><a href="#">HTML & CSS foundations</a></h1>
    <p class="card-description">
      These languages are the backbone of every website, defining structure, content, and presentation.
    </p>
  </div>
  <div class="author">
    <img class="author-avatar" src="assets/images/image-avatar.webp" alt="Greg Hooper" />
    <span class="author-name">Greg Hooper</span>
  </div>
</article>
```

```css
.card-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 12px;
}

.card-title a:hover,
.card-title a:focus-visible {
  color: #F4D04E;
}
```

### Continued development

In future projects, I want to continue practicing fluid responsive sizing with CSS `clamp()` and refining my workflow for structuring semantic HTML before writing CSS.

### AI Collaboration

I used Gemini as a coding assistant during this project to:
- Understand the difference between semantic HTML grouping (`<article>`, `<section>`, `<main>`) and layout containers (`<div>`, `<span>`).

## Author

- Frontend Mentor - [@DA-Isaacudofia](https://frontendmentor.io/profile/DA-IsaacUdofia)
- GitHub - [@DA-Isaacudofia](https://github.com/DA-IsaacUdofia)
