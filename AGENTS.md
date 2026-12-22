<!-- LOVABLE:BEGIN -->
> [!IMPORTANT]
> This project is connected to [Lovable](https://lovable.dev). Avoid rewriting
> published git history — force pushing, or rebasing/amending/squashing commits
> that are already pushed — as it rewrites history on Lovable's side and the
> user will likely lose their project history.
>
> Commits you push to the connected branch sync back to Lovable and show up in
> the editor, so keep the branch in a working state.

## What Lovable manages

Rules outside this block are the project's own. Change the pieces below in
Lovable, not by hand. With the [Lovable MCP](https://mcp.lovable.dev)
connected, `send_message` asks Lovable to do it; otherwise ask the user to
use the editor.

- **Database.** Do not add or edit `supabase/migrations/` or `drizzle/`.
  Ask Lovable to change the schema.
- **Generated files.** Do not edit a file whose header says it is automatically
  generated.
- **AI gateway.** Keep model calls on Lovable's gateway, and keep
  `LOVABLE_API_KEY` out of browser code.
- **Connectors.** Lovable provides native connectors. `list_connectors` shows
  which are enabled; `get_connector_setup_url` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules

- Voter search runs in the browser: matching and filters live in `src/lib/voter-search.ts` (pure functions, tested in `src/test/voter-search.test.ts`) and the data comes from `src/lib/voter-data.ts`. Why: the site must stay free to host, with no login or paid backend.
- `src/lib/voter-data.ts` holds invented sample voters behind `IS_SAMPLE_DATA`; real voter data replaces that module's exports, not the search or page code. Why: the page shows a sample notice until real data is wired.
- The site is one prerendered page that must work as static files from a sub-folder: asset and link URLs go through `import.meta.env.BASE_URL` (Vite `base` from `BASE_PATH`, router `basepath`), never a hard-coded leading `/`. Why: it is hosted on GitHub Pages at `/<repository-name>/` via `.github/workflows/deploy.yml`.
- Uploaded voter-list PDFs are read in the browser (`src/lib/pdf-text.ts`, loaded by dynamic import only), parsed by pure functions in `src/lib/voter-pdf-parse.ts`, and stored per visitor in IndexedDB (`src/lib/voter-uploads.ts`); when any upload exists it replaces the sample data. Why: the owner chose uploads visible only to the uploader, with no server.
