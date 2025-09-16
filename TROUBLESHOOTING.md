# Contact Form Troubleshooting Guide

## 🚨 QUICK FIX for "The recipients address is empty" Error

**If you see this error:** `"The recipients address is empty" (422)`

**Solution:** Configure the recipient email in your EmailJS service:
1. Go to [EmailJS Dashboard](https://dashboard.emailjs.com/)
2. Click "Email Services"
3. Find `service_vsqlj8d` and click "Edit"
4. Set the "To Email" field to: `baljit2611@gmail.com`
5. Save the service
6. Test your form again

---

If your contact form is showing "Failed to send message", follow these steps:

## Step 1: Check Browser Console

1. Open your website
2. Right-click and select "Inspect" or press F12
3. Go to the "Console" tab
4. Try submitting the form
5. Look for error messages and copy them

## Step 2: Verify EmailJS Setup

### Check Your EmailJS Dashboard:
1. Go to [EmailJS Dashboard](https://dashboard.emailjs.com/)
2. Verify these IDs match your HTML:

**User ID:** `JyDprUPFLEYFbqlWj`
**Service ID:** `service_vsqlj8d`
**Template ID:** `template_2gw5bso`

### Check Email Service Status:
1. Go to "Email Services" in your dashboard
2. Make sure `service_vsqlj8d` is **Active** and **Connected**
3. If it shows "Disconnected", reconnect it

### Check Email Template:
1. Go to "Email Templates" in your dashboard
2. Open `template_2gw5bso`
3. Verify it contains these variables:
   - `{{from_name}}`
   - `{{from_email}}`
   - `{{from_phone}}`
   - `{{message}}`

## Step 3: Common Issues & Solutions

### Issue 1: "Service not found"
- **Solution:** Check if your service ID is correct
- **Action:** Go to Email Services and copy the exact service ID

### Issue 2: "Template not found"
- **Solution:** Check if your template ID is correct
- **Action:** Go to Email Templates and copy the exact template ID

### Issue 3: "Authentication failed"
- **Solution:** Reconnect your email service
- **Action:** Go to Email Services → Edit → Reconnect

### Issue 4: "Invalid template variables"
- **Solution:** Check template variable names
- **Action:** Make sure template uses: `{{from_name}}`, `{{from_email}}`, `{{from_phone}}`, `{{message}}`

### Issue 5: "The recipients address is empty" (422 Error)
- **Solution:** Configure recipient email in EmailJS service
- **Action:** Go to Email Services → Edit your service → Set "To Email" field to your email address

## Step 4: Test EmailJS Connection

Add this test button to your HTML temporarily:

```html
<button onclick="testEmailJS()" class="mt-4 px-4 py-2 bg-blue-500 text-white rounded">
  Test EmailJS Connection
</button>

<script>
function testEmailJS() {
  emailjs.send('service_vsqlj8d', 'template_2gw5bso', {
    from_name: 'Test User',
    from_email: 'test@example.com',
    from_phone: '1234567890',
    message: 'This is a test message'
  })
  .then(function(response) {
    alert('Test email sent successfully!');
    console.log('SUCCESS!', response.status, response.text);
  })
  .catch(function(error) {
    alert('Test failed: ' + error.text);
    console.log('FAILED...', error);
  });
}
</script>
```

## Step 5: Check EmailJS Limits

- **Free Plan:** 200 emails/month
- **Check Usage:** Go to EmailJS Dashboard → Account → Usage
- **If Limit Reached:** Upgrade plan or wait for next month

## Step 6: Alternative Quick Fix

If EmailJS continues to have issues, try Formspree:

1. Go to [Formspree.io](https://formspree.io/)
2. Create account and get your endpoint
3. Replace your form with:

```html
<form action="https://formspree.io/f/YOUR_ENDPOINT" method="POST">
  <input type="text" name="name" placeholder="Your Name" required>
  <input type="email" name="email" placeholder="Your Email" required>
  <input type="tel" name="phone" placeholder="Your Phone Number" required>
  <textarea name="message" placeholder="Your Message" required></textarea>
  <button type="submit">Send Message</button>
</form>
```

## Need More Help?

1. **EmailJS Support:** [support@emailjs.com](mailto:support@emailjs.com)
2. **Check Console Errors:** Share any error messages you see
3. **Verify Setup:** Double-check all IDs and template variables
