# CS-305


This repository contains my completed Artemis Financial Practices for Secure Software Report. Artemis Financial is a financial services company that needed to improve the security of its web application. The company wanted to address software vulnerabilities and ensure that sensitive financial data was properly protected. My role was to analyze the application, identify security risks, and implement improvements such as encryption, secure communication, and checksum verification.

During this project, I identified insecure communication protocols and vulnerable dependencies using OWASP Dependency-Check. I refactored the application to use HTTPS instead of HTTP and implemented SHA-256 hashing using Java’s MessageDigest class to verify data integrity. Coding securely is important because financial applications handle sensitive data, and even small vulnerabilities can lead to major breaches or loss of trust. Strong security practices protect both the company and its customers.

One of the more challenging parts of the vulnerability assessment was understanding CVE reports and determining which vulnerabilities were most critical. However, this helped me develop a stronger understanding of real-world security risks. After refactoring the code, I tested the application to ensure it still functioned correctly and reran scans to confirm that no new vulnerabilities were introduced. This reinforced the importance of validating both functionality and security after making changes.

In this project, I used tools such as Java Keytool for certificate generation, OWASP Dependency-Check for vulnerability scanning, and secure coding practices within a Spring-based application. If I were showing this work to a future employer, I would highlight my ability to assess vulnerabilities, implement cryptographic hashing, configure HTTPS, and document my security process clearly and professionally.
