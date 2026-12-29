# City1 holding pages

Static "coming soon" pages for City1 towns, owned by DAKP Connected Limited.

| Folder | Netlify project (City1 team) | Domain |
| --- | --- | --- |
| `bristol1/` | bristol-1 | bristol1.co.uk |
| `basingstoke1/` | none (basingstoke-1 now builds the live site from shared-ground/bath1) | basingstoke1.co.uk |
| `city1/` | city1-network | city1.co.uk |

Each Netlify project is linked to this repo with no base directory. The root `netlify.toml` copies the folder matching the project name (bristol-1 → bristol1) into `dist` and publishes it.

To change a page, edit its folder and push to `main`; Netlify deploys every linked project automatically.
