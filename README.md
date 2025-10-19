# Kat Lady · Luxe Liaisons

Sumptuous single-page companion site featuring seductive maroon tones, lavender highlights, and cursive headlines powered by Tailwind CDN.

## Preview Locally

1. Clone or download the project.
2. Open `index.html` directly in your browser, or serve the directory with any static server (for example, `python3 -m http.server 3000`).

## Preparing for GitHub

```bash
git init
git add .
git commit -m "Initial commit: Kat Lady landing page"
git branch -M main
git remote add origin https://github.com/<your-account>/<your-repo>.git
git push -u origin main
```

Update the remote URL to match your GitHub repository.

## Deploying to Vercel

### Option 1 · Vercel Dashboard
1. Push the repo to GitHub.
2. Visit [vercel.com/import/git](https://vercel.com/import/git), connect your GitHub account, and select the repository.
3. Use the following settings when prompted:
   - **Framework Preset:** `Other`
   - **Root Directory:** `/`
   - **Build Command:** _leave empty_
   - **Output Directory:** `./`
4. Deploy. Vercel will serve `index.html` and the accompanying images as static assets.

### Option 2 · Vercel CLI
```bash
npm install -g vercel
vercel login
vercel --prod
```
When asked for build settings during the first deploy, choose:
- Root directory: `./`
- Build command: `None`
- Output directory: `./`

The answers are saved in `.vercel/project.json` (ignored by default).

## Customizing

- Tweak the palette or typography in the `<style>` block of `index.html`.
- Replace the placeholder gallery images (`kat1.png`, `kat2.png`, etc.) with your own assets while keeping the same filenames or updating the `<img>` `src` paths.
- If you add more pages or assets, update `vercel.json` (or re-run `vercel --prod`) to ensure they are included.

## License

No license specified.
