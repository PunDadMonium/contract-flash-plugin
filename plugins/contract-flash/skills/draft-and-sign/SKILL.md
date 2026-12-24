---
name: draft-and-sign
description: Add a contract to Contract Flash, draft a new agreement from one the user already has there, or send a contract for e-signature. Use when the user wants to upload, draft or get a contract signed with Contract Flash.
---

# Add, draft and send for signature

1. To add a file, use `cf_upload_file` if this app can pass files to it. Otherwise call `cf_create_upload_link` and give the user the link. If the user wants the document signed but not kept with their contracts, set `purpose` to `sign_only`. Check `cf_get_contract` until its status is `ready` (for `sign_only`, until `has_extracted_text` is true). If the status is `error` or `needs_review`, stop and tell the user the document could not be read.
2. To draft, call `cf_list_available_draft_templates`, agree on the starting contract with the user, then call `cf_generate_draft`. To change a draft, send its complete new text with `cf_update_draft`, because what you send replaces the whole draft. Show the user what changed.
3. Before `cf_send_for_signature`, show the document name, every signer's name and email, the signing order and anyone copied, and wait for a clear yes. It sends real emails. If it returns `missing_content`, tell the user what may be missing and ask again before sending.
4. Check progress with `cf_get_signature_status` or `cf_list_signature_requests`.
5. Drafts need the user's own review. Do not give legal advice.
