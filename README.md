# Real estate AI enquiry assistant (demo)

A working demo of a website chat assistant for a small real estate agency. Visitors find homes by chatting, book a viewing, and every enquiry is saved as a lead with the follow-up message it received.

It shows what I build for agencies: an assistant that answers enquiries at any hour, so no lead waits until the morning.

## What it does

- **Property search by chat.** Ask in plain words, such as "2 bed to rent in Marina under 160k", and the assistant filters the listings by area, bedrooms, rent or buy, and budget.
- **Viewing bookings.** The visitor picks a property and leaves a name, phone number and preferred time.
- **Lead capture.** Each enquiry appears in an agent view with the details and the follow-up message that was sent.
- **Export.** The agent can copy all leads as CSV for a spreadsheet or CRM.
- **Light and dark mode**, keyboard friendly, and works on phones.

The listings are sample data for Dubai and are not real properties.

## How it works

Everything runs in the browser from one file, `index.html`, with no server and no API key.

- The assistant reads the message with simple rules that pick out the area, bedrooms, budget and whether the visitor wants to rent or buy.
- Leads are kept in the browser's `localStorage`, so they stay after a page refresh on the same device.

In a client project, the same front end connects to a language model for free-form answers, to the agency's real listings, and to WhatsApp, email or a CRM for follow-up.

## Run it

Open `index.html` in any modern browser. Nothing to install.

To put it online, turn on GitHub Pages for this repository (Settings, Pages, deploy from the `main` branch).

## Built with

HTML, CSS and plain JavaScript.

## Author

Muhammad Umar Farooq, Abbottabad, Pakistan. I build AI chat assistants and lead follow-up automation for real estate agencies.
