# Django Login Sanitization Test Cases

This document outlines the manual test cases for testing the sanitization and security of the Django login functionality. These test cases aim to ensure that the login form properly handles various edge cases, including SQL injection, XSS (Cross-site Scripting), special characters, and invalid inputs.

### Test Cases for Django Login

1. **Valid Username and Password**
   - **Username**: `validuser`
   - **Password**: `validpassword`
   - **Expected Outcome**: Successful login if the credentials match an existing user.
   - **Actual Outcome**: Successful login if the credentials match an existing user.

2. **SQL Injection in Username**
   - **Username**: `admin' OR '1'='1`
   - **Password**: `any_password`
   - **Expected Outcome**: Login fails; input is sanitized or rejected without breaking the application.
   - **Actual Outcome**: Login fails; input is sanitized or rejected without breaking the application.

3. **SQL Injection in Password**
   - **Username**: `admin`
   - **Password**: `password' OR '1'='1`
   - **Expected Outcome**: Login fails; input is sanitized or rejected.
   - **Actual Outcome**: Login fails; input is sanitized or rejected.

4. **JavaScript Injection in Username**
   - **Username**: `<script>alert('XSS');</script>`
   - **Password**: `any_password`
   - **Expected Outcome**: Login fails, no JavaScript executes, input is displayed or handled safely.
   - **Actual Outcome**: Login fails, no JavaScript executes, input is displayed or handled safely.


### How to Manually Test

1. Go to the login page in your Django application.
2. For each test case, enter the username and password as described and submit the form.
3. Observe the application’s response and compare it to the expected outcome.

### Notes
- These test cases focus on testing common sanitization issues like SQL injection, XSS, and invalid inputs.
- Make sure that the application handles all input safely and does not allow malicious or dangerous input to compromise the security of the system.