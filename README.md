# V² Digital Agency

A full-stack digital agency website for V² Digital Agency, built with Node.js, Express, and a responsive vanilla HTML/CSS/JavaScript frontend. The site presents digital services, interactive pricing, a chat-style product assistant, contact form, Razorpay checkout, and a post-payment dashboard.

## Features

- Responsive agency landing page
- Digital service catalog:
  - Website development
  - Instagram Reels management
  - WhatsApp management
  - YouTube Shorts
  - Job search and matching
  - Custom digital solutions
- Interactive service details and chat assistant
- Starter, Growth, and Complete pricing plans
- Razorpay payment integration
- Contact form API
- Client dashboard for displaying selected services and payment details

## Tech Stack

- Node.js
- Express 5
- Razorpay SDK
- Vanilla JavaScript
- HTML and CSS
- dotenv

## Prerequisites

- Node.js 18 or later
- npm
- A Razorpay account for payment testing

## Installation

```bash
git clone https://github.com/vinay5ain/VSquare.git
cd VSquare
npm install
```

## Environment Variables

Create a `.env` file in the project root:

```env
PORT=3000
RAZORPAY_KEY_ID=rzp_test_your_key_id
RAZORPAY_KEY_SECRET=your_key_secret
```

Use Razorpay Test Mode credentials during development. Never commit `.env` or expose the key secret in frontend files.

## Run the Application

```bash
npm start
```

Open `http://localhost:3000` in a browser.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/contact` | Accepts a contact form submission |
| `POST` | `/create-order` | Creates a Razorpay order for a known plan |
| `POST` | `/verify-payment` | Verifies a Razorpay payment signature |

### Example: Create an Order

```json
POST /create-order
{
  "plan": "starter"
}
```

Supported plans: `starter`, `growth`, and `complete`.

### Contact Request

```json
POST /contact
{
  "name": "Example Customer",
  "email": "customer@example.com",
  "service": "Website Development",
  "message": "I would like to discuss a website."
}
```

## Project Structure

```text
VSquare/
├── Public/
│   ├── assets/          # Images and media assets
│   ├── index.html       # Main agency website
│   ├── style.css        # Main website styles
│   ├── script.js        # UI interactions and client-side payments
│   ├── dashboard.html   # Post-payment dashboard
│   └── dashboard.css    # Dashboard styles
├── server.js            # Express server and API routes
├── package.json         # Dependencies and npm scripts
└── package-lock.json    # Locked dependency versions
```

## Payment Notes

The frontend currently uses Razorpay Checkout for browser payments, while `server.js` also provides order creation and payment-signature verification routes. In production, create and verify every order on the backend and store verified orders and customer records in a database.

The contact submissions and pending orders are currently held in memory or logged only; they are not persisted across server restarts.

## Development Notes

- Static files are served from the `Public` directory.
- The server listens on `PORT`, with `3000` as the default.
- The application exits at startup if the Razorpay key ID or key secret is missing.
- No automated test suite is currently configured.
