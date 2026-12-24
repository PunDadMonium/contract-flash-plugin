---
name: contract-questions
description: Answer questions about the user's own contracts stored in Contract Flash, such as what a contract says, who it is with, what it is worth or whether it is signed, and quote the exact clause. Use when the user asks about contracts in their contract management system or repository.
---

# Answer questions about contracts

1. Find the contract with `cf_search_contracts`, using the other party's name or the file name. Then call `cf_get_contract` for its key facts.
2. For exact wording, call `cf_get_contract_extracted_text`. If `next_offset` is set, keep reading from that offset until it is empty, then answer. Quote word for word and name the contract.
3. If the workspace is empty, say so. Offer to add a first contract, or to show the made-up one from `cf_get_sample_contract`.
4. If a tool says the plan or role does not allow something, pass that message on as it is.
5. Say what the contract says. Do not give legal advice; suggest a lawyer for questions about enforceability or legal risk.
