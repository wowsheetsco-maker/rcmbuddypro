# Owner Console Completion

## User-facing changes
- Add an owner-console home showing the per-hospital access overview and an isolation health check with flagged items clearly called out.
- Keep hospital creation and owner invitation available from the console, with a refreshable hospitals list.
- Add the `/admin` authenticated route and ensure only verified platform owners can see console data.

## Technical details
- Read both existing report RPCs through the browser client; their SQL functions enforce platform-owner authorization.
- Use the existing create-hospital-with-owner server function for invitations, keeping service-role work inside server handlers.
- Validate the route, loading/error/empty states, invitation flow, and build output without changing unrelated admin tools.
