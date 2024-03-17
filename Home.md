# 1) ARPSPOOF

## Use the `arpspoof` tool to perform the following attacks

### (a) Use ARP packets to perform the DNS spoofing attack. Whatever the website the user types, it should navigate to http://testphp.vulnweb.com/login.php as a part of the attack.

- Check the Interface

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/23f69ddc-8404-424b-ab32-f438c5963d63)

- `arpspoof`

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/b9546a87-b1f7-459d-8356-756b128300e2)

- `arp -a`

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/ceb04b8e-b405-4f26-a320-dec718ebd609)

- `spoofhosts.txt`

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/6ebb53c1-7aa8-4d2e-855b-b81a6b89bf39)

- **DNS Spoofing HOST**

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/6b6f4284-ccdf-43a3-97c6-6456a2849786)

- Example.com

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/9c008cb3-bd39-4c29-aec3-4bab0aac9f81)

- Google.com

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/f6a765a8-1531-41bd-9a4b-32bccc24ece3)


### (b) Use ICMP Packets to perform only DDOS attacks over the victim.

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/bca679ee-4934-449e-a41f-b01bb13de414)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/f6a765a8-1531-41bd-9a4b-32bccc24ece3)




***


# 2) SPLUNK

## Use Splunk to answer the following questions

### (a) Capture these above attacks using Splunk in an active or passive method. 

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/d7c5093a-d40d-4dcc-9d3d-ed9f08564e57)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/f30610b9-b312-44af-b550-d74fdb0214a6)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/2be44cbc-e0da-4688-a5a3-c29acb459530)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/4f3c1a29-2611-42ae-aa14-7c54ae112625)

### (b) Identify and Analyse the Indicator of Compromise for the attack

- DNS Log Analysis:

  - Unusual DNS Queries:
      - Analyzing DNS server logs may reveal a sudden increase in DNS queries for various domain names, especially if these queries are repetitive or unrelated to typical user behavior.
      - Unexpected DNS Responses: Monitoring DNS responses can help identify anomalies such as responses directing users to unauthorized IP addresses or domains that are not part of the legitimate network infrastructure.
      - Inconsistent DNS Record Changes: If there are sudden changes in DNS records, such as the IP address associated with a legitimate domain being altered to point to a malicious server, it could indicate DNS spoofing.

  - DNS Traffic Analysis:

      - Abnormal DNS Traffic Patterns: Analysis of network traffic may reveal abnormal spikes in DNS query volume or frequency, indicating potential DNS spoofing activity.
      - DNS Requests for Malicious Domains: Detection of DNS queries for known malicious domains, or domains associated with phishing campaigns or malware distribution, could signify a DNS spoofing attack.

  - File Hashes:

      - Hash Values of Malicious Scripts/Executables: If the DNS spoofing attack involves the use of malicious scripts or executables, identifying their hash values can help in detecting their presence on compromised systems.

  - Suspicious IP Addresses:

      - IP Addresses Associated with Command and Control Servers: Detection of communication with IP addresses known to be associated with command and control servers used by attackers.
      - IP Addresses in DNS Responses: Analysis of DNS responses may reveal IP addresses that are inconsistent with legitimate services or known to be associated with malicious activities.

  - Anomalous Login Activity:

      - Unauthorized Access Attempts: Monitoring for unusual login attempts or authentication failures on DNS servers or other critical network infrastructure devices can indicate unauthorized access attempts by attackers.
      -  Privilege Escalation Attempts: Detection of suspicious activities indicating attempts to escalate privileges or gain unauthorized access to critical systems involved in DNS resolution.
      - By closely analyzing these indicators of compromise, security analysts can identify signs of a DNS spoofing attack, enabling them to take appropriate measures to mitigate the threat and prevent further damage to the network.

### (c) Explore and create an Alert for similar attacks in the Future

- First selecting due to what incident the attack is generated
- Select Monitoring tool
- Create alerts
- Test the alerts
- Fine-Tuning the alert
- Document the alert rules which are crafts
- Continuous Improvement

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/a87d6f4e-25c1-4b88-bf1a-4370cf16cf21)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/a72a030e-aaf0-439c-91d6-942318a19c56)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/ef53e116-f968-47b3-817d-e9c26f26c541)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/d901d859-f86b-486f-85ea-2462622f3ea9)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/42a19e1e-49c0-44af-96df-e13d2e383256)


***


# 3) PASSWORD CRACKING

## Use the given PCAP file to analyze and answer the following questions

### (a) Decrypt the traffic by cracking the password using appropriate tools and techniques. It is a must to mention briefly your method of cracking the password in the documentation. [HINT: password length –16, Capital letter –2, numerals –6, It is a repetition of the same word as [CyberCyber].[6 Marks]

- Create : Wordlist : `crunch 8 8 ,@@@@123 -o temp.txt`

- 16 characters with concatenation command : `sed "s/^\(.\{8\}\)$/\1\1/" temp.txt > final.txt`

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/c811cd7b-6225-4728-9177-89acc97eda84)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/4bf5e3b9-1c68-415d-b91b-48ed7b8f67b7)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/def0443d-10ee-4d2d-b6be-bf2e50ad0688)

### (b) Analyse the decrypted traffic using tools to identify the malicious/suspicious activity recorded in the WLAN. [4 Marks]

1. Edit
2. Preferences 
3. Protocol
4. IEEE 802.11 --> **Enable Decryption** checkbox --> Then click on Edit **Decryption Keys** section 
5. Add your PSK by click `New (+)`.
6. Select Key-type as `wpa-pwd`

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/866fce53-a656-4188-92c4-e8d6fe72cf36)

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/778c3499-4a1b-4c1f-a0ee-5fb134f07541)

- On Analyzing the pcap file, we can observe that Voip call is made through `Skinny` Protocol and all details regarding the call are available in this pcap.

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/c927308e-15a9-4c06-825d-92e7d66e81ea)

- 

![image](https://github.com/NANDITHA90/CYBER-LAB-MIDTERM/assets/85455463/aad8bb81-3d35-4534-9765-02bd51c7470f)



































