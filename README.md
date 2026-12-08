# Library Management System

A web app for managing a small library: add books, search them instantly and switch them between available and borrowed, with live totals.

**Live demo:** https://rad-kheer-d35a02.netlify.app/ &nbsp;·&nbsp; **Portfolio:** https://genaa06.github.io/Portfolio/Profile/

![Library Management System](https://genaa06.github.io/Portfolio/Profile/assets/web/library.webp)

## The problem

Small libraries often track books on paper, which makes it hard to know what is borrowed or to find a specific book quickly.

## What I did

- Designed and built the app, and deployed it to Netlify.
- Documented the software development stages (SDLC) and drew a use-case diagram.

## Features

- Add and delete books
- Instant search by title, author or category as you type
- Switch a book between available and borrowed with one click
- Live totals for all, available and borrowed books

## Tech

| Area | Used |
|---|---|
| Logic | Vanilla JavaScript, no libraries; data held in an array in the browser |
| Layout | HTML, CSS variables, Flexbox and media queries (responsive) |
| Diagram | Use-case diagram drawn in SVG |
| Hosting | Netlify |

> Data lives in the browser while the page is open, so it resets on refresh. There is no database in this version.

## Pages

| File | Purpose |
|---|---|
| `index.html` | The library app |
| `sdlc-report.html` | Software development life cycle stages |
| `use-case-diagram.html` | Use-case diagram |

## Run it locally

Open `Library-Management-System/index.html` in any browser. No installation needed.
