Prosjekt uke 49

I dette prosjektet skal vi sette opp vår egen server helt fra starten. Serveren skal ha DNS, active directory og lagring for filer via en eller flere delte mapper
Det vi har av utstyr er:
En lab PC (LudvigServer)
Skole PC-en (Ludvig-pc/klient-pc)
Vår egen ruter (192.168.1.1 /24)
En minnepinne med Windows server 2025

Jeg tenker det skal se litt sånn ut:
<img width="410" height="414" alt="Untitled Diagram-Page-1 drawio" src="https://github.com/user-attachments/assets/4b28b1db-1a36-4fe2-84a1-0f78cecaf7b0" />


Det første vi gjorde var å installere serveren. Det gjorde vi ved å sette minnepinnen med Windows server inn i en USB inngang på lab PC-en og trykke f12 ved oppstart. Her møtte jeg på et problem, PC-en så ikke minnepinnen i oppstartsmenyen. Etter å ha prøvd flere minnepinner, flere av inngangene, inkludert den musen var tidligere tilkoblet til og etter å prøvd å koble fra og til strøm funket det fortsatt ikke. Så jeg byttet maskin og da funket det med en gang.
Når serveren er innstallert vill du få et spørsmål om du vill laste det ned på nytt da tar du ut minnepinnen og trykker nei.
Når du er helt ferdig med installasjonen og er inne på serveren er det noen viktige ting du må gjøre først.
Endre navn på serveren til det du ønsker, jeg satte "LudvigServer".
Konfigurere netverksinstillingene til det du skal bruke. for meg var det:
IPv4: 192.168.1.10
Mask: 255.255.255.0
Default gateway: 192.168.1.1
DNS: 192.168.1.10
Alt DNS: 8.8.8.8
At klokken på maskinen var riktig.
Jeg endret også språket og tastaturet på maskinen til Norsk.

Da alt dette var konfigurert brukte jeg "Add Roles and Features Wizard" til å installere AD DS og DNS. Her ga jeg domenet mitt navnet swix.local.

Etter installasjonen var ferdig trengte maskinen en omstart. Da det var ferdig tokk jeg en liten "helsesjekk"
Først sjekket jeg IP og lignende med en "ipconfig /all" i windows powershell.

<img width="856" height="523" alt="ip-bilde" src="https://github.com/user-attachments/assets/85b3a8f5-de6a-4ad4-8340-71cd5a5816cb" />

Alt så bra ut der. Så Sjekket jeg videre på DNS og domenet men disse komandoene:

<img width="502" height="451" alt="Førstehelsesjekk33" src="https://github.com/user-attachments/assets/ba0cb64c-dbff-458d-909d-eedfccf4abfc" />

Kjørte også "nslookup -type=SRC _idap._tcp.dc._msdcs.swix.local" og "dcdiag".
Det så også bra ut.

Så undersøkte jeg domenet mer nøye med powershell:

<img width="894" height="506" alt="get-addomain" src="https://github.com/user-attachments/assets/6de96803-b71a-42e0-829f-5cddc75124f4" />

<img width="1012" height="312" alt="get-adforest" src="https://github.com/user-attachments/assets/69d77a9e-6829-4034-b230-693cb1222a6b" />

<img width="512" height="103" alt="(get-addomain)" src="https://github.com/user-attachments/assets/ae78fa6b-5e91-4ce9-93e4-13bea0ede16b" />

Nå som jeg ser at domenet er oppe og funker er det på tide å melde klient PC-en inn i domenet. Det gjorde jeg på klient PC-en ved å gå inn i innstillinger > system > om > domene eller arbeidsgruppe.

<img width="236" height="290" alt="image" src="https://github.com/user-attachments/assets/07a4d950-d607-4fef-8778-394e54119aa5" />

Så sjekket jeg at klient PC-en "Ludvig-pc" var en del av domenet ved å kjøre dette på serveren:

<img width="779" height="281" alt="get-adcomputer" src="https://github.com/user-attachments/assets/79a33606-77fc-4e05-b904-fc1e544ccba8" />

