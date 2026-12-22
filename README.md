# Brazil Spring Break landing page

Upload `index.html` and the `assets` folder to the root of the `brazil-spring-break` GitHub repo (replace the old index.html). GitHub Pages serves it at https://laurenneym.github.io/brazil-spring-break/

## Connect the forms to Formspree (about 5 minutes, once)

All three forms (waitlist, "Stay in the loop" and brand inquiries) send to one Formspree form. Each submission is emailed to you, with a subject line saying which form it came from, and is saved in your Formspree inbox.

1. Sign up at https://formspree.io with laurenne@founderswoborders.com and confirm your email.
2. Create a new form, e.g. "Brazil Spring Break".
3. Copy its endpoint (looks like `https://formspree.io/f/abcdwxyz`).
4. In `index.html`, find `const FORMSPREE_URL="";` near the bottom and paste the endpoint between the quotes. Save and upload to GitHub.
5. Test: fill in the waitlist form on the live page. The first submission may ask you to confirm the form in Formspree; after that every sign-up arrives by email.
6. In the form's settings, add https://laurenneym.github.io as an allowed domain so others can't post to your form.

Google Sheets: in the Formspree form, open Plugins > Google Sheets and connect your Google account. Every new submission becomes a row. Formspree includes this on its paid plans (Personal and up); on the free plan you can export submissions as a CSV and open it in Sheets.

Until `FORMSPREE_URL` is filled in, the forms open an email to laurenne@founderswoborders.com with the person's details instead.

## Also
- TikTok: replace `[TIKTOK-URL]` in the footer with your TikTok link.
- The countdown runs to February 1, 2027, 11:59 pm Eastern.

## "Your journey begins" page (journey.html)
After someone joins the waitlist, the passport pop-up's "See your next stamps" button opens journey.html. Live link once uploaded:
https://laurenneym.github.io/brazil-spring-break/journey.html
Add ?name=Maya to the end to personalize it. In Mailchimp use ?name=*|FNAME|*.
Links live at the bottom of journey.html in `const LINKS`: apply (Google Form), budget (add your travel budget form link), call (Calendly).
The email GIF is assets/stamp-brazil.gif.
