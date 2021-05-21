UITBREIDINGEN VAN HET BESTURINGSSYSTEEM.


ExFAT (Extended File Allocation Table) is ontwikkeld om optimaal te werken met USB flash geheugen, flash schijven en sticks.

Alvorens je de ondersteuning voor exFAT of een ander programma installeert voer je eerst en vooral een update van het besturingssysteem uit. Dit doe je met onderstaande commando’s 

sudo apt-get update 
en 
sudo apt-get upgrade

 of

sudo apt-get update && sudo apt-get upgrade -Y


Om exFAT ondersteuning toe te voegen aan ons systeem hebben we 2 extra pakketten nodig.

Namelijk exfat-fuse en exfat-utils deze 2 pakketten laten het besturingssysteem toe om te werken met exFAT geformatteerde schijven.

Dit doen we als volgt.

sudo apt-get install exfat-fuse
sudo apt-get install exfat-utils


Vertraging opstarten.
Soms start je harde schijf niet op, dit komt omdat de harde schijf niet op tijd gemount is. Dit kan je oplossen met een aanpassing van de local file. 
Zie bijlage:  software - 01 - 03 Troubleshooting - not being mounted on boot

Verminderen of uitschakelen wegschrijven data naar kaart.
Om de slijtage van je SD kaart tegen te gaan kan je onder andere je Data wegschrijven naar een virtuele schijf in het RAM geheugen van je Pi. 
Zie bijlage software - 01 - 04 Log2Ram
