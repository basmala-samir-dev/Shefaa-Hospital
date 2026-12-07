# Shefaa — Hospital Landing Page

A multi-section landing page for a hospital, built with HTML and CSS. Blue and white palette, Font Awesome icons, and a full scroll from the hero down to the appointment form and footer.

**Live demo:** https://hospital-gamma-two.vercel.app

## Sections
- **Hero:** doctor photo, "We Provide Medical Services That You Can Trust!", Get Appointment and Contact Now buttons
- **About:** who we are, with a six-point feature list (advanced equipment, 24/7 emergency care, qualified doctors, patient-centred approach, laboratories, clean environment)
- **Stats:** four counters — hospital rooms, specialist doctors, happy patients, years of experience
- **Ready to help:** three cards for Emergency Help, Enriched Pharmacy and Medical Treatment
- **Emergency banner:** 24/7 emergency call-out with a phone number and two buttons
- **Services:** six cards — General Treatment, Teeth Whitening, Heart Surgery, Ear Treatment, Vision Problems, Blood Transfusion
- **Pricing:** three packages with a per-visit price and five included items each
- **Partners:** four partner tiles (Central Hospital, Panacea Clinic, Cardiac Science, Pharmacy)
- **Doctors:** three doctor cards with photo, name, specialty and a details link
- **Blog:** three article cards with date, title and excerpt
- **Appointment:** form with name, email, phone, department, doctor, preferred date and message
- **Newsletter and footer:** subscribe strip, about text, quick links, opening hours and a second subscribe form

## Tech stack
- HTML5, one `index.html`
- CSS3: grid and flexbox layouts, cards, a full-width banner section, circular partner tiles, hover states
- Font Awesome 6.4.0 (CDN) for the icons
- No JavaScript, no framework, no build step

## Run it locally
```bash
git clone https://github.com/basmala-samir-dev/Shefaa-Hospital.git
```
Then open `index.html` in your browser.

## Project structure
```
.
├── index.html
├── css/
│   └── style.css
└── images/          (logo, about, three doctors, three blog photos, contact)
```

## Known limits / next steps
- No JavaScript: the stat counters are static text and nothing is interactive.
- The appointment and newsletter forms have no action, so they do not send anything yet. Wiring the appointment form to a backend or a form service is the obvious next step.
- Only the Blogs and Contact nav links resolve; Home, About, Services and Doctors point at ids that do not exist on the page.
- Placeholder content to replace: the lorem ipsum under the appointment heading, the emergency number, the doctor names and the prices.
- The site calls itself "Shefaa" in the header and "Ashfa Shefaa Hospital" in the footer.
