# Cinematic Canvas

## Deploy to Cloudflare Pages

1. Push this repository to GitHub or GitLab.
2. In the Cloudflare dashboard, open **Workers & Pages** and create a Pages project connected to the repository.
3. Use these build settings:
   - Framework preset: **Vite**
   - Build command: `npm run build`
   - Build output directory: `dist`
   - Root directory: `/`
4. Save and deploy. Cloudflare will build the site on each push to the selected production branch.

The Vite base path is `/`, so generated assets work on the Pages project URL and a connected custom domain.

### TMDB API key

The app can accept a TMDB API key in its interface. To provide a default key at build time, add `VITE_TMDB_API_KEY` under **Settings > Environment variables** in the Pages project and redeploy. Vite embeds `VITE_` variables into browser code, so this is not a secret; use a TMDB key intended for client-side use and restrict it where possible.

## Local development

```sh
npm install
npm run dev
```

Create a production build locally with `npm run build`.
