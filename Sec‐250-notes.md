Access control type definitions and their use cases

Mandatory access control  - A central authority manages access rights and is based on predefined policies. This is common with high security areas (military and governments); however, it can be inflexible when dynamic environment changes are in play.

Discretionary Access Control - The owner of a resource accesses and decides the permissions users have. Access rights are accessed through access lists. This is used in environments where owners of the data need to retain control over resources. They customize permissions based on needs or relationships. However, human error could occur.

Attribute-based access control - access rights are determined by user, resources, and environmental attributes rather than only roles. (more stuff involved rather than just roles). This is good for decision making, this provides access based on user identity, time of access, and resource sensitvity. This is good for organizations with complex access needs. This is very detailed. The issue is that these policies can be challenging and tedious to implement.

Role-based  Access Control - Assigning access rights based on defined roles in an organization, these roles have their own permissions, which users will get when they are assigned to that role.  This is good for organizations with clear hierarchies and job functions; it is also good at reducing complexity in managing permissions. If a user switches roles, they will easily have the proper access controls.
***

CIA Triad and definitions

Confidentiality - Data is protected from being seen/accessed

Integrity - The data has not been changed and is the same

Availability - Data can be accessed when needed with no delay


***

Symmetric and Asymmetric encryption

Symmetric - Message is encrypted using a key. The same key is used to decrypt the message. This makes it a lot quicker and is efficient for large amounts. can be used in VPNS, file encryption, and data storage. Only ensures confidentiality. less secure than asymmetric. Very simple to implement compared to asymmetric. Symmetric is also widely supported by most software.

Asymmetric key encryption - One key is used to encrypt(public), and a different key is used to decrypt(private). This is more secure, the private key does not need to be shared (less exposure). Algorithms (RSA, ECC, Diffie-Hellman, etc.) This is slower but more secure. Ensures Confidentiality and authenticity.


***
Encryption algorithms & Ciphers (RSA, AES, DES, Diffie-Hellman, Caesar Cipher)


RSA - An asymmetric algorithm. This one is based on the factors of a large composite number are difficult to determine when the integers are prime.

AES - A Symmetric algorithm. used by the USA government. uses 3 128-bit block ciphers. Key sizes are unlimited, by block size is limited to 2556 bits.

DES - symmetric algorithm. Encrypts 64-bit blocks using a 56-bit key. It is insecure due to the key size being small.

triple-DES - Symmetric algorithm key length of 168 bits with three 56-bit DES keys. It is replaced by AES cause it sucks.

Diffie-Hellman - asymmetric algorithm, public numbers are given, they also get private keys, and they compute public values. and shared secrets. they exchange public numbers.

Caesar Cipher - symmetric, a letter is replaced by another letter a certain number of positions further in the alphabet.

vigenère cipher - symmetric,. a table of alphabets written out 26 times is show in different rows. a code is given to help teh user encrypt/decyrpt.

railfence - symmetric rearrange plaintainx in a wave pattern with a certain number of rows. 


C      R           S 
   
Y    E   C      T 
  
  B        A

***


Hashing

