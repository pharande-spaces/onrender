# Vaarivana — The Amenities (Render)

Static landing page for the **Vaarivana by Pharande Spaces** amenities and
clubhouse in Urse, Pune. No PHP, no build step, no dependencies.

```
render/
├── render.yaml           static site blueprint
├── README.md
└── public/
    ├── index.html
    ├── _headers          cache + security headers
    ├── assets/css/       base.css + verdant.css
    ├── assets/js/site.js
    └── images/
```

## Deploy

**Blueprint (recommended)**
1. Push this folder to a repository.
2. In Render: **New → Blueprint**, pick the repo.
3. Render reads `render.yaml`: a `static` web service publishing `./public`.
4. Accept the plan and deploy. Render assigns
   `https://vaarivana-amenities.onrender.com`.

**Dashboard (manual)**
1. **New → Static Site**.
2. Name: `vaarivana-amenities`.
3. Build command: `echo "Static site - no build required"`.
4. Publish directory: `public`.
5. Create the service.

**Local check**
```bash
python -m http.server 8080 --directory public
```

## Settings

| Setting | Value |
|---|---|
| Type | Static site |
| Build command | `echo "Static site - no build required"` |
| Publish directory | `public` |
| Pull request previews | disabled (`render.yaml`) |

## Environment variables

None required — the page has no server-side code.

## The enquiry form

Client-side only: it validates and confirms in the browser but **does not send
anything**. To capture leads, set the `action` on the `<form>` element in
`public/index.html` to your endpoint:

```html
<form class="enq__form enq__form--tiles" action="https://formspree.io/f/YOUR_ID" method="post" ...>
```

`assets/js/site.js` then POSTs the fields and shows the success panel only
after a 2xx response. If your endpoint returns a non-2xx status the visitor is
shown the sales phone number instead.

## SEO

- Canonical and `og:url` point at `https://vaarivana.com/amenities/`, the
  permanent home for this content, so the five platform copies are not
  treated as duplicate content. To make the Render subdomain canonical
  instead, update both values in `public/index.html`.
- `og:image` points at `https://vaarivana.com/images/vaarivana-og.jpg`; the
  file is included at `public/images/vaarivana-og.jpg`.

## Notes

- Render static sites have no runtime, so PHP is not required.
- Free static sites sleep after inactivity; the first request after an idle
  period can take a few seconds.
- Replace any image by dropping a file with the same name into `public/images/`.
