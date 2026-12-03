# Al-Taiba International Tours & Travels

Node.js/Express website project for deployment on Hostinger Node.js hosting.

## Hostinger deployment

1. Push the complete website source and assets to this repository.
2. In Hostinger, create a Node.js application and connect it to this GitHub repository.
3. Set the startup file to `server.js`, use Node.js 18 or later, and install dependencies with `npm install`.
4. Configure the environment variable `ADMIN_PASSWORD` to a strong, unique password. Do not commit `.env` or credentials to GitHub.
5. Deploy/restart the application after setting the environment variable.

## Files still needed for a complete website

The repository currently contains the Express server and package metadata. Add the HTML pages, `assets/` directory, `data/content.json` (or initialize it through the CMS), and the referenced JavaScript/CSS files before deployment. The server routes expect these files in the repository root and the static assets under `assets/`.
