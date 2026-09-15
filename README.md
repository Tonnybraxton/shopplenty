# Shopplenty

A static storefront interface built with HTML, CSS, and bundled Bootstrap assets. The project includes product browsing, a gallery, registration screens, and informational pages.

## Preview locally

Clone the repository and serve the website directory with Python 3:

```sh
git clone https://github.com/Tonnybraxton/shopplenty.git
cd shopplenty
python -m http.server 8000 --bind 127.0.0.1 --directory shoplenty-htm-css-master
```

Open [localhost:8000](http://localhost:8000). There is no dependency installation or build step.

## Pages and assets

| Path | Purpose |
| --- | --- |
| [index.html](shoplenty-htm-css-master/index.html) | Storefront entry point |
| [products.html](shoplenty-htm-css-master/products.html) | Product listing |
| [gallery.html](shoplenty-htm-css-master/gallery.html) | Gallery |
| [register.html](shoplenty-htm-css-master/register.html) | Registration interface |
| [about.html](shoplenty-htm-css-master/about.html) and [contact.html](shoplenty-htm-css-master/contact.html) | Informational pages |
| [css](shoplenty-htm-css-master/css) | Custom styles |
| [assets](shoplenty-htm-css-master/assets) | Images |
| [bootstrap](shoplenty-htm-css-master/bootstrap) | Bundled framework assets |

## Scope

This repository contains a frontend demonstration. No application server, database, authentication service, or payment backend is included. Form screens do not establish a working account or checkout service by themselves.

## Contributing

Keep assets and relative links inside the website directory. Check affected pages at desktop and mobile widths, and include screenshots with interface changes.

## License

No project license file is currently included. Bundled libraries retain their own notices.
