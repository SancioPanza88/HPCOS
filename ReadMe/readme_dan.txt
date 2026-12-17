==================================================================
Harry Potter og Hemmelighedernes Kammer(tm) Version 1.0
Readme Fil
15. November 2002
==================================================================

==================================================================
Systemkrav
==================================================================

Minimumskonfiguration:

Styresystem		Windows(r) 95/98/2000/ME/XP (Windows NT 3.x, 4.0 understøttes ikke)
Processor		300 MHz Intel Pentium II processor eller tilsvarende
Hukommelse		64 MB RAM (128MB til Windows 2000 & XP)
Skærmkort 		4 MB (software rendering), 8MB (hardware rendering) DirectX 8.0a eller højere kompatibelt skærmkort
Harddiksplads		600 MB ledig harddiskplads (yderligere plads kræves til Windows swap filen)
CD ROM hastighede 	4 x hastighed
Lydkort			DirectX 8.0a eller højere kompatibelt
DirectX 	 	DirectX 8.0a eller højere
	


Anbefalet konfiguration:

Styresystem		Windows(r) 95/98/2000/ME/XP (Windows NT 3.x, 4.0 understøttes ikke)
Processor		500 MHz eller hurtigere Intel Pentium III eller tilsvarende
Hukommelse		128 MB RAM (256MB til Windows 2000 & XP)
Skærmkort		16MB Direct3D, DirectX 8.0a eller højere kompatibelt skærmkort
Harddiskplads		600 MB ledig harddiskplads (yderligere plads kræves til Windows swap filen)
CD ROM hastighed	8 x hastighed
Lydkort 	 	DirectX 8.0a eller højere kompatibelt
DirectX 	 	DirectX 8.0a eller højere
	
==================================================================
Harddiskplads
==================================================================

Udover pladsen til det installerede spil, kræver Windows yderligere
ledig harddiskplads til styresystemet (virtuel hukommelse). 
Mængden af ledig harddiskplads varierer fra 100 MB til 250 MB. Hvis 
du har mindre end 250 MB ledig harddiskplads, kan du opleve at få 
følgende fejlmeddelelse:

	"Ran out of virtual memory" (Løb tør for virtuel hukommelse)

Hvis du modtager denne besked, skal du skabe noget ekstra harddiskplads.

==================================================================
Fejlfinding
==================================================================

DirectX:

DirectX 8.0a leveres på Harry Potter og Hemmelighedernes Kammer cd'en.

Du kan hente og installere den nyeste version af DirectX på :

http://www.microsoft.com/directx/homeuser/downloads/default.asp

