# DigiCard

Digital visiting cards. Each card has its own public page and QR code, so a customer can save the contact or start a call in one tap.

## Features

- Public page for each card at `/c/username`
- Five color themes and up to 12 links per card
- vCard download, WhatsApp and call buttons
- QR code and a view counter
- Dashboard to create and edit cards

## Getting started

You need Node.js 20.9 or newer.

```bash
git clone https://github.com/0xzahed/digicard.git
cd digicard
npm install
npm run dev
```

Open http://localhost:3000 and use the demo data button to fill the dashboard.

## Configuration

Everything is optional. To change a setting, create a `.env.local` file in the project root:

```bash
MONGODB_URI=mongodb://localhost:27017/digicard
```

Without `MONGODB_URI` the app saves to a local file in `.data/`, which is git-ignored.

## API

| Route | Methods | Purpose |
|---|---|---|
| `/api/cards` | GET, POST, PATCH, DELETE | Manage cards |
| `/api/cards/[username]/vcard` | GET | Download the contact as a vCard |
| `/api/seed` | POST | Add demo data |

## Project structure

```text
app/       dashboard, public card page and API routes
lib/       business rules, storage and database connection
models/    Mongoose schemas
```

## Good to know

- There is no login yet. Add authentication before putting real customer data in it or hosting it publicly.

## Built with

Next.js 16, React 19, TypeScript, Tailwind CSS 4, react-qr-code and Mongoose.
