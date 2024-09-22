# Date:
05-September-2024
# Attendees:
- Labib
- Andre
# Agenda:
## 1) Design of the contacts page
- Discuss the design of the contacts page and possibly draw a hand sketch and Figma design
## 2) The way it is going to connect with the transfer page
- Possibly need to refactor the code if two components are going to communicate with each other
## 3) Division of the contacts page by bank account and phone number
- Discuss whether there should be one single contacts page or divided into two sections
# Discussion:
## 1) The structure of the Contact page
- Divide the transfer page into two sections where users can register their contacts using either bank details or phone number
## 2) Interaction of the Contact page with the transfer page
- The data for the contacts may have to be passed on to the Contacts page and as well as the Transfer page via prop, such that if users add a new contact, it renders on the transfer page as well.
# Decisions:
## 1) The functionalities for the Contacts page
- The contacts need to be sorted in alphabetical order
- There should be a search button where the users can search their contacts
- Users should be able to delete their contacts
- Have a safety check that if a contact with the same account number or phone number exists, it cannot be added again
## 2) From the Transfer page users should be able to open up the contacts page
- Upon selecting the particular contact, the form fields with be filled with the details of the selected contact
- If there is a new payee, if the payment is successful the new payee gets automatically added to the contacts
## 3) Decided on the parent component from where the data of the Contacts will be passed on to the Contacts and Transfer page
- The Parent prop is the account page
# Action Items:
## 1) Discuss with backend if this is something they could work now or leave it as a stretch goal
## 2) Show the entire team the design of the current Contact page.
## 3) Finish the complete Transfer page design with CSS properties.
## 4) Troubleshoot any rendering issues or logical issues.
