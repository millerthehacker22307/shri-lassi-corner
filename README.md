# Shri Lassi Corner — Website, Lucknow

A one-page website for Shri Lassi Corner, a lassi and snack shop in Chowk, Lucknow, serving since 1983 and famous for its thick Kesar Malai Lassi and Chole Bhature.

Address: Shop No. 5, 311/11/19, Kamla Nehru Marg, near Bata Shoe Company, Chowk, Lucknow, Uttar Pradesh 226003. Phone: +91 522 400 6237. Open daily: 10:00 AM – 11:00 PM. Live: https://shri-lassi-corner.vercel.app

## The Problem

A well-known lassi shop with more than forty years of history needs a simple online presence that shows what it serves, where it is and when it is open. Without a website, new customers learn about it only by word of mouth or by walking past, and regulars have no single place to check the details.

## Why I Built It

I built this one-page website for Shri Lassi Corner so the shop has a clean, professional home on the web: its signature lassi, its story, its address, phone and hours in one place, in professional English.

## How It Works

The site is a single static page, `index.html`. It opens with a hero, then a story section, menu highlights — thick Kesar Malai Lassi and Chole Bhature, with Badam Milk, Rabdi, Kulfi Faluda, Gajar Ka Halwa and Rasgulla also at the counter — a gallery, opening hours, directions, click-to-call and a WhatsApp enquiry form. Menu prices are intentionally not listed on the site, so no prices are invented for the shop.

## Technologies Used

- HTML and CSS in a single page
- Vanilla JavaScript
- No build step and no backend
- Vercel for hosting

## Architecture

The repository holds `index.html`, the complete one-page website, and this README. There is no build step, no server and no database: the files in the repository are exactly the files that are deployed.

## How to Run It

There is no build step. Open `index.html` in a browser, or serve the folder with any static server:

```bash
npx serve .
```

To deploy, import the repository into Vercel.

## Limitations

- The site is informational only: there is no online ordering or delivery.
- Menu, address and hours are written into the page, so any change needs an edit to `index.html`.
- Prices are not listed on the site.
- There is no content management system.

## What I'd Improve Next

- Add an online ordering or enquiry form for bulk orders.
- Add a photo gallery of the shop and its lassi.
- Add a map and directions to the shop.
- Add a way to update the menu and hours without editing the HTML by hand.

## Engineering Decisions

- **A single static page over a framework or CMS:** a lassi shop website needs to load fast and be easy to maintain, so plain HTML/CSS/JS with no build step keeps hosting free and updates simple.
- **An informational site with a WhatsApp enquiry form over an ordering system:** the shop needed a web presence first, so the site focuses on menu, story and visit information, with enquiries handled on WhatsApp rather than a shop that would need payment and delivery handling.
- **Prices left off the site over listing prices that may change:** the shop can update prices without a site change, so the site never shows an out-of-date price.

## Updating the Content

After starting the local server with `npx serve .`, open the address printed in the terminal (usually `http://localhost:3000`) to preview the site. To update the menu, address or hours, edit `index.html`, check the change in the local preview, and then commit it so the deployed site can be refreshed.

