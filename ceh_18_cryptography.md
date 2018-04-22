# cryptography
* study of hiding information
  * intersects descipline of mathematics, computer science and electrical engineering
  * cryptography synnomous to encryption
    * encryption: symmetric and public key to encrypt and decrypt data
    * hash: cryptography but not encryption
    * many cryptographic algorithm is used to encrypt plaintext

1. calculating MD5 hashes and verify file intefgrity using quick checksun verifier
* checksum or hashsum
  * calculate a small data from block of data using hash
  * used to detect error introduced during transmission or storage
  * checksum verifier generates and checks file integrity using MD5 and SHA-1
  * if attacker modifies file, checksum is different. 
    * it is nigh impossible to create same checksum for an altered file given a modern  hashing algorithm

* install checksum verifier
  * choose algorithm
  * select file
  * generate MD5 hash
  * changing content of the file, however small changes the hash dramatically
  * When sending the file, send the hash as well. 
  * receiver can verify the autheticity of the file by comparing hash

2. Calculate one-way hashes using hashCalc
* hash distills information within a file into a single fixed length number
* install HashCalc
  * choose a file
  * generate many different hash for the file
  * sha-1 sha-256 md5

3. calculate MD5 hashes using MD% calculator
* install MD5Calc
  * choose file
  * generate MD5 Hash

4. understanding file and text encryption using cryptoforge
* cryptoForge encrypts sensitive files, folders and emails
  * using upto four strong endcryption
  * now the file can be store in insucure media or transmitted over insecure network

* install CryptoForge
  * encrypt file using cryptoforge --> right click and encrypt
  * need to add passphrase "secret key"
  * to decrypt --> need cryptoforge installed
    * need to know the secret key

5. encryting and decrypting data using BCTextEncoder
* BCTextEncoder uses public key encryption as well as symmetric key encryption
* install BCTextEncoder
  * AES-256 encryption for symmetric
  * need password to decrypt data

6. Exploiting OpenSSL heartbleed vulnerability on https website
* 2014 was the year when heartbleed was made public
  * openSSL library had a bug that allowed easy decryption of encrypted data
  * buffer over read
  * compromised content of the traffic
  * can be exploited where the problem is in server or client
* kali --> nmap
  * check if an ip has heartbleed vulnerability ie older version of openSSL
  * if found --> open heartbleed module in msfconsole
     * set the options like target machine
  * client logs into server with heartbleed problem using https
    * kali displays everything in plain text
    * get cookie --> session hijacking

7. creating and using self-signed certificates
* launch IIS
  * create self-signed certificate
  * edit binding and add port 443

8. basic disk encryption using veracrypt
* encrypts all data on the system
  * files, folders and operating system
  * useful when physical security is not guaranteed
  * veraCrypt: on-the-fly-encryption (OTFE)
    * open-source
* install veracrypt
  * create encrypted volume
  * AES algorithm
  * SHA 512 hash
  * volume password
  * move mouse randomly: used as part of encryption
  * can be used to hide sensitive inforamtion in plainsight

9. basic data encryption using cryptoTool
* defense strategies focus on perimeters
  * attacker just needs one opening
  * employees can go rogue
  * encryption providers strong security for sensitive data stored on local or network server
* cryptoTool: open-source
  * install cryptoTool
  * encrypt using one of the modern symmetric algorithm like RC2 and AES
  * set number of bits and hexadecimal key
  * save the encrypted file
  * load encrypted file
  * decrypt file using same algorithm
















