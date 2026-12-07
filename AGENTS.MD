## Chat Instructions

Do not try to launch the dev server or build the project. Focus on providing guidance and answering questions related to the project structure, code, and development process. If you encounter any issues or have questions about the codebase, feel free to ask for clarification or assistance.

## UI Style

### Guidelines

'Blur Bold' font should be used for headings and important text elements to create a strong visual hierarchy.
For other texts use 'IBMPlexMono-Regular' font to ensure readability and a clean, modern look.

#### 2027 identity (Ceramic Culture) - for now ONLY on the sponsor page (`src/pages/sponsor.astro`, `src/components/sponsor/`)

Do not apply these fonts/colors to the rest of the site unless explicitly asked.

Fonts:
- 'Satoshi' (`font-satoshi`, with `font-bold`) for titles and headings.
- 'IBM Plex Mono' (`font-plex`) for body text.
- 'Cherolina' (`font-cherolina`) only for big display titles made of a single word (e.g. "Pubblico", "Contatti").

Colors (Tailwind tokens in `src/styles/global.css`):
- Ceramic white `#F8FAE3` (`ceramic-white`)
- Electric cobalt `#346FE8` (`electric-cobalt`)
- Deep ceramic blue `#0D0E82` (`ceramic-blue`)

Create components for reusable UI elements such as buttons, cards, and navigation bars to maintain consistency across the website and improve development efficiency.

The website must be responsive on web and mobile devices, ensuring that users can access the information from any device. The layout is designed to adapt to different screen sizes, providing an optimal viewing experience for all users.

### Tools and Technologies

Project uses Tailwind 4.3.0.