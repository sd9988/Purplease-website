# Discuss Your Project page

Live at https://purplease.com/discuss-your-project/ (WordPress page ID 2703).

- `page-content.html` is the page's content (one Custom HTML block with scoped styles). Paste it into the page's code editor to restore or update it.
- The form is Contact Form 7 form ID 2704, "Discuss Your Project" (shortcode `[contact-form-7 id="1be5f13" title="Discuss Your Project"]`).
  - Emails info@purplease.com with any attached brief; Reply-To is the customer.
  - Sends the customer an automatic thank-you email.
  - Submissions are also saved by the CFDB7 plugin (wp-admin → Contact Forms → Contact Form DB).
- Fields accept pre-filled values from the URL (`default:get`): `your-name`, `your-email`, `your-company`, `your-phone`, `your-service`, `your-budget`, `your-start`, `your-project`, `your-message`. The rate card's "Discuss this team" button uses this.
