![image](https://github.com/user-attachments/assets/27dbce38-4a82-46fe-83bf-47c010e089b4)
<p align="center">Figure 1: EnggLib1 User Dashboard<p>

---

# User Dashboard
## Library Services Page
This is where approved users can avail EnggLib miscellaneous services (Figure 1).

![image](https://github.com/user-attachments/assets/6fdb1c94-ade8-4869-91d1-ee75329f865a)
<p align="center">Figure 2: EnggLib1 User Dashboard Need Approval First<p>

---

### Realtime Updates
Realtime updates enable the user dashboard to be updated with relevant changes from the database. Below are the information the user dashboard is subscribed to:
1. User Information - If a user is approved by an admin, the dashboard will immediately change from the blank page (Figure 2) to showing all available services (Figure 1).
2. Available and Unavailable Services - The avail and end of services by others will automatically update the current user's list of available services to avoid concurrency issues and enable smoother user experience.
3. Usage Log Start and End - Starting and ending a usage log will correctly update the current list of active usage logs.

![image](https://github.com/user-attachments/assets/94155eea-221f-49c1-9992-0b21f297f2a9)
<p align="center">Figure 3: EnggLib1 Link UP ID Page<p>

## Link UP ID Page
This is where users can link their UP ID to their accounts by tapping their ID on an RFID reader (Figure 3). This enables faster and easier login for users.