# Assignment 04 — Burp Suite

This assignment focuses on web application security testing using Burp Suite. It covers HTTP request manipulation, request smuggling vulnerabilities and practical testing techniques using Burp Suite Repeater.

The exercises helped me understand how HTTP requests are processed by web servers and how security weaknesses can be identified through request interception, modification and analysis.

## Table of Contents

- [Lab 1 — HTTP Request Smuggling: Basic TE.CL Vulnerability (PortSwigger)](#lab-1--http-request-smuggling-basic-tecl-vulnerability-portswigger)
- [Lab 2 — Burp Suite: Repeater (TryHackMe)](#lab-2--burp-suite-repeater-tryhackme)
- [Overall Learning Outcomes](#overall-learning-outcomes)

---

# Lab 1 — HTTP Request Smuggling: Basic TE.CL Vulnerability (PortSwigger)

**Platform:** [PortSwigger Web Security Academy](https://portswigger.net/web-security/request-smuggling)  
**Focus:** HTTP Request Smuggling and TE.CL Vulnerabilities

This lab introduced HTTP request smuggling, a vulnerability that occurs when front-end and back-end servers interpret HTTP request boundaries differently.

## Topics Covered

During this lab, I explored:

- HTTP request smuggling fundamentals.
- The role of the `Content-Length` header.
- The role of the `Transfer-Encoding` header.
- Differences between front-end and back-end HTTP request parsing.
- The TE.CL vulnerability.
- How inconsistent request interpretation can affect the back-end request queue.

## Vulnerability Analysis

In this challenge, I investigated a TE.CL request smuggling vulnerability.

The front-end server processed the request using `Transfer-Encoding: chunked`, while the back-end server relied on `Content-Length`.

This parsing discrepancy allowed part of the request to be interpreted differently by the two servers.

The back-end consequently treated the smuggled `GPOST /` prefix as the beginning of the next request.

## Lab Summary

This exercise helped me understand how differences in HTTP request parsing can create security vulnerabilities between front-end and back-end servers.

I learned that request smuggling can potentially be used to bypass front-end security controls, interfere with request handling and create risks such as authentication bypass and web cache poisoning.

**Screenshot:**

![HTTP Request Smuggling — TE.CL](./Lab-01-HTTP-Request-Smuggling-TE-CL/screenshots/screenshot-01.png)

---

# Lab 2 — Burp Suite: Repeater (TryHackMe)

**Platform:** [TryHackMe — Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater)  
**Focus:** HTTP Request Manipulation and SQL Injection

This lab focused on using Burp Suite Repeater to intercept, modify and resend HTTP requests during web application security testing.

## Topics Covered

During this lab, I practiced:

- Understanding HTTP requests and responses.
- Sending intercepted requests to Repeater.
- Modifying HTTP request parameters and headers.
- Resending requests and analyzing server responses.
- Using custom HTTP headers to retrieve hidden flags.
- Exploring SQL injection vulnerabilities.
- Understanding UNION-based SQL injection.

## Practical Exercise — UNION SQL Injection

One of the exercises involved exploiting a UNION-based SQL injection vulnerability in the `/about/ID` endpoint.

By manipulating the request and analyzing the server responses, I practiced extracting information from the database through SQL injection.

This exercise demonstrated how insufficient input validation can expose database information to unauthorized users.

## Lab Summary

Through this lab, I gained practical experience using Burp Suite Repeater to test web application behavior by modifying and resending HTTP requests.

I also improved my understanding of HTTP headers, server responses and UNION-based SQL injection techniques.

**Achievement:** [View completed TryHackMe room](https://tryhackme.com/room/burpsuiterepeater)

**Screenshot:**

![Burp Suite Repeater — Completion](./Lab-02-Burp-Suite-Repeater/screenshots/screenshot-01.png)

---

# Overall Learning Outcomes

After completing this assignment, I strengthened my knowledge in three important areas:

**HTTP Protocol and Request Smuggling**
- Understanding HTTP request structure and headers.
- Identifying inconsistencies between front-end and back-end request parsing.
- Understanding TE.CL request smuggling vulnerabilities.
- Recognizing potential security impacts such as request queue manipulation and cache poisoning.

**Burp Suite and Web Application Testing**
- Intercepting, modifying and resending HTTP requests.
- Using Repeater to analyze server responses.
- Working with custom HTTP headers.
- Testing web application behavior through controlled request manipulation.

**Web Application Vulnerabilities**
- Understanding UNION-based SQL injection.
- Identifying weaknesses in input validation.
- Recognizing the risks of exposing database information.
- Understanding how request manipulation can help identify security flaws.

This assignment provided practical experience with HTTP request analysis and web application security testing, strengthening my understanding of techniques used during web penetration testing.

---

**Assignment Status:** Completed