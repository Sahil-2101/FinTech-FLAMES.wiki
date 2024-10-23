# Date
05 - October - 2024

# Attendees
- Labib
- Mitchell
- Fischer

# Agenda
## 1. A bug that caused app failure in the account transactions page has appeared regarding date
- Originated on Fischers laptop
- Date time formatting in front end conflicts with backend

# Discussion
## 1. Backend and Frontend Connection
- discussed how date is stored in database and how its displayed in front end

# Decision
## 1. Frontend and Backend coordination
- Backend database to change format to fit frontend's expected values
- was displaying dd/MM/yyyy when database stores and outputs it as MM/dd/yyyy format

# Action Items
- Mitchell to fix datetime bug in transaction account and savings account page with Labib as a frontend consult