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







