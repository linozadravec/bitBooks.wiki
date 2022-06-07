Ova stranica sadržava svu tehničku dokumentacija koja je korištena u ovome projektu.
# Specifikacije zahtjeva i dizajna programskog proizvoda
# 1. Uvod 
[Setnik] <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Specifikacija zahtjeva ovog programskog proizvoda rađena je prema standardu IEEE Std 830-1998. U uvodnome dijelu bit će navedena svrha specifikacija, cilj i motivacija za izradu aplikacije te područje rada koje će biti pokriveno ovom aplikacijom.
## 1.1. Svrha specifikacija
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Svrha navođenja specifikacija zahtjeva služi za pobliže opisivanje cjelokupnog načina rada aplikacije, odnosno detaljno objašnjavanje svake funckionalnosti uz pomoć raznih dijagrama.
## 1.2. Cilj i motivacija
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Motivacija za izradu ove aplikacije bila je u tome što na današnjem tržištu na našem području nema aplikacija ovoga tipa koje su fokusirane na korisnika. Većina aplikacija knjižnica služi zaposlenicima za pregled baze knjiga te olakšava rad zaposlenicima, no naša aplikacija omogućuje i korisnicima pregled dostupnih, ali i trenutno nedostupnih knjiga, posudbu knjiga, rezervaciju knjiga na željeni datum te automatske obavijesti o statusu traženih knjiga ukoliko su one već bile rezervirane. Aplikacija još nudi mogućnost odabira dostave knjiga čije bi obavijesti primali zaposlenici. Osim toga aplikacija ima i mogućnost razgovara korisnika sa zaposlenicima u realnome vremenu preko livechat usluge ukoliko korisnik ima pitanja, a još će postojati razne novosti i obavijesti o knjižnici i knjigama koje će korisnici primati. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Aplikacija se sastoji od dva dijela, gdje je prvi dio sama baza podataka s kojom mogu imati interakciju i korisnici aplikacije i zaposlenici. Svaka knjižnica će za svoju bazu imati postavljenog barem 1 admina koji će upravljati tom bazom, dok će postojati i uloga super admina koji će imati mogućnost upravljanja nad cjelokupnom bazom podataka svih knjižnica. Drugi dio aplikacije odnosi se na klijentsku aplikaciju, odnosno programski proizvod koji će koristiti korisnici i zaposlenici kako bi izvršavali već prije navedene akcije.
## 1.3. Područje rada aplikacije
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Područje rada naše aplikacije jest pružanje jednostavnog korisničkog sučelja zaposlenicima i ostalim korisnicima aplikacije preko kojeg će zaposlenici moći pregledavati knjige, korisnike, statuse knjiga te raditi određene akcije koje su njima dopuštene, dok će ostali korisnici aplikacije moći također pregledavati popise knjiga, posuđivati ih ili rezervirati te će imati opcije pregledavanja ostalog sadržaja koji nudi knjižnica i livechat uslugu.
# 2. Specifikacija zahtjeva programskog proizvoda
[Setnik]
## 2.1. Funkcionalni zahtjevi
* **Prijava korisnika i zaposlenika knjižnice** - Ovaj dio aplikacije služi za prijavljivanje već registriranih korisnika. Kod prijave potrebno je unijeti korisničko ime i lozinku te ukoliko su podaci ispravni prijava je uspješna, a u slučaju da nisu ispisuje se prikladna poruka. Korisnik koji nije prijavljen može samo pregledavati sadržaj knjižnice, odnosno popis knjiga, dok registriran i prijavljen korisnik može raditi rezervacije, posudbe i ostale akcije dodijeljene korisniku.
* **Registracija korisnika** - Dio aplikacije koji služi za registriranje korisnika. Korisnik prilikom ispunjavanja obrasca za registraciju mora unijeti svoje ime, prezime, email adresu, kućnu adresu i lozinku, dok prema tim podacima sustav sam generira korisničko ime te šalje korisniku obavijest na mail u kojoj se nalazi korisničko ime i aktivacijski kod za korisnički račun. Zaposlenici ne vrše registraciju, već ih u sustav dodaje admin.
* **Pregled knjiga** - Funkcionalnost koja omogućuje pregled svih knjiga koje se nalaze u knjižnici. Moguće je filtriranje po autoru, nazivu knjige, žanru, godini ili izdavaču. Prijavljeni korisnici mogu vidjeti i status dostupnosti knjige, dok neprijavljeni korisnici vide samo popis svih knjiga bez njihova statusa.
* **Posudba knjiga** - Dio aplikacije koji prijavljenim korisnicima omogućuje posudbu knjiga. Maksimalan broj posudbi za jednog korisnika iznosi 3 knjige. Ukoliko korisnik u aplikaciji izvrši posudbu knjige, no u roku jednog dana ne dođe po tu knjigu, šalje se automatska obavijest na e-mail korisniku i zaposleniku koja otkazuje posudbu.
* **Rezervacija knjiga** - Funkcionalnost koja omogućuje rezervaciju knjige neovisno o njezinome statusu, bila ona trenutno dostupna, posuđena ili već rezervirana do određenog datuma. Kada knjiga postane dostupna korisnik se obavještava e-mail obaviješću. Također, za ovu funkcionalnost potrebno je da i zaposlenici popis rezervacija za knjigu jer može biti više ljudi na listi čekanja kako ne bi došlo do izdavanja knjige pogrešnoj osobi.
* **Dostava knjiga** - U aplikaciji postoji funkcionalnost koja omogućuje dostavu knjiga. Korisnik kod rezervacije ili posudbe knjige može odabrati opciju dostava knjige te će se knjiga dostaviti na adresu koju je korisnik postavio kod registracije. Zaposlenik svaki dan automatski na početku radnog dana dobiva na e-mail popis dostava za taj dan, zajedno s labelama na kojima su adrese za ispis i lijepljenje na pakete. Također je moguće i ispisati adresu kroz aplikaciju za pojedinu dostavu te mijenjati status dostave, ovisno o tome je li knjiga poslana ili ne.
* **Live chat sa zaposlenikom** - Funkcionalnost koja omogućuje kontaktiranje nekog od zaposlenika u realnome vremenu preko oblačića za razgovor. Ova funkcionalnost dostupna je za vrijeme radnog vremena knjižnice, a korisnik ju može otvoriti preko menija za opcije u bilo kojem dijelu aplikacije.
* **Pregled članova** - Zaposlenik može vidjeti popis svih članova knjižnice, sve njihove posudbe i rezervacije te knjige koje su trenutno posuđene od strane određenog korisnika.
* **Novosti knjižnice** - Stranica na kojoj se prikazuju sve novosti vezane uz knjižnicu koje mogu pregledavati prijavljeni i neprijavljeni korisnici, dok zaposlenici imaju mogućnost uređivanja te stranice.
* **Recenzije** - Svaki član može napraviti recenziju knjižnice, ili ukoliko je imao razgovor s nekim od zaposlenika može im dati ocjenu
* **Početna stranica** - Dio aplikacije koji korisnici vide nakon prijave, ili u slučaju neprijavljenih korisnika dio aplikacije koji se odmah prilikom pokretanja iste prikazuje. Neprijavljeni korisnici na početnoj stranici mogu odabrati samo opciju pregledavanja knjige ili novosti, dok prijavljeni korisnici mogu birati između pregledavanja knjiga, novosti, posudbi, rezervacija ili razgovora s zaposlenikom.
* **Obavijesti članovima i zaposlenicima** - Funkcionalnost koja korisnicima koji trenutno imaju posuđenu neku od knjiga tjedan dana prije roka vraćanja šalje prikladnu obavijest na e-mail. Ukoliko član ne vrati knjigu u određenome roku, zaposlenici dobivaju e-mail obavijest o nepravovremenome vraćanju knjige s podacima o članu i knjizi.
## 2.2. Nefunkcionalni zahtjevi
* **Performanse** -  Performanse aplikacije odnose se na brzinu odziva aplikacije na pojedine radnje korisnika. Pošto se ova aplikacija primarno fokusira na pregladavanju određenih sadržaja, potrebno je da taj sadržaj bude dohvaćen iz baze i prezentiran korisniku u što kraćem vremenu. Nad zahjtevanim sadržajem mogu se provoditi razna filtriranja i sortiranja. Performanse aplikacije testiraju se na način da se provjerava vrijeme za određene radnje korisnika.<br>
* **Pouzdanost** - Pouzdanost aplikacije odnosi se na mogućnost nesmetanog rada aplikacije. Aplikacija bi morala izvršavati sve funkcionalnosti bez ikakvnih grešaka na bilo kojoj razini. Pouzdanost aplikacije testira se detaljnim prolaženjem kroz aplikaciju i isprobavanjem svih mogućih korisničkih radnji.<br>

