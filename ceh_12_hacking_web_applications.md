# hacking web applications

* web app is software running on web browser 
  * allows a web user to submit and retrieve data 
  * to and from database 
  * over the internet or intranet
* reasons for popularity
  * ubiquity of web browsers
  * convinence to client
  * easy to update and maintain
  * cross-platform compatibility
  * webmail, online shipping, online auction, wikis etc
* popular hacks 
  * sql injection
  * cross-site scripting XSS
  * cross-site request forgeries CSRF
* first step to attacking a website
  1. test XSS 
  2. test parameter tampering
Last lab was about hacking web server now it is time to hack web app

1. Exploiting Parameter Tampering and XSS Vulnerabilities in Web Applications
* web parameter tampering: 
  * manipulation of parameters exchanged between client and server
  * modify application data like price, quantity etc
  * usually stored in cookies, hidden form fields or URL qury strings
* changing something in URL give access to different page that require login from different user
  * data exposed easily
* putting something in <script></script> to test XSS vulnerability
  * if the webapp is vulnerable to XSS, that script runs 
  * any other user that goes into that page will run that script 

2. Using stored XSS attack to hijack an authenticated user session
* XSS attacks are persistent, in that they reside on the target server until thier existence is detected and removed
  * when client becomes victom of this script, attackers gain vimtim's session ID
  * commandeer vimtim's session without logging into the app
* running script on comment section of blog
  * <a onclick="document.location=malicious_website" href="#">something</a>
  * if admin clicks on this link
  * session cookie is sent to the malicious site
  * attacker logs into the website and changes the session id in the cookie and gets admin right to the webapp
* stored XSS attack
  * hijack admin account's user session
  * or any user for that matter. 

3. Enumerating and hacking web application using WPScan and metasploit
* WPScan is a black-box wordpress vulnerability scanner
  * part of most pen tester's assessment toolkit
* kali
  * enumerate username `wpscan --url http://website/something --enumerate u`
  * dictionary attack to crack password using metasploit 
	`use auxillary/scanner/http/wordpress_login_enum`
  * set all the options and run
  * when setting option: choose one username that was gained during enumeration
  * brute force by using various passwords from file.txt provided in the option

4. exploiting wordpress pluin vulnerabilities using metasploit
* vulnerable wordpress plugin
  * could lead to "blind sql injection" attacke
  * able to query database or even take over a site
* Kali
* enumerate all the plugins installed in wordpress using WPScan
   `wpscan --url http://website/wp --enumerate p`
* metasploit to exploit wordpress plugin
  `use exploit/windows/webapp/wp_nmediawebsite_file_upload`
  * set the option and exploit
  * begins exploitation of vulnerable plugin (arbitrary file upload and remote code execution)

5. exploiting remote command execution vulnerability to compromise a target web server
* Using DVWA (damn vulnerable web app)
  * view process running in the machine
  * terminate process
  * view directory structure
  * add new user remotely
  * escalate priveledges of user

6. auditing web application framework using W3AF
* kali --> web app --> web vulnerability scanner --> w3af
  * set the target
  * set the options --> scan
  * display all the vulnerabilities
* audit result can be used to fix vulnerable codes in web app

7. Website vulnerability scanning using Acunetix WVS
* install `acunetix web vulnerability scanner`
  * set target URL
  * scan 
  * shows all the threat in the website
  * generates a report for developer, executive, possible threats etc

