# rill embed sample

1. Start cloud locally and deploy desired project.
2. Create service token. `rill service create <token_name>`
3. Create `.env` file
    ```
    RILL_EMBED_EMAIL=<email on cloud>
    RILL_EMBED_SERVICE_TOKEN=<token from previous step>
    RILL_EMBED_ORG=...
    RILL_EMBED_PROJECT=...
    ```
4. Start embed server `go run ./main.go` (keep running)
5. Start embed client `cd public && npm run dev` (keep running)

Tweak the resource names from `public/src/routes/...`