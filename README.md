# Privileged Cookies - Broken Access Control Write-up

A write-up of a **cookie-based privilege escalation** flaw found in a web security training challenge ("Privileged Cookies", application: *Star Bakery*). The application stored the user's role in a browser cookie and trusted it, so changing the cookie value changed the user's permissions.

> **Authorised use only.** This was done in a training challenge. Only test systems you own or have explicit permission to test.

## Summary

| | |
|---|---|
| **Vulnerability** | Broken Access Control: authorisation based on client-side data |
| **OWASP category** | OWASP Top 10, Broken Access Control |
| **Type** | Vertical privilege escalation (User to *Master Baker*) |
| **Root cause** | The server trusted a role value stored in a cookie and did not verify it server-side |
| **Tools** | Burp Suite Community Edition, browser Developer Tools |

## How the flaw works

The application kept the user's role in a cookie, for example:

```
role=user
```

Changing it to a higher role (the challenge's *Master Baker*) was enough to reach restricted features. The server did **not**:

- verify the role against the database
- check which user the session belonged to
- validate the permission on the server before responding

## Steps (high level)

1. Log in as a normal user.
2. Intercept the request with Burp Suite.
3. Identify the session cookie.
4. Find the role parameter.
5. Change the role value.
6. Forward the request.
7. Observe the change in privileges.

You can also edit the cookie directly in the browser: **DevTools, Application, Cookies**, change the value, then refresh the page. Burp Suite gives more control, but DevTools is enough for basic manipulation.

## How to fix it

- Store the role **server-side** (in the database or session store).
- Give the browser only an opaque, random session token.
- Check the user's permission **on the server for every request** before responding.
- Never treat cookies, hidden form fields, JWT claims or API parameters as proof of privilege without verifying them.

## Why it matters in real applications

If this flaw existed in production, an attacker could:

- reach admin dashboards
- view confidential data
- modify database records
- extract secrets

Many real breaches begin with a small access control mistake.

## Concepts covered

| Concept | Short explanation |
|---|---|
| **Cookie manipulation** | Changing the cookie values stored in the browser to change how the application behaves |
| **Improper access control** | The application does not properly limit what a user may do |
| **Privilege escalation** | Gaining more access than intended. *Vertical* means user to admin; *horizontal* means one user to another user's data |
| **Server-side validation** | The golden rule: never trust client-side data |

## What to ask when testing for this

- What data controls access?
- Where is it stored?
- Can I change it?
- Does the server check it again?

Always inspect cookies, hidden fields, JWT tokens and API parameters.

## What to learn first

- HTTP basics: requests, responses, headers
- Cookies and session management
- Authentication vs. authorisation, and role-based access control (RBAC)
- The Burp Suite workflow: proxy, intercept, edit, replay
- OWASP Top 10, especially Broken Access Control, Security Misconfiguration and IDOR

## Learning outcome

- The difference between client and server trust boundaries
- How cookies can influence authorisation
- How privilege escalation happens
- Why validation must always happen on the server
- How tools such as Burp Suite expose hidden weaknesses

*Every challenge solved sharpens the attacker mindset, and strengthens the defender within.*

## Author

**Prasad Umarani** - [GitHub: @psumarani](https://github.com/psumarani)
