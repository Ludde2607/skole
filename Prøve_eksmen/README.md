Prøve eksamen uke 50

Det første jeg gjorde på mandag var å sjekke om alt så bra ut på maskinen.
Serverens IP var fortsatt 192.168.1.10 /24

<img width="899" height="307" alt="1 ipadresse" src="https://github.com/user-attachments/assets/f1822a77-29aa-44e9-87d3-338c4fcd44c5" />


Client PC-en fant serveren og domenet med nslookup

<img width="293" height="215" alt="1 dns funker" src="https://github.com/user-attachments/assets/757b9ea4-193b-4036-a733-35194d441483" />

Tilgang til domene brukerene og GPO-er var fortsakk aktive og delte mapper fungerte fortsatt og var kun tilgjengelige på tildelte brukere. Så alt var som det skulle være.
Så planla jeg hvordan databasen min skulle være. Det gjorde jeg ved å lage et ER diagram på dbdiagram.io De så slikt ut.

<img width="743" height="712" alt="Prøveeksamen uke 50 (1)" src="https://github.com/user-attachments/assets/965c2d04-6436-434b-a686-662a2efe2368" />

Neste oppgave var å sette opp web server på serveren. Det gjorde jeg ved å bruke "Add Roles and Features Wizard" på Server manager programmet på serveren. IIS ble da instalert.

Så lagde jeg et enkelt HTML dokument i notisblokk med bare en h1. Den ga jeg navnet "index.html". Filen plaserte jeg i «C:\inetpub\wwwroot» på serveren. Når jeg da åpnet nettleseren og skrev inn "swix.local" kom jeg til den html siden jeg lagde. Det funket også ved å bruke 192.168.1.10 og localhost

<img width="287" height="146" alt="3 min nettside" src="https://github.com/user-attachments/assets/1c59cf81-6231-409f-b44b-94e62337488f" />


Jeg kom også inn på nettsiden på Klient PC-en, både med IP og swix.local

<img width="350" height="172" alt="3 nettsiden via dns" src="https://github.com/user-attachments/assets/6e1bdbb5-859d-4958-9a86-84cd2b902ded" />

Så var det SQL. Det første jeg gjorde var å laste ned "Microsoft SQL server 2025" og "SQL Server Managment Studio 22" på serveren. Når ned lastningen var ferdig åpnet jeg SSMS og koblet meg til SQL serveren.

<img width="500" height="485" alt="4 sql innlogging" src="https://github.com/user-attachments/assets/d885358d-2619-440f-9d96-3a9d33ec42bc" />

Jeg ville at databasen skulle hete Swix.DB så jeg ga den det navnet. Via dbdiagram.io kunne jeg eksportere det til SQL serveren å få det oppsettet med de tabellene.

<img width="204" height="364" alt="4 swixdb" src="https://github.com/user-attachments/assets/14f7777f-5e4c-4720-83f5-57c0a9cb908f" />

Tabellene hadde ikke noen verdier lagret i seg så jeg tenker det er på tide å fylle de inn med litt informasjon. Det første jeg gjorde var å fylle inn Avdeling tabellen, der lagde jeg Administrasjon og Support. Her la jeg merke til at jeg ikke hadde auto increment på ID verdien så jeg måtte inkludere det når jeg "INSERT INTO" tabelene. Jeg burde sikkert ha brukt tid på å finne ut hvordan jeg endrer tabelene til å ha det, men jeg nærmet meg fag samtalen så jeg prioriterte å få inn noen verdier inn i tabelene så jeg hadde mer å vise fram. Jeg hadde aldri importert noe fra dbdiagram.io før så jeg viste ikke hvordan mitt ER diagram ville bli overført og hva de forskjellige verdiene jeg hadde satt der faktisk endret når det kom inn i SQL serveren.
Så lagde jeg de ansatte, det så slikt ut:

<img width="378" height="116" alt="4 insertinto ansatt" src="https://github.com/user-attachments/assets/9788d41c-7087-44ba-b9c3-30135f100871" />

Så lagde jeg kunder og saker

