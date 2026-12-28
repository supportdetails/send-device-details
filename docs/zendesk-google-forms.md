# A link for Zendesk, Google Forms and similar

No code: give your customers this link.

```
https://www.mysupportdetails.com/#form=https://help.example.com/new&field=tf_123456
```

- `form` is the address of your form
- `field` is the name of the field that receives the details

## Where to find the field name

- **Zendesk:** use the address of your request form, which ends with `/requests/new`. The field is `tf_description` for the description, or `tf_` followed by the field ID for a custom field (Admin Center > Objects and rules > Tickets > Fields). Your theme must use Templating API version 2 or higher. If customers have to log in first, the filled-in values can be lost. See the [Zendesk guide](https://support.zendesk.com/hc/en-us/articles/4408839114522-Creating-pre-filled-ticket-forms).
- **Google Forms:** open the form, choose **More**, then **Pre-fill form**. Write something in the field you want and press **Get link**. The link contains a name such as `entry.123456`: that is your field. See the [Google guide](https://support.google.com/docs/answer/2839588).

## What the customer sees

The customer presses **`Send to help.example.com`** and your form opens with the details already filled in.

**[Create your link](https://supportdetails.github.io/send-device-details/)** · **[Try it](https://supportdetails.github.io/send-device-details/)** · **[See the example form](https://github.com/supportdetails/send-device-details/blob/main/prefilled-form.html)**

## Good to know

- If your form address contains `&` or `#`, use the [link page](https://supportdetails.github.io/send-device-details/), which encodes it for you.
- The details travel in the address, so they can appear in the logs of your form service.
- **Your customer's language:** add the language code before the `#`, for example `https://www.mysupportdetails.com/de/`. The page is in 46 languages.

---

[Back to the start](https://github.com/supportdetails/send-device-details)
