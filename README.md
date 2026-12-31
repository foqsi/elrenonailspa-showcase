# El Reno Nail Spa

Website and booking system for a nail salon in El Reno, Oklahoma. Customers can see services and prices, browse the salon's work, and book a visit. Staff run it all from a built-in dashboard, without touching code.

**Live site: [elrenonailspa.com](https://www.elrenonailspa.com)**

![Home page](screenshots/home.png)

> This repository is a showcase. The site belongs to a working business, so its source code is private.

## For customers

### Book an appointment

Booking starts with a phone number, then asks for a date, a time and any requests. The form only offers times that are inside opening hours, at least two hours away and not already full.

![Booking form](screenshots/booking.png)

### Services and prices

Services are grouped into categories that open with a tap. Prices come from the database, so a change in the dashboard shows up on the site right away.

![Services page](screenshots/services.png)

### Gallery

Photos of real sets done at the salon, with a full-size viewer.

![Gallery page](screenshots/gallery.png)

There is also a contact page with a message form, a map and opening hours, and a scrolling banner for current offers.

### On a phone

| Home | Services | Gallery | Booking |
| --- | --- | --- | --- |
| ![Home on a phone](screenshots/mobile-home.png) | ![Services on a phone](screenshots/mobile-services.png) | ![Gallery on a phone](screenshots/mobile-gallery.png) | ![Booking on a phone](screenshots/mobile-booking.png) |

## For salon staff

*Every name, phone number, email and booking below is made up.*

### Appointments

Upcoming bookings, grouped by day, with tap-to-call phone numbers.

![Appointments in the dashboard](screenshots/admin-appointments.png)

### Customers

Add, search and edit customer records, including notes and marketing preference.

![Customer records in the dashboard](screenshots/admin-customers.png)

### Services and categories

Edit names, descriptions and prices. Categories are reordered by dragging.

![Service editor in the dashboard](screenshots/admin-services.png)

### Promo banner

Write several messages and choose which ones show on the site.

![Promo banner editor in the dashboard](screenshots/admin-banner.png)

### Gallery uploads

New photos get the salon's logo added automatically before they are uploaded.

### Works from a phone too

On small screens, tables become cards and the menu moves to the bottom.

<img src="screenshots/mobile-admin.png" alt="Dashboard on a phone" width="300">

## Built with

| Part | Tools |
| --- | --- |
| Site and server | Next.js 15 (App Router), React 19, TypeScript |
| Styling and motion | Tailwind CSS, Framer Motion |
| Database and photo storage | Supabase (Postgres) |
| Email | EmailJS, Nodemailer |
| Drag and drop | dnd kit |
| Map | Google Maps |
| Hosting | Vercel |

## About this repository

It contains only this page and the screenshots. The public pages were captured from the live site. The booking form and dashboard were captured from a local copy running on sample data.

The El Reno Nail Spa name, logo and photos belong to the salon.
