# EmailJS Setup Guide for Portfolio Contact Form

## Overview
This guide will help you set up EmailJS to receive emails from your portfolio contact form directly to your inbox, allowing you to reply to them.

## Step 1: Create an EmailJS Account

1. Go to [https://www.emailjs.com/](https://www.emailjs.com/)
2. Click **Sign Up** (it's free for up to 200 emails/month)
3. Create your account using email or Google

## Step 2: Add an Email Service

1. After logging in, go to **Email Services** in the dashboard
2. Click **Add New Service**
3. Choose your email provider:
   - **Gmail** (recommended for personal use)
   - **Outlook**
   - **Yahoo**
   - Or any other supported service
4. Click **Connect Account** and authorize EmailJS to send emails on your behalf
5. **Copy the Service ID** (you'll need this later)

## Step 3: Create an Email Template

1. Go to **Email Templates** in the dashboard
2. Click **Create New Template**
3. Use this template configuration:

### Template Settings:
- **Template Name**: Portfolio Contact Form
- **Subject**: New Contact Form Message: {{subject}}

### Email Body Template:
```
Hello Kishore,

You have received a new message from your portfolio website.

From: {{from_name}}
Email: {{reply_to}}
Subject: {{subject}}

Message:
{{message}}

---
This email was sent from your portfolio contact form.
Reply directly to this email to respond to {{from_name}}.
```

### Important Template Variables:
- `{{from_name}}` - Sender's name
- `{{reply_to}}` - Sender's email (this allows you to reply)
- `{{subject}}` - Email subject
- `{{message}}` - Message content

4. In the **To Email** field, enter: `kishorekumarramaraj@gmail.com`
5. In the **From Name** field, enter: `{{from_name}}`
6. In the **Reply To** field, enter: `{{reply_to}}` (CRITICAL - this enables replies)
7. Click **Save**
8. **Copy the Template ID** (you'll need this later)

## Step 4: Get Your Public Key

1. Go to **Account** → **General** in the EmailJS dashboard
2. Find your **Public Key** (also called API Key)
3. **Copy the Public Key**

## Step 5: Update Your Portfolio Code

Open `js/script.js` and replace these placeholders:

```javascript
// Line 80: Replace with your Public Key
emailjs.init('YOUR_PUBLIC_KEY');

// Lines 98-99: Replace with your Service ID and Template ID
const response = await emailjs.sendForm(
    'YOUR_SERVICE_ID',    // Replace with your Service ID
    'YOUR_TEMPLATE_ID',   // Replace with your Template ID
    contactForm
);
```

### Example (with fake IDs):
```javascript
emailjs.init('abc123XYZ456');

const response = await emailjs.sendForm(
    'service_abc1234',
    'template_xyz5678',
    contactForm
);
```

## Step 6: Test Your Contact Form

1. Open your portfolio website
2. Go to the Contact section
3. Fill out the form with test data
4. Click **Send Message**
5. Check your email inbox (`kishorekumarramaraj@gmail.com`)
6. You should receive the message
7. **Reply directly to that email** - it will go to the sender's email address!

## How Reply-To Works

When someone fills out your contact form:
1. EmailJS sends the message to your email (`kishorekumarramaraj@gmail.com`)
2. The email's **Reply-To** field is set to the sender's email
3. When you click "Reply" in your email client, it automatically addresses the response to the sender
4. You can have a normal email conversation!

## Troubleshooting

### Emails not sending?
- Check that all three IDs are correctly entered in `script.js`
- Verify your EmailJS service is connected and active
- Check the browser console for error messages

### Can't reply to emails?
- Make sure the template has `{{reply_to}}` in the Reply-To field
- Verify the form field name is `reply_to` (already set in your HTML)

### Getting spam/blocked emails?
- Add EmailJS to your email whitelist
- Check your spam folder
- Verify your email service is properly connected in EmailJS

## Free Tier Limits

EmailJS free tier includes:
- **200 emails per month**
- **2 email services**
- **2 email templates**
- All features enabled

For more emails, you can upgrade to a paid plan.

## Security Notes

- Your Public Key is safe to expose in client-side code
- Never share your Private Key (not used in this setup)
- EmailJS handles all email authentication securely
- The form field names (`from_name`, `reply_to`, `subject`, `message`) must match the template variables

## Support

If you need help:
- EmailJS Documentation: [https://www.emailjs.com/docs/](https://www.emailjs.com/docs/)
- EmailJS Support: [https://www.emailjs.com/support/](https://www.emailjs.com/support/)

---

**That's it! Once configured, you'll receive all contact form submissions directly to your inbox and can reply to them like normal emails.**
