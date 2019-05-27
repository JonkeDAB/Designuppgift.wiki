# Packet tracer

## Fysiska kablar
* Router
1. Gig0/0 -> Core Switch Gig0/1
* Core Switch
1. Gig0/2 -> Switch Gig0/2
2. Fa0/1  -> Server0 Fa0
3. Fa0/2  -> Server1 Fa1
* Switch 
1. Fa0/1 -> AP0
2. Fa0/2 -> PC0 Fa0
3. Fa0/3 -> PC1 Fa0
4. Fa0/4 -> AP1
5. Fa0/5 -> AP2
6. Fa0/6 -> Printer0
7. Fa0/7 -> PC2

## IP Konfiguration
* Router	- 172.16.0.1
* Switch	- 172.16.0.2 - 172.16.0.5
* Server	- 172.16.0.6 - 172.16.0.7
* Accesspunkt	- 172.16.0.8 - 172.16.0.12 Pass phrase: Elochenergi@123
* Skrivare	- 172.16.0.13 - 172.16.0.23
* Övrigt        - 172.16.0.24 - 172.16.0.44
* DHCP Server0	- 172.16.0.45 - 172.16.1.254

## DHCP inställningar
* Default Gateway: 172.16.0.1
* Start IP: 172.16.0.45
* Subnet Mask: 255.255.0.0
* Antal enheter: 512

# Windows Server
## Windows installation
1. Hyper-V, skapa ny virtuell dator
2. Namnge servern, Gen 2, dynamiskt minne, standardväxel
3. Skapa virtuell hårddisk, 127GB
4. Välj "Installera ett operativsystem från en startbar avbildningsfil" välj operativsystem
5. godkänn
6. välj standard, skrivbordsmiljö
7. installera
8. Lösenord: Elochenergi@123

## AD installation
1. Öppna Server manager, hantera
2. Lägg till roller och funktioner
3. Rollbaserad eller funktionsbaserad installation
4. välj en server i serverpoolen
5. Lägg till "Active Directory Domain Services" och "DNS-Server"
6. Hoppa över Funktionssidan
7. Kryssa "Starta om målservern automatiskt om det behövs"
8. Installera

## AD Konfiguration
1. Klicka på flaggan uppe till höger i Server Manager
2. Befordra den här servern till en domänkontrollant
3. Lägg till en ny skog, namnge skogen OBS! Använd en punkt
4. Sätt ett lösenord, Elochenergi@123
5. Välj NetBIOS-Domännamn - VIKTORS
6. Installera