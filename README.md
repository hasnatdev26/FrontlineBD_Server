# Front Line BD API

Express and MongoDB API for the Front Line BD storefront.

## Run locally

1. Install dependencies with `npm install`.
2. Copy `.env.example` to `.env` and fill in the local credentials.
3. Run `npm start` to start the API on port 5000.

## Deploy as a new Vercel project

This folder is ready to import as a standalone project in a new Vercel account.
`api/index.js` exports the Express handler and `vercel.json` sends API paths to it.

1. Push this backend folder to a Git repository and import that repository from
   the new Vercel account. Set the project Root Directory to this backend folder.
2. Select **Other** as the Framework Preset. Leave Build Command and Output
   Directory empty; Vercel will install the dependencies from `package.json`.
3. Add the following in **Settings → Environment Variables** for Production
   (and Preview too, if preview deployments need to access the same services):

   | Variable | Required | Notes |
   | --- | --- | --- |
   | `MONGODB_URI` | Yes* | MongoDB Atlas connection string. Alternatively set both `DB_USER` and `DB_PASS`. |
   | `ACCESS_TOKEN_SECRET` | Yes | Long, private random value used to sign login tokens. |
   | `CLOUDINARY_CLOUD_NAME` | Yes | Persistent image storage for product, banner, gallery, and profile uploads. |
   | `CLOUDINARY_API_KEY` | Yes | From the Cloudinary console. |
   | `CLOUDINARY_API_SECRET` | Yes | Keep private; never commit it. |
   | `DB_NAME` | Recommended | Use the database that contains the store data (currently `TechTrade` by default). |
   | `CLIENT_URL` / `FRONTEND_URL` | Recommended | Storefront origin, such as `https://frontlinebd.net`. |
   | `CORS_ORIGINS` | Optional | Comma-separated additional frontend origins, including any Vercel preview domain. |
   | `NODEMAILER_USER` / `NODEMAILER_PASS` | Optional | Enables email notifications. |
   | `MAIL_FROM`, `ADMIN_EMAIL`, `SMTP_*`, `DEEPL_API_KEY` | Optional | See `.env.example`. |
   | `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Optional | Sends order alerts to a Telegram chat. |

   *Set either `MONGODB_URI`, or both `DB_USER` and `DB_PASS`.

4. In MongoDB Atlas, allow connections from Vercel's serverless network using
   the network access setting appropriate for your Atlas setup.
5. Deploy the backend. Copy its public URL (for example,
   `https://your-api-project.vercel.app`) into the frontend's
   `VITE_API_URL`, then redeploy the frontend. Add the frontend's production
   and preview origins to the backend's `CORS_ORIGINS` when they are not the
   two `frontlinebd.net` domains.

Vercel rejects request bodies above 4.5 MB. Single image uploads are limited to
3.5 MB, and product forms limit each of their three images to 1.2 MB. Uploaded
files use `/tmp` only while processing; Cloudinary stores them permanently.
The filesystem is not persistent between serverless invocations.

Do not commit `.env` or copy secrets into this README. Add credentials through
Vercel's Environment Variables page.
