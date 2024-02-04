* Shift + PageUp and Shift + PageDown moves up and down the Cent-OS terminal page
* usermod -aG wheel [name] to add a user as admin
* Use SSH for web01 and nmon01
* Look into remote powershell, as it is rather confusing
* SNMP is on port 161, and the community string is in clear text, meaning anyone can query a SNMP server if not setup correctly
* nmon01 is the only one who can query ad01 for SNMP
* Look into tcpdump, as it seems powerful for the Cent-OS machines
* Look into securing SSH from SYS255, as letting people sign in as root is unsafe
* Look into how to use traps to query system information like CPU temp