Discoverer : xcuter in NBP (NAVER BUSINESS PLATFORM - https://www.ncloud.com)

# 1. Upload malicious .php file as .jpg
![](https://github.com/kbgsft/vuln-wbce/blob/master/1.upload.png)

# 2. Change the file name to "xxx.ph" and the extension to "p"
![](https://github.com/kbgsft/vuln-wbce/raw/master/2.rename.png)

# 3. Direct access to uploaded and renamed file
![](https://github.com/kbgsft/vuln-wbce/blob/master/3.access.png)

# 4. How to find this vulnerability?
The "Web Security Checker" automatically diagnoses vulnerabilities in Web services.
It can diagnose the following vulnerabilities : SQL Injection, XSS, LFI, RFI, SSRF, File Upload, File Download, XXE, Command Injection, File management, Direcroty Listing, Source Code Disclosure, URL Redirection, Insecure SSL/TLS, Mixed Content, Specific Vulnerabilities(CVE ShellShock, etc.)

> https://www.ncloud.com/product/security/webSecurityChecker


![](https://nil.naver.com/m?s=naver_blog&c=xcuter&r=https%3A%2F%2Fgithub.com%2Fkbgsft%2Fvuln-wbce%2Fwiki%2FArbitrary-file-upload-vulnerbility-in-WBCE-CMS-1.4.0&l=ko-KR&v=1.0.7&u=http%3A%2F%2Fblog.naver.com%2Fxcuter%2F221678897764&m=90000003_00000000000000339B8D1E87&d1=IT%25C2%25B7%25EC%25BB%25B4%25ED%2593%25A8%25ED%2584%25B0&o1=1&f=1&h=cv&ec=post_view&ea=&el=&ev=&t=1571249218631)
![](https://nil.naver.com/m?s=naver_blog&c=n_cloudplatform&r=https%3A%2F%2Fgithub.com%2Fkbgsft%2Fvuln-wbce%2Fwiki%2FArbitrary-file-upload-vulnerbility-in-WBCE-CMS-1.4.0&l=ko-KR&v=1.0.7&u=http%3A%2F%2Fblog.naver.com%2Fn_cloudplatform%2F2221653048967&m=90000003_00000000000000339B8D1E87&d1=IT%25C2%25B7%25EC%25BB%25B4%25ED%2593%25A8%25ED%2584%25B0&o1=1&f=1&h=cv&ec=post_view&ea=&el=&ev=&t=1571249218696)