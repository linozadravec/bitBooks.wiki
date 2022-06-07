# bitBooks - Korisnička dokumentacija

### 1. Uvod
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Aplikacija bitBooks kreirana je za potrebe lakšeg pristupa informacijama o knjigama iz knjižnice. Aplikacija je namijenjena korisnicima knjižnice, ali i zaposlenicima knjižnice. Svrha aplikacije za korisnika knjižnice je olakšavanje svih radnji koje su vezane uz knjižnicu, kao što je rezervacija, posuđivanje, pregled knjiga i informiranje o novostima. <br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Za korištenje aplikacije, potreban je korisnički račun koji se može kreirati unutar aplikacije. Za ovaj korisnički račun biti će potrebno imati valjan 
e-mail kojim će se potvrditi registracija pomoću aktivacijskog koda. Nakon prijave, biti će prikazane sve dostupne radnje za ulogu prijavljenog korisnika. <br/> <br/>

### 2. Prijava
![prijavaslika](https://user-images.githubusercontent.com/80400435/122190076-c70c8b80-ce91-11eb-8b50-1cf545a43caf.png) <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kako bi korisnik dobio mogućnosti korištenja aplikacije mora proći proces prijave. U slučaju da korisnik nema korisnički račun kojim bi se prijavio potrebno je koristiti proces registracije koji će biti opisan kasnije. <br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Na zaslonu prijave korisnik će morati unijeti dva polja. Prvo polje sadržavat će korisnikovo korisničko ime, ovo korisničko ime korisnik je stekao prilikom registracije u aplikaciju. Ukoliko se korisnik ne sjeća svojeg korisničkog imena, kopija se nalazi u e-mailu koji mu je bio poslan prilikom registracije u emailu sa Predmetom "bitBooks Podaci za registraciju". Drugo polje koje korisnik mora unijeti jest njegova lozinka, ovu lozinku korisnik je proizvoljno birao prilikom registracije. <br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nakon unosa ovih dvaju polja i klikom na "Prijavi se", korisnik će biti prijavljen u svoj korisnički račun. U slučaju da dođe do greške korisnika se moli da provjeri je li unio ispravne podatke. <br/> <br/>


### 3. Registracija
![Registracija](https://user-images.githubusercontent.com/80400894/122190106-d095f380-ce91-11eb-9a33-7e2967d6e034.png) <br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Registracija korisnika proces je koji mora proći svaki novi korisnik knjižnice. Ukoliko već imate postojeći korisnički račun, pređite na točku "2. Prijava". Ukoliko nemate korisnički račun prilikom odabira gumba "Registracija" biti će vam prikazan obrazac za unos podataka za registraciju. Ova polja moraju se ispuniti pripadajućim informacijama. <br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Početna dva polja za unos su "Ime" i "Prezime", gdje korisnik unosi svoje ime i prezime. Nakon toga nalazi se padajući izbornik, klikom na ovo polje pojavljuje se lista knjižnica kojima korisnik može pripadati, korisnik tada bira svoju knjižnicu i lijevim klikom je odabire. U polje "Email" potrebno je unijeti ispravnu e-mail adresu, kojom će korisnik potvrditi svoju registraciju. Polje "Kućna adresa" potrebno je ispuniti kako bi u slučaju odabira opcije "Dostava knjige" pri posudbi, knjižnica znala na koju adresu poslati knjigu. Sljedeća dva polja odnose se na lozinku koja će biti ispitana pri svakoj prijavi. Ova lozinka mora u prvom polju biti upisana, a u drugom polju prepisana ispravno od znaka do znaka.<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;U slučaju da bilo koja od ovih informacija nije ispravno unesena, prilikom klika na "Registriraj se" korisnik će biti obaviješten putem aplikacije da je došlo do greške.<br/><br/>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;U suprotnome, korisniku će se otvoriti novi prozor u kojemu se od korisnika očekuje da upiše aktivacijski kôd. Ovaj kôd korisnik može pronaći na svojem e-mail računu pod pristiglom poštom. Email će sadržavati predmet pod nazivom "bitBooks Podaci za registraciju", i u njemu korisnik može pronaći svoje korisničko ime i aktivacijski kôd. Ovaj aktivacijski kôd korisnik sada može upisati u pripadajuće polje. Klikom na "Završi Registraciju" registracija je završena i korisnik može pristupiti procesu Prijave navedenom pod točkom "2. Prijava". <br/><br/>

###  Pregled korisnika

![1](https://user-images.githubusercontent.com/80401253/123952644-9440b800-d9a6-11eb-8c31-0d5308d1284c.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ukoliko je status ulogiranog korisnika admin ili zaposlenik, taj korisnik može kliknuti na gumb "Pregled korisnika" čime se otvara forma na prethodnoj slici. Na toj Formi postoje 2 textboxa u koja se mogu upisati ili samo ime ili samo prezime ili i ime i prezime te se prema tim podacima filtriraju korisnici.

![slika2](https://user-images.githubusercontent.com/80401253/122177521-ff0dd180-ce85-11eb-9c83-c526a9c81291.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ukoliko se ta polja ostave prazna prikazat će se svi korisnici. Na samome otvaranju forme također se prikazuju svi korisnici. Zaposlenik još može i kliknuti na gumb "Pregledaj posudbe i rezervacije" čime vidi sljedeću formu za člana odabranog u DGV-u:

![slika3](https://user-images.githubusercontent.com/80401253/122177533-0339ef00-ce86-11eb-84af-005ffb7fdd5c.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Na toj formi u textboxevima pišu podaci odabranog korisnika te se mogu ispisati ili recenzije ilip posudbe tog korisnika. Kod posudbi, vraćene posudbe označene su zelenom, trenutno posuđene su žute, a zakašnjele su označene crvenom bojom.

![slika4](https://user-images.githubusercontent.com/80401253/122177541-046b1c00-ce86-11eb-871b-b4eb02a2fd4f.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Osim toga svega, ako je ulogiran korisnik tipa "Admin" on još vidi i gumb obriši člana gdje može odabrati određenog člana iz DGV-a te ga obrisati.

![slika 5](https://user-images.githubusercontent.com/80401253/122177549-059c4900-ce86-11eb-8205-d285f3f9fee8.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Na ovoj formi još postoji i gumb napravi iskaznicu koji za određenog korisnika izrađuje jedinstvenu iskaznicu s barkodom za knjižnicu u pdf formatu te još ima i combobox iz kojeg se odabire izvor za skeniranje te gumb skeniraj čime se pokreće skeniranje iskaznice te se dohvaća skenirani korisnik prema barkodu.

![skeniranje](https://user-images.githubusercontent.com/80401253/123951776-73c42e00-d9a5-11eb-966c-3821a4aab233.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Izgled generirane iskaznice:

![iskaznica](https://user-images.githubusercontent.com/80401253/123951781-745cc480-d9a5-11eb-910f-3b42846912a5.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Dodani su i gumbovi za unos i ažuriranje korisnika u kojima se otvara forma za unos, odnosno ažuriranje te se tamo unose svi podaci o to se sprema nakon klika na gumb spremi. 

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Update:

![updateusera](https://user-images.githubusercontent.com/80401253/123951801-77f04b80-d9a5-11eb-90b8-6472c66c9a28.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Unos:

![unosusera](https://user-images.githubusercontent.com/80401253/123951796-7757b500-d9a5-11eb-91d1-9d0ea53c8752.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klikom na gumb zatvori forme se zatvaraju.

###  Recenzije

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Kod recenzija nakon logiranja u račun svaki korisnik može kliknuti na gumb "Moje recenzije". Klikom na taj gumb prikazuje se sljedeća forma:

![slika6](https://user-images.githubusercontent.com/80401253/122177554-06cd7600-ce86-11eb-8302-ae5d177c54f2.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Samim otvaranjem te forme automatski se ispisuju sve recenzije knjižnice koje je taj korisnik član te sada korisnik ima mogućnost odabira gumba "Prikaži recenzije zaposlenika knjižnice" gdje se prikazuju sve recenzije svih zaposlenika te knjižnice u kojoj je korisnik član, ili korisnik može odabrati određenog zaposlenika iz comboboxa i kliknuti na "Prikaži recenzije određenog zaposlenika" gdje se prikazuju sve recenzije samo tog jednog odabranog zaposlenika. Sve recenzije sortirano su silazno od današnjeg datuma.

![slika7](https://user-images.githubusercontent.com/80401253/122177559-07660c80-ce86-11eb-9682-d38d114d4107.png)

![slika 8](https://user-images.githubusercontent.com/80401253/122177580-0af99380-ce86-11eb-8d58-7ee9984e3a07.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klikom na gumb "Unesi recenziju za knjižnicu otvara se sljedeća forma:

![slika 9](https://user-images.githubusercontent.com/80401253/122177585-0c2ac080-ce86-11eb-83df-2a30d97ca141.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Na toj formi gumb spremi je zamrznut, isto kao i svi textboxovi ako je korisnik već prije unio recenziju. Tu sada korisnik može napraviti izmjene klikom na gumb "Uredi" gdje se  u formi otključavaju elementi "Komentar" i "Ocjena" te se njihove izmjene spremaju klikom na gumb "Spremi". Ukoliko je došlo do izmjene podataka, datum unosa se automatski ažurira. Osim toga, ukoliko se neko polje ostavi prazno, ili pak se polje popuni s previše podataka nego što baza može primiti, tada se ispisuje message box s iznimkom koja govori u čemu je problem. Korisnik još može odabrati na glavnoj formi za recenzije i gum "Unesi recenziju za zaposlenika" gdje se otvara sljedeća forma: 

![slika 10](https://user-images.githubusercontent.com/80401253/122177589-0d5bed80-ce86-11eb-990a-89e607a47f92.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ta forma radi na isti način kao i prethodna forma, jedino je razlika u tome što se iz padajućeg izbornika odabira određeni zaposlenik za kojeg se želi unijeti recenzija. Klikom na gumb zatvori forme se zatvaraju.


###  Novosti

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klikom na gumb novosti otvara se sljedeća forma:

![novosti](https://user-images.githubusercontent.com/80401253/123951785-74f55b00-d9a5-11eb-9049-d5bf5bb44a5b.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Postoji slučaj gdje u određenoj knjižnici uopće ne postoje novosti pa će doći do iznimke koja vraća poruku korisniku da za njegovu knjižnicu nema nikakvih novosti. Ako se klikne na gumb "Novosti", a tip korisnika je "Korisnik", on tada ima samo mogućnost pregledavanja novosti, a ako se prijavi korisnik s tipom "Zaposlenik" tada on vidi i gumbove "Uredi" zasebno za svaku novost te još vidi i gumb "Unesi novo" čime se otvara forma za novi unos novosti:

![slika12](https://user-images.githubusercontent.com/80401253/122177601-0fbe4780-ce86-11eb-8b68-d09a4d8bf9a7.png)


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Klikom na gumb zatvori forme se zatvaraju.

### 4. Pregled knjiga

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Forma za pregled knjiga za zaposlenike osmišljena je za svakodnevni rad zaposlenika knjižnice koji radi u fizičkoj knjižnici. Forma omogućuje knjižničaru pregled svih knjiga, svih izdanja za pojedinu knjigu, posuđivanje izdanja članu knjižnice te povrat knjiga i otkazivanje registracije. Posudba knjige nije omogućena ako postoji aktivna rezervacija za to izdanje. Forma također omogućuje i generiranje barkoda za izdanje koji se zatim zalijepi na knjigu, implementirano je i skeniranje barkoda čime se taj barkod očita i u formi se označi točno ta knjiga i točno to izdanje. <br><br>
![slikaPregledKnjigaZap](https://user-images.githubusercontent.com/80400435/123919974-c7bf1a80-d985-11eb-9f4d-e312776223c9.png)
<br><br>
Forma pregled knjiga izrađena je za sve korisnike knjižnice, te mu omogućuje rezervaciju i posudbu knjiga.
<br><br>
![slikaPregledaKnjigaKorisnik](https://user-images.githubusercontent.com/80400435/123920386-2daba200-d986-11eb-81a6-f3b5f3115198.png)
<br><br>
Izgled generiranih barkoda, naljepnica za knjige:
<br><br>
![slikaGeneriraniBarkod](https://user-images.githubusercontent.com/80400435/123921441-49fc0e80-d987-11eb-94c5-c4b56a0139c3.png)
<br><br>

###  SuperAdmin
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Superadmin je uloga u knjižnicu koja ima sve ovlasti koje imaju i druge uloge, no uz to još ima i mogućnost kreiranja nove knjižnice, ažuriranja te brisanja i pregledavanja. Do forme za unos knjižnica dolazi se klikom na gumb knjižnice koji je vildjiv samo superadminu. Izgled forme pregleda knjižnica:

![pregled-knjiznica](https://user-images.githubusercontent.com/80401253/123951786-74f55b00-d9a5-11eb-8b4f-6f5b92c6e3f6.png)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Izgled forme ažuriranja ili unosa nove knjižnice:

![updateiliunosknjiznica](https://user-images.githubusercontent.com/80401253/123951797-77f04b80-d9a5-11eb-997a-c4771c7d19ff.png)

# Najčešća pitanja i nedoumice

### Ne mogu obaviti prijavu, pojavljuje se greška unatoč ispravnim podacima?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pri prijavi bitno je biti pažljiv pri upisivanju korisničkog imena i lozinke. Važna napomena jest ta da su polja korisničko ime i lozinka "case-sensitive", tj. bitno je paziti na velika i mala slova, jer postoji razlika između upisane lozinke "Lozinka" i "lozinka". <br/><br/>

### Ne mogu obaviti registraciju, pojavljuje se greška nakon ispunjenih svih polja?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pri ispunjavanju polja bitno je duplo provjeriti jesu li sva polja ispravno popunjena. Najčešće greške se pojavljuju pri unosu neispravnog e-maila ili razlike između polja "Lozinka" i "Potvrda Lozinke". Bitno je prvo provjeriti jesu li uneseni podaci u poljima "Lozinka" i "Potvrda Lozinke" u potpunosti jednaki, čak i veličina slova, tj. njihova kapitalizacija.

### Registracija je prošla, no e-maila nema u pristigloj pošti?
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Ukoliko se nakon klika na "Registriraj se" ne pojavi niti jedna greška i otvori se novi obrazac za unos aktivacijskog kôda potrebno je pratiti sljedeće korake. Prijaviti se u e-mail račun koji je bio naveden pri registraciji, postoji mogućnost da se podaci za registraciju gledaju na krivome e-mail računu, u tome slučaju potrebno je odjaviti se i prijaviti u ispravan račun.<br/><br/> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Ukoliko i dalje nema e-maila sa podacima treba provjeriti spam folder, postoji mogućnost da je e-mail sistem zabunom stavio e-mail u spam folder. U slučaju da se e-mail i dalje ne pojavljuje treba pričekati par minuta i dati vremena da se e-mail pošalje, jer postoji mogućnost da je aplikacija preopterećena u tome trenutku.

