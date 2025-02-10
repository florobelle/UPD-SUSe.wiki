# User Login Page
The user login page allows users (non-admin users) to be authenticated and access the user dashboard where they can avail a service. There are two ways to verify user authenticated: **UP ID** or **UP Mail** login. The UP Mail login allows College of Engineering freshmen or library users without a UP ID to still avail EnggLib miscellaneous services. The UP ID login allows for a faster authentication as users do not need to use an OTP to verify their login.

<div align="center">
<img src="https://github.com/user-attachments/assets/aaf333cd-6b9d-4731-a41d-0a1426d67a53" width="50%">
</div>
<p align="center">Figure 1: EnggLib1 User UP ID Login Page<p>

<div align="center">
<img src="https://github.com/user-attachments/assets/385ec3f0-7d5e-4f61-9b11-02f33e747e04" width="50%">
</div>
<p align="center">Figure 2: EnggLib2 User UP ID Login Page<p>

## UP ID Login
If a user has a UP ID, they can tap their ID on an RFID reader to login (shown in Figure 1 and 2). If they are registered, they are redirected to the user dashboard. Else, they are redirected to the registration page.

## UP Mail Login
If a user does not have a UP ID, they can use their UP Mail to login (shown in Figure 3). If they are registered, they are redirected to the OTP verification page (Figure 4) before redirecting to the user dashboard. Else, they are redirected to the registration page.

<div align="center">
<img src="https://github.com/user-attachments/assets/f35fd226-01d0-491e-8698-5f3482b9e32c" width="50%">
</div>
<p align="center">Figure 3: EnggLib2 User UP Mail Login<p>

---

<div align="center">
<img src="https://github.com/user-attachments/assets/57e0adce-ba95-4516-bf5e-4ef66ec53904" width="50%">
</div>
<p align="center">Figure 4: EnggLib2 OTP Verification<p>


---

# Admin Login Page
The user login page allows library admin to be authenticated and access the admin dashboard where they can monitor student, service, usage log and admin records (shown in Figure 4). Admins can only login using their UP ID. If they are not yet registered, they will be redirected to a registration page for admins.

<div align="center">
<img src="https://github.com/user-attachments/assets/a003024c-e5e3-4e79-a83c-033eab314d38" width="50%">
</div>
<p align="center">Figure 5: EnggLib2 Admin UP ID Login<p>

---

Developers:
- Allaine Tan (Frontend)
- Zarah Floro (Backend)