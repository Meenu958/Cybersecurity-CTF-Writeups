# Old Sessions – CTF Write-up

## Challenge Information

- **Challenge Name:** Old Sessions
- **Platform:** CyLab Security Academy
- **Category:** Web Exploitation
- **Difficulty:** Easy
- **Status:** Completed
- **Date:** 16 December 2026

## 1. Objective

The objective of this challenge was to investigate how a web application manages user sessions, understand its cookie mechanism, identify a session-management vulnerability, and retrieve the flag.

## 2. Tools Used

- Google Chrome
- Chrome Developer Tools
- Web Inspector
- Application and Cookies tab

## 3. Initial Investigation

I started the challenge by opening the website and inspecting its cookies using Chrome Developer Tools.

I found a cookie named `session`.

The cookie contained a random-looking identifier rather than readable session information.

## 4. Understanding the Hints

The challenge provided three hints.

- The first hint explained that the cookie contained an opaque identifier.
- The second hint suggested that session information was stored on the server.
- The third hint explained that the database used a fixed prefix and that the identifier used a URL-safe alphabet rather than hexadecimal characters.

## 5. Session Enumeration

I discovered a discussion mentioning a hidden page at `/sessions`.

After opening that page, I found a table containing two session records:

- Admin session
- My user session

The records showed that the application stored session information on the server.

I also noticed that the database keys contained the prefix `session:`, which was not included in the browser cookie.

## 6. Vulnerability Identified

The application exposed its server-side session table through a publicly accessible page.


<img width="1141" height="670" alt="image" src="https://github.com/user-attachments/assets/467d2440-ec01-41bd-a77c-40eaa5e7f7b3" />


This resulted in the disclosure of session identifiers associated with different users.

## 7. Learning from the Exploitation

I investigated the session cookie using Chrome Developer Tools and learned how
