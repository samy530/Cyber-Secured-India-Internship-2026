# Assignment 05 — Types of Injections, Broken Authentication, Broken Access Control, CSRF & SSTI

This assignment focuses on common web application vulnerabilities, including SQL Injection, Broken Authentication, Broken Access Control and Cross-Site Request Forgery (CSRF).

Through practical labs, I explored how attackers can manipulate database queries, bypass authentication mechanisms, exploit access control weaknesses and perform unauthorized actions through vulnerable web applications.

## Table of Contents

- [1. SQL Injection](#1-sql-injection)
  - [Lab 1 — Retrieving Hidden Data](#lab-1--sql-injection-vulnerability-in-where-clause-allowing-retrieval-of-hidden-data)
  - [Lab 2 — Authentication Bypass](#lab-2--sql-injection-vulnerability-allowing-login-bypass)
  - [Lab 3 — Oracle Database Enumeration](#lab-3--sql-injection-attack-querying-the-database-type-and-version-on-oracle)
- [2. Broken Authentication](#2-broken-authentication)
  - [Lab 1 — Username Enumeration](#lab-1--username-enumeration-via-different-responses)
  - [Lab 2 — 2FA Simple Bypass](#lab-2--2fa-simple-bypass)
- [3. Broken Access Control](#3-broken-access-control)
  - [Lab 1 — Unprotected Admin Functionality](#lab-1--unprotected-admin-functionality-with-unpredictable-url)
  - [Lab 2 — User Role Controlled by Request Parameter](#lab-2--user-role-controlled-by-request-parameter)
- [4. CSRF](#4-cross-site-request-forgery-csrf)
  - [Lab 1 — CSRF Vulnerability with No Defenses](#lab-1--csrf-vulnerability-with-no-defenses)
  - [Lab 2 — CSRF Token Validation Depends on Request Method](#lab-2--csrf-where-token-validation-depends-on-request-method)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

# 1. SQL Injection

**Focus:** Database Manipulation, Authentication Bypass and Database Enumeration

SQL Injection is a vulnerability that occurs when an application incorporates untrusted user input into SQL queries without proper validation or parameterization.

During these labs, I explored different SQL injection techniques and their potential impact on database security.

## Lab 1 — SQL Injection Vulnerability in WHERE Clause Allowing Retrieval of Hidden Data

**Objective:** Understand how SQL injection can manipulate database queries and expose hidden records.

### Techniques Explored

- Identifying vulnerable input parameters.
- Analyzing SQL query conditions.
- Using Boolean-based SQL injection.
- Bypassing application filtering conditions.

### Observations

In this lab, I discovered that the category filter was vulnerable to SQL injection.

By injecting `' OR 1=1--` into the category parameter, I bypassed the `released = 1` condition and forced the query to return all products, including unreleased items.

### Key Takeaways

- Unfiltered user input can manipulate SQL queries.
- SQL injection can expose data that applications intend to hide.
- Parameterized queries are essential to prevent SQL injection.

**Screenshot:**

![SQL Injection — Hidden Data](./screenshots/sql-injection/lab-01.png)

## Lab 2 — SQL Injection Vulnerability Allowing Login Bypass

**Objective:** Understand how SQL injection can bypass authentication mechanisms.

### Techniques Explored

- Identifying vulnerable login forms.
- Manipulating username input.
- Using SQL comment syntax.
- Bypassing password verification.

### Observations

I discovered that the login function was vulnerable to SQL injection.

By entering `administrator'--` in the username field, I used the SQL comment operator to ignore the remaining part of the query, including the password verification condition.

This allowed me to authenticate as the administrator without providing valid credentials.

### Key Takeaways

- Login forms can be vulnerable to SQL injection.
- SQL comments can be abused to modify query logic.
- Authentication queries must use parameterized statements.

**Screenshot:**

![SQL Injection — Login Bypass](./screenshots/sql-injection/lab-02.png)

## Lab 3 — SQL Injection Attack, Querying the Database Type and Version on Oracle

**Objective:** Explore UNION-based SQL injection to retrieve database information.

### Techniques Explored

- Identifying UNION-based SQL injection.
- Understanding Oracle SQL query requirements.
- Enumerating database information.
- Querying Oracle system tables and views.

### Observations

In this lab, I exploited a UNION-based SQL injection vulnerability against an Oracle database.

By using a UNION SELECT statement to query the `v$version` view, I retrieved the database version information from the `BANNER` column.

### Key Takeaways

- UNION-based SQL injection can expose database information.
- Database-specific syntax is important when testing SQL injection.
- Database version disclosure can help attackers identify potential weaknesses.
- Input handling and parameterized queries are essential security measures.

**Screenshot:**

![SQL Injection — Oracle Database Enumeration](./screenshots/sql-injection/lab-03.png)

---

# 2. Broken Authentication

**Focus:** Username Enumeration, Credential Attacks and Multi-Factor Authentication

Broken Authentication vulnerabilities occur when authentication mechanisms are improperly implemented, potentially allowing attackers to identify valid accounts or bypass authentication controls.

## Lab 1 — Username Enumeration via Different Responses

**Objective:** Understand how differences in authentication responses can reveal valid usernames.

### Techniques Explored

- Comparing login error messages.
- Identifying valid usernames.
- Using Burp Suite Intruder.
- Performing password brute-force testing.
- Analyzing HTTP response codes and redirects.

### Observations

In this lab, I learned how to enumerate valid usernames by comparing server responses.

The application returned different messages for invalid usernames and incorrect passwords.

Using Burp Suite Intruder, I identified a valid username and then tested passwords until a successful login was indicated by an HTTP 302 redirect.

### Key Takeaways

- Different authentication error messages can enable username enumeration.
- Burp Suite Intruder can help automate credential testing.
- Generic error messages reduce information disclosure.
- Rate limiting and account protection mechanisms help prevent brute-force attacks.

## Lab 2 — 2FA Simple Bypass

**Objective:** Understand how an improperly implemented Two-Factor Authentication mechanism can be bypassed.

### Techniques Explored

- Analyzing multi-step authentication workflows.
- Identifying missing server-side verification.
- Testing direct access to authenticated pages.
- Understanding the importance of session validation.

### Observations

In this lab, I discovered that the application did not properly verify whether the second authentication step had been completed.

After entering the victim's credentials, I navigated directly to `/my-account` without providing the 2FA code and successfully accessed Carlos's account.

### Key Takeaways

- Authentication must be enforced server-side at every step.
- Access to protected pages must depend on successful completion of 2FA.
- Applications should validate authentication state before granting access to sensitive resources.

**Screenshot:**

![Broken Authentication — Lab Evidence](./screenshots/broken-authentication/screenshot-01.png)

---

# 3. Broken Access Control

**Focus:** Authorization Bypass, Privilege Escalation and Administrative Access

Broken Access Control occurs when an application fails to properly enforce restrictions on what authenticated users are allowed to access or modify.

## Lab 1 — Unprotected Admin Functionality with Unpredictable URL

**Objective:** Understand why hiding administrative functionality does not provide effective access control.

### Techniques Explored

- Inspecting client-side JavaScript.
- Analyzing page source code.
- Discovering hidden administrative endpoints.
- Accessing administrative functionality without proper authorization.

### Observations

In this lab, I discovered that the administrative panel URL was exposed in client-side JavaScript.

By inspecting the page source, I identified the hidden admin endpoint and accessed the administrative functionality, allowing me to delete the user Carlos.

### Key Takeaways

- Hidden URLs do not provide real security.
- Client-side code can expose sensitive application endpoints.
- Administrative functionality must be protected through server-side authorization checks.

## Lab 2 — User Role Controlled by Request Parameter

**Objective:** Understand how client-controlled parameters can lead to privilege escalation.

### Techniques Explored

- Inspecting browser cookies.
- Identifying client-controlled authorization parameters.
- Modifying cookie values.
- Testing unauthorized administrative access.

### Observations

In this lab, I discovered that the application relied on a client-side cookie to determine user privileges.

By changing the cookie value from `Admin=false` to `Admin=true`, I was able to gain administrative access.

### Key Takeaways

- Client-side parameters must never be trusted for authorization.
- User roles must be validated server-side.
- Privileged operations require proper authorization checks.

**Screenshot:**

![Broken Access Control — Lab Evidence](./screenshots/broken-access-control/screenshot-01.png)

---

# 4. Cross-Site Request Forgery (CSRF)

**Focus:** Unauthorized Actions, CSRF Tokens and HTTP Request Validation

Cross-Site Request Forgery is a vulnerability that allows an attacker to trick an authenticated user into performing unwanted actions on a web application.

## Lab 1 — CSRF Vulnerability with No Defenses

**Objective:** Understand how the absence of CSRF protection can allow unauthorized actions.

### Techniques Explored

- Analyzing state-changing HTTP requests.
- Identifying missing CSRF protection.
- Creating a malicious HTML page.
- Automatically submitting a POST request.

### Observations

In this lab, I exploited the absence of CSRF protection on an email change form.

I created a malicious HTML page that automatically submitted a POST request to modify the victim's email address.

When the victim visited the page while authenticated, the request was processed without their explicit intention.

### Key Takeaways

- State-changing actions must be protected against CSRF.
- CSRF tokens help verify the legitimacy of requests.
- Applications should validate the origin of sensitive requests.

## Lab 2 — CSRF Where Token Validation Depends on Request Method

**Objective:** Understand how inconsistent CSRF token validation can allow protection bypass.

### Techniques Explored

- Analyzing CSRF token validation.
- Comparing GET and POST request handling.
- Identifying inconsistent security controls.
- Testing state-changing requests using different HTTP methods.

### Observations

In this lab, I discovered that CSRF token validation was only enforced for POST requests.

By sending a GET request without a valid CSRF token, I was able to change the victim's email address.

This demonstrated that relying on HTTP method-specific validation can leave an application vulnerable.

### Key Takeaways

- CSRF protection must be consistently enforced.
- GET requests should not be used for state-changing operations.
- Security validation must cover every operation that modifies application state.

**Screenshot:**

![CSRF — Lab Evidence](./screenshots/csrf/screenshot-01.png)

---

# Overall Learning Outcomes

After completing this assignment, I strengthened my knowledge in four important areas:

**SQL Injection**
- Identifying SQL injection vulnerabilities.
- Retrieving hidden database records.
- Bypassing authentication through SQL injection.
- Enumerating database type and version information.

**Broken Authentication**
- Performing username enumeration.
- Understanding credential brute-force attacks.
- Identifying weaknesses in 2FA implementations.
- Recognizing the importance of server-side authentication validation.

**Broken Access Control**
- Discovering exposed administrative functionality.
- Identifying client-side authorization weaknesses.
- Understanding privilege escalation risks.
- Applying server-side access control principles.

**Cross-Site Request Forgery (CSRF)**
- Understanding how malicious pages can trigger unauthorized requests.
- Identifying missing CSRF protections.
- Analyzing token validation mechanisms.
- Recognizing the importance of consistent request validation.

This assignment provided practical experience with common web application vulnerabilities and reinforced the importance of secure authentication, authorization, input handling and request validation.

---

**Assignment Status:** Completed