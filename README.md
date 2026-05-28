# Click Inclusivo

A simple accessibility-focused Next.js project that presents curated digital inclusion resources as MDX articles. The app includes an accessible homepage, article cards, and a speech narrator button for reading content aloud.

![Main Page](images/mainpage.png)

## Features

- Homepage with article cards linking to accessibility resources
- Support for MDX article content in `src/content`
- Speech narration button using the Web Speech API
- Static article routes generated for blog entries
- Tailwind CSS styling and Google Fonts integration


![Example article](images/article.png)

## Pages

- `/` - Main landing page with clickable cards
- `/articles/blog1` through `/articles/blog5` - Individual accessibility articles loaded from MDX files

## Project Structure

- `src/app/layout.tsx` — Root layout with site metadata and the narrator component
- `src/app/page.tsx` — Home page displaying article cards
- `src/app/Narrador.tsx` — Client-side speech narration button
- `src/app/articles/[slug]/page.tsx` — Dynamic MDX article loader
- `src/content/*.mdx` — Accessibility article content

## Technologies

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS v4
- MDX support via `@next/mdx`

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Run the development server:
   ```bash
   npm run dev
   ```
3. Open the app in your browser at `http://localhost:3000`

## Build and Production

- Build the project:
  ```bash
  npm run build
  ```
- Start the production server:
  ```bash
  npm run start
  ```



## Notes

- The narrator button appears at the bottom-right of the page and reads the page text aloud using Spanish (`es-ES`) speech synthesis.
- Article pages are statically generated with fixed slugs defined in `generateStaticParams()`.