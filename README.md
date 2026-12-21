# CS 305 – Software Security

Southern New Hampshire University | 2026

## Course Overview

This repository showcases my work in CS 305: Software Security. Throughout this course, I gained practical experience identifying software vulnerabilities, implementing security measures, and applying secure coding practices to Java applications.

## Portfolio Reflections

### Briefly summarize your client, Artemis Financial, and its software requirements.

Artemis Financial was a financial consulting company that provided personalized financial planning services to its customers. The company wanted to improve the security of its software application and protect sensitive customer information. My responsibility was to identify potential security vulnerabilities and implement appropriate security measures to improve the application's overall security.

### What did you do well when you found your client's software security vulnerabilities? Why is it important to code securely?

I think I did well identifying potential vulnerabilities and learning how to address them using appropriate security practices. I used OWASP Dependency-Check to identify vulnerabilities within the application's dependencies and determine which findings needed attention. Secure coding is important because software vulnerabilities can expose sensitive information, cause financial losses, and damage a company's reputation. Strong software security helps protect customers while maintaining trust in the company.

### Which part of the vulnerability assessment was challenging or helpful to you?

One of the most challenging parts was configuring OWASP Dependency-Check and interpreting the vulnerability reports. I initially encountered errors while configuring the Maven plugin, which required troubleshooting before I could successfully generate a report. Learning how to identify and properly handle false positives was also helpful because it taught me that not every vulnerability reported by an automated tool necessarily applies to the application.

### How did you increase layers of security?

I increased the application's layers of security by implementing SHA-256 checksum verification, generating a digital certificate, configuring HTTPS, and reviewing software dependencies for vulnerabilities. In future projects, I would use automated vulnerability scanners, manual code reviews, and resources such as the OWASP Top 10 and National Vulnerability Database to evaluate potential threats and determine appropriate mitigation techniques.

### How did you make certain the code and software application were functional and secure?

After refactoring the code, I ran the application to verify that it continued to function correctly. I also tested the checksum verification and HTTPS configuration. I performed additional dependency scanning and reviewed the results to identify potential vulnerabilities introduced during the refactoring process. This experience taught me the importance of testing software after making security-related changes rather than assuming that the changes worked correctly.

### What resources, tools, or coding practices might be helpful in future assignments or tasks?

Some of the most useful tools I worked with were OWASP Dependency-Check, Maven, Eclipse, Java Keytool, and Java's built-in cryptographic libraries. I also learned the importance of dependency management, secure communication, code reviews, and regular vulnerability assessments. These tools and practices will be valuable in future software development projects because they can help identify security issues before an application is released.

### What might you show future employers from this assignment?

I would show future employers my completed Artemis Financial Practices for Secure Software Report. This project demonstrates my ability to identify software vulnerabilities, implement security measures, configure secure communication, and verify data integrity. It also demonstrates my problem-solving skills and ability to troubleshoot unfamiliar security tools while developing a functional Java application.

## Skills Demonstrated

- Secure Java development
- Vulnerability assessment and mitigation
- OWASP Dependency-Check
- Cryptography
- SHA-256 checksum verification
- SSL/TLS and HTTPS
- Digital certificate generation
- Dependency management
- Secure coding practices
- DevSecOps fundamentals

## Technologies and Tools

- Java
- Eclipse IDE
- Maven
- Spring Boot
- OWASP Dependency-Check
- Java Keytool
- Git and GitHub
