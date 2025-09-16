# Contact Form Email Setup Guide

Your contact form is now configured to send emails using EmailJS. Follow these steps to set it up:

## Step 1: Create an EmailJS Account

1. Go to [EmailJS.com](https://www.emailjs.com/)
2. Sign up for a free account
3. Verify your email address

## Step 2: Set Up Email Service

1. In your EmailJS dashboard, go to "Email Services"
2. Click "Add New Service"
3. Choose your email provider (Gmail, Outlook, etc.)
4. Follow the authentication steps
5. **IMPORTANT:** In the service settings, set the "To Email" field to your email address (`baljit2611@gmail.com`)
6. Note down your **Service ID**

## Step 3: Create Email Template

1. Go to "Email Templates" in your dashboard
2. Click "Create New Template"
3. Use this template content:

```
Subject: New Contact Form Message from {{from_name}}

Name: {{from_name}}
Email: {{from_email}}
Phone: {{from_phone}}
Message: {{message}}

This message was sent from your website contact form.
```

4. Save the template and note down your **Template ID**

## Step 4: Update Your HTML

Replace the placeholder values in your `index.html` file:

1. **User ID**: Find it in your EmailJS dashboard under "Account" → "API Keys"
2. **Service ID**: From Step 2
3. **Template ID**: From Step 3
4. **Your Email**: Replace `'your-email@example.com'` with your actual email

```javascript
// Replace these values:
emailjs.init('YOUR_USER_ID'); // Your EmailJS User ID
emailjs.send('YOUR_SERVICE_ID', 'YOUR_TEMPLATE_ID', { // Your Service and Template IDs
  // ... other parameters ...
  to_email: 'your-email@example.com' // Your actual email address
})
```

## Step 5: Test the Form

1. Open your website
2. Fill out the contact form
3. Submit the form
4. Check your email for the message

## Features Added

- ✅ Form validation
- ✅ Loading states
- ✅ Success/error messages
- ✅ Email sending functionality
- ✅ Form reset after successful submission
- ✅ Responsive design maintained

## Alternative Solutions

If you prefer not to use EmailJS, here are other options:

### Option 1: Formspree (Easier)
- Go to [Formspree.io](https://formspree.io/)
- Create a free account
- Get your form endpoint
- Replace the form action with your Formspree endpoint

### Option 2: Netlify Forms (Free hosting)
- Deploy your site to Netlify
- Add `netlify` attribute to your form
- Forms are automatically handled

### Option 3: Backend Solution
- Create a Node.js/Express server
- Use Nodemailer to send emails
- Requires hosting and domain

## Support

If you need help setting up EmailJS:
- [EmailJS Documentation](https://www.emailjs.com/docs/)
- [EmailJS Support](https://www.emailjs.com/support/)

## Security Notes

- EmailJS is safe for client-side use
- No sensitive data is stored on their servers
- Free tier allows 200 emails/month
- Consider upgrading for business use
