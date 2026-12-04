# Nagpur Daily Stays: mock-up 3

A one-page, mobile-first website for Nagpur Daily Stays in the design language of ankestern.com, an interior-architecture studio site. It borrows Anker Stern's layout, colours and interactions. The photos, text, reviews and hosts are all Nagpur Daily Stays' own. Anker Stern's photos, copy, logo and licensed Zoom Pro fonts are not used; Unbounded, Host Grotesk and Geist Mono stand in for them.

## Files

```
nagpur-daily-stays-mock3/
├── index.html        page shell: header, cursor, menu, overlays, booking bar
├── css/style.css     colours, type, layout, phone breakpoints, animations
├── js/app.js         homes data, reviews, hosts, page sections, sliders, booking flow
└── img/              29 photos (1050px), phone thumbnails in img/t/, and the logo
```

## What's on the page

- **Header:** a beige header with the lowercase wordmark. The centre "n" has an orange slice beside it that spins as you scroll. You can also drag it like a dial: it carries on with momentum, then settles. On the right are Book, the EN language circle and Menu. An orange corner bracket sits top left.
- **Cursor (laptop only):** an orange crosshair that springs after the mouse. Its label reads live Nagpur coordinates (latitude and longitude). Over a link or button it closes into a bracket and the label scrambles to say what the link does, such as "OPEN HAPPY HEARTS".
- **Hero:** a full-screen photo that changes on each visit. On a laptop the headline "we make you feel home" ripples like liquid as the mouse moves across it. Phones show it as plain text.
- **Intro:** "we shape stays & memories". The last word scrambles through mornings, homecomings, evenings and stories.
- **Our homes:** each home has three panels:
  - a large photo;
  - a white "Fig." card that flips through photos while you hover;
  - a dark spec sheet with home, type, area, guests, price and rating.
  Photos change with one of three effects in turn: fade, aperture or glitch. On phones each home is a swipeable photo with its spec sheet below.
- **Home page:** opens over the site, as in Anker Stern's project view:
  - a pager between the three homes;
  - a photo stage that auto-plays every 4.5 seconds, with an orange progress line, a pause button, Fig. counter and up/down arrows;
  - swipe on phones, arrow keys on laptops;
  - a bottom bar showing area, guests, price and a Book button;
  - the description, house notes and amenities.
- **How we host:** four numbered columns.
- **Guests from:** a drifting strip of the cities guests came from.
- **Guest notes:** all 21 reviews as a timeline (date, guest, quote, with the key phrase underlined in orange). Six show first, then "Show all".
- **About:** a pager through the four hosts (Vaishnavi, Mamta, Archana, Sharad). Their portrait plates are placeholders until real photos arrive.
- **Contact:** a teal band with email, phone, WhatsApp and Book.
- **Menu:** a teal overlay with numbered sections on the left. On the right is an index of the homes with All / Studio / Apartment / Pets filters, where hovering a home shows a floating photo. Below it are six Nagpur places with drive times.
- **Booking desk:**
  - steps: choose a home (with availability for your dates), then dates and guests on the calendar with the price breakdown, then details, then payment (full or 25%), then confirmation with a booking code, confetti and a WhatsApp message to the host;
  - a bottom bar that tracks home, dates and total, with an orange progress line.
- **Phones:** a floating "Check dates" bar appears after the hero. The back button closes the home page and the booking desk.

## Put it online

Upload the folder's contents to any static host (Netlify, Vercel, or `public_html` on cPanel hosting), keeping the folder structure. Fonts come from Google Fonts. There are no other external libraries.

## Placeholders

- Prices for the 3BHK and HomeHub, the extra-guest charges and the cleaning fees.
- Phone, WhatsApp number and email: change `PHONE`, `WA` and `MAIL` near the top of `js/app.js`.
- Host bios and roles in `HOSTS`, and the drive times in the menu.
- The legal links and Instagram show "coming soon". Hindi and Marathi only switch the label.
- Payment is a demo, and bookings are stored only in the visitor's browser.

## Going live

Before taking real bookings, the site needs four things:

1. Razorpay connected for payments.
2. Each Airbnb listing's calendar synced over iCal, in both directions.
3. A bookings database.
4. Host notifications for new bookings.
