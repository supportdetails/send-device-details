# A button in the form on your website

Add a button to your form. It opens this address:

```
https://www.mysupportdetails.com/#site=https://www.example.com&field=device-details
```

- `site` is your website
- `field` is the id of your text field

The customer presses **`Send to www.example.com`**, the details appear in your field and the tab closes.

**[Copy the code](https://github.com/supportdetails/send-device-details/blob/main/contact-form.html)** · **[Try it](https://supportdetails.github.io/send-device-details/contact-form.html)** · **[Get update notices](https://github.com/supportdetails/send-device-details/discussions/1)**

## Good to know

- Your website needs HTTPS.
- Do not add `noopener` to `window.open` and do not send the header `Cross-Origin-Opener-Policy: same-origin` on the form page.
- If the tabs cannot talk, the customer sees the text ready to copy.
- Keep the line under the button, "A new tab opens: press **Send to** and the details come back here". Without it, some customers close the new tab and the details do not arrive.

## If your form is in another language

The page is in 46 languages. For example, for a form in Italian:

1. In the code, change `'/#site='` to `'/it/#site='`, so the page opens in Italian.
2. Translate the button and the line under it. Use the same words your customer sees on the page: in Italian the button says **Invia a**.

---

[Back to the start](https://github.com/supportdetails/send-device-details)