<img width="368" height="126" alt="4 kunder" src="https://github.com/user-attachments/assets/4461bbee-331f-496e-9fa4-092db935a0e6" />

<img width="898" height="223" alt="4 saker" src="https://github.com/user-attachments/assets/fe87b086-603a-4bd1-9a0a-cba8f29fbe20" />

For "Status" brukte jeg "enum" og sa at den kun kunne være "active", "inactive" eller "pending". Jeg hadde aldri brukt det før så jeg ville teste det. Det funket ikke helt som jeg trodde så når jeg sjekket tabellen etter jeg hadde laget de første 6 sakene så jeg det sto "NULL" under status, Så jeg lagde en til sak hvor jeg inkluderte status. opprettelsesdato ga meg også noen verdier som for meg var uforståelige. Jeg brukte litt tid for å prøve og endre/sette inn forskjellige verdier, men for å få det som jeg ønsket måtte jeg endre hele tabellen. Noe jeg ikke prioriterte siden jeg følte jeg lå litt bakpå og det var noe jeg kunne vise/snakke om underfagsamtalen.

Så tenkte jeg å prøve noen spørringer som var mer enn "SELECT * FROM (tabellnavn)". Det jeg tenkte var å lage en spørring som benyttet seg av JOIN og WHERE. Så med litt forskjellige forsøk og google søk kom jeg fram til denne:

<img width="356" height="181" alt="4 sjekke sakene til torstein" src="https://github.com/user-attachments/assets/bc761e80-cf5e-45dc-8e2a-1e9b93ab55ea" />

Den viste kun den ene saken "Torstein Olsen" hadde. 

Så tenkte jeg å endre de saken som hadde status "NULL" til å bli active. Det gjorde jeg med UPDATE og det så sånn ut.

<img width="213" height="139" alt="4 update status" src="https://github.com/user-attachments/assets/40a23363-cece-4d8a-8f34-4b191bdb83db" />

Det finnes sikkert en bedre måte å ta flere samtidig, men det var ikke så mange saker og det funket for nå. Da så tabellen slik ut:

<img width="891" height="168" alt="4 update resultat" src="https://github.com/user-attachments/assets/2946f59a-96d3-4b59-aa58-a579794506be" />

Det neste i oppgaven var å koble klient PC-en til SQL serveren og kunne starte å bruke den til å endre/fylle inn informasjon i databasen. Det første jeg gjorde var å laste ned SSMS 22 på kilient PC-en og mens det lastet ned satte jeg opp SQL serveren så det var murlig.
Det første jeg gjorde var å gå inn i "SQL Server Configuration Manager" på serveren og slo på "TCP/IP" under "Protocols for SQLEXPRESS" og gikk inn på "egenskaper" og "IP Addresses" og satte "IPAll" TCP Port til 1433. Og deretter restartet SQL serveren.
Så gikk jeg inn i brannmuren på server maskinen og lagde en "Inbound Rule" som åpner Port 1433.
Så Testet jeg porten fra klient:

<img width="490" height="140" alt="image" src="https://github.com/user-attachments/assets/d523c488-50ad-44ff-8513-da682aa318fe" />

"TCPTestSucceeded: true" så alt skal være bra
Så prøvde jeg å koble meg til med LUDVIGSERVER\SQLEXPRESS som navn men får error: 26

<img width="441" height="115" alt="Skjermbilde 2026-12-11 114411" src="https://github.com/user-attachments/assets/6e7d867c-e429-47f8-92ee-5638463cc031" />

Så lagde jeg en "New Login" med Login name "SWIX\martin.hav" og ga brukeren rettigheter for å sjekke om det var det jeg manglet. Jeg kom meg fortsatt ikke inn, og etter flere timer med feil søk følte jeg meg ferdig så jeg ga meg. Så kan jeg spørre om hjelp på mandag

Syntes oppgaven var lang denne uken og det at det var en samtale midt i prosjektet gjorde at det var dårlig flyt i arbeidet. Neste gang tenker jeg å bruke mer tid på å lage et bedre ER-diagram. ER diagram er absolutt noe jeg kan bli bedre på, kanskje prøve å bruke noe annet en dbdiagram.io. 




