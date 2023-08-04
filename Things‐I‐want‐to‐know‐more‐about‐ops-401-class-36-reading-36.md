# Readings: XSS with w3af, DVWA

# Explain how a cross-site scripting attack works in non-technical terms.
a cross-site scripting (XSS) attack is a type of cyber attack where a malicious actor tries to trick a website into displaying harmful content to its users. Imagine you're visiting a popular website where users can post comments or messages. A hacker identifies a vulnerability in the website's code, which allows them to inject their own malicious code into the site.

Now, when you or other users visit the same website and view the comments section, the harmful code inserted by the hacker is also loaded and executed by your web browser. You might not even realize it's happening because the code looks like a normal part of the website, such as a comment from another user.

 
# What are the three types of XSS attacks?
Stored XSS (Persistent XSS):
In a Stored XSS attack, the malicious code is permanently stored on the target website's server. It typically occurs when an attacker injects malicious code into a website's database through input fields like comment sections, user profiles, or message boards. When a user visits the affected page, the server retrieves the malicious code from the database and displays it to the user's browser, executing the attack. This makes the attack persistent and potentially harmful to all users who access the compromised page.

Reflected XSS (Non-Persistent XSS):
Reflected XSS attacks occur when the malicious code is embedded in a URL or input field, and the website reflects that code back to the user's browser without storing it. The attacker usually tricks users into clicking on a specially crafted link containing the malicious payload. When the user clicks the link, the website processes the URL, incorporates the malicious code, and sends it back to the user's browser, which then executes the code. Since the code is not stored on the server, this type of attack is often one-time and affects users who interact with the crafted link.

DOM-based XSS:
DOM-based XSS, also known as client-side XSS, is a type of XSS attack that manipulates the Document Object Model (DOM) of a web page. The attack takes place entirely within the user's browser, without involving the web server. Malicious code is injected into the website's JavaScript code, and when the script runs in the user's browser, it modifies the page's DOM, leading to unintended behavior or execution of malicious actions. This type of XSS attack is particularly challenging to detect and prevent since it doesn't rely on server interactions.




# If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?

Three malicious attacks they can do are listed below:

Spreading malware or viruses: An attacker can use XSS to deliver malicious code that infects the victim's computer with malware, viruses, or other harmful software. This can lead to further compromise of the user's system and potential data loss.

Defacement or content manipulation: An attacker might modify the content of the web page by injecting malicious scripts. This could lead to defacement of the website, displaying inappropriate or offensive content, or altering the information displayed to users.

Phishing attacks: XSS can be used to create convincing phishing pages that appear to be legitimate websites. These fake pages can trick users into entering their credentials or personal information, which the attacker then captures.



# What are some security controls that can be implemented to prevent XSS attacks?

Five security controls that can be implemented to prevent xss attacks are listed below:

Content Security Policy (CSP): Implement a Content Security Policy that defines the allowed sources for scripts, styles, images, and other resources. CSP helps to limit the potential sources of malicious scripts and restricts what can be executed on the web page.

HTTP-only cookies: Set the "HttpOnly" flag on cookies, which prevents them from being accessed by JavaScript. This protects session cookies from being stolen through XSS attacks.

Secure coding practices: Encourage developers to follow secure coding practices, including avoiding inline scripts, using proper APIs, and employing framework features to handle user input safely.

Regular security testing: Perform regular security assessments and penetration testing on the web application to identify and fix any potential XSS vulnerabilities.

Web application firewalls (WAF): Deploy a WAF that can detect and block known XSS attack patterns. WAFs can act as an additional layer of defense against XSS and other web application attacks.