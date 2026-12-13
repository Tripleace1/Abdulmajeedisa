# Isa Abdulmajeed — Product Designer Portfolio

Personal portfolio site for Isa Abdulmajeed (Peakydesigns).

**Live:** https://isaabdulmajeed.netlify.app (hosted on Netlify) It is a static site made of one HTML file and its images, with no build step or dependencies.

## Pages

| Link | Page |
|---|---|
| `#home` | Hero, impact numbers, design snippets, services, process, testimonial |
| `#about` | Bio, experience timeline, skills, CV download |
| `#projects` | Filterable project list |
| `#fcmb`, `#vetkonect`, `#peakycheck`, `#social-designs`, `#versity-edge` | Case studies |
| `#contact` | Contact options |

## Structure

```
index.html                    # everything: markup, styles and script
assets/
  *.webp                      # screenshots, photos, logo, 3D illustration
  favicon.png
  Isa-Abdulmajeed-CV.pdf      # served by the "Download my CV" buttons
```

## Editing content

All text that repeats lives in arrays near the top of the `<script>` block at the bottom of `index.html`:

- `stats`: the impact numbers under the hero
- `projects`: each project's summary, tags, role, timeline, challenge, "What I did", screenshots and links
- `jobs`: the experience timeline on the About page
- `skills`, `fun`, `services`, `steps`: the lists and cards

To add a project, add an entry to `projects` and put its screenshots in `assets/` as `.webp`.

**Social links:** the X and Instagram icons in the header use `href="#"`. Replace them with real profile URLs.

## Run locally

Open `index.html` in a browser, or serve the folder:

```
python3 -m http.server 8000
```

## Deploy (free)

**Current host:** Netlify project `isaabdulmajeed`. To redeploy from this folder, run `netlify deploy --prod --dir .`, or connect the GitHub repo in Netlify so every push deploys automatically. If you change the domain, update the `og:url`, `og:image` and `canonical` tags in `index.html`.

**GitHub Pages:** go to *Settings → Pages*, set *Source* to `Deploy from a branch`, choose `main` and `/ (root)`, then save. The site goes live at `https://<username>.github.io/AbdulmajeedIsa/`.

**Netlify or Vercel:** import this repository. There is no build command, and the publish directory is the root (`/`).

**Custom domain:** add it in your host's settings, then point the domain's DNS records to the host.

## To-do

- [ ] Add one measurable outcome to each case study
- [ ] Add X and Instagram URLs
- [ ] Re-export the `vetkonect-home` and `versity-events` screenshots without the Figma toolbar
- [x] Replace `isa-portrait.webp` with a higher-resolution photo (full-length version: `isa-portrait-full.webp`)
- [ ] Update the CV PDF to match the site
