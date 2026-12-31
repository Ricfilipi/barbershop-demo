# Sharp & Co. Barbershop (Demo)

**Live demo: https://ricfilipi.github.io/barbershop-demo/**

A one-page website for a neighborhood barbershop, written in plain HTML, CSS and JavaScript with no dependencies and no build step.

> **This is a demonstration, not client work.** "Sharp & Co." is a fictional business with a fictional address. Bookings are not sent anywhere.

![The home section](cover.png)

## Features

- Service cards with prices and a "Book this" button that pre-selects the service
- Photo gallery with click to enlarge
- "Open now / Closed now" badge based on the visitor's local time
- Booking form with time slot buttons that respect opening hours
- Preview of the WhatsApp message a live site would send
- Mobile friendly, with keyboard focus styles

## Stack

| Piece | Role |
|---|---|
| HTML5 | structure, native `<dialog>` for the photo viewer |
| CSS | responsive grid, hover and focus states |
| JavaScript | booking validation, time slots, open/closed badge |
| GitHub Pages | hosting |

## Project structure

```
index.html      page, styles and script
shop.jpg        hero background and gallery
haircut.jpg     gallery
razor.jpg       gallery
cover.png       screenshot used in this README
```

## What a live version would add

- A real WhatsApp link with the shop's number
- The shop's own photos, prices and address
- A booking calendar that blocks taken time slots

## Run it

Open `index.html` in a browser. There is nothing to install.

## License

The code is MIT, © 2026 Ricardo. The photos (`shop.jpg`, `haircut.jpg`, `razor.jpg`) come from [Unsplash](https://unsplash.com/license) and are under the Unsplash License, not MIT.
