# API Documentation: `auth_routes.py`

Authentication routes for Local_LLHAMA web interface.
Provides login, logout, and password change endpoints.

---

## `POST` /change-password

**Description:** Handle password change requests. Requires old password verification.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /change-password-required

**Description:** Serve the forced password change page.

🔒 **Authentication Required:** Yes (login_required)

---

## `GET` /check-auth

**Description:** Check if user is authenticated. Used by frontend to determine if login is required.

---

## `GET, POST` /login

**Description:** Handle login requests. GET: Serve login page POST: Process login credentials

---

## `POST` /logout

**Description:** Handle logout requests.

🔒 **Authentication Required:** Yes (login_required)

**Returns:** JSON response confirming logout

---

