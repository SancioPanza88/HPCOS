==================================================================
Harry Potter ja salaisuuksien kammio(tm) versio 1.0
LueMinut-tiedosto
15. marraskuuta 2002
==================================================================

==================================================================
järjestelmävaatimukset
==================================================================

vähimmäiskokoonpano:

Käyttöjärjestelmä	Windows(r) 95/98/2000/ME/XP (ei Windows NT 3.x, 4.0 -tukea)
Prosessori		300 MHz Intel Pentium II -prosessori tai vastaava
Muisti			64 Mt RAM (Windows 2000:n & XP:n kanssa 128Mt)
Näytönohjain 		4 Mt (ohjelmistopohjainen renderöinti), 8Mt (laitteistopohjainen renderöinti) DirectX 8.0a:n tai uudemman version kanssa yhteensopiva näytönohjain
Kiintolevytila		600 Mt vapaata kiintolevytilaa (Windowsin heittovaihtotiedosto vaatii vielä lisätilaa)
CD ROM -nopeus 		4-nopeuksinen
Äänikortti 	 	DirectX 8.0a:n tai uudemman version kanssa yhteensopiva
DirectX 	 	DirectX 8.0a tai uudempi versio
	


Suosituskokoonpano:

Käyttöjärjestelmä	Windows(r) 95/98/2000/ME/XP (ei Windows NT 3.x, 4.0 -tukea)
Prosessori		500 MHz tai nopeampi Intel Pentium III tai vastaava
Muisti			128 Mt RAM (Windows 2000:n & XP:n kanssa 256Mt)
Näytönohjain 		16Mt Direct3D:n, DirectX 8.0a:n tai uudemman version kanssa yhteensopiva näytönohjain
Kiintolevytila		600 Mt vapaata kiintolevytilaa (Windowsin heittovaihtotiedosto vaatii vielä lisätilaa)
CD ROM -nopeus 		8-nopeuksinen
Äänikortti 	 	DirectX 8.0a:n tai uudemman version kanssa yhteensopiva
DirectX 	 	DirectX 8.0a tai uudempi versio

	
==================================================================
Kiintolevytila
==================================================================

Asennetun pelin lisäksi Windows tarvitsee vapaata kiintolevytilaa 
käyttöjärjestelmälle (näennäismuisti). Tilan tarve vaihtelee 100 
Mt:n ja 250 Mt:n välillä. Jos sinulla on alle 250 Mt vapaata tilaa, 
voit saada seuraavanlaisen virheilmoituksen: 

	"Näennäismuisti lopussa"

Jos saat tämän ilmoituksen, vapauta lisää tilaa kiintolevyltäsi. 

==================================================================
Ongelmanratkaisu
==================================================================

DirectX:

DirectX 8.0a tulee mukana Harry Potter ja salaisuuksien kammio -pelilevyllä. 

Voit imuroida ja asentaa viimeisimmän DirectX:n version osoitteesta:

http://www.microsoft.com/directx/homeuser/downloads/default.asp

Jos käytössäsi ei ole DirectX-yhteensopivaa näytönohjainta, sinun on 
valittava pelin käynnistysvalikon 3D-asennuksesta ohjelmistopohjainen renderöinti.

Näytönohjaimen ajurit:

jotkut näytönohjaimen ajurit eivät tue Direct3D:tä kunnolla. Tällaiset ajurit 
voivat aiheuttaa seuraavia ongelmia: 

	- Peli kaatuu käynnistettäessä
	- Peli kaatuu vaihdettaessa näytön resoluutiota
	- Tekstuurit ovat virheellisiä
	- Kirkkaita välähdyksiä ruudulla
	- Poikkeuksellista hitautta.

Tällöin on syytä käydä näytönohjaimen valmistajan www-sivuilla hakemassa korttiin 
päivitetyt ajurit. Mikäli mahdollista, suosittelemme että imuroit ja asennat 
Microsoftin hyväksymät (WHQL) ajurit.

3DFX-piiriä käyttävät näytönohjaimet (esim. Voodoo) eivät tue DirectX 8:aa ja 
sitä uudempia versioita. Koska Harry Potter ja salaisuuksien kammio vaatii 
toimiakseen DirectX8.0a:n tai sitä uudemman version, nämä näytönohjaimet eivät enää toimi pelin kanssa. 

==================================================================
Tuetut piirisarjat
==================================================================

Harry Potter ja salaisuuksien kammio(tm) tukee seuraavien näytönohjainten piirisarjoja:

ATI Rage 128
ATI Radeon -sarja
nVidia RIVA TNT
nVidia RIVA TNT2 (Ultra) 
nVidia GeForce -sarja
Matrox G400
Matrox G450
Matrox G550
Matrox Parhelia
Power VR Kyro I & II 
SiS 315

Jos Harry Potter ja salaisuuksien kammio -pelissä ilmenee ongelmia näytönohjaimen kanssa, 
suosittelemme että lataat itsellesi viimeisimmät saatavilla olevat ajurit näytönohjaimen valmistajalta. 

==================================================================
Pelin suorituskyvyn parantaminen
==================================================================

