# Portfolio

A React single-page portfolio site: landing sections, project pages and a theme.

## Stack

- React (Create React App, `react-scripts`)
- React Router, styled-components / baseui, chart.js
- Deployed to GitHub Pages through the `gh-pages` script

## Run it

```bash
npm install
npm start      # http://localhost:3000
npm run build  # production build in build/
npm run deploy # publish build/ to the gh-pages branch
```

`CNAME` points the site at a custom domain.

## Structure

```
src/containers/   page sections (landing, projects, about)
src/pages/        routed pages
src/components/   shared UI
src/theme.js      theme tokens
src/portfolio.js  the content shown on the site
```
