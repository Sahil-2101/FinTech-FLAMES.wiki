# Date:
21 - August - 2024
# Attendees:
- Sahil
- Fischer
- Mitchell
# Agenda:
## 1. Review of project progress after 3 weeks
Team discussion and review progress after 3 weeks and discuss any roadblocks.
## 2. Identify roadblocks and discuss solutions
Identifying these roadblocks and discussing ways to solve them including small redistribution of responsibilities.
# Discussion:
## 1. Identifying issues in database operations and fixing them
Backend team identified issues with data consistency in database operations, including challenges with 2FA token generation and validation.
## 2. Identifying issues in controllers and routes operations and fixing them
Controllers and routes team faced difficulties in implementing transaction logic.
## 3. Identifying synchronization issues in between the two operations and fixing them
Need to ensure synchronization between database updates and API calls, especially for sensitive operations like password resets and 2FA.
# Decisions:
## 1. Scheduling session for debugging and testing 
Schedule an extra session for deeper debugging and testing of database and API interactions.
## 2. Understand and utilize MongoDB transactions to manage complex operations
Research, understand, and utilize MongoDB transactions to manage complex operations related to user management and 2FA.
# Action Items:
## 1. Database Dev (Sahil):
Focus on resolving data consistency issues, especially with 2FA.
## 2. Controllers Dev (Mitchell):
Collaborate with the database team to test transaction logic.
## 3. Routes Dev (Fischer):
Collaborate with the database team to test transaction logic.