* **Jednostavnost** - Funkcionalnosti aplikacije moraju biti organizirane u smislenu cjelinu neovisno o njihovome broju čime se postiže jednostavnost aplikacije.<br>

* **Dostupnost** - Dostupnost aplikacije postiže se na način da korisnik u bilo koje vrijeme može izvršavati osnovne radnje aplikacije kao što su pregledavanje, posudba ili rezervacija knjiga. Taj zahjtev usko je povezan s radom baze podataka, jer ukoliko dođe do pada računala poslužitelja, baza podataka postaje nedostupna te i rad same aplikacije već nije ispravan. U tome slučaju potrebno je otkloniti problem u što kraćem roku.<br>

* **Sigurnost** - Sigurnost aplikacije ostvaruje se na način da svaki korisnik ima obvezu postavljanja željene zaporke. Na taj način štite se korisnički pdoaci od neovlaštenih pristupa.<br>

* **Održivost** - Aplikacija uvijek mora biti dostupna za provođenje promjena koje mogu biti zahtijevane od strane zaposlenika ili uzrokovane nekim greškama u aplikaciji.<br> 

* **Skalabilnost** - Aplikacija mora raditi brzo i bez grešaka neovisno o količini podataka koja se obrađuje.<br>
## 2.3. Karakteristike uloga
* **Neprijavljeni korisnik** - Prije otvaranja aplikacije ima mogućnost registracije ili prijave, a nakon otvaranje aplikacije može pregledavati popis knjiga uz odabir željenih filtera te još ima mogućnost pregledavanja novosti knjižnice.
* **Prijavljeni korisnik** - Nakon prijave dolazi na početnu stranicu, gdje se nalazi izbornik sa sljedećim opcijama: pregled knjiga, posudba knjige, rezervacija knjige, novosti knjižnice, livechat usluga i recenzije.
* **Zaposlenik** - Radnik u knjižnici koji nakon prijave može uređivati sadržaj sekcije novosti, može pregledavati popis članova i trenutno posuđenih ili rezerviranih knjiga te može po potrebi upravljati rezervacijama i posudbama. Zaposlenik prema dobivenom e-mailu mora brinuti i o dostavama za taj dan. Zaposlenici dodaju nove knjige u bazu podataka knjižnice zajedno s njihovim informacijama.
* **Administrator** - Postoje 2 tipa administratora: administrator te super administrator. Običan administrator zadužen je za upravljanje samo jednom knjižnicom koja mu je dodijeljena dok super administrator upravlja cijelom bazom podataka povezanih knjižnica.
## 2.4. Ograničenja
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ova aplikacije rađena je za windows operacijske sustave, a verzija .NET
Frameworka koja je potrebna za pokretanje ove aplikacije je 4.7.2. Osim toga, pošto je rad cijele aplikacije povezan s bazom podataka, u slučaju pada baze podataka, aplikacija neće moći dohvaćati potrebne informacije.
## 2.5. Skica sustava
[Vidovic]<br>
U alatu Balsamiq napravili smo skicu korisničkog sučelja, odnosno wireframe. Sljedeće slike prikazuju nekoliko forma aplikacije - Početna stranica, Prijava, Registracija, Novosti, Live chat korisnika i zaposlenika, Pregled knjiga kao prijavljeni ili neprijavljeni korisnici i kao zaposlenici, Pregled rezervacija knjiga kao korisnik i zaposlenik, Pregled posudba, Obavijesti i Recenzije
<br>
![Početna](https://user-images.githubusercontent.com/68107740/116011813-35b63100-a627-11eb-82b0-7a841cb7c3ce.png)
<br><br>
**<p align="center" >Slika 1: Početna stranica </p>**
<br><br>
![novosti](https://user-images.githubusercontent.com/68107740/116011817-3a7ae500-a627-11eb-9174-c1b0b55f8cf7.png)
<br><br>
**<p align="center" >Slika 2: Stranica novosti </p>**
<br><br>
![Prijava](https://user-images.githubusercontent.com/68107740/116011979-094ee480-a628-11eb-900f-014c85230c1c.png)
<br><br>
**<p align="center" >Slika 3: Obrazac prijava </p>**
<br><br>
![Registracija](https://user-images.githubusercontent.com/68107740/116011982-0c49d500-a628-11eb-8eb8-482c9eaebad0.png)
<br><br>
**<p align="center" >Slika 4: Obrazac registracija </p>**
<br><br>
![Live chat](https://user-images.githubusercontent.com/68107740/116011856-639b7580-a627-11eb-8c2f-7ab5f9caf25c.png)
<br><br>
**<p align="center" >Slika 5: Live chat korisnika sa zaposlenikom </p>**
<br><br>
![Live chat zaposlenik pov](https://user-images.githubusercontent.com/68107740/116011858-65fdcf80-a627-11eb-8c6f-4d8c6690ea5c.png)
<br><br>
**<p align="center" >Slika 6: Live chat zaposlenika sa korisnicima </p>**
<br><br>
![Pregled knjiga - nepravljeni korisnici](https://user-images.githubusercontent.com/68107740/116011867-72822800-a627-11eb-8211-1555b147a888.png)
<br><br>
**<p align="center" >Slika 7: Stranica pregled knjiga za neprijavljene korisnike </p>**
<br><br>
![Pregled knjiga - prijavljeni korisnici](https://user-images.githubusercontent.com/68107740/116011884-8c236f80-a627-11eb-89ab-f37cad45164c.png)
<br><br>
**<p align="center" >Slika 8: Stranica pregled knjiga za prijavljene korisnike </p>**
<br><br>
![Pregled knjiga - zaposlenik pov](https://user-images.githubusercontent.com/68107740/116011899-9fced600-a627-11eb-8a8f-2a614a5cdbca.png)
<br><br>
**<p align="center" >Slika 9: Stranica pregled knjiga za zaposlenike </p>**
<br><br>
![Rezervacije](https://user-images.githubusercontent.com/68107740/116011911-ad845b80-a627-11eb-931f-40b712a79052.png)
<br><br>
**<p align="center" >Slika 10: Stranica rezervacije za prijavljene korisnike</p>**
<br><br>
![Rezervacije - zaposlenici pov](https://user-images.githubusercontent.com/68107740/116011914-b2e1a600-a627-11eb-9978-542e0c908c73.png)
<br><br>
**<p align="center" >Slika 11: Stranica rezervacije za zaposlenike</p>**
<br><br>
![Posudba knjiga](https://user-images.githubusercontent.com/68107740/116011966-f1776080-a627-11eb-9a87-7fc54fdf7474.png)
<br><br>
**<p align="center" >Slika 12: Stranica posudba knjiga</p>**
<br><br>
![Recenzije](https://user-images.githubusercontent.com/68107740/116012000-2a173a00-a628-11eb-9d5f-73acfc3277c1.png)
<br><br>
**<p align="center" >Slika 13: Stranica recenzije</p>**
<br><br>



# 3. Specifikacije dizajna programskog proizvoda
## 3.1. Arhitektura sustava
[Setnik]<br>
![arhitektura_sustava vpd](https://user-images.githubusercontent.com/80401253/115992306-45a12700-a5cd-11eb-9b08-664bc97fc218.png)<br><br>
**<p align="left" >  Slika 14: Arhitektura sustava aplikacije bitBooks </p>**<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Arhitektura sustava izrađena je na način da postoji super admin koji upravlja cjelokupnom bazom podataka u kojoj se nalaze podaci o knjigama iz svih knjižnica. Više o toj logici bit će objašnjeno u ERA modelu. Zatim je u arhitekturi sustava svaka knjižnica prikazana zasebno te njezinim dijelom baze upravlja admin. Osim toga, dijelu baze za određenu knjižnicu mogu pristupiti i zaposlenici i korisnici aplikacije.

## 3.2. ERA model
[Cerovec, Zadravec] <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ERA model sastoji se od tablica koje će biti u bazi podataka te njihovih atributa i veza sa kardinalnostima. ERA model naše baze podataka izgleda kako slijedi:
![eraKnjiznica](https://user-images.githubusercontent.com/80400435/116122017-867a6800-a6c1-11eb-8b8c-7f2403f61eb6.png)
**<p align="center"> Slika 15: ERA model </p>**<br><br>
 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Kao što možemo vidjeti ERA model za ovu bazu podataka nije toliko kompliciran, no pokušat ćemo ga pomnije objasniti na dijelovima kojima je to potrebno.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Kao primarna tablica u ovom modelu nalazi se tablica "LibraryUser" ona predstavlja korisnika knjižnice sa njegovim "UserType"-om koji definira njegovu ulogu. Prema toj ulozi biti će definirano kolike ovlasti ovaj korisnik ima. Uz sve informacije koje definiraju korisnika nalazi se i "Activation Code" koji je potreban za registraciju. Uz ovu tablicu povezane su i tablice "ReviewEmployee" i "ReviewLibrary" koje su povezane sa recenzijama zaposlenika i knjižnice u kojoj je taj korisnik učlanjen.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Tablica "Library" prikazuje o kojoj je knjižnici riječ, ona je povezana sa tablicom "Department" koja označava jednu od instanci knjižnice određenog lanca knjižnica. Svaki odjel sadržava tablicu knjiga ("Book") koje posjeduje. Svaka knjiga napisana je od jednog ili više autora, što je riješeno slabim entitetom "Wrote".  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Svaka knjiga ("Book") kao atribut sadrži broj dostupnih i trenutno nedostupnih primjeraka. Ovim atributima kontrolirat će se sposobnost posuđivanja knjiga iz knjižnice. Prilikom posudbe u tablici "Loan" nastaje novi entitet koji sadržava informacije o tome koji korisnik je posudio koju knjigu, uz to u tablici "Book" broj nedostupnih knjiga inkrementira se, dok se broj uz atribut dostupnih knjiga dekrementira.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Svaka knjiga ("Book") ima i mogućnost rezervacije, pri kojoj se kreira novi entitet u tablici ("Reservation") koji uz informacije o korisniku i knjizi koja je rezervirana sadrži i informacije o vremenu kada će ta knjiga biti nedostupna.
## 3.3. Dijagram klasa
[Cerovec, Setnik, Vidović, Zadravec] <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dijagram klasa:
![Dijagrama_klasa_Decki_i_veky (1) vpd](https://user-images.githubusercontent.com/80401253/122053941-822c1a80-cde7-11eb-9dc4-84fb83a62bd5.png)
<br><br>**<p align="center"> Slika 16. Dijagram klasa </p>**<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Dijagram klasa opisuje klase, koje atribute one sadržavaju te koje metode mogu koristiti. Klasa knjižnica sadržava identifikacijski broj knjižnice, ime te dodijeljenog admina. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Klase Odjel i Korisnik kompozicije su klase knjižnice. Klasa Odjel sadržava svoj identifikacijski broj, te identifikacijski broj knjižnice kojoj pripada. Također sadržava osnovne informacije kao što su ime odjela, adresa i broj odjela unutar knjižnice. Metode klase odjel su metode za dohvaćanje pojedinog odjela, svih odjela i svih odjela pojedine knjižnice. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Klasa Grad sadržava gradove u kojima su odjeli knjižnica, poštanski broj grada kao identifikator te metode za dohvaćanje svih gradova i dohvaćanje određenog grada. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Klasa Korisnik sadržava identifikator korisnika, identifikator knjižnice u kojoj je korisnik bio te identifikator po tipu korisnika(admin ili obični korisnik). Metode koje sadržava klasa korisnik su metode za dohvaćanje svih korisnika određene knjižnice i metoda dohvaćanja korisnika po njegovom identifikatoru. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa TipKorisnika povezana je klasom korisnik te sadržava identifikacijski broj te naziv tipa. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Posudba sadržava informacije o posudbi te metode za dohvaćanje svih posudbi te posudbi pojedinog korisnika knjižnice. Osim toga klasa sadržava i enumeraciju koja opisuje trenutni status neke posudbe i metodu za promjenu tog statusa. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Rezervacija sadržava informacije o rezervaciji i prikladne metode za dohvaćanje svih rezervacija ili rezervacija pojedinog korisnika. Klasa rezervacija kompozicija je klase korisnik i klase izdanje. Klase posudbi i rezervacija kompozicije su klase korisnik i klase izdavač.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Izdanje sadržava informacije o pojedinom izdanju neke knjige, metode za dohvaćanje svih knjiga te metode za promjenu broja dostupnih i broja posuđenih izdanja knjige. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Izdavač sadržava kontaktne informacije o nekom izdavaču čije knjige se nalaze u knjižnici.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Recenzija apstraktnog je tipa te sadržava informacije o tome tko je dao recenziju te ocjeni i komentaru. Ona sadržava metodu za dohvaćanje svih recenzija nekog korisnika. Ona je agregacija klase Korisnik.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa RecenzijaKnjižnice podklasa je klase recenzija te opisuje knjižnicu o kojoj je recenzija napisana. <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa RecenzijaZaposlenika također je podklasa klase recenzija, ona opisuje o kojem zaposleniku je riječ.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Knjiga je klasa koja sadržava informacije o knjizi  kao što su njezin ISBN, naziv, žanr i godina pisanja. Sadržava metode za dohvaćanje neke knjige te metodu za dohvaćanje svih knjiga nekog žanra.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Žanr jednostavna je klasa s atributima identifikacijskog broja i imena žanra, a agregacija je klase Knjiga<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa Autor sadržava informacije o pojedinom autoru, osim identifikacijskog broja i ime, prezime i državu.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klasa AutoriKnjige povezuje klasu Autor i klasu Knjiga te daje informaciju tko je autor neke knjige. Metode ove klase su za dohvaćanje svih knjiga nekog autora i dohvaćanje svih autora neke knjige. Klasa je kompozicija klasi Autor i Knjiga.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![DijKlasePocetna vpd](https://user-images.githubusercontent.com/68107740/122187067-f968b980-ce8e-11eb-9033-e9114b29724c.png)
**<p align="center" >Slika 17: Dijagram klasa početne stranice </p>** <br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovaj dijagram opisuje klase koje početna forma koristi, njihove atribute i metode koje su potrebne.

## 3.4. Dijagram slučaja korištenja
[Setnik]<br>
![Dijagram_slučajeva_korištenja](https://user-images.githubusercontent.com/80401253/115991211-d37a1380-a5c7-11eb-89a0-f28ee326d3a2.png)<br><br>
**<p align="center" >Slika 18: Dijagram slučajeva korištenja posudbe knjige </p>** <br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ovaj dijagram prikazuje dijagram slučaja korištenja funkcionalnosti posudba knjige. Postoje 2 vrste učesnika, primarni i sekundarni. Primarni učesnik je korisnik što je generalizacija od neregistriranog i registriranog korisnika, a sekundarni učesnik je knjižnica, odnosno zaposlenik knjižnice. U slučaju neregistriranog korisnika najprije je potrebno registrirati se.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Registracija uvijek uključuje slanje validacijskog koda, no u nekim slučajevima će doći do ispisivanja pogreške ukoliko postoji korisnik s istim imenom, prezimenom i kućnom adresom.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Nakon registracije korisnika, ili ako je korisnik već prije bio registriran potrebno je napraviti prijavu. Kod prijave uvijek dolazi do validacije podataka koji su uneseni kod prijave i kod nekih slučajeva ispisat će se poruka o pogrešci ukoliko se unešeni podaci ne podudaraju s već postojećim podacima o tome korisničkome računu.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Zatim korisnik može pregledavati knjige što zahtijeva da knjižnica iz baze podataka korisniku prikaže popis svih knjiga i njihove statuse.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Zadnji korak koji korisnik radi u ovome dijagramu jest posudba knjige te se radi provjera je li moguće odobriti posudbu i u slučaju da jest, korisniku se odobrava posudba i ažurira se popis knjiga, dok se u suprotnome slučaju zabranjuje posudba. Do zabrane posudbe dolazi u slučaju da je trenutni status knjige "nedostupna" što znači da je već posuđena, ili ako korisnik već trenutno ima 3 posuđene knjige. Kada je odobrena posudba korisnik može odabrati i opciju dostave knjige te je uvijek nakon toga od strane zaposlenik potrebno pripremiti potrebne naljepnice, poslati knjigu i obavijest o toj pošiljci. <br>

## 3.5. Prijava<br>
[Cerovec]<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost prijave napravljena je kako bi korisnici i zaposlenici knjižnice mogli koristiti svoj registrirani račun koristeći jedinstveno korisničko ime i lozinku.<br><br>

![PrijavaAktivnosti](https://user-images.githubusercontent.com/80400435/122186786-adb61000-ce8e-11eb-9351-06f7e442331c.png)

<p align="center"> Slika 19: Dijagram aktivnosti prijave </p><br>


![PrijavaDijKlase](https://user-images.githubusercontent.com/80400435/122184052-22d41600-ce8c-11eb-8a7b-32fb89b8a2db.png)

<p align="center"> Slika: Dijagram Klasa prijave</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Dijagram aktivnosti prijave sastoji se od otvaranja aplikacije i unos potrebnih informacija od strane korisnika. Informacije se šalju aplikaciji koja ih prosljeđuje bazi podataka koja provjerava postoji li korisnički račun s unesenim podacima.<br><br>

![PrijavaSlijeda](https://user-images.githubusercontent.com/80401253/116623096-00228800-a946-11eb-8f13-6437270b992c.png)

<p align="center"> Slika 20: Dijagram slijeda prijave</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Dijagram slijeda prijave sadržava jednu alternativnu putanju za pogrešno unesene podatke, ukoliko su podaci točno uneseni prijava se izvršava.<br><br>

## 3.6. Registracija <br>

[Zadravec]<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost registracije korisnika napravljena je kako bi novi korisnici mogli kreirati svoj korisnički račun kojim će se kasnije moći prijaviti i koristiti aplikacijom. Za ovo je potreban unikatan e-mail. <br><br>

![RegistrirajSeAD](https://user-images.githubusercontent.com/80400894/123867795-1b524980-d92f-11eb-9f79-ee23010cfaaa.png)
<p align="center"> Slika 21.1: Dijagram aktivnosti registracije</p><br>

![RegistrirajSeCD](https://user-images.githubusercontent.com/80400894/122166589-22cb1a80-ce7a-11eb-841b-b2b7a46f4a91.png)
<p align="center"> Slika 21.2: Dijagram klasa za funkcionalnost registracije</p><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Na dijagramu aktivnosti može se vidjeti da je prvo potrebno kliknuti na gumb "Registracija" gdje kada unesemo osobne podatke generiramo aktivacijski kod i šaljemo ga na korisnikov email. Otvara se nova forma za upisivanje aktivacijskog koda, gdje ako korisnik ispravno upiše aktivacijski kod, novi korisnik se kreira, a u suprotnome dolazi poruka o neispravnom kodu.<br> <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Prema dijagramu klasa možemo iščitati da se registracija sastoji od dvije forme, u prvoj formi je unos potrebnih informacija za potvrdu, dok druga forma služi za potvrđivanje e-maila aktivacijskim kodom. Registracija form za izvršavanje svog zadatka koristi još dvije klase, a to su Knjižnica i Korisnik. Knjižnica je potrebna za popunjavanje elementa "cmbKnjižnice", dok je Korisnik potreban pri provjeri postojanja korisničkog računa sa tom e-mail adresom. 

![RegistrirajSeSD](https://user-images.githubusercontent.com/80400894/116621215-209d1300-a943-11eb-981e-9d71d27aebcf.png)
<p align="center"> Slika 22: Dijagram slijeda registracije</p><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Na dijagramu slijeda sve započinje otvaranjem aplikacije. Pri tome korisniku se otvara forma za prijavu gdje klikom 
na gumb korisnik otvara formu za registraciju. Nakon što korisnik unese svoje podatke za registraciju treba se posalati upit bazi podataka koji traži člana sa unesenim e-mailom. U slučaju da korisnik sa tim e-mailom u bazi postoji, vraća se pogreška. U slučaju da takav korisnik ne postoji, vraća se null što znači da taj korisnik još ne postoji u bazi podataka i tada se šalje upit za unos podataka u bazu. Nakon toga vraća se poruka uspjeha te poruka koja korisniku naznačava da je registracija uspjela. Tada se zatvara forma za registraciju i po odluci korisnika i sama aplikacija.<br>

## 3.7. Pregled knjiga<br>
[Cerovec]<br>
![slika234123123](https://user-images.githubusercontent.com/80400435/123944363-57bc8e80-d99d-11eb-8fa9-62c318291486.png)

<p align="center"> Slika: Dijagram Klasa pregleda</p><br>

![PrikazKnjigaAktivnosti](https://user-images.githubusercontent.com/80400435/116609818-1d9b2600-a935-11eb-8005-47941d747e66.png)

<p align="center"> Slika 23: Dijagram aktivnosti pregleda knjiga</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kako bi korisnik mogao koristiti ovu funkcionalnost mora se prvo prijaviti i otvoriti početnu formu. Aplikacija otvara formu za prikaz knjiga i šalje upit bazi za prikaz svih knjiga u knjižnici. Baza podataka vraća informacije o knjigama aplikaciji i ona ih prikazuje na formi. Korisnik tada ima opciju filtrirati prikaz po svojoj želji.<br>

![PregledZaposlenik](https://user-images.githubusercontent.com/80400435/123944939-edf0b480-d99d-11eb-954c-902fa112f306.png)
<p align="center"> Slika: Dijagram Klasa pregleda za korisnike</p><br><br><br>

## 3.8. Posudba knjiga <br>
[Vidovic]<br>

![PusudbaPregledK vpd](https://user-images.githubusercontent.com/68107740/123949971-7d4c9680-d9a3-11eb-9a4d-649038ef6415.png)
<p align="center"> Slika 24: Dijagram aktivnosti posudbe knjiga</p><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Korisnik odabire formu posudba knjiga te se šalje upit bazi za posuđene i rezervirane knjige. Tada aplikacija pokazuje knjige moguce za posudbu te se klikom na gumb posudi može izvršiti posudba. <br><br>
![Posudbaslijed vpd](https://user-images.githubusercontent.com/68107740/116756838-19dad280-aa0d-11eb-8565-833671683ab3.png)
<p align="center"> Slika 25: Dijagram slijeda posudbe knjiga</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

![DijKlasePosudba vpd](https://user-images.githubusercontent.com/68107740/123949979-7f165a00-d9a3-11eb-8c30-ac2b8b97c63b.png)
<p align="center"> Slika 26: Dijagram klasa posudbe knjiga</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;

## 3.9. Rezervacija knjiga<br>
[Cerovec]<br>

![rezervacija](https://user-images.githubusercontent.com/80400435/116609892-34417d00-a935-11eb-9ef1-b25b2ea76267.png)

<p align="center"> Slika 27: Dijagram aktivnosti rezervacije knjiga</p><br>

![dijagramRezervacijaKlasa](https://user-images.githubusercontent.com/80400435/122184071-25cf0680-ce8c-11eb-8c90-925e0249a6e0.png)

<p align="center"> Slika: Dijagram Klasa rezervacija</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Korisnik odabire knjigu u formi koja prikazuje knjige. Šalje se upit bazi za podatke odabrane knjige. Aplikacija tada prikaže dostupna izdanja knjige. Korisnik zatim odabire izdanje, a aplikacija prikazuje dostupne datume rezervacije. Korisnik odabere datum i potvrđuje rezervaciju, aplikacija odobri rezervaciju ukoliko je valjana i šalje korisniku informacije o rezervaciji na mail.<br><br>

![RezervacijaSlijeda](https://user-images.githubusercontent.com/80400435/116622377-e0d72b00-a944-11eb-8206-6a5fe4bc2b0a.png)

<p align="center"> Slika 28: Dijagram slijeda rezervacije knjiga</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; <br>
<br>
<br>

## 3.10. Dostava

[Zadravec]<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost dostave u aplikaciji ima svrhu odabira mogućnosti dostave knjige na određenu adresu pri posudbi. U formi za posudbu knjige postojat će opcija dostave koja će otvoriti novu formu za unos podataka dostave knjige.<br>

![DostavaAD](https://user-images.githubusercontent.com/80400894/116738314-914f3880-a9f2-11eb-8de9-20bddf34a16f.png)
<p align="center"> Slika 29: Dijagram aktivnosti dostave</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U dijagramu aktivnosti možemo vidjeti da prva akcija koja pokreće ovu funkcionalnost je odabir dostave na formi za posudbu. Aplikacija nam tada otvara formu za unos podataka dostave. Uneseni podaci za dostavu šalju se kao upit bazi podataka koja ih unosi kao dostavu.
Nakon uspješnog unosa korisniku se prikazuje poruka uspjeha.<br>

![DostavaSD](https://user-images.githubusercontent.com/80400894/116738304-8dbbb180-a9f2-11eb-9c82-f7bab792b753.png)
<p align="center"> Slika 30: Dijagram slijeda dostave</p><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U dijagramu slijeda možemo pomnije vidjeti slijed akcija koji se događaju. Kao i pri Dijagramu aktivnosti, započinje se odabirom knjige za posudbu te odabirom opcije dostave. Na formi za dostavu unose se podaci koji se zatim šalju bazi podataka kao upit. Pri tome se vraća poruka uspjeha koja se prikazuje korisniku. Nakon toga zatvara se forma za dostavu i sama forma za posudbu. <br><br>


## 3.12. Pregled članova <br>
[Setnik]<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost pregleda članova iznimno je napravljena za zaposlenika knjižnice kako bi mogli dohvaćati i pregledavati podatke o određenim ili svim članovima neke knjižnice.<br><br>
![activityDgram_PregledClanova vpd](https://user-images.githubusercontent.com/80401253/122133700-808d4180-ce3d-11eb-8b61-6a46ab603dab.png)<br><br>
<p align="center"> Slika 31.1: Dijagram aktivnosti pregleda članova </p><br><br>

![DG_PregledClanova vpd](https://user-images.githubusercontent.com/80401253/123953444-85a6d080-d9a7-11eb-9d6b-9005512c7aaf.png)<br><br>
<p align="center"> Slika 31.2: Dijagram klasa za funkcionalnost pregleda članova </p><br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; U dijagramu aktivnosti zaposlenika za pregled članova najprije je potrebno prijaviti se u aplikaciju što je u dijagramu predstavljeno kao aktivnost koja se može rastaviti na podaktivnost, odnosno akcije, nakon toga dolazi akcija pristisni gumb te unos podataka o članu. U slučaju da traženi član nije specificiran, dohvatit će se svi članovi iz baze, dok je u slučaju specificiranja člana potrebno dohvatiti samo tog jednog traženog člana. Nakon unosa podataka o članu dohvaća se određeni član, i ako član s time podacima ne postoji ispisuje se poruka pogreške, a ako postoji vraćaju se podaci o tome članu. Na kraju dijagrama aktivnosti bilo da se radi o određenome članu ili listi članova, ti podaci se ispisuju.<br><br>

![sequenceDgram_pregled vpd](https://user-images.githubusercontent.com/80401253/123953501-935c5600-d9a7-11eb-899f-e9c00b0791c5.png)
<br><br>
<p align="center"> Slika 32: Dijagram slijeda pregleda članova </p><br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kod dijagrama slijeda za pregled članova postoji 5 različitih objekata: korisnik, početna forma, forma za pregled članova, član i baza podataka. Kod dijagrama je prikazano kako korisnik na samome početku korištenja aplikacije poziva novu formu te u njoj pritišće gumb za pregled članova gdje se opet otvara nova forma koja služi za pregledavanje članova. Nakon toga taj zaposlenik može specificirati člana kojeg želi pretražiti ili jednostavno želi popis svih članova knjižnice. Ako se traži specifični član potrebno je unijeti podatke o tome članu te ga pokušati dohvatiti iz baze podataka. Ukoliko baza vrati objekt, potrebno je ispisati podatke za tog člana, a ako baza vrati null potrebno je isipisati poruku o pogrešci. Ako član nije specificiran dohvaća se lista članova iz baze podataka te se ona ispisuje. Na kraju neovisno o tome je li član bio specificiran ili ne zatvaraju se forma za pogled i početna forma.<br><br>

## 3.13. Recenzije <br>
[Setnik]<br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost recenzija služi za korisnike knjižnice kako bi mogli ocijeniti svoje zadovoljstvo uslugom aplikacije knjižnice. <br><br>
![activityDgram_Recenzije vpd](https://user-images.githubusercontent.com/80401253/122133684-7b2ff700-ce3d-11eb-8de8-2de7b51db438.png)<br><br>
<p align="center"> Slika 33.1: Dijagram aktivnosti recenzija </p><br><br>

![DG_Recenzije (1) vpd](https://user-images.githubusercontent.com/80401253/123953462-89d2ee00-d9a7-11eb-9e0a-a2c0ce875d42.png)<br><br>
<p align="center"> Slika 33.2: Dijagram klasa za funkcionalnost recenzija </p><br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kod dijagrama aktivnosti recenzije također je naprije potrebno izvršiti aktivnost prijave korisnika u sustav. Nakon toga dolazi do korištenja aplikacije od korisnika te nakon što korisnik ima formirano mišljenje o radu aplikacije rad akciju pritiska na gumb za recenzije te nakon toga aplikacija otvara formu za recenzije. U toj formi korisnik može unijeti želejnu recenziju na način da daje ocjenu i tekst kojim opisuje svoje iskustvo s aplikacijom i uslugom. Nakon unosa podataka aplikacija sprema rezultate recenzije na način da se recenzija korisnika pokušava zapisati u bazu podataka te ovisno o tome je li korisnik već unio recenziju ili ne, recenzija će se zapisati. Ako recenzija još ne postoji, ona se zapisuje te se ispisuje poruka o uspješnosti bilježenja recenzije, dok se u slučaju greške ispisuje prikaldna poruka pogreške.<br><br><br>

![sequenceDgram_Recenzija vpd](https://user-images.githubusercontent.com/80401253/122180981-3631b200-ce89-11eb-9b5a-78e7adbe0438.png)<br><br>
<p align="center"> Slika 34: Dijagram slijeda za recenziju </p><br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Na dijagramu slijeda za recenzije Korisnik najprije otvara novu početnu formu te u njoj bira gumb za otvaranje nove forme za recenzije nakon čega u toj novoj formi unosi svoju recenziju. Nakon unosa, ovisno o postojanju korisnikove recenzije, ta recenzija se sprema u bazu podataka i vraća se potrvda o uspješnosti spremanja recenzije, odnosno vraća se poruka pogreške ako recenzija korisnika već postoji. Nakon što je jedna od ovih poruka vraćena korisnik zatvara formu za receneziju i početnu formu.<br><br>


## 3.15. Obavijesti <br>
[Vidovic]<br><br>

![obavijesti vpd](https://user-images.githubusercontent.com/68107740/116754839-b7cc9e00-aa09-11eb-8ce4-3033acc6a18b.png)
<p align="center"> Slika 35: Dijagram aktivnosti za obavijesti </p><br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Najprije je potrebno izvršiti prijavu u sustav te nakon toga korisnik mora kliknuti na gumb obavijesti gdje može vidjeti sve najvažnije obavijesti vezane uz njegov korisnički račun i uz njegove aktivnosti u knjižnici. <br><br>

![ObavijestiSlijed vpd](https://user-images.githubusercontent.com/68107740/116754852-bac78e80-aa09-11eb-852c-3e508d072cd6.png)
<p align="center"> Slika 36: Dijagram slijeda za obavijesti </p><br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
![DijKlaseObavijesti vpd](https://user-images.githubusercontent.com/68107740/123951997-b128bb80-d9a5-11eb-8b83-58e2fb39c20c.png)
<p align="center"> Slika 37: Dijagram klasa obavijesti </p><br><br>

## 3.16. Novosti<br>
[Setnik]<br><br>

![DG_Novosti vpd](https://user-images.githubusercontent.com/80401253/123953434-82abe000-d9a7-11eb-945b-053989d2ae26.png)
<p align="center"> Slika 38: Dijagram klasa za funkcionalnost novosti</p><br><br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Klikom na gumb novosti otvaraju se 3 najrecentnije novosti knjižnice koje je korisnik član. Korisnik kao član može samo pregledavati te novosti, dok korisnik pristunjem formi za novosti može urediti bilo koju od 3 najnovije novosti ili pak može unijeti novu koja će se nakon toga prikazati na samome vrhu novosti.

## 3.17. Livechat
[Zadravec] <br><br>

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Funkcionalnost Livechata napravljena je kako bi korisnici mogli postavljati bilokakva pitanja zaposlenicima knjižnice u realnom vremenu. <br><br>

![LivechatAD](https://user-images.githubusercontent.com/80400894/123867804-1db4a380-d92f-11eb-9315-f9f1ba7d20cb.png)
<p align="center"> Slika 39: Dijagram aktivnosti Livechat</p><br>



&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Iz dijagrama aktivnosti možemo vidjeti da je tok aktivnosti sljedeći. Korisnik pritiskom na gumb "Live chat sa knjižničarom" otvara novu formu za čekanje i ujedno kreira zahtjev za Livechat u bazi podataka. Korisnik se nalazi u formi za čekanje tako dugo dok jedan od zaposlenika njegove knjižnice ne prihvati ovaj zahtjev. U trenutku kada korisnik kreira zahtjev zaposlenicima se pojavljuje gumb "Prihvati Livechat" kojim se zaposleniku i ujedno i korisniku otvaraju forme za Livechat. U ovoj formi zaposlenik i korisnik mogu razgovarati u realnom vremenu na način da upišu svoju poruku u textbox i pritisnu na gumb "Pošalji".

## 3.18. Testni podaci

Superadmin: User: brunosrnec Password: bsrnec2000
Admin: User: linozadravec Password: lzadravec1999
zaposlenik: User: vedranvidovic Password: vvidovic1998
korisnik: User: doriansetnik Password: dsetnik
