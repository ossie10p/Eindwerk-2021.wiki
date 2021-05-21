

Besturingssystemen (Raspbian)

Het besturingssysteem van de Raspberry Pi staat op een micro-sd-kaart.
Deze heeft best minimaal 8 GB opslagruimte van categorie (Speed Class) 10.
Minimaal 8 GB om voldoende ruimte voor het besturingssysteem, de applicaties en alle bestanden te hebben. 
Categorie 10 omdat de gegevens dan met 10 MB/s kunnen worden overgedragen.
Om een micro-sd-kaart van een besturingssysteem voor de Raspberry Pi te voorzien heb je een computer met kaartlezer nodig.

Installatie-image
Stap 1
	Eerst en vooral downloaden van een recente raspberry Pi OS 	en installeren op een opslagmedium.

	 https://www.raspberrypi.org/software/operating-systems/

  


Dit is de versie met desktop , 
maar zonder kantoor e.a. aanbevolen software, dit omdat ik vanaf iedere Pi die in gebruik is met een desktop wil kunnen werken.
Als het downloaden is afgerond, graag het zip-bestand (met daarin de Raspbian image) uitpakken

Installatie tools.
Het opslagmedium is een 32 GB geheugenkaartje van SAMSUNG.
Geformatteerd met SD Card Formatter.
Vervolgens wordt met ApplePiBaker het gedownloade O.S. op het kaartje geplaatst.


Image micro-sd

Intussen heb je een micro sd kaart in de geheugenkaartlezer van de computer geplaatst, en je kopieert het gedownloade 
en uitgepakte Raspian image  naar de micro sd kaart.
Vervolgens kun je de micro sd kaart veilig uit de computer verwijderen.
Deze meenemen naar de Raspberry Pi,

Kabels






==>













Als dit gedaan is plaatsen we het opstart kaartje in een Pi en sluiten die aan op scherm, toetsenbord, internet en tenslotte sluiten we dit alles aan op de voeding.

Let op: 
de Pi start op vanaf het moment dat hij stroom krijgt.
Na het opstarten roepen we het terminalvenster op en typen het volgende in. Sudo apt-get update && sudo apt-get upgrade -y
Waarna alle updates worden uitgevoerd. 
Gevolgd door een serie van aanpassingen via het configuratiescherm, die we zelf kiezen en ingeven naar eigen omstandigheden. 

Dit doen we met behulp van de Raspberry Pi Software Configuration Tool ga je de Linux-distributie Raspian configureren.
Het Raspberry Pi Software Configuration Tool start je als volgt:
      
      Klik bovenaan het scherm op het pictogram Terminal.
      Typ de opdracht  sudo raspi-config  en druk Return om de opdracht uit te voeren.
      




Sluit de 









	



	Paswoord.
	Hostname.
	Disable screen blanking.
	Enable ==>  SSH en VNC.
	Locatie gegevens, NL-BE UTF8 – UTF8
	Timezone, Brussel.
	Keyboard => Engels UK
	WLAN => BE
		Expand filesystem
		screen blanking disable

      De  Raspberry Pi sluit je dan veilig af.

Back-uppen

Je maakt namelijk een image van de inhoud van de micro-sd-kaart. 

Let wel, dat is inclusief de nieuwe Linux-partitie met daarop, als dat reeds van toepassing is, al je persoonlijke bestanden en instellingen.

En als er later iets misgaat met de micro sd kaart in de Raspberry Pi, dan heb je een back-up bij de hand waarmee je in de toekomst vliegend doorstart !

Voor meer en een uitgebreider uitleg zie, 
BIJLAGE : software - 01 – 00
		 software - 01 – 01 
		 software - 01 - 02
