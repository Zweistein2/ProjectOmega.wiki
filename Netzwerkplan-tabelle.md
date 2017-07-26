Switch 1 - Unterrichtsnetz			
Switch-Port	VLAN ID	IP	Client/Gerät
1	10	192.168.10.1	DHCP/Domain Controller - Server
2	10	192.168.10.2	Access Point (WLAN Schüler + Lehrer)
3	10	192.168.10.3	Systembetreuung
4	10	DHCP	Schüler
5	10	-	
6	1	-	Management
7	10, 20	-	Trunk - Switch
8	10, 20	-	Trunk - Router
			
			
Switch 2 - Verwaltungsnetz			
Switch-Port	VLAN ID	IP	Client/Gerät
1	20	192.168.20.1	Web/DB - Server
2	20	192.168.20.2	Schulleitung
3	20	DHCP	Sekretariat
4	20	DHCP	Mitarbeiter SL
5	20	-	
6	1	-	Management
7	20	-	
8	20	-	Trunk - Switch
