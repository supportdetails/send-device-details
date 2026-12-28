# Send device details to your support form

Your customer presses a button, and their browser, operating system, screen and IP address appear in your support form. No more emails asking "which browser do you use?".

**Anyone can use it, right away.** No sign-up, no permission to ask, no need to contact us: copy the code or the link and it works. It is free and in 46 languages. The page your customer sees is [My Support Details](https://www.mysupportdetails.com/).

> **These are tools for companies and support teams.** We do not offer technical support: your customers' requests go only to you.

### **[Get your code or link, ready to copy](https://supportdetails.github.io/send-device-details/)**

## The three ways

### 1. You have a form on your website

Add a button to your form. It opens this address:

```
https://www.mysupportdetails.com/#site=https://www.example.com&field=device-details
```

- `site` is your website
- `field` is the id of your text field

The customer presses **`Send to www.example.com`**, the details appear in your field and the tab closes.

**[Copy the code](https://github.com/supportdetails/send-device-details/blob/main/contact-form.html)** · **[Try it](https://supportdetails.github.io/send-device-details/contact-form.html)** · **[Get update notices](https://github.com/supportdetails/send-device-details/discussions/1)**

### 2. You use Zendesk, Google Forms or another form that accepts prefilled links

No code: give your customers this link.

```
https://www.mysupportdetails.com/#form=https://help.example.com/new&field=tf_123456
```

- `form` is the address of your form
- `field` is the name of the field that receives the details

**Where to find the field name**

- **Zendesk:** use the address of your request form, which ends with `/requests/new`. The field is `tf_description` for the description, or `tf_` followed by the field ID for a custom field (Admin Center > Objects and rules > Tickets > Fields). Your theme must use Templating API version 2 or higher. If customers have to log in first, the filled-in values can be lost. See the [Zendesk guide](https://support.zendesk.com/hc/en-us/articles/4408839114522-Creating-pre-filled-ticket-forms).
- **Google Forms:** open the form, choose **More**, then **Pre-fill form**. Write something in the field you want and press **Get link**. The link contains a name such as `entry.123456`: that is your field. See the [Google guide](https://support.google.com/docs/answer/2839588).

The customer presses **`Send to help.example.com`** and your form opens with the details already filled in.

**[Create your link](https://supportdetails.github.io/send-device-details/)** · **[Try it](https://supportdetails.github.io/send-device-details/)** · **[See the example form](https://github.com/supportdetails/send-device-details/blob/main/prefilled-form.html)**

### 3. You only have an email address

No code: give your customers this link.

```
https://www.mysupportdetails.com/#to=support@example.com
```

The customer presses **`Send to support@example.com`** and their email app opens with the message ready.

**[Create your link](https://supportdetails.github.io/send-device-details/)** · **[Try it](https://www.mysupportdetails.com/#to=support@example.com)**

## No button? Copy these texts

If you do not want to touch your form, ask for the details in your reply, macro or help center. You can use these texts without any credit.

<details>
<summary><b>English</b></summary>

> To help us find the problem faster, please open https://www.mysupportdetails.com/ on the device where it happens, press TAKE SCREENSHOT and attach the image to your reply. Nothing needs to be installed.

</details>

<details>
<summary><b>Italiano</b></summary>

> Per aiutarci a trovare prima il problema, apra https://www.mysupportdetails.com/it/ sul dispositivo in cui si verifica, prema CATTURA SCHERMO e alleghi l'immagine alla risposta. Non serve installare nulla.

</details>

<details>
<summary><b>Español</b></summary>

> Para ayudarnos a encontrar antes el problema, abra https://www.mysupportdetails.com/es/ en el dispositivo donde ocurre, pulse HACER CAPTURA y adjunte la imagen a su respuesta. No hay que instalar nada.

</details>

<details>
<summary><b>Deutsch</b></summary>

> Damit wir das Problem schneller finden, öffnen Sie bitte https://www.mysupportdetails.com/de/ auf dem betroffenen Gerät, klicken Sie auf BILDSCHIRMFOTO und hängen Sie das Bild an Ihre Antwort an. Es muss nichts installiert werden.

</details>

<details>
<summary><b>Français</b></summary>

> Pour nous aider à trouver le problème plus vite, ouvrez https://www.mysupportdetails.com/fr/ sur l'appareil concerné, appuyez sur CAPTURE D'ÉCRAN et joignez l'image à votre réponse. Rien à installer.

</details>

**When you prefer text to an image:**

> Please open https://www.mysupportdetails.com/, press Copy and paste the result into your reply.

The image and the text include the public IP address. If you do not need it, tell your customers to use **Private Screenshot**, or to delete the "Internet Protocol" line from the copied text.

<details>
<summary><b>A simple link button</b> for your contact page: it only opens the page, it does not fill in your form</summary>

```html
<a href="https://www.mysupportdetails.com/" target="_blank" rel="noopener"
   style="display:inline-block;padding:10px 16px;border-radius:6px;background:#1f2937;color:#fff;font:600 15px/1.2 system-ui,sans-serif;text-decoration:none">
  Get your support details
</a>
```

</details>

<details>
<summary><b>For open source projects</b>: a README line and a GitHub issue form</summary>

```markdown
Reporting a bug? Please include your [support details](https://www.mysupportdetails.com/) (browser, operating system, screen).
```

For the issue form, copy [github-issue-form.yml](https://github.com/supportdetails/send-device-details/blob/main/github-issue-form.yml) into the `.github/ISSUE_TEMPLATE/` folder of your repository. It reminds people to remove their IP address, because GitHub issues can be public.

</details>

## Good to know

- **Language:** add the language code before the `#`, for example `https://www.mysupportdetails.com/de/#to=support@example.com`.
- **Way 1** needs HTTPS. Do not add `noopener` to `window.open` and do not send the header `Cross-Origin-Opener-Policy: same-origin` on the form page. If the tabs cannot talk, the customer sees the text ready to copy.
- **Way 2:** if your form address contains `&` or `#`, use the [link page](https://supportdetails.github.io/send-device-details/), which encodes it for you. The details travel in the address, so they can appear in the logs of your form service.

## Privacy

- Nothing is sent until the customer presses the button, which shows the website or email address that receives the details.
- The details go from the customer's browser to you. They do not pass through the My Support Details server.
- They include the public IP address, which is personal data in the EU. You are responsible for the details you receive: mention them in the privacy notice linked to your form.

### Text for your privacy notice

You can copy this and adapt it to your case:

> To help you faster, our support form can add the technical details of your device: operating system, browser, screen, language, time zone, public IP address and internet provider. We use [My Support Details](https://www.mysupportdetails.com/), an independent free service, to show them to you. They reach us only if you press the "Send to" button, and we use them only to handle your request.

It also works in a help article that explains to your customers what the button does.

## Tell us what you need

This repository is also where companies help decide what comes next. Missing a detail, a format or a way to connect your help desk?

- **[Suggest an idea or vote for one](https://github.com/supportdetails/send-device-details/discussions/categories/ideas)**: tell us what your team needs and why.
- **[Report a problem](https://github.com/supportdetails/send-device-details/issues/new)** with the button or the links.

We read everything, but we cannot promise that every idea will be built. Everything here is public: do not write personal data or details of your customers. We do not provide technical support to your customers.

## Get told when something changes

**If we update the code or the links, we announce it in [this discussion](https://github.com/supportdetails/send-device-details/discussions/1).** Leave a comment there with the name and website of your company and GitHub will notify you, so your button keeps working.

It is the only thing we ask, and it is optional: the button works even if you do not write.

## Why is it free?

I have worked in IT for more than 30 years, always close to companies. I know how much time is lost asking "which browser do you use?". This is my free contribution, and also a way to let people know my work.

No ads, no paid version, no data for sale: the details go from your customer to you, without passing through us.

Who is behind it: [Michel-IT](https://github.com/Michel-IT)

## Licence

[MIT](https://github.com/supportdetails/send-device-details/blob/main/LICENSE), copyright (c) 2026 [Michel-IT](https://github.com/Michel-IT). Use it and change it freely, also in commercial websites. The only condition is to keep the comment with the author's name in the code. The visible line "Device details by My Support Details" is optional.
