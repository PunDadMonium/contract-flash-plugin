---
name: draft-and-sign
description: Add a contract to Contract Flash, draft a new agreement from one the user already has there, or send a contract for e-signature. Use when the user wants to upload, draft or get a contract signed with Contract Flash.
---

# Add, draft and send for signature

1. To add a file, use `cf_upload_file` if this app can pass files to it. Otherwise call `cf_create_upload_link` and give the user the link. Check `cf_get_contract` until its status is `ready`.
2. To draft, call `cf_list_available_draft_templates`, agree on the starting contract with the user, then call `cf_generate_draft`. Use `cf_update_draft` for changes.
3. Before `cf_send_for_signature`, show the document name and every signer's name and email, and wait for a clear yes. It sends real emails.
4. Check progress with `cf_get_signature_status` or `cf_list_signature_requests`.
5. Drafts need the user's own review. Do not give legal advice.
