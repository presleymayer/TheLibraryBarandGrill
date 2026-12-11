# The Library: Website Development Checkpoint

This is our site for **The Library**, the bar and grill across from campus. It's been open since 1997 in a building that's been there since 1920, and it's a GL Dining restaurant.

- 607 W Boyd St, Norman, OK 73069
- (405) 366-7465

GL Dining's other restaurant, blu, has closed, so we took it off the site. The site now covers The Library only.

We kept it simple and just used HTML, CSS, and JavaScript. No framework, nothing to install, no build step. That way GitHub Pages can just host the files the way they are.

## Run it locally

Just open `index.html` in your browser. If you want to use a local server instead, run `python3 -m http.server` in this folder and open the address it gives you.

## What is in the folder

- `index.html`: the home page
- `menu.html`: the full menu, in tabbed "chapters"
- `visit.html`: address, hours, patio and parking notes
- `jobs.html`: the staff application with the availability grid
- `contact.html`: phone, Instagram and Facebook, the "Reference desk" FAQ, and a "Request slip" message form
- `styles.css`: all our styling, with the design tokens at the top in `:root`
- `site.js`: The Library's hours, deals, and menu (in `LIB`), plus the open/closed status and page behavior. Every page loads it
- `img/`: our own photos, taken at The Library in December 2026 and exported as WebP, plus the GL Dining logo

| Photo | Where it's used |
|---|---|
| `front-entrance.webp` / `front-entrance-1000.webp` | Home page cover (big and small sizes) |
| `holiday-room.webp` | Behind the "A pub you can check out" intro on the home page |
| `menu-head-bar.webp` | Menu page header |
| `visit-head-chalk.webp` | Visit page header (chalkboard wall) |
| `beer-taps-close.webp` | Jobs page header |
| `dining-tables.webp` | Not used right now (kept in the folder) |
| `footer-sign.webp` | Footer on every page (The Library sign, on the right) |
| `gl-dining-logo-green.png` | GL Dining logo in the top bar |
| `slide-…` photos, 12 in all (each with a `-900` phone copy) | The home page slideshow. Taken from the camera's own JPEG inside each raw .CR3 file, resized only, with no crop or color changes |

Photos are used the way they came from our files. We only crop them, with no color edits.

## Pages

