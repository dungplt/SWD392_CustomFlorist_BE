# SWD392_CustomFlorist
This is a flower shop where customers can customize the bouquet they want to purchase.

## Required environment variables
Set these variables before you start the application. The repository contains no default values for them. Do not commit the values.

| Variable | Value |
|---|---|
| `FIREBASE_CREDENTIALS` | Location of the Firebase service account JSON file, for example `file:/etc/secrets/firebase-key.json` |
| `GOOGLE_API_KEY` | Gemini API key for the chatbot |
| `GOOGLE_OAUTH2_CLIENT_SECRET` | Google sign-in client secret |
| `JWT_SECRET_KEY` | Base64 signing key. Create one with `openssl rand -base64 48` |
| `MAIL_USERNAME`, `MAIL_PASSWORD` | Brevo SMTP login and key |
| `VNPAY_SECRET_KEY` | VNPay hash secret |
