# Date:
05-September-2024
# Attendees:
- Labib
- Andre
# Agenda:
## 1) Design of the Transfer page
- Create a hand sketch of the design of the transfer page and, finally, the Figma design
## 2) Pseudocode for the basic HTML structure
- Write out in plain text the pseudocode for the basic HTML structure
# Discussion:
## 1) The structure of the Transfer page
- Details of the Transfer page
- Adding a scheduled bill functionality so users can send payments at a designated time or have recurring payments
- Having a scheduled payments log where users can see which payments are scheduled
## 2) Transfer funds between accounts
- Take inspiration from the current 'Learn-to-Bank' website and transfer funds between user's accounts
## 3) Should there be PayID and BPay as well along with bank transfer
- This is to make the simulation compatible with the current system of banking where money can be transferred using phone numbers
## 4) Future prospect:
- Have a contacts page so that the users can fill in the receiver details directly from the contacts
- Users can add/delete their contacts
# Decisions:
## 1) Decided scheduled transfer and normal transfer should be on different tabs
- This is done to improve usability for the target audience so they are more aware what kind of transfer they are making
## 2) Decided on the information required to make the normal and scheduled transfer
- For Normal transfer: 
   - The sender and receiver account details, amount, description
- For Scheduled transfer:
    - Start date, Number of Payments, Recurring or one-time, frequency of recurring payments
## 3) Decided on having PayID only
- Need to discuss with Cheryl about the Bpay option
# Action Items:
## 1) Talk with the backend team about how feasible the current structure of HTML is in terms of connecting with the backend.
## 2) Show the entire team the design of the current Transfer page.
## 3) Finish the complete Transfer page design with CSS properties.
## 4) Troubleshoot any rendering issues or logical issues.
## 5) Discuss Bpay options with Cheryl.