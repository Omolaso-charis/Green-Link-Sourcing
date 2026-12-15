# Green Link Sourcing (MVP)

Static site (HTML, CSS, JavaScript) with a Netlify Function for the chatbot and Netlify Forms for quote requests.

## Contact details

- Email: greenlinksourcingng@gmail.com
- Instagram: @greenlink_sourcing (https://www.instagram.com/greenlink_sourcing/)

These appear in the footer of every page, the call-to-action buttons, `js/main.js` (`CONTACT_EMAIL`), `data/chat-faq.json` and `netlify/functions/chat.js`. Search the project for the email address to change them all.

## Deploy

1. Push this folder to a GitHub repository.
2. In Netlify, choose **Add new site** → **Import an existing project**, and select the repository. Leave build settings empty.
3. In **Site configuration → Environment variables**, add `ANTHROPIC_API_KEY`, then trigger a new deploy.
4. In **Forms**, add an email notification for the `quote` form.
5. Optional: set up an auto-reply for form submissions that confirms the two-working-day response time.

## Privacy policy

- `payment-delivery.html` holds the payment and delivery terms. The home and campaign pages show a short summary, so update those too if terms change.
- `privacy.html` covers the quote forms, campaign tracking, Netlify and Google. Update it if you add new tools, such as analytics or sign-in.

## Campaign page

- `campaign.html` is the page for social media posts. Its styles are in `css/campaign.css`, and its scripts are in `js/campaign.js`.
- Share it with campaign tags, for example `https://greenlinksourcing.netlify.app/campaign.html?utm_source=instagram&utm_campaign=lagos-qa`. The form records the source, medium and campaign, so you can see which post brought each lead.
- Enable form notifications for the `campaign-quote` form in Netlify, separate from the `quote` form.

## Not in this MVP (planned)

- Customer sign-in and order tracking (planned with Supabase Auth and a database)
- WhatsApp contact
- Product gallery
- Sample upload for shoes and bags
- Shared header and footer templates
