<div align="center">
  <img src="src/assets/profile.png" alt="Dipesh Singh" width="144" />
  <h1>Dipesh Singh · Portfolio</h1>
  <p><strong>Web developer & AI/ML enthusiast</strong></p>
  <p>A personal portfolio for my work, skills, and the ideas I'm building next.</p>

  <a href="https://dipu9813.github.io/dipesh-portfolio/"><strong>Explore the live portfolio →</strong></a>
  &nbsp;·&nbsp;
  <a href="mailto:mail@singhdipesh.com.np">Get in touch</a>

  <br /><br />

  <img src="https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white" alt="React 19" />
  <img src="https://img.shields.io/badge/Vite-7-646cff?logo=vite&logoColor=white" alt="Vite 7" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06b6d4?logo=tailwindcss&logoColor=white" alt="Tailwind CSS 4" />
  <img src="https://img.shields.io/badge/JavaScript-ES_modules-f7df1e?logo=javascript&logoColor=222" alt="JavaScript ES modules" />
</div>

## About

This is the source code for my personal portfolio: a responsive, single-page experience introducing me and bringing together selected projects, technical skills, and ways to connect. It also features a downloadable CV and a contact form.

## What you'll find

- **A little about me** — my interests in web development, AI/ML, and UI/UX.
- **Selected projects** — project summaries, technology tags, source code, and live demos where available.
- **Skills** — browse frontend, backend, and tool skills by category.
- **A personal touch** — animated details, interactive docks, and a theme toggle that remembers your preference.
- **Ways to connect** — social links and an EmailJS-powered contact form.

## Featured projects

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://movie-recommender-system-complete.onrender.com/">
        <img src="public/projects/movie-recommender.jpeg" alt="Movie Recommender System preview" width="100%" />
      </a>
      <h3>Movie Recommender System</h3>
      <p>Movie recommendations using content-based filtering.</p>
      <p><strong>Python · Flask · Machine Learning</strong></p>
      <a href="https://movie-recommender-system-complete.onrender.com/">Live demo</a> ·
      <a href="https://github.com/Dipu9813/Movie-Recommender-System-Complete">Source</a>
    </td>
    <td width="33%" valign="top">
      <img src="public/projects/hisab-kitab.jpeg" alt="Hisab-Kitab preview" width="100%" />
      <h3>Hisab-Kitab</h3>
      <p>A hackathon-winning app for tracking and fairly splitting group expenses.</p>
      <p><strong>React · Node.js · Express · Supabase</strong></p>
      <a href="https://github.com/Dipu9813/hisabkitab-dev">Source</a>
    </td>
    <td width="33%" valign="top">
      <a href="https://dipu9813.github.io/Currency-Converter/">
        <img src="public/projects/currency-converter.jpeg" alt="Currency Converter preview" width="100%" />
      </a>
      <h3>Currency Converter</h3>
      <p>A straightforward web app for converting currencies in real time.</p>
      <p><strong>HTML · CSS · JavaScript</strong></p>
      <a href="https://dipu9813.github.io/Currency-Converter/">Live demo</a> ·
      <a href="https://github.com/Dipu9813/Currency-Converter">Source</a>
    </td>
  </tr>
</table>

## Built with

- **React 19** and **React Router** for the interface and navigation
- **Vite 7** for local development and production builds
- **Tailwind CSS 4** for styling
- **Motion**, **Lucide**, and **React Icons** for animation and interface details
- **EmailJS** for contact form delivery

## Run locally

You'll need [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/Dipu9813/dipesh-portfolio.git
cd dipesh-portfolio
npm install
npm run dev
```

Vite prints the local development URL in the terminal.

### Contact form setup

To enable message delivery locally, create a `.env.local` file in the project root and add your EmailJS project values:

```env
VITE_EMAILJS_SERVICE_ID=your_service_id
VITE_EMAILJS_TEMPLATE_ID=your_template_id
VITE_EMAILJS_PUBLIC_KEY=your_public_key
```

Restart the development server after changing environment variables. These `VITE_` values are used by the browser-side contact form; don't put private credentials in them.

## Checks and deployment

```bash
npm run lint
npm run build
npm run preview
```

The repository includes a GitHub Pages deployment script:

```bash
npm run deploy
```

## Say hello

Have a project in mind or want to connect?

- **Email:** [mail@singhdipesh.com.np](mailto:mail@singhdipesh.com.np)
- **GitHub:** [@Dipu9813](https://github.com/Dipu9813)
- **LinkedIn:** [Dipesh Singh](https://www.linkedin.com/in/dipesh--singh/)
- **Portfolio:** [dipu9813.github.io/dipesh-portfolio](https://dipu9813.github.io/dipesh-portfolio/)
