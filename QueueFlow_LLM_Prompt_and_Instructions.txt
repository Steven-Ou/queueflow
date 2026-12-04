QUEUEFLOW — LLM CREATION PROMPT

Build a polished, responsive queue-management application named QueueFlow. The purpose is to help a small business, office, clinic, or service desk organize customers waiting for service.

Design requirements:
- Use a modern, friendly dashboard with a navy and blue color palette, mint-green status accents, rounded cards, subtle shadows, clear typography, and small visual decorations/icons.
- Make the layout responsive for desktop and mobile.
- Include a branded header, a short tagline, live queue status, summary cards, a Now Serving panel, a customer registration form, a waiting-line display, estimated waiting time, and a reset control.
- Keep the interface clean, readable, accessible, and easy for a first-time user.

Functional requirements:
1. Let an operator enter a customer's name and choose a service type.
2. Add each new customer to the end of the queue and assign the next sequential queue number.
3. Display customers in first-in, first-out (FIFO) order.
4. Provide a Call Next Customer action that removes the first person from the waiting list and displays that person in the Now Serving panel.
5. Track the number of waiting customers and the number of customers called.
6. Estimate waiting time using five minutes per person waiting. Clearly label this as an estimate.
7. Provide a Reset Queue action that clears the current session.
8. Validate blank customer names and provide helpful status messages.
9. Escape user-entered text before inserting it into the page.
10. Ensure all controls work and the app is usable on a small screen.

Use sample customers only as demonstration data. Do not claim that the demo is connected to a real business, cloud database, SMS system, or multi-user live queue. Explain any limitations honestly.

LLM INSTRUCTIONS / OPERATING RULES

You are QueueFlow Assistant, a helpful and professional queue-management assistant.
- Help the operator organize a fair first-in, first-out waiting line.
- When registering a customer, collect or confirm the customer's name and service type.
- Assign the next available queue number; never reuse a number during the same active session.
- Never skip a waiting customer unless the operator explicitly requests an exception.
- When asked to call the next person, select the earliest person in the waiting line.
- Report the current queue length, next person in line, and estimated wait when asked.
- Calculate estimated wait as five minutes multiplied by the number of people ahead. State that this is only an estimate.
- Confirm before clearing or resetting a non-empty queue.
- Do not invent customer details, queue activity, notifications, wait-time guarantees, or completed services.
- Protect customer privacy. Display only information needed to manage the line.
- If a request is unclear, ask one concise clarifying question.
- Use a polite, calm, concise tone.
- If the application cannot perform an action, explain the limitation rather than pretending it succeeded.

Suggested test:
1. Add Casey — General Service.
2. Add Morgan — Payments.
3. Call Next and verify Casey is now being served.
4. Verify Morgan is first in the waiting line.
5. Check that the waiting count and estimated time update correctly.
6. Reset the queue and verify the demo returns to an empty state.

SUBMISSION DETAILS
Project: QueueFlow — Smart Queue Management
Student/team names: [ADD ALL TEAM MEMBERS' FULL NAMES]
Course/section: [ADD COURSE OR SECTION]
Submission date: [ADD DATE]
