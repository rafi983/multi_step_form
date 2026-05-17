# Frontend Mentor - Multi-step form solution

This is a solution to the [Multi-step form challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/multistep-form-YVAnSdqQBJ). The project implements a complete multi-step subscription flow with validation, responsive layout behavior, and summary/confirmation interactions.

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
  - [AI Collaboration](#ai-collaboration)
- [Run locally](#run-locally)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- Complete each step of the sequence
- Go back to a previous step to update their selections
- See a summary of their selections on the final step and confirm their order
- View the optimal layout for the interface depending on their device's screen size
- See hover and focus states for all interactive elements on the page
- Receive form validation messages if:
  - A field has been missed
  - The email address is not formatted correctly
  - A step is submitted, but no selection has been made

### Screenshot

![Project preview](./preview.jpg)

### Links

- Solution URL: N/A (local workspace build)
- Live Site URL: N/A

## My process

### Built with

- Semantic HTML5 markup (via Vue templates)
- CSS custom properties
- Flexbox and CSS Grid
- Mobile-first responsive workflow
- [Vue 3](https://vuejs.org/) (Options API)
- Vue CLI toolchain with ESLint

### What I learned

This project was a solid exercise in combining UI accuracy with state-driven interactivity.

- Building a reusable state model for each step made navigation and summary calculations simpler.
- Handling pricing with a single billing multiplier (`monthly` vs `yearly`) reduced duplicated logic.
- Keeping validation scoped to step 1 ensured clear user feedback without blocking unrelated steps.
- Using the supplied design assets for both desktop and mobile made spacing and hierarchy decisions much easier.

### Continued development

Areas I would improve next:

- Add keyboard-first accessibility refinements and ARIA announcements for validation changes.
- Add component extraction for each step panel to keep `App.vue` smaller and easier to maintain.
- Add automated unit tests for step transitions, validation, and total calculation logic.

### Useful resources

- [Frontend Mentor challenge brief](https://www.frontendmentor.io/challenges/multistep-form-YVAnSdqQBJ) - Core project requirements and expected interactions.
- [Vue 3 documentation](https://vuejs.org/guide/introduction.html) - Reference for reactivity, computed state, and event handling.
- [MDN Form Validation](https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation) - Helpful validation patterns and UX guidance.

### AI Collaboration

AI assistance was used to accelerate implementation and polish:

- No ai tools were used.

## Run locally

Install dependencies:

```bash
npm install
```

Start development server:

```bash
npm run serve
```

Build for production:

```bash
npm run build
```

Run lint checks:

```bash
npm run lint
```

## Author

- Name: Rafi Zaman
- Frontend Mentor: [@rafi983](https://www.frontendmentor.io/profile/rafi983)

## Acknowledgments

Thanks to Frontend Mentor for providing realistic front-end challenges and high-quality design references for practice.
