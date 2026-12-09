Objectives


Part 1: Plan an ACL Implementation

Part 2: Configure, Apply, and Verify a Standard ACL

Part 3:  Configure and Apply a Named Standard ACL

Step 2: Evaluate two network policies and plan ACL implementations.


a. The following network policies are implemented on R2:


• The 192.168.11.0/24 network is not allowed access to the WebServer on the 192.168.20.0/24
network.


• All other access is permitted.


To restrict access from the 192.168.11.0/24 network to the WebServer at 192.168.20.254 without
interfering with other traffic, an ACL must be created on R2. The access list must be placed on the
outbound interface to the WebServer. A second rule must be created on R2 to permit all other traffic.


b. The following network policies are implemented on R3:


• The 192.168.10.0/24 network is not allowed to communicate with the 192.168.30.0/24 network.


• All other access is permitted.


To restrict access from the 192.168.10.0/24 network to the 192.168.30/24 network without interfering with
other traffic, an access list will need to be created on R3. The ACL must be placed on the outbound
interface to PC3. A second rule must be created on R3 to permit all other traffic.

<img width="1366" height="768" alt="Screenshot (105)" src="https://github.com/user-attachments/assets/d245b0a3-b023-4187-93b7-dac8408ff9f0" />
<img width="1366" height="768" alt="Screenshot (104)" src="https://github.com/user-attachments/assets/10b88941-ce58-44b5-8b9f-5439e011b73b" />

