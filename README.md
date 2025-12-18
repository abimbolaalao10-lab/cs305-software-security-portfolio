# CS 305 – Software Security Portfolio

## Client Summary
Artemis Financial is a consulting company that develops individualized financial plans for its customers, including retirement, investment, and insurance services. The company required improvements to its web application security to protect sensitive financial and client data. The primary issues addressed were secure data transmission, data integrity verification, and mitigation of known software vulnerabilities.

## Secure Coding and Vulnerability Assessment
One of the strongest aspects of this project was identifying and addressing security vulnerabilities through static analysis and secure coding practices. Secure coding is essential because vulnerabilities can expose sensitive data, damage customer trust, and result in regulatory or financial consequences. Implementing strong encryption and secure communication protocols significantly improves an organization’s overall security posture.

## Challenges and Learning
The most challenging aspect of the vulnerability assessment was interpreting dependency-check results and understanding which findings posed real security risks versus false positives. This process was also highly educational, as it improved my ability to evaluate security reports critically.

## Increasing Layers of Security
Multiple layers of security were added, including cryptographic hashing for data integrity, HTTPS for secure communication, and dependency analysis for third-party libraries. In the future, I would continue using tools such as OWASP Dependency-Check, static analysis tools, and industry security frameworks to assess and mitigate vulnerabilities.

## Verification and Testing
After refactoring the code, functionality and security were verified by running the application over HTTPS, validating checksum outputs, and reviewing dependency-check results to ensure no new vulnerabilities were introduced.

## Tools and Resources
Key tools and practices used in this project included Java Keytool, Spring Boot SSL configuration, SHA-256 hashing, AES-256 encryption concepts, and OWASP Dependency-Check. These tools will be valuable for future secure software development tasks.

## Portfolio Value
For future employers, this project demonstrates my ability to assess software vulnerabilities, implement secure communication protocols, apply industry-standard encryption techniques, and follow secure coding best practices in a real-world scenario.
