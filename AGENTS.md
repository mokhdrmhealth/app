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
  which are enabled; `add_connector` only returns the dashboard link. When a
  connector is enabled, calls go through the connector gateway and need
  `LOVABLE_API_KEY`. When Lovable does not provide one, users can bring their
  own key and store it in Secrets.
- **Secrets.** Lovable manages them. Do not put secret values in the repo.
<!-- LOVABLE:END -->

## Project rules
- The Makhdram Seha Mini App lives as one self-contained file at public/app.html (also delivered to the user as index.html); `/` only forwards to it, preserving the URL hash so Telegram launch data survives.
- Refresh uses the existing external login/autoLogin actions and keeps manual credentials in memory only; never persist them.
- Outside Telegram, remember only an opted-in phone number after successful login and expose standard password-manager form fields; persistent authenticated sessions require external server support, so browser storage never holds passwords or substitutes for authentication.
- Until the external server implements auditing, show an explicitly device-local, account-scoped audit of whitelisted non-secret fields; do not imply shared history or restore support.
- Staff roles: Admin sees everything; Reception uses the admin view with `.perm-mgr` elements hidden and `canAccess()` blocking finance/audit; Doctor = therapist view. UI-only — the external server must enforce the same rules.
- Invoices: generated client-side from contract data (`openInvoice`); print via print CSS, download as a standalone HTML file — no server storage or invoice numbering beyond Contract_ID.
- Extra monetary claims use external doctorSubmitClaim/adminReviewClaim actions and state.claims; never credit the wallet locally, since the server must verify roles and apply approved claims exactly once.