Joillakin laitteistoilla voi kuvan ja äänen asetusten 
muuttamisesta olla apua: 

	- Kokeile madaltaa tekstuuritarkkuutta 'Asetukset'-valikosta. 
	Tästä on hyötyä erityisesti, jos koneessa on alle 128 Mt muistia. 
	  

	- Jos näytön resoluutio on tarkempi kuin 640x480 ja peli tuntuu 
	hitaalta tai nykivältä, laske resoluutio 640x480:een 'Asetukset'-valikosta.

	- Jos värisyvyys on 32-bittinen, muuta se 16-bittiseksi 
	näyttövalikosta.  


==================================================================
Muita asioita
==================================================================
Näppäimien uudelleen määrittely:

Jos määrität KARTTA-näppäimen uudelleen, kartalta pääsee pois vain ESC-näppäimellä. 

Jos haluat palauttaa näppäinten oletusmääritykset, sinun on poistettava Game.ini-tiedosto 
Harry Potter II -kansiosta, joka sijaitsee Omat tiedostot -kansiossa (Windows 2000/XP).
Jos käyttöjärjestelmäsi Windows 95,98tai ME, kyseinen tiedosto löytyy 
Harry Potter II -kansiosta, joka sijaitse järjestemäkansiossa. Tiedoston poistaminen 
palauttaa kaikki näppäinten oletusmääritykset.

Tietyt näppäinyhdistelmät voidaan määrittää sekä huispausta että tavallista peliä varten.  
Kyseisten näppäinyhdistelmien uudelleenkartoittaminen ei vaikuta pelin toimivuuteen, mutta 
saattaa aiheuttaa sekaannusta pelin aikana. Jos haluat palauttaa oletuskartoitukset, poista 
Game.ini-tiedosto edellä ilmoitettujen ohjeiden mukaisesti.


Uuden näytönohjaimen asentaminen tietokoneeseen:

Jos asennat uuden näytönohjaimen koneellesi, sinun on poistettava Game. 
INI-tiedosto, joka löytyy Windows 2000/XP:ssä Omat tiedostot\Harry Potter II -hakemistosta. Windows 95/98:ssa ja ME:ssä tämä 
tiedosto löytyy Harry Potter II -asennushakemistosta. 
Kun olet poistanut tämän tiedoston, peli havaitsee uuden näytönohjaimen.  

Näppäimistöasetukset:

Emme suosittele yhdistämään Insert- ja shift-näppäintä. Tämä yhdistelmä ottaa 
pelistä kuvia.   

CTRL+ALT+DEL

Emme suosittele hyppäämään pelistä pois CTRL+ALT+DEL -yhdistelmällä. 
Tämä voi tehdä pelistä epävakaan ja pelikelvottoman.  

Huomaa, että tehtävän vaihto ei toimi Harry Potter ja salaisuuksien 
kammio -pelin kanssa. 

Kuva:

Savage 4 -piirisarjan käyttäjillä voi ilmetä pieniä ongelmia pelin 
valotehosteiden kanssa. 

Savage 2000 -piirisarjalla ei ole virallisia Windows XP -ajureita, minkä 
johdosta se toimii vain Win 9X -järjestelmissä.

Latausajat saattavat pidentyä käytettäessä SIS 315 -piirisarjoja. 

Ääni:

Musiikin/äänten voimakkuussäätimet löytyvät 'Asetukset'-valikon 'Äänet'-kohdasta. 
Liukusäädinten avulla voit muuttaa pelin eri äänialueiden voimakkuuden mieleiseksesi. 

Huom: Jotkut pelin puheäänet saattavat kadota käytettäessä ALS4000-äänikorttia.  

Ohjaimet:

Harry Potter ja salaisuuksien kammio tukee Microsoft Windows -yhteensopivaa 
näppäimistöä, hiirtä ja DirectX-yhteensopivia peliohjaimia. 

Jotkut PC:n näppäimistöt eivät tunne tiettyjä kolmen tai useamman näppäimen 
yhdistelmiä. 

Voit ratkaista tämän ongelman määrittelemällä ohjauskomennot uudestaan 
'Asetukset'-valikosta. Jos muutat näppäimet alkuperäisistä asetuksista, 
huomaa että pelin opetustekstit viittaavat kuitenkin alkuperäisiin näppäimiin. 

Windows XP:

Windows XP:ssä on ominaisuus nimeltä 'Nopea käyttäjän vaihto', minkä avulla 
samaa konetta käyttävät henkilöt voivat pitää omat profiilinsa ja vaihtaa 
työtilojaan kirjautumatta ulos. Harry Potter ja salaisuuksien kammio ei tue 
tätä ominaisuutta kunnolla, minkä vuoksi se on poissa käytöstä pelin pyöriessä. 


==================================================================
Hyödyllisiä www-sivuja
==================================================================

http://www.eagames.com
Käy Electronic Artsin kotisivuilla ja tutustu muihin tuotteisiimme.

http://techsupport.ea.com
Paljon hyödyllistä Electronic Artsin tuotetukitietoa. 

http://windowsupdate.microsoft.com
Pidä Windows-asennuksesi päivän tasalla.


==================================================================
Ilmoitukset
==================================================================

© 2002 Electronic Arts Inc.  Kaikki oikeudet pidätetään.

HARRY POTTER, characters, names and related indicia are trademarks of and © Warner Bros.  
Harry Potter Publishing Rights © JKR.
Anglia is a trademark owned and licensed by Ford Motor Company      
(s02)

Kaikkien muiden tavaramerkkien oikeudet ovat niiden omistajien hallussa. 