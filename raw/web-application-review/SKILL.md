---
name: web-application-review
description: Review a web application at architecture level — client visibility and control, page flow and out-of-order requests, session state and the mechanisms that carry it, authentication and authorization, transport, phishing exposure, the common vulnerability set, an auditing strategy for unfamiliar web stacks, and the per-platform hazards of CGI, Perl, PHP, Java, ASP and ASP.NET plus SOAP, REST and AJAX. Use when a web review needs the architecture layer the request-level API skills do not cover.
disable-model-invocation: true
---

# Web Application Review

This extract is kept, not installed. The request-level work — confirming that an endpoint
can be driven to execute an injected payload, that a token can be forged, that a response
leaks another user's data — is already covered by the installed `api-*` skills. What is kept
here is the architecture layer underneath them: why a web application fails even when each
endpoint looks correct.

## 1. Client visibility

Everything sent to the client is in one trust domain. Users see the generated HTML, every
URL and parameter, every form field.

- Forms, parameters and URLs reveal the site's structure, so a mechanism whose strength
  comes from an attacker not guessing a page, a sequence or a variable name is not a
  mechanism.
- Hidden tags are not hidden. Internal addresses, temporary filenames and anything else
  placed in a hidden field is readable.
- HTML comments leak internal paths, credentials and explanations of functionality.
- Client-side code is visible: a password-format check tells an attacker the rules to
  brute-force against, and a client-side character filter is a hint that nobody tested the
  server side with those characters.
- Obfuscating the page source does not help; an attacker reuses your own functions to undo
  it. Security belongs on the server.
- Error messages are shown to users, including real pathnames.

## 2. Client control

A client can construct any request — any combination of parameters, cookies and headers,
in any order, with fields missing or duplicated — and proxies make editing in transit
trivial. So:

- every parameter can be altered, including the innocuous-looking hidden ones such as a
  category number or a language code;
- JavaScript validation is not a security control, and testing through the browser hides
  vectors that exist when the request goes straight to the server;
- cookies and request headers are client input like any other.

Review each page as though it exists in a vacuum: consider every combination of inputs and
look for a state the developer did not intend, then check whether the page uses the input
without validating it first.

## 3. Page flow

A page flow is the order a user is expected to move through pages. The client controls that
order. If a confirmation page is the one that validates ownership of an account, going
straight to the page that performs the action skips the validation. Walk each flow and ask
what each page assumes the previous page already checked.

## 4. State and sessions

State can be carried by the client IP address, the `Referer` header, values embedded in
HTML or URLs, HTTP authentication, or cookies. A session is the server-side container that
removes the need to trust any of them: the client holds only a token, ideally a large
random value, and the data stays where the client cannot change it.

Sessions are used two ways, and they have different risk profiles: as a safe store for
state that every page needs, and as a temporary store that replaces hidden form fields so a
later page can trust the data. In the second use, a session variable is an authorisation
decision — find every place it is written and every place it is read, because a page that
assumes "the session says the user is logged in" is only as good as the code that set it.

## 5. Authentication, authorisation and transport

Check where authentication happens for each request, whether every protected action
re-checks it server-side, and what the application does with a request that arrives without
a session. Transport is not only the login: decide per transaction class whether the
channel has to protect it.

## 6. Phishing and impersonation

The simplest attack against a web application is a fake one. Anything that makes the fake
site more convincing helps the attacker: cross-site scripting, cross-site tracing, and
look-alike names — an internationalised domain name can render as a trusted hostname while
being a different domain, complete with a valid certificate for the attacker's name. As a
reviewer, look for application behaviour that simplifies the phisher's job.

## 7. The common vulnerability set

SQL injection, operating-system and file-system interaction, XML injection, XPath
injection, cross-site scripting, threading issues, and C/C++ problems in native components
of the web stack. Each has its own request-level procedure in the installed `api-*` skills;
what belongs here is the architectural question — where in the stack does untrusted data
become a query, a path, a command, a document or a page, and is that conversion the same
everywhere?

## 8. Auditing strategy for an unfamiliar stack

- **Focus on the elements.** Web applications do a few straightforward things: interact
  with the web server's query string and posted parameters, read and write session
  variables, touch the host file system or run programs, talk to a database, and render
  HTML. Isolate each one and trace user-supplied data through it.
- **Session variables.** Locate every read and write; that map usually shows how to attack
  the application.
- **File and program names.** Every open and every exec is a place to study how the name
  and arguments are constructed.
- **Database interaction.** Find where the application talks to the database and you have
  found every end-activity of interest.
- **Black boxing** is worth the time when the code is unavailable or the schedule is short;
  a vulnerability found black-box and then traced to its cause usually reveals a mistake
  the developers repeated elsewhere.
- **Attack from multiple angles**, including end-to-end data tracing from the web server to
  the data tier and back.

## 9. Platform hazards

Each platform has its own version of the same set: SQL injection, file access, shell
invocation, file inclusion, inline evaluation, cross-site scripting, threading, and
configuration. Review the ones the application actually runs on rather than the generic
list — the mechanism differs (a shell invocation through a platform helper, a file
inclusion through a template directive, an inline evaluation through a dynamic include),
and the configuration defaults differ too. Web services — SOAP, REST and AJAX — add the
same questions at a different boundary, and state carried in a hidden field (as ASP.NET's
view state does) is client data unless it is protected and verified.

## Source

Mark Dowd, John McDonald and Justin Schuh, *The Art of Software Security Assessment:
Identifying and Preventing Software Vulnerabilities* (Addison-Wesley, 2007), chapters 17
and 18.