Bygg Katalogen
Først lagde jeg en Organisational Unit med navnet "Prosjektuke49" som er "bedriften" jeg jobber med denne uken. I den lagde jeg under OU-er med navnene Brukere, Datamaskiner og Grupper. Under Brukere lagde jeg igjen to OU-er med navnene Administrasjon og Support som jeg tenker å ha brukerene som er i bedriften.
I Datamaskiner plasserte jeg Ludvig-pc. Dersom jeg skulle koble flere maskiner til serveren ville jeg plassert de der. Under Grupper tenker jeg å ha de forskjellige gruppene som brukerne og grupper kan være medlem av så jeg følger AGDLP prinsippet. Det går ut på at du ikke gir rettigheter til vær bruker, men heller gir rettigheter til grupper som du kan melde brukere eller andre grupper inn i, så det er lettere å gi riktig rettigheter til vær bruker.

Jeg lagde to brukere i Administrasjon og to i Support
Jeg lagde to grupper i Grupper med navnene GG-Administrasjon og GG-support og meldte de riktige brukerene inn i vær.

<img width="883" height="428" alt="riktig gruppe" src="https://github.com/user-attachments/assets/a280fbe7-9996-4dde-bc6e-48554ad17447" />

Så kontrollerte jeg det i powershell

<img width="990" height="336" alt="gg-support" src="https://github.com/user-attachments/assets/ad3bc007-2e6e-468d-964e-696d4fde7848" />

Nå lagde jeg to nye grupper med navnene DL-Felles-Administrasjon-RW og DL-Felles-Support-RW og meldte riktig GG-gruppe inn i tilsvarende DL-gruppe.
Så lagde jeg en delt mappe og ga tilgang til DL-Felles-Administrasjon-RW og sjekket først om en av Administrasjons brukerene har tilgang fra klient PC-en. Det hadde den. Så Sjekket jeg en Support bruker, den hadde ikke tilgang.

Det er fordi DL-Felles-Administrasjon-RW har tilgang til mappen, GG-Administrasjon er medlem av den gruppen så får da også tilgang og brukeren jeg testet på (Martin Hav) er igjen medlem av GG-Administrasjon og får da rettigheter til mappen fra den.

GPO
Jeg lagde to GPO-er en for Administrasjonen med navnet AdministrasjonGPO og en for Support med navnet SupportGPO og plasserte og linket de til den relevante OU-en.

<img width="299" height="212" alt="GPOer2" src="https://github.com/user-attachments/assets/94973e2a-d01c-4408-9aa0-89b854fbc6d4" />

I AdministrasjonsGPO endret jeg slik at "Change password" knappen var borte fra "Ctr+Alt+Del" og at de ikke kunne bruke "Graphing Calculator". 
For å kontrollere at det var aktivt på Administrasjons brukeren:
1. Logget jeg på Martin Hav.
2. Åpnet Powershell
3. Kjørte "gpupdate /force"
4. Kjørte "gpresult /r"
Da så jeg dette:

<img width="626" height="187" alt="martinhavgpofull" src="https://github.com/user-attachments/assets/f2df2c06-439a-4173-9183-d8d159787b26" />

Så jeg ser at AdministrasjonGPO er aktiv på brukeren.
Der etter sjekket jeg om det jeg hadde endret virket og når jeg trykket "Crt+Alt+Del" var ikke "change password/endre passord" der. I ettertid så jeg at den var ikke der på de andre brukerene heller og kan ikke huske at den har vært på Ludvig-pc noen gang. Så det viste egenlig ingen ting.
Brukeren hadde heller ikke murlighet til å bruke "Graphing Calculator" eller "Grafisk fremstilling" som det blir på norsk.

<img width="177" height="202" alt="kalkulatornowork" src="https://github.com/user-attachments/assets/e5476075-2b03-415f-a87e-03defe3c01dc" />

Kontrollerte det også på min private bruker og en support bruker og de hadde mulighet til å bruke den. Så endringene mine i GPO-en fungerte.

Sikkerhet

Sikkerhet er viktig så jeg gikk også inn i "Default Domain Policy". Brukeren som jeg bruker på serveren Admin hadde ikke tilgang til å endre den. Så jeg måtte gi den brukeren tilgang til det. Så jeg meldte den inn i "Domain admin" gruppen og da fikk den tilgang til å endre den.
For sikkerhet gikk jeg inn å så på "Sikkerhetsinnstillinger" og "KontoPolocyer".
Under "Passordpolicy" var noen ting jeg hadde murlighet til å endre på. Jeg gikk inn på alle å leste forklaringen så jeg forsto hva de gjorde. Jeg endret også "Maksimal passordalder" fra 42 til 420 dager og "minimal passordlenge" fra 7 til 10 tegn.
Under "Policy for låsing av konto" Kunne jeg blandt annet bestemme hvor mange forsøk brukeren hadde før den ble låst og etter hvor mange minutter "feil passord" telleren ventet før den glemte at brukeren hadde skrevet feil passord.

