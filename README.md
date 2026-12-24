# FICMUN-V website

**The website and registration system for the fifth FIC Nur Khan Model United Nations.**

### [Visit the live site →](https://ficmun-v.vercel.app)

![FICMUN-V home page in burgundy and gold](assets/home.jpg)

<sub>The source code is private because the site handles real registrations.</sub>

## What it does

- **Tells the story of the event:** an animated home page with a countdown, an invitation that opens as you scroll, the programme and a venue gallery.
- **Takes registrations:** a four-step form covers personal details, committee and country choices, and proof of payment. Each person gets their own registration ID.
- **Answers "am I in?":** people check their status with their ID and email.
- **Gives the team one place to work:** a private desk to search, review payments, approve or reject, assign committees and export to CSV.

## How it's built

| Part | Technology |
|---|---|
| Site | React, Vite, GSAP, Motion |
| Database, sign-in and file storage | Supabase |
| Emails | Supabase Edge Function |
| Hosting | Vercel |

Some animated components are adapted from [React Bits](https://github.com/DavidHDev/react-bits).

## Easy to update

Dates, fees, committees and FAQs sit in one settings file, so the organisers' changes don't touch the page code.

---

Designed and built by [M. Umer Aamir](https://github.com/b4lll1).
