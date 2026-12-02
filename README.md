# Zeus Technology

Responsive React website for Zeus Technology, built with Vite and Tailwind CSS.

## Run locally

```sh
npm install
npm run dev
```

## Configure inquiry email

The contact form sends inquiries through EmailJS to `zeus.technologies.net@gmail.com`.

1. Create an EmailJS account and add an email service from the [Email Services dashboard](https://dashboard.emailjs.com/admin). Connect the mailbox that should send the notifications.
2. Create an email template in the [Email Templates dashboard](https://dashboard.emailjs.com/admin/templates). Configure it as follows:
   - **To Email:** `zeus.technologies.net@gmail.com`
   - **From Name:** `{{from_name}}`
   - **Reply To:** `{{reply_to}}`
   - **Subject:** `New {{service}} inquiry from {{from_name}}`
   - **Message body:**

     ```text
     Name: {{from_name}}
     Reply email: {{reply_to}}
     Service: {{service}}

     Project details:
     {{message}}
     ```
3. Copy `.env.example` to `.env.local` in the project root.
4. Fill in the EmailJS **Service ID**, **Template ID**, and **Public Key**. Find the Public Key on the [EmailJS Account page](https://dashboard.emailjs.com/admin/account).
5. Restart the Vite development server.

The `.env.local` file is ignored by Git. Never put an email account password or private key in the frontend or commit it.

See EmailJS's guides for [adding an email service](https://www.emailjs.com/docs/tutorial/adding-email-service/) and [creating an email template](https://www.emailjs.com/docs/tutorial/creating-email-template/).

## Checks

```sh
npm run lint
npm run build
```