| Page | What is on it |
|---|---|
| `index.html` | Front entrance cover photo with the name, the open/closed stamp, and buttons to read the menu or call. Then a short intro over the holiday dining room photo (the 1920 building and GL Dining) on the left, with five highlights on the right: comfort food & happy hour deals, 30+ beers on tap, newly renovated patio, game day on the TVs, open till 2am Fri & Sat, the "Daily deals & specials" chalkboard, and a "Take a look around" photo slideshow (12 photos) |
| `menu.html` | Bar and taps header with the open/closed stamp and happy hour line. The whole menu scrolls as one page, split into 8 chapters, with a sticky list of chapters on the left (also on phones) that jumps to each one and highlights the one you're reading. "From the kitchen" has Appetizers, Salads & Soups, Burgers & Sammies, Pizzas, and Sweets. "From the bar" has Draft Beer, Bottles & Cans, and Wine |
| `visit.html` | "Bookmark this spot" header over the chalkboard wall photo. One clean info card with three columns: Find us (address, phone, open/closed stamp, Get directions), Hours (grouped, with today's line in bold). The card uses one font and one green to stay clean, and Good to know (parking and patio). Below that, a "Game day at The Library" section in crimson type. On the left, "Sooner nation," a short paragraph (crimson and cream, just west of Campus Corner, TVs inside and out on the patio, and "Sooner Magic on tap": rotating game-day specialty cocktails and tall boys). On the right, a taped slip with the joke "Tell your family you spent all night at the library. Technically, you did.", a line about graduations, campus visits and family weekends, and an "Excused" stamp. The section has a thin crimson double frame |
| `contact.html` | "Get in touch" header over the dining room photo, then a slim row with the phone (and open/closed status), Instagram and Facebook. Below it, the "Ask the reference desk" FAQ (tap a question to open the answer: parking, the patio in winter, happy hour, game day TVs, late hours, online ordering, applying) next to a taped "Request slip" form (name, email, topic, message) with a "Signed, sealed" stamp. Address and directions stay on the Visit page so nothing repeats |
| `jobs.html` | "Join our staff" header and the staff card application: role, contact info, availability grid, times you can't work, start date, hours per week, an optional note and resume, then the client's own questions: over 18, permitted to work in the US, felony and removal questions (with an "if yes, explain" box that opens on Yes), "Can you perform the essential duties of this job, with or without reasonable accommodation?" (with an explain box on No), education, three work experiences, permission to verify, and who referred you |

## Navigation

- Every page has the same top bar: the GL Dining logo, "The Library" (goes home), and the four nav links
- The page you're on is filled in green in the nav
- On phones the nav turns into 5 equal buttons, no hamburger menu
- There's a "Skip to content" link for keyboard users
- On the menu, tap a chapter on the left to jump to it

## Design system

Everything is set up in `:root` in `styles.css`. The idea is a pub that's also a library: card catalogs, rubber stamps, and Dewey call numbers, in a light theme of cream, bookplate green, and brick red.

- Colors: `--paper`, `--paper-2`, `--card`, `--cream` (cream backgrounds), `--ink`, `--muted`, `--rule`, `--line`, `--green`, `--green-2` (bookplate green), `--brass`, `--stamp` (brick red), `--brass-2`, `--open`, `--closed`, and `--crimson` (OU crimson, used only in the game day section)
- Fonts: one family across the whole site, so it stays cohesive
  - Libre Caslon Display for big headings
  - Libre Caslon Text for everything else: body text, menu, nav, buttons, forms, labels and the chalkboard
  - Source Serif 4 italic only for menu descriptions and chapter notes, because it's easier to read than Caslon italic at small sizes
  - Courier Prime only for small call numbers (the nav numbers like 027, and chapter numbers in the menu's chapter list)
- Library touches:
  - Each nav link has a real Dewey number: 027 Home (libraries), 641 Menu (food & drink), 917 Visit (travel), 331 Jobs (work), 384 Contact (communications)
  - The menu is split into chapters
  - The open/closed status is a straight, stamp-style box
  - The game day joke is on a taped library slip with an "Excused" stamp
  - The job form turns into a "Received" library card
- Chalkboard: the deals board has a wood frame, chalky lettering, and doodles (mug, pizza, vine, stars, heart) drawn with SVG
- Photo sections sit behind a cream wash so the page stays light. The footer uses a dark green wash
- Motion: the status stamp fades in when the page loads, page titles rise in, the menu scrolls smoothly to a chapter, and sections drift up as you scroll. Movement turns off for people who set prefers-reduced-motion
- It works on small screens too (breakpoints at 900px, 760px, 680px, and 560px)

## Features already working

- The site shows if The Library is open or closed right now based on its hours (Central time), and it updates every minute
- The footer on every page lists the hours, grouped the same way and built from `LIB.hours`, so they're never out of date
- The Visit page groups days that share the same hours (for example Mon–Thu) such as Mon–Thu
- The menu, hours, and deals come from the `LIB` data in `site.js`, so if you need to change them you just change the data, not the HTML
- The bottom of the menu says "Reference only. This menu can't be checked out online." The site is an online brochure, so there's no online ordering or Uber Eats, per the client
- The Contact page request slip checks the required fields and shows a "Received" note. Like the job form, it's a class demo and doesn't send anywhere yet
- The home page slideshow moves to the next photo every 4 seconds while it's on screen. It waits while someone hovers over it, restarts the countdown after a tap or swipe, and doesn't autoplay for people who turn motion off. Arrows, dots, swipe and the arrow keys also work. The photos and their order are listed in `LIB.photos` in `site.js`
- The phone number is tap-to-call on phones, and Get directions opens Google Maps
- The footer on every page links to Menu, Hours & directions, Join the staff, and Contact & FAQ (Instagram and Facebook live on the Contact page)
- The jobs form has an availability grid (days by AM, PM, Eve, Late shifts). Tap a box to mark a shift, or tap a day or shift name to fill the whole row or column. It also asks for times you can't work, a start date, and hours per week
- The form won't submit without at least one shift marked. When you submit, it shows a "Received" library card with your shifts. Since this is for class it doesn't actually send anywhere yet, and the page says that

## How to edit

- Menu, hours, and deals: change `LIB` in `site.js`
  - Each menu item looks like `["Name", "Price", "Description", ""]`
  - A sub-heading inside a chapter looks like `{h:"Light"}`
  - Chapters with `group:"bar"` go under "From the bar"
- Address, phone, the happy hour line, and the Visit info card and game day section: these are written in the page HTML (top of each page and the footer), so change all five pages
- Colors and fonts: change `:root` in `styles.css`
- Anything else: change the page's HTML file. The top bar and footer are copied on each page, so change all five
- Photos: put them in `img/` and point to them from the page or `styles.css`

## Checkpoint checklist

| Requirement | Status |
|---|---|
| Development environment / project established | Done. Five pages, one stylesheet, one script, and an `img/` folder. You don't have to install anything |
| GitHub repository established and shared | Repo is made at https://github.com/shingai7/gl-dining and it's public. Next we need to send collaborator invites (see below) |
| Basic website structure created | Done. Full HTML document with a header, main, sections, and footer |
| Major pages / routes created or planned | Done. Home, Menu, Visit, Jobs, and Contact pages |
| Navigation implemented or substantially underway | Done. Sticky top bar on every page, with the current page highlighted |
| Design system / styles beginning to be implemented | Done. Color and font tokens, motion, and mobile styles in `styles.css` |
| Development responsibilities divided | Plan is below, by GitHub username |
| Hosting / deployment approach identified | GitHub Pages, steps are below |
| Meaningful development activity from all team members | Commit plan is below |

## GitHub setup

Our repo is https://github.com/shingai7/gl-dining. shingai7 owns it, it's public, and we made it empty (no README, .gitignore, or license).

1. Go to Settings, then Collaborators, and invite jaxsonjennings, onyekwerechinedu04, presleymayer, and Cisn0015. Everyone has to accept their invite
2. Add to the repo piece by piece using the commit plan below. Everyone commits their own part from their own account
3. Turn on Pages: Settings, then Pages, then Deploy from a branch. Pick the `main` branch and the `/ (root)` folder

## How we worked

We designed and built this site together as a team, in group sessions on one laptop (shingai7's). Because of that, most commits are authored by shingai7 and list the rest of the team as co-authors (`Co-authored-by`), so everyone's work shows on GitHub. All five of us took part in the sessions behind those commits:

- **shingai7**: page structure and navigation
- **jaxsonjennings**: design system, colors, type, and motion
- **onyekwerechinedu04**: the menu and its data
- **presleymayer**: specials, hours, and the Visit page
- **Cisn0015**: the Jobs page, form, and GitHub Pages hosting

## Team commit plan

We're building the repo in parts and each person owns one part. That way every commit actually adds something and everyone's work shows up. Since blu closed, the blu tasks moved to The Library's menu and specials.

**shingai7, structure and navigation**
- `Set up Home, Menu, Visit, Jobs, and Contact pages`
- `Create shared navigation with current-page state`
- `Add hero with live open status`

**jaxsonjennings, design system**
- `Create design tokens for colors, fonts, and spacing`
- `Add hero load animation and menu tab transition`
- `Add mobile styling`

**onyekwerechinedu04, menu**
- `Build printed-menu component with chapters`
- `Add Library menu data`
- `Add sticky chapter list to the menu`

**presleymayer, specials and visit**
- `Add Library specials`
- `Build Visit info card with hours and notes`
- `Add Get directions and tap-to-call`

**Cisn0015, Careers and hosting**
- `Build Jobs section with open roles`
- `Add job application form with confirmation message`
- `Enable GitHub Pages and verify the live site`

Stick to one owner per part.

## Known gaps and next steps

- The job application and the Contact request slip need to actually send somewhere before the site goes live, like a form service (Formspree) or an email setup
