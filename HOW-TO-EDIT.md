# How to edit your Ratios Bakery link page

Open `index.html` on github.com, click the pencil icon, make your change, then click **Commit changes**. The live page (ratiosbakery.vercel.app) updates by itself in about a minute.

## Buttons and wording
Find `const LINKS = [` near the bottom of `index.html`. Each line is one button:

    { label: "Call 01111162062", url: "tel:+201111162062", icon: "phone", primary: true },

- `label` is the text on the button.
- `url` is where it goes.
- `primary: true` makes it a highlighted (filled) button. Remove it for a plain white button.
- `{ heading: "Follow us" }` is a small section title.
- Icons you can use: instagram, whatsapp, phone, menu, app, map, tiktok, message, link.

Keep the quotes and the comma at the end of each line.

## Name and tagline
Search for `Ratios Bakery` and `Baked by the numbers` in `index.html` and change the text between the tags.

## Colours
Near the top of `index.html`:

    --flour:#f7f1e8;   background
    --crust:#b8763c;   highlighted buttons and accents
    --cocoa:#3b2a20;   text, borders and button shadows
    --soft:#7a6656;    small grey text

Replace the code after the colon with any hex colour (e.g. #2e5e3a for dark green).

## Display picture
1. Upload your logo to the repository as `logo.jpg` (Add file > Upload files).
2. In `index.html`, replace this line:

       <div class="mark" aria-hidden="true">R<span>:</span>B</div>

   with:

       <img class="mark" src="/logo.jpg" alt="Ratios Bakery" style="object-fit:cover">

## App store links
These live in `vercel.json` (for /ios and /android) and `app/index.html` (for /app).
