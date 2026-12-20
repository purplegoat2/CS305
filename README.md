# CS305 – Software Security

## 1. Client and Software Requirements

Artemis Financial is a financial consulting company that helps customers create financial plans. Software security is very important because the company handles sensitive personal and financial information. The client wanted to fix security vulnerabilities in its existing web application and protect customer information through secure communication.

## 2. Vulnerability Assessment and the Importance of Software Security

I was able to identify various security vulnerabilities through manual code reviews and OWASP Dependency-Check. In particular, I identified issues such as missing input validation, hard-coded credentials, and security vulnerabilities in external libraries. I also suggested ways to fix these issues.

Writing secure code is important because it helps prevent data breaches and external attacks. Improving software security can help a company reduce financial losses, protect its reputation, and maintain customer trust.

## 3. Challenges and Learning Experience

The most challenging part of the vulnerability assessment was understanding the different vulnerabilities listed in the Dependency-Check report. I had to research how each vulnerability could affect the application and find appropriate solutions. Through this process, I learned the importance of regularly checking and maintaining the security of external libraries.

## 4. Increasing Security Layers and Future Vulnerability Assessments

I used SHA-256 to generate a checksum, generated a certificate with an RSA key pair, and configured HTTPS to enable secure communication. I also used an environment variable instead of hard-coding the password to protect sensitive information.

In the future, I will continue to use manual code reviews and OWASP Dependency-Check to assess security vulnerabilities. I will also consider the severity of each vulnerability and its impact on the application when choosing appropriate mitigation techniques.

## 5. Functional and Security Testing

After refactoring the code, I ran the application and performed functional testing to make sure it worked properly. I also performed a manual code review to check for errors in the code. I ran OWASP Dependency-Check again to check whether my code changes introduced any new known vulnerabilities in the application's dependencies.

## 6. Resources, Tools, and Coding Practices for Future Use

Through this project, I learned how to use OWASP Dependency-Check, Java's built-in security classes, and security technologies such as SHA-256, RSA, and HTTPS. I also learned how to avoid using unnecessary external libraries and protect sensitive information through environment variables. These tools and coding practices will be useful when developing other software applications in the future.

## 7. Work to Share With Future Employers

I would like to show future employers my Artemis Financial Practices for Secure Software Report. This report shows my ability to analyze security vulnerabilities, improve existing code, implement secure communication, and perform testing. It also shows that I understand the importance of considering security throughout the software development process.