Hashing turns plaintext into a string of randomized characters (this is a one-way process, you can't reverse a hash). A mathmatical formula is applied to the data, the same input will always produce the same output, the output will be the same size (depending on the formula/algorithm) a slight change to the data will cause a completely different hash to occur. (sha-256 is an example of an algorithm) hashes are also unreadable. They can determine if files are identical or not. (Sha-2 also exists)


***


Malware types

Botnet - network of compromised computers controlled by a single person for malicious intentions

Worm - a self-replicating program that spreads through a network without human intervention

Spyware - secretly monitors and collects information about the user

Rootkit - hides malicious activity from the system, making it hard to detect and remove

Trojan - disguises itself as a legit program to trick users into running it (user error)

steganography - concealing messages/information within a non-secret file.

viruses - malicious code that attaches to legitimate files and spreads when the host file executes

backdoor - a method to get into a system. it is usually built by attackers to get another way onto the system.

scareware- triggers fake security alerts to trick users into buying software

fileless malware- operates in the computer's memory rather than a file.


Common web app attacks (SQL, XSS, etc.)


***

SQl - injects SQL code into database. SQL queries can execute commands like data retrieval and removal. Data can be altered and accessed. private data can be exposed. PLP could help with lowering the risk and damage this attack can do.

(example)

txtUserId = getRequestString("UserId");

txtSQL = "SELECT * FROM Users WHERE UserId = " + txtUserId;


XSS - scripts are injected into a trusted website. This web application sends malicious code (possibly through a browser-side script) to the end user. When a user inputs information into a web app, the XSS could gain an attack vector.

reflected - non-persistence, a malicious script is sent in a link is reflected back to the user's browsers, which might require the user to click it. (requirers user errors)

stored - persistent, the script is saved on the web server/database and can be executed by any user. (doesn't need user error since it accesses the database)

(example)

<SCRIPT type="text/javascript">
var adr = '../evil.php?cakemonster=' + escape(document.cookie);
</SCRIPT>

command injection

arbitrary commands are entered on the host operating system via a vulnerable app. This can occur if the user passes unsafe user-supplied data to a system shell. The attacker commands are executed with the privileges of the vulnerable application.

(example)

system("cd /var/yp && make &> /dev/null");

$ ./catWrapper Story.txt

***

Elements of a web app

presentation layer - accessible to users via a web app. This consists of UI processes. the content delivered to the client can be developed using HTML, JavaScript, etc. It overall manages how end-users interact with the web application. (front-end client-side)

business layer - This accepts user requests from the browser, processes them, and determines how the data will be accessed.

data persistence - this consists of the database server, which stores relevant data for the applicated. The business layer works with this so the logic knows which database to refer to and retrieve data from.

backend(handles logic, authentication, database queries, and server communication

The database stores and retrieves user data

APIs connect the web app to external or internal tools/services

web servers - processes and receives requests from the client and sends back responses

load balancer, distributes traffic to ensure performance

cache - speeds of content delivery by temporarily storing frequently accessed data.


***

Ncat

ncat reads and writes data across network connections using various protocols. it is more modern than netcat, used for port scanning, creating remote shells, redirecting traffic, and testing network services. it also includes features like SSL support and proxy connections. it uses TCP and UDP for communication. IT can be used across networks from other command lines other than the host machine.

example

(nc -lvp 8001) This lets the user communicate on port 8001.

(nc -lvp 8002 bin/bash) This lets the user execute/bin/bash, which allows the attacker to read/write data or the connection. The attacker can edit data within the command line


***


Certificate Authorities - this is an organization that acts to validate the identities of entities (websites, email addresses, companies, or people). it issue digital certificates these entities. It verifies the business/website, and it builds trust. it ensures that sensitive data stays private. (HTTPS verifies that the site is certified).  An SSL certificate binds details of a web server to cryptographic keys.  Public CA are well-known and trusted organizations that issue certificates for public use. Private CA are set up and managed by individual organizations for internal use within private networks. This allows for control certificate issuance and management for internal servers. 


***


Cookies

pieces of data sent from a website and stored on your device to remember information about you, login, site preferences and stuff.

Session cookies only exist as long as your web browser/session stays open

Persistent cookies last longer than session cookies; websites create these cookies and assign expiration dates (has to last less than 6 months


***

AAA (Access control framework)

Authorization - user providing information about who they are

Authentication - user can be granted privileges to access certain areas of the system/network

Accounting - Keeps track of user activity while they are logged into a network


***

Permissions (read, write, modify, execute, full control)

(chmod on linux)

read - lets the user view the contents of the file

write - make changes to existing files. it can also add files

modify - includes read and write, and can view, navigate, run, add, change, and delete files. can not change permissions or take ownership.

full control - view, navigate, run, add, change, delete, change permissions and take ownership.