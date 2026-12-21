# CS-305-Matthew-Blanton
Who was the client, and what did they need? Artemis Financial is a consulting company that creates personalized financial plans for its customers. They wanted to modernize their web application and make sure it was secure. My job was to find vulnerabilities in their code, add a SHA-256 checksum to verify data integrity, and switch the application from HTTP to HTTPS.

What did I do well, and why does secure coding matter? I combined a manual code review with an automated dependency check, which helped me find problems in both the code and its libraries. Secure coding matters because it protects customer data and prevents costly breaches. For a financial company, good security builds trust and protects its reputation.

What was challenging or helpful? Sorting through the dependency-check report was challenging because it listed many vulnerabilities and I had to decide which ones mattered. The vulnerability assessment flowchart was helpful because it broke the review into clear areas.

How did I add layers of security? I added SHA-256 hashing, a self-signed certificate, and HTTPS. In the future, I would use tools like OWASP Dependency-Check and the OWASP Top 10 to find vulnerabilities and decide which to fix first.

How did I make sure the code was functional and secure? I ran the application and checked that the HTTPS page showed the correct checksum. Then I ran the dependency check again to make sure I hadn't introduced any new vulnerabilities.

What tools or practices will help me in the future? OWASP Dependency-Check, Java's keytool, the OWASP Top 10, and the habit of re-testing security after every change.

What would I show future employers? This report shows that I can find security vulnerabilities, fix them, and verify the fixes, which are valuable skills for any development team.