Event Viewer er også fin å sjekke. Jeg har aldri brukt det før nå så kan ikke noe om det så jeg prøvde å logge på en bruker og bevist skrive passordet feil et par ganger før jeg skrev passordet riktig og logget inn. For å se hva jeg kunne se i Event Viewer. Jeg klarte ikke å finne noe sted at brukeren hadde skrevet passordet feil eller lignende, men jeg fant at brukeren hadde logget inn.

<img width="366" height="110" alt="eventpålogging" src="https://github.com/user-attachments/assets/340361fb-74fc-483f-acb7-9c76d9e17a92" />

I oppgaven fikk vi en liste med noen ting vi kunne kontrollere. Det første jeg sjekket var medlemskap i privilegerte grupper. Jeg gikk gjennom alle gruppene som var i domenet og fant ingenting jeg ville endre.
Jeg så også gjennom alle brukerene i domenet, jeg hadde en test bruker som jeg brukte for noen bilder og tester som jeg ikke trengte lenger så den fjernet jeg.
Fordi serveren var så ny var det minimalt med ting som jeg ikke trengte lenger/ var ferdig med.
Jeg gikk inn i Windows Firewall på serveren. Trenger å øve mer på det så tittet litt men gjorde ingen endringer.

Kontrollert feil
 Jeg klarte å "snubble" og når jeg forsøkte å besøke vg.no fikk jeg denne meldingen:
 
 <img width="732" height="432" alt="dnsikkefunke1" src="https://github.com/user-attachments/assets/2831b78d-1e2a-404b-bb5d-ebc3f3dff33d" />
 
 Fordi det sto noe om DNS åpnet jeg CMD og kjørte en "ipconfig /all" og så dette:
 
 <img width="647" height="260" alt="dnsikkefunke2" src="https://github.com/user-attachments/assets/e8c05b92-2316-40d7-b4ea-d3125dbc3204" />
 
Der ser jeg at DNS Serveren var satt til 192.168.1.100 og det er ikke riktig. Så jeg gikk inn i nettverksinnstillingene på PC-en og endret den tilbake til 192.168.1.10.

<img width="357" height="383" alt="dnsikkefunke3" src="https://github.com/user-attachments/assets/cb5a6402-ed73-4905-bae2-039bc80eed02" />

Og da fungerte DNS-en og jeg kom meg inn på vg.no.

Kontrollert restart og helsesjekk
Serveren fungerte fint, DNSen var bra, jeg kom meg inn på brukere, de delte mappene fungerte og GPO-ene var aktive.
Så restartet jeg serveren.
Når serveren kom på igjen kontrolerte jeg først IPv4 addressen og den var fortsatt 192.168.1.10 /24, med default gateway til 192.168.1.1 .
DNS serveren er fortsatt linket til 192.168.1.10 og på Server manager dashboardet lyser DNS grønn og jeg har tilgang til forskjellige nettsider.
Jeg kontrollerte Active Directory ved å bruke "nslookup swix.local», «nslookup LudvigServer» og «Get-ADComputer Ludvig-PC» i powershell og alt kom opp slikt det skulle likt som i de tidligere bildene.
Så gikk jeg på klient PC-en Ludvig-pc gjorde det samme i powershell og de samme verdiene kom opp. Og for å sjekke at DNS-en fungerte prøvde jeg å gå inn på en nettside og det fungerte også.

For å sjekke at GPO-er fortsatt fungerte logget jeg på en bruker jeg lagde før restarten, men som jeg enda ikke hadde brukt på klient PC-en og med en "gpupdate /force" og "gpresult /r" så jeg at GPO-en var aktiv på brukeren. Jeg sjekket også om brukeren hadde tilgang til en av de delte mappene og det hadde den.
Så alt fungerte som det skulle

Under prosjektet møtte jeg ikke på så mange problemer og det gikk egentlig veldig bra. Og de få problemene jeg kom over løste jeg enkelt.







