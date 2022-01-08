# Application Development
## Development environments
Segregating software development, testing, and production environments can limit the spread of malicious code and
minimizes the likelihood of faulty code in a production environment.

Security Controls:
* Testing and production environments are segregated.
* Development and modification of software only take place in development environments.
* Information in production environments is not used in testing or development environments.
* Unauthorised access to the authoritative source for software is prevented.

## Secure software design
Threat modeling is an important part of secure software design. Threat modeling identifies at-risk components of
software, enabling security controls to be identified to reduce security risks.

Security Controls:
* Threat modeling and other secure design techniques are used to ensure that threats to software and mitigations to
those threats are identified and accounted for.

## Secure programming practices
Secure programming practices should be followed during software development activities.

Security Controls:
* Platform-specific secure programming practices are used when developing software, including using the lowest privilege
needed to achieve a task, checking return values of all system calls, validating all inputs, and encrypting all
communications.

## Software testing
Software testing will lessen the possibility of security vulnerabilities in software being introduced into a production
environment. Software testing can be performed using both static testings, such as code analysis, as well as dynamic
testing, such as input validation and fuzzing. Using an independent party for software testing will remove any bias that
can occur when a software developer tests their own software.

Security Controls:
* Software is tested for security vulnerabilities by software developers, as well as an independent party before it is used in
a production environment.

## Further information
An example of a secure development life cycle model, known as the Trustworthy Computing Security Development
Lifecycle, and used by Microsoft in the development of all versions of Microsoft Windows since Microsoft Windows
2003, is available at https://msdn.microsoft.com/en-au/library/ms995349.aspx.

Further information on secure coding practices is available at https://www.sei.cmu.edu/research-capabilities/all-work/display.cfm?customel_datapageid_4050=21274.

***

# Web Application Development
## Web application frameworks
Web application frameworks can be leveraged by software developers to enhance the security of a web application
while decreasing development time. These resources can assist software developers in securely implementing complex
components such as session management, input handling, and cryptographic operations.

Security Controls:
* Robust web application frameworks are used to aid in the development of secure web applications.

## Web application interactions
Hypertext Transfer Protocol Secure (HTTPS) is Hypertext Transfer Protocol (HTTP) using Transport Layer Security (TLS)
encryption. The use of HTTPS for web applications ensures that not only are individuals’ interactions with web
applications kept confidential, but the integrity of their interactions is also maintained.

Security Controls:
* All web application content is offered exclusively using HTTPS.

## Web application input handling
Most web application security vulnerabilities are caused by the lack of secure input handling. It is essential that web
applications do not trust any input such as the website address and its parameters, Hypertext Markup Language (HTML)
form data, cookie values, and request headers without validating or sanitizing them. Examples of validation and sanitization
include:
* ensuring a telephone form field contains only numerals
* ensuring data used in a Structured Query Language query is sanitized properly
* ensuring Unicode input is handled appropriately

Security Controls:
* Validation and/or sanitization is performed on all input handled by a web application.

## Web application output encoding
The likelihood of cross-site scripting and other content injection attacks can be reduced through the use of contextual
output encoding. The most common example of output encoding is the use of HTML entities. Performing HTML entity
encoding causes potentially dangerous HTML characters such as `<`, `>` and `&` to be converted into their encoded
equivalents `&lt;`, `&gt;` and `&amp;`.

Output encoding is particularly useful where external data sources, which may not be subject to the same level of input
filtering, are output to users.

Security Controls:
* Output encoding is performed on all output produced by a web application.

## Web browser-based security controls
Web browser-based security controls such as Content-Security-Policy, HTTP Strict Transport Security (HSTS) and X-
Frame-Options can be leveraged by web applications to help protect themselves and their users. This is achieved via
the use of security policy in response headers which users’ web browsers apply according to the defined security policy.
Since the security controls are applied via response headers, it makes it possible to apply the security controls to legacy
or proprietary web applications where changes to the source code are impractical.

Security Controls:
* Web applications implement Content-Security-Policy, HSTS, and X-Frame-Options response headers.

## Open Web Application Security Project
The Open Web Application Security Project (OWASP) provides a comprehensive resource to consult when developing
web applications.

Security Controls:
* The OWASP Application Security Verification Standard is followed when developing web applications.

## Further information
Further information on web application security is available in the OWASP Application Security Verification Standard at https://www.owasp.org/index.php/Category:OWASP_Application_Security_Verification_Standard_Project.

Further information on common web application frameworks for different programming languages, including a comparison of their functionality, is available at https://en.wikipedia.org/wiki/Comparison_of_web_frameworks.