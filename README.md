# Hedake site

A simple static website for Hedake, a headache tracking app. The homepage
introduces the app and links to a placeholder for future documentation.

## Local preview

No dependencies or build step are required. From the repository root, run:

```sh
python3 -m http.server 8000
```

Visit <http://localhost:8000/> to view the site and
<http://localhost:8000/docs/> to view the documentation.

The site can be deployed as static files, including to GitHub Pages. Links are
relative so it also works when served from a subdirectory.