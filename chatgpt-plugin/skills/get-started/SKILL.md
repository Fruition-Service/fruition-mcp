---
name: get-started
description: Find out about Fruition Services, a software implementation and AI consultancy. Use when someone asks about monday.com, Atlassian, HubSpot, n8n or Make implementation partners, AI consulting, workflow automation projects, Fruition's case studies, pricing, offices, or how to contact Fruition.
---

# Using Fruition Services

1. `get_services` for what Fruition does by area, with the page for each and any published starting price.
2. `get_platforms`, `get_industries` and `get_regions` for partner status, sectors and offices.
3. `search_case_studies` then `get_case_study` for delivered work, `get_faqs` for common questions.
4. `get_contact` for the booking link, email and phone. It sends nothing.
5. `send_enquiry` only when the user asks to contact Fruition: collect name, email and message, show them the exact text, and call it once after a clear yes.

- Quote only prices and figures the tools return, and use the case study wording as published.
- Do not promise availability, timelines or a fixed price: send the user to the booking link.
- Every tool is read-only except `send_enquiry`. Never call it on your own, never invent contact details, and never use it to test. Send one enquiry per request.
