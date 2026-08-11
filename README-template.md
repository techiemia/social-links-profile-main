# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)


## Overview

This is my solution to Frontend Mentor's challenge. This is a responive social links web page that doesn't have any active links applied to it yet ---COMING SOON---. Visual Studio code is the IDE that was used. No frameworks outside of HTML and CSS were used during the development of this project challenge. I am starting to get the hang of using relative units and logical properties when developing applications. 

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./assets/images/Social-links-card.png)



### Links

- Solution URL: [Add solution URL here](https://social-links-profile-main-jet-kappa.vercel.app/)


## My process

The name and location were placed within <header> tags for structural subheading --- name was most emphasized since it is the first element we see immediately after the avatar image. Description and the social links were placed within paragraph tags. I used grid instead of flexbox for the container as the grid attribute is more easier to centralize the content in this container and reduces line of code. I centeralized the child elements held within the parent using the place-items property. Logical properties were used to dymanically space the targeted elements in relation to the users' layout instead of being subjected under fixed physical dimensions. Relative units were used instead of pixel values to provide accessiblity and readability in response to the users' device layout. I went in to test the responsitivity of my applications to ensure that the elements properly scaled in accordance to the dimensions that were set (i.e. small screens like the iPhone to devices with larger screens like tablets). 

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Google Fonts 'Inter' 



### What I learned

Flexbox vs Grid. I actually enjoyed using the grid layout option. I frequently use the flex display, and have learned that when it comes to centrlizing a single element it's best to use grid instead of flex as this value of display doesn't require additional line of code. I also learned more about logical properties such as the margin-block-start and how they provide internalization for users' all over and provides cleaner code. 

To see how you can add code snippets, see below:


```css
.container{
    
    padding-block-start: 5rem;
    padding-block-end: 5rem;
}
```




### Continued development

I want to continue working on the responsitivity of my applications. I have my focus geared towards mastering the knowledge of layouts, relative units, using logical properties and understanding their the best practices of using them. 

### Useful resources

- [MDN's CSS and Logical Properties and Values](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Logical_properties_and_values) - This helped me understanding the difference between inline-start/end and block-start/end. I really enjoyed using the properties and will use it going forward.
- [Ron Mason's Complete Guide to CSS Logical Properties, with Cheat Sheet](https://www.sitepoint.com/css-logical-properties-guide/) - This is an amazing article which helped me finally understand the properties best usage and how they function. I'd recommend it to anyone still learning this concept.





## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/techiemia)

