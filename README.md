# Free Indeed Foundation — wepleadthefif.org

Website for the Free Indeed Foundation (FIF), empowering justice-impacted
individuals — and their families — toward economic stability through
workforce development and career pathways.

Plain static HTML/CSS/JS. No build step, no dependencies — open
`index.html` directly in a browser to preview.

## Structure

```
index.html              the whole site
assets/team/            team photos
assets/media/           self-hosted video (see assets/media/README.md)
```

## To finish setting up

1. **Video**: drop a clip in as `assets/media/fif-story.mp4` (see that
   folder's README for specs).
2. **Booking**: create a free Calendly account at calendly.com, then
   replace `YOUR-CALENDLY-USERNAME` in `index.html` (search for
   `CALENDLY_URL`) with your real scheduling link.
3. **Walter's photo**: swap the placeholder avatar in the Team section
   for a real headshot once one's available (`assets/team/`).
4. **Deploy + domain**: hosted on [wherever we deploy it — GitHub Pages/
   Netlify], with wepleadthefif.org's DNS at GoDaddy pointed at it.
