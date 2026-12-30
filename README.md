# Strike Hackathon

A UI redesign of the **Strike** learning platform (DSA, web development, system design, DevOps, security and Generative AI courses), built for a hackathon. The challenge was to redesign the interface and match every section and feature of the original platform.

**Live demo:** < strikesin.vercel.app/ >

![Screenshot](<img width="2870" height="1708" alt="Screenshot 2026-12-31 045914" src="https://github.com/user-attachments/assets/0ca4fc11-b01e-4c0c-96b6-b64d46a22cbf" />
)

## Features

- Dark, responsive landing page that works on mobile, tablet and desktop
- Sections that match the original platform:
  - Navbar and hero
  - Stats bar
  - Courses
  - Why choose Strike
  - Learning tracks
  - Instructor
  - Testimonials
  - Membership plans
  - FAQ
  - Call to action and footer
- Sale experience with a countdown timer (`useSaleTimer` hook)
- Smooth, consistent styling with Tailwind CSS

## Tech stack

| Area | Technology |
| --- | --- |
| UI | React 18, TypeScript |
| Build tool | Vite |
| Styling | Tailwind CSS |
| Icons | Lucide React |
| Backend | Supabase |
| Linting | ESLint |

## Project structure

```
src/
├── components/   # One component per page section (Hero, Courses, FAQ, ...)
├── hooks/        # useSaleTimer
├── App.tsx       # Assembles all sections
├── main.tsx
└── index.css
```

## Run locally

You need Node.js 18 or newer.

```bash
git clone https://github.com/SajidKelkar/strike-hackathon.git
cd strike-hackathon
npm install
npm run dev
```

Open the local address printed in your terminal.

### Environment variables

If you use Supabase, create a `.env` file in the project root:

```
VITE_SUPABASE_URL=your-project-url
VITE_SUPABASE_ANON_KEY=your-anon-key
```

Do not commit `.env`.

## Scripts

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint the code |
| `npm run typecheck` | Check TypeScript types |

## Hackathon brief

Students were asked to redesign the Strike platform UI while keeping every feature and section of the original. This project rebuilds each section from scratch with its own components, layout and styling.

## Disclaimer

This is a student hackathon project. Strike, its name, branding and course content belong to their respective owners. This project is not affiliated with or endorsed by them.

## Author

Sajid Kelkar. [GitHub](https://github.com/SajidKelkar)
