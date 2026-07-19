# Testimonials Section

This is a small project I built while practicing HTML and Tailwind CSS in my bootcamp. I took a design I found and tried to recreate it as close as possible using only HTML and Tailwind (CDN, no build tools).

## What I built

A testimonials section with:
- A heading and short description on the left
- Three "rated 5 stars" badges on the right, staggered diagonally
- Three testimonial cards at the bottom, also staggered so they don't all line up on the same top edge

## Tech used

- HTML
- Tailwind CSS (via CDN)
- Google Fonts (Poppins)

## What I practiced

- Using Tailwind utility classes instead of writing custom CSS
- Flexbox and Grid layout together in the same section
- Matching a design pixel by pixel (spacing, font size, line breaks) instead of just "close enough"
- Using `md:` breakpoints so the staggered layout only shows on bigger screens and stacks nicely on mobile
- Customizing Tailwind's default theme (added my own `plum` and `star` colors in the config)

## Challenges

Getting the badges and cards to actually stagger was harder than I expected. At first I used `items-end` to align them, but that cancelled out the margin I was adding to push them further right, so everything stayed level. I had to switch to `items-start` and give each badge its own width (`w-fit`) with increasing left margin so they could actually cascade to the right like in the original design.

I also had to hardcode line breaks in the heading and paragraph text instead of letting them wrap naturally, so the text would break in the exact same place as the reference image no matter the screen size.

## How to view it

Just open `testimonials.html` in a browser. No installation needed since Tailwind is loaded from a CDN.

## Notes

- Avatar images are stored in an `images/` folder — replace `image-colton.jpg`, `image-irene.jpg`, and `image-anne.jpg` with your own if needed.
- Built as part of Week 4 of my full-stack mentorship bootcamp.