Hvis ikke du har adgang til et DirectX kompatibelt skærmkort, vil du  
skulle køre spillet via muligheden 3d Setup i menuen Starte og vælge `software'.

Skærmkort drivere:

Nogle skærmkort drivere understøtter ikke Direct3D korrekt. Nogle af de
problemer, der kan opstå med disse drivere er bl. a.:

	- Systemstop ved opstart
	- Systemstop ved ændring af skærmopløsning
	- Ødelagte grafikoverflader
	- Uventede, lyse glimt på skærmen
	- Usædvanlig langsom ydelse

Løsningen er at gå ind på skærmkortproducentens website og hente 
nogle opdaterede drivere til dit kort. Det anbefales på det kraftigste
at du, hvis du får muligheden, henter og installerer Microsoft-godkendte 
(WHQL) drivere.

Skærmkort, der anvender en 3DFX chip (af mærket Voodoo etc.) understøtter
ikke længere DirectX libraries 8 og derover. Da Harry Potter og 
Hemmelighedernes Kammer kræver DirectX8.0a eller højere, understøttes 
disse skærmkort ikke længere. 

==================================================================
Understøttede chipsæt
==================================================================

Følgende grafikkort chipsæt understøttes af Harry Potter og Hemmelighedernes Kammer(tm) :

ATI Rage 128
ATI Radeon series
nVidia RIVA TNT
nVidia RIVA TNT2 (Ultra) 
nVidia GeForce series
Matrox G400
Matrox G450
Matrox G550
Matrox Parhelia
Power VR Kyro I & II 
SiS 315

Hvis der opstår problemer med dit skærmkort sammen med Harry Potter 
og Hemmelighedernes Kammer, kan du prøve at opdatere din skærmkort 
driver ved at hente den nyeste driver hos kortproducenten.

==================================================================
Forbedring af spillets ydelse
==================================================================

Du kan på nogle maskiner med fordel eksperimentere med dine 
billede/lyd indstillinger:

	- Prøv at nedsætte overfladedetaljerne i menuen 'Options'. 
	  Dette finder specielt anvendelse med computere med  
 	  mindre end 128 MB RAM.

	- Hvis din skærmopløsning er højere end 640x480 og spillet 
	  virker langsomt og hakkende, så prøv at nedsætte den til 
	  640x480 i menuen 'Indstillinger'.

	- Hvis din farvedybde er 32 bit, kan du prøve at nedsætte 
	  denne til 16 bit i din skærmmenu.


==================================================================
Andre problemer
==================================================================
Tildeling af taster:

Hvis du tildeler en ny funktion til KORT tasten, skal du bruge ESC tasten til at lukke kortet.

For at gendanne standard tastetildelingen, skal du slette GAME.INI filen i mappen 
My Documents\Harry Potter II i Windows 2K / XP, i Windows 95/98 & ME er denne fil placeret i 
system mappen i Harry Potter II mappen. Dette vil nustille tastetildelingen.

Der findes nogle tastekombinationer, der kan tildeles i både Quidditch og under normalt spil. Hvis du ændrer
disse, vil spillet fungere fint, men det kan godt virke lidt forvirrende. For at nustille tastetildelingen skal du 
slette GAME.INI filen som beskrevet ovenfor.

Installation af et nyt skærmkort på computeren:

Hvis du installerer et nyt skærmkort på din computer, skal du 
slette GAME.INI filen i mappen My Documents\Harry Potter II i Windows 2K / XP, i Windows 95/98 & ME er
denne fil placeret i system mappen i Harry Potter II mappen. På denne måde kan spillet finde dit nye skærmkort.

Tastaturindstillinger:

Vi kan ikke anbefale at holde det nummeriske tastaturs insert tast
nede sammen med shift. Det vil betyde at der tages en række 
skærmdumps. 

CTRL+ALT+DEL

Vi anbefaler ikke på noget tidspunkt at taste CTRL+ALT+DEL mens 
spillet kører. Dette kan få spillet til at blive ustabilt og gøre
det uspilleligt.

Vær opmærksom på at du ikke kan bruge funktionen til at skifte mellem 
de åbne vinduer Harry Potter og Hemmelighedernes Kammer, da denne
funktion er blevet deaktiveret.

Billede:

Savage 4 chipsæt brugere kan opleve mindre problemer med lyglimt under spillet.

Savage 2000 chipsættet har ikke nogen officielle WIndows XP drivere og virker derfor kun på WIn 9X systemer.

SIS 315 chipsæt brugere kan opleve lange indlæsningstider.

Lyd:

Skyderne til justering af musik/lyd er placeret i 'Lyd' afsnittet i 
menuen 'Indstillinger'.  Med skyderne kan du justere de forskellige
lydniveauer i spillet.

Bemærk: ALS4000 lydkort brugere kan opleve at nogle stemmelyde mangler nogle steder i spillet.

Funktioner:

Harry Potter og Hemmelighedernes Kammer understøtter Microsoft Windows-kompatible tastaturer, mus og DirectX kompatible spilleenheder.

Nogle PC tastaturer kan ikke genkende visse kombinationer med 3 eller
flere taster trykket ned på samme tid.

Dette kan løses ved at redefinere funktionstasterne via menuen
'Indstillinger'.  Beslutter du dig for at ændre funktioner til noget andet
end standardkonfigurationen, vil nogle af beskederne under træningen
henvise til de originale standardtaster og ikke til de nye indstillinger.

Windows XP:

Windows XP har en funktion, der kaldes Fast User Switching (Hurtig skift af bruger); der gør det muligt for flere brugere, der deler den samme computer at have individuelle profiler og skifte mellem de aktuelle arbejdsrum uden at logge af. Harry Potter og Hemmelighedernes Kammer understøtter ikke denne funktion fuldt ud, og er som sådan blevet deaktiveret mens spillet kører.


==================================================================
Brugbare websites
==================================================================

http://www.eagames.com
Besøg Electronic Arts og se vores andre produkter.

http://techsupport.ea.com
En række anvendelig Electronic Arts support information.

http://windowsupdate.microsoft.com
Hold din Windows installation opdateret.


==================================================================
Bekendtgørelse
==================================================================

© 2002 Electronic Arts Inc.  Alle rettigheder forbeholdes.

HARRY POTTER, characters, names and related indicia are trademarks of and © Warner Bros.  
Harry Potter Publishing Rights © JKR.
Anglia is a trademark owned and licensed by Ford Motor Company      
(s02)


Alle øvrige varemærker er deres respektive ejeres ejendom.
