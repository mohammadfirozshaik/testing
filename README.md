# Crave

Crave is a static food discovery demo. Open `index.html` in a browser, or run `python3 -m http.server 8000` from this directory and visit `http://localhost:8000`.

Search dishes and restaurants, filter or sort the catalogue, save favourites, and open a dish to view details and calculate a quantity total. Favourites are stored in the browser's local storage. The catalogue is a demo; ordering is unavailable.

## Deploy to Vercel

Deploy the repository root with the Vercel CLI: `vercel --prod`. `vercel.json` selects the **Other** framework preset, skips the build command, and serves files directly from the project root. No framework or package installation is needed.
