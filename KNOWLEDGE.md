#### Cross-site scripting (XSS)

types:
* Reflected XSS, where the malicious script comes from the current HTTP request.
* Stored XSS, where the malicious script comes from the website's database.
* DOM-based XSS, where the vulnerability exists in client-side code rather than server-side code.

#### Content Security Policy (CSP)

* HTTP response header or an HTML meta tag
* directives to block untrusted resources and inline code
* helps protect websites against attacks like cross-site scripting (XSS) and clickjacking
