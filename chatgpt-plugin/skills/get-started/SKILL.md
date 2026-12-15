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
6. `ask_implementation_calculator` for scope and cost questions, `build_quote_estimate` for a priced estimate (platform, users, teams). Always say it is an estimate, not a binding quote.
7. `get_booking_times` then `book_call` when the user wants a call: ask for their timezone, offer a few times, collect name, email, company and what they need, show the details, and call `book_call` once after a clear yes. Give them the `confirm_url`: they press Schedule Event to confirm.

- Quote only prices and figures the tools return, and use the case study wording as published.
- Do not promise availability, timelines or a fixed price: send the user to the booking link.
- Every tool is read-only except `send_enquiry` and `book_call`. Never call either on your own, never invent contact details, and never use it to test. Send one enquiry or booking per request. The booking is only made once the user has opened `confirm_url` and confirmed on Calendly, so never tell them it is booked before that.
