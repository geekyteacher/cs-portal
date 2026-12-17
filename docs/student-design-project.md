# Student project: Give the Computing Portal a thoughtful visual refresh

## The challenge

Help us explore how the Computing Portal could feel more distinctive, polished, and useful to students. The goal is not to make it flashy or to change everything. It is to make thoughtful visual and formatting choices that help students find and use their computing resources.

You will start by exploring and proposing ideas. Only make changes to the site after discussing and agreeing on a small first step with your teacher.

## Who is the site for?

The portal is used by students to find computing lessons, class resources, and course information. Keep that audience in mind when you make design decisions:

- Is it clear where to go?
- Is the text comfortable to read?
- Does the design work on both a phone and a larger screen?
- Does the site feel welcoming and appropriate for our classes?

## Your project steps

### 1. Explore

Browse the home page, at least one course page, and at least one lesson page. Look at the site on a phone-sized screen as well as a larger screen.

Write down:

- Three things that already work well.
- Three things that could be clearer, easier, or more distinctive.
- One important task a student should be able to complete easily.

Be specific. For example, instead of “the site needs to look better,” explain what you noticed and how it affects a student using the site.

### 2. Collect inspiration

Find two or three design examples that could inspire the project. They do not need to be school websites. For each one, note what you like—perhaps its typography, spacing, colour, navigation, or use of diagrams.

Use the examples as inspiration, not something to copy. Include links or screenshots in your notes, and say what you would adapt for this portal.

### 3. Propose a direction

Prepare a simple moodboard, sketch, or mockup for the home page and one lesson page. It does not need to be perfect or made with specialist design software.

Show:

- The overall visual direction and a small set of colours.
- How headings and normal text might look.
- How students would find a course or move around a lesson.
- How the design might adapt to a narrow screen.

Be ready to explain what you chose and how it helps students. Discuss your proposal with your teacher before changing the site.

### 4. Agree on a small first change

With your teacher, choose one change that is achievable and easy to review. For example, you might refine the home page, improve a reusable course card, or adjust the visual style of lesson pages.

Agree what files and pages are in scope. Check with your teacher whether anyone else is working on the portal so you can avoid overlapping changes. Leave other pages and features alone unless your teacher asks you to work on them.

### 5. Make and review the change

If you are making a code change, work on a Git branch that your teacher helps you create, and show your teacher the result before it is merged or published. If using a branch is not practical, agree on a separate copy of the project with your teacher first.

Check that:

- The change works on a phone and a larger screen.
- Text is readable, links are recognisable, and keyboard focus is visible.
- Existing navigation and lesson content still work.
- You have not added private student information, passwords, or unapproved school links.
- The project builds successfully.

Finish by showing what changed, explaining your design choices, and noting anything you would improve next.

## Finding your way around the project

The project is built with Astro. You do not need to understand every file to get started. These are useful places to look:

- `src/pages/index.astro` — the home page.
- `src/styles/global.css` — the site-wide styles, including colours, spacing, and responsive rules.
- `src/layouts/` — shared page layouts.
- `src/components/` — reusable pieces of the site, such as the header and resource cards.
- `content/` — lesson and course content. Do not edit lesson content as part of this design project unless it is agreed.

The [project README](../README.md) explains how to set up and run the site. To run it, you need Node.js 20.19 or newer within the 20.x series, or 22.19 or newer (Node.js 22 LTS is recommended; Node.js 21 is not supported), and npm 9.6.5 or newer. Check installed versions with `node --version` and `npm --version`. If Node.js is missing or the school computer prevents setup, ask your teacher before installing anything. You can complete the exploration and design proposal before setting up the code.

Once Node.js is ready, run `npm ci` and then `npm run dev` in the project folder. Astro will print a local address to open in your browser. Before handing over code changes, run `npm run build` and tell your teacher whether it succeeded.

## Useful references

- [Astro: Layouts](https://docs.astro.build/en/basics/layouts/)
- [Astro: Components](https://docs.astro.build/en/basics/astro-components/)
- [MDN: CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
- [MDN: Accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)

Ask your teacher before adding packages, external fonts, images, or other assets. Check that any assets you do use are appropriate and permitted.

## What to hand in

For the first design review, hand in:

1. Your notes from exploring the site.
2. Links or screenshots of your inspiration, with a note about what you learned from them.
3. Your proposed direction and mockup or sketches.
4. A short explanation of how your idea helps students.

If you and your teacher agree to implement a change, also show the finished result and explain what you tested.
