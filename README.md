# Local business website starter (Romanian)

A one-file website for small local businesses: a sticky call button, a services list, and a quote form that opens WhatsApp with the message already written. No build step, no dependencies, no tracking.

I make websites for small businesses around Huedin and Cluj, Romania. Most of them need the same few things, so I got tired of rebuilding them each time and put them here.

## Use it

1. Open `index.html` in a text editor.
2. Edit the `SITE` block near the bottom (name, phone, WhatsApp number, services).
3. Upload the file to any host. Netlify, Cloudflare Pages and GitHub Pages all work.

## Why it's built this way

- **Phone first.** On a phone the call and WhatsApp buttons stay fixed at the bottom of the screen. Many local customers just want to call.
- **One file, about 6 KB.** It loads fast on slow mobile connections and is easy to hand over to a client.
- **No form backend.** The form builds a WhatsApp message instead of storing data, so there's nothing to host or secure.

## Planned

- A second layout for shops with a product list
- Notes on setting up a Google Business profile
- A script for moving product data from an old site to a new one

Contributions and issues are welcome, including in Romanian.

## License

MIT
