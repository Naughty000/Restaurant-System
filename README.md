# Restaurant Management System

A full-stack restaurant website called **Gourmet**, with a React frontend and a Node.js backend. Visitors can browse a searchable menu, reserve a table, and contact the restaurant. The site also has login, sign-up and a management portal entry point.

**Live demo:** [resturant-system-6hax.vercel.app](https://resturant-system-6hax.vercel.app/)

**Stack:** React · HTML · CSS · Node.js · Express

## Demo

https://github.com/user-attachments/assets/6e602c4d-27a6-401c-a470-66493c904206


A short walkthrough of the main flows.

## Screenshots

<img src="images/home.png" width="900" alt="Gourmet home page">
<br>Home page

<table>
<tr>
<td><img src="images/menu.png" width="440"><br>Menu with search and filters</td>
<td><img src="images/reservation.png" width="440"><br>Table reservation</td>
</tr>
<tr>
<td colspan="2"><img src="images/contact.png" width="700"><br>Contact page</td>
</tr>
</table>

## Features

- **Menu:** 19 dishes with photos, a search box, and filters by food category and food type
- **Dietary tags:** each dish is marked Halal, Non-Halal or Vegetarian, with a count of each at the top of the page
- **Table reservations:** choose a date, a time slot (6, 7, 8 or 9 PM), the number of guests and a table type (window table for 2, center table for 4, private booth for 6, family table for 8)
- **Ordering:** a cart and a Start Ordering button
- **Accounts:** Login and Sign Up, plus a Management Portal entry point
- **Contact page:** address, phone, email, opening hours, social links and a message form

## Tech stack

| Part | Tools |
|---|---|
| Frontend | React, HTML, CSS |
| Backend | Node.js, Express |
| Deployment | Vercel (frontend) |

## Project structure

```
Restaurant-System/
├── frontend/    React app
├── backend/     Node.js + Express server
├── images/      README screenshots
└── README.md
```

## Getting started

You need [Node.js](https://nodejs.org) installed.

**1. Clone the repo**

```bash
git clone https://github.com/Naughty000/Restaurant-System.git
cd Restaurant-System
```

**2. Start the backend**

```bash
cd backend
npm install
npm start
```

**3. Start the frontend** (in a second terminal)

```bash
cd frontend
npm install
npm start
```

The app opens at http://localhost:3000.

## What I learned

- Building a multi-page React app that talks to an Express backend
- Filtering and searching a list of items in the UI
- Building forms for reservations and contact messages
- Deploying a React app on Vercel

## Next steps

- [ ] Save reservations and orders in a database
- [ ] Email confirmation for bookings
- [ ] Demo video of the full flow

## Author

Arooj Abbas · [GitHub](https://github.com/Naughty000) · [LinkedIn](https://linkedin.com/in/arooj-abbas-80110a3a7)
