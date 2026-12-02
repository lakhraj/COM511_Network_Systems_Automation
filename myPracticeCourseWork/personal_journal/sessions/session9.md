[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 9

## Topics covered
*What topics were covered in this session*

The topics we have covered  during our week session 9 lab consistent of using VPNS virtual private network, two types of different VPNS such as Road Warrior and peer-to-peer.
OPNsense which is an open source firewall and network, with the use of SSH tunnelling.
Overall this session we focused mainly on understanding VPNs and secure network communication ,firewall managemnt and how OPN sense can be used to protcet traffic.

## Personal Notes and research following this session
*Which class sessions and personal research refers to technology in this proposal. Link to examples.*



## Exercises and results
*What exercises did you complete. What results. Screen shots and notes*

I have completed exercise 9.1 

<img width="959" height="563" alt="week 9 exercise 9 1" src="https://github.com/user-attachments/assets/60671769-fe44-46ad-be97-3cb240030c6f" />

as you can see the first screenshot shows OPNsense login page. The webpage is was accessed by a local ip address of 192.168.56.56

<img width="959" height="566" alt="week 9 exercise 9 2" src="https://github.com/user-attachments/assets/75d13bdf-aaa9-407e-8bcc-5135f992c67f" />

 Once logged  into the OPN sense it shows the main dashboard which display information such as Memory,servers.

<img width="662" height="385" alt="week 9 exercise 9 1 4th pic" src="https://github.com/user-attachments/assets/b3dd43f0-9428-45df-b8ed-98412797ed86" />

I have created a certificate configuration page for setting up a VPN which is Road warrior VPN. It shows that I have created a client certificate which is used for VPN client such as the user devices. The main reason for setting up a client certificate is to authetcate thye client when connecting to VPN.

<img width="662" height="389" alt="Screenshot 2026-11-25 165231" src="https://github.com/user-attachments/assets/f119b9a0-d4b2-437f-86f0-a81ed6aecfaa" />

The second certificate I have created consist of server Certificates, this is intended for the VPN server and the firewall. When the client connects to the server it present this certificate to prove its identity 

 <img width="957" height="529" alt="Screenshot 2026-11-25 165303" src="https://github.com/user-attachments/assets/b8abc361-6bf2-4375-91f9-c1cd04f190e4" />

As you can see in this image it shows that the server and client certification has successfully  been installed. 

<img width="672" height="427" alt="Screenshot 2026-11-25 165351" src="https://github.com/user-attachments/assets/29a38bd4-e1f0-49fd-aa94-de683c18095a" />

The certificate  Authority has been implemented into the system and contains both the certificate authority certificate and its private key keeping data secure. The certificate authority is used to issue and discover the  VPN server and client certificate , allowing trust between remote users and VPN server. 

<img width="944" height="464" alt="Screenshot 2026-11-25 165422" src="https://github.com/user-attachments/assets/1f80a506-54bd-4315-8efe-f230c7eac4ea" />

This image shows that Certificate Authority is installed successfully  and configured  

 <img width="958" height="491" alt="Screenshot 2026-11-25 165610" src="https://github.com/user-attachments/assets/d7ff15d6-5d1a-49c5-ba7a-750a163527b3" />

This screenshots shows that I have configured a Open VPN server within the instance. The VPN server is configured with the server mode and a description which consists of Road Warrior VPN. The service is also enabled using the protocol  UDP on port 1194.This configuration is very beneficial as it allows authenticate users using client certificate to securely connect and access network using VPN connection. Overall I have configured a virtual network of 10.8.0.0 /24 which is a Ip address top remote VPN clients 

<img width="951" height="498" alt="Screenshot 2026-11-25 165849" src="https://github.com/user-attachments/assets/bfd0dbda-15c1-4c54-b1e1-a9a86c9e6cf9" />

This screenshots shows that the WAN firewalls are implemented and configured in OPNsense. Firewall provides rules that allows incoming UDP traffic on port 1194 for OpenVPN and port 51820 for Wire guard. It allows remote VPN clients connect to the firewall from external network.




## Summary of learning
*What did you learn through these exercises*
