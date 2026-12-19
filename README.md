# Nashville Distance Project

Website for Nashville Distance Project, a distance running club for Nashville middle and high school runners.

It is a static site with no build step: `index.html`, the images in `img/`, and a `CNAME` file for the custom domain. Open `index.html` in a browser to preview it.

## Editing

- **Practice schedule:** comes from the NDP Google Calendar. Edit the calendar and the site updates itself. The calendar ID and API key are near the bottom of `index.html` (`CALENDAR_ID`, `API_KEY`). The key is restricted in Google Cloud Console to nashvilledistanceproject.com and to the Google Calendar API.
- **Backup schedule:** the Tuesday, Thursday and Saturday cards in `index.html` show when the calendar can't load.
- **Instagram feed:** paste a Behold (behold.so) JSON feed URL into `INSTAGRAM_FEED` in `index.html` to show the latest posts.

## Hosting

Served by GitHub Pages at https://www.nashvilledistanceproject.com. The domain is registered with GoDaddy, where its DNS records point to GitHub Pages.
