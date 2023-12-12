# 1. O projektu

**Preschool Managment Software** je projekt usmjeren na razvoj softverskog rješenja za praćenje i upravljanje operacijama dječjeg vrtića. Cilj je stvoriti sveobuhvatan sustav koji olakšava administrativne procese, poboljšava komunikaciju između vrtića i roditelja te osigurava učinkovito praćenje i evidenciju aktivnosti unutar vrtića.

Glavne funkcionalnosti obuhvaćaju registraciju i prijavu zaposlenika, upis djece, administraciju korisnika (zaposlenika i djece), kreiranje rasporeda aktivnosti, evidentiranje prisutnosti, komunikaciju s roditeljima putem e-pošte, vrednovanje djece, generiranje izvještaja, upravljanje vrtićkom godinom, upravljanje opremom i resursima te vizualizaciju statističkih podataka. 

Osnovna zamisao ovog projekta je stvoriti multifunkcionalni sustav koji će integrirati sve ključne aspekte upravljanja vrtićem. Primjenom najnovijih tehnoloških dostignuća, uključujući C# programski jezik, Visual Studio, Windows Forms i ADO.NET, projekt će rezultirati razvojem intuitivnog i korisnički prihvatljivog softverskog sučelja koji će olakšati upravljanje i povećati efikasnost svakodnevnih operacija u vrtićima.

# 2. Osobni podaci

Ime i prezime | E-mail adresa (FOI) | JMBAG | Github korisničko ime 
------------  | ------------------- | ----- | --------------------- 
Matej Banović | mbanovic21@student.foi.hr | 0016154542 | mbanovic21

# 3. Plan projekta
## 3.1. Metodološki pristup

Za razvoj softverskog rješenja za dječji vrtić, odabrali smo **inkrementalni pristup**. Ovaj metodološki pristup karakterizira postupno dodavanje novih funkcionalnosti kroz seriju manjih, upravljivih koraka, što nam omogućuje visoku razinu fleksibilnosti i prilagodljivosti tijekom cijelog procesa razvoja. Svaki inkrement u razvoju fokusira se na implementaciju određenog skupa funkcionalnosti, omogućujući nam da kontinuirano testiramo i evaluiramo napredak softvera.

Ova metoda pruža nekoliko ključnih prednosti. Prvo, olakšava nam prilagodbu promjenama u zahtjevima korisnika ili tržišnim uvjetima, što je posebno važno u dinamičnom okruženju kao što je upravljanje dječjim vrtićem. Drugo, omogućuje ranije isporuke radnih verzija softvera, što znači da korisnici mogu početi koristiti osnovne funkcionalnosti softvera dok se daljnji razvoj odvija. To također olakšava prikupljanje povratnih informacija od krajnjih korisnika, što može biti ključno za usmjeravanje daljnjeg razvoja.

Tijekom razvoja, redovito ćemo provoditi sastanke s timom kako bismo pregledali napredak i planirali buduće aktivnosti. Ovo će osigurati da su svi članovi tima usklađeni s projektom i da se bilo kakve promjene u planu ili zahtjevima učinkovito komuniciraju. Svakom inkrementu će prethoditi detaljna analiza kako bi se osiguralo da su ciljevi jasni i da svaki korak doprinosi krajnjem cilju stvaranja robusnog, korisnički prijateljskog softverskog rješenja za dječji vrtić.

## 3.2. Terminski plan projekta
Terminski plan projekta za razvoj softvera za praćenje rada dječjeg vrtića usmjeren je na postizanje definiranih ciljeva unutar postavljenih rokova. Plan je strukturiran na temelju inkrementalnog pristupa razvoju, uzimajući u obzir specifične zahtjeve i rokove projekta. 

***
**Početna Faza (do 03.12.2023.)**
***
#### Priprema i planiranje projekta
* Formiranje tima i definiranje uloga (1 tjedan)
* Izrada početnog projektnog plana (2 tjedna)
* Uspostava razvojnog okruženja (1 tjedan)
#### Razvoj i dokumentacija
* Analiza zahtjeva i specifikacija (2 tjedna)
* Početak razvoja temeljne arhitekture i dizajna (3 tjedna)
* Izrada početne verzije tehničke dokumentacije (2 tjedna)
* Unos početnih zadataka u GitHub Projects i Issues (1 tjedan)
#### **Prva provjera (do 03.12.2023.)**
* Pregled i ažuriranje projektnog plana
* Pregled i ažuriranje tehničke i provedbene dokumentacije
* Prikaz prototipa ili djelomične implementacije

![image](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/assets/126493500/c5ae071d-23e0-4a04-9c92-34e1e0c36f87)

***
**Razvojna Faza (04.12.2023. - 15.01.2024.)**
***
#### Iterativni razvoj
* Kontinuirana implementacija i testiranje novih funkcionalnosti (5 tjedana)
* Redoviti sastanci tima i ažuriranje dokumentacije (tijekom cijelog perioda)
* optimizacija (tijekom cijelog perioda)
#### Finalizacija projekta (posljednja 2 tjedna)
* Završni testovi i ispravci grešaka
* Finalizacija svih projektnih dokumentacija
* Priprema za predaju i demonstraciju konačnog rješenja
#### **Završna predaja (do 15.01.2024.)**
* Završna provjera koda i dokumentacije
* Priprema konačne verzije softvera i dokumentacije za predaju
* Predaja konačnog softverskog rješenja i pripadajuće dokumentacije na GitHub

![image](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/assets/126493500/b2bf01fc-651e-436b-93de-e1304c2b300a)

***

 Ključne točke:

- Redovito praćenje napretka i prilagodba plana prema potrebi
- Aktivna komunikacija unutar tima i s dionicima projekta
- Održavanje fokusa na kvaliteti i funkcionalnosti softvera

Ovaj terminski plan osigurava strukturirani pristup razvoju, omogućujući učinkovitovitu navigaciju kroz različite faze projekta, uz stalno praćenje napretka i prilagodbu plana prema razvojnim zahtjevima i rokovima.

## 3.3. Zaduženja članova tima

![image](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/assets/126493500/29e701ea-ed70-42ef-93e4-14a91034bdf9)

#### F04: Kreiranje i pregled rasporeda za zaposlenike

* Razvoj i održavanje sustava za planiranje i pregled rasporeda rada zaposlenika.

* Integracija s ostalim funkcionalnostima za optimizaciju radnog procesa.

#### F07: Kreiranje i distribucija obavijesti za roditelje i zaposlenike

* Implementacija sustava za automatsko kreiranje i slanje obavijesti.

* Upravljanje komunikacijskim kanalima između vrtića, roditelja i zaposlenika.

#### F09: Izrada izvještaja

* Razvoj funkcionalnosti za generiranje izvještaja u PDF formatu.

* Održavanje sustava izvještavanja i osiguranje njegove usklađenosti s potrebama korisnika.

![image](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/assets/126493500/be1c322b-2b58-446a-8ce3-1410f3a49d27)

#### F02: Upisivanje djece

* Razvoj funkcionalnosti za upisivanje djece u vrtić.

* Upravljanje bazom podataka i sigurnosnim aspektima vezanim za dječje podatke.

#### F11: Upravljanje opremom i resursima

* Implementacija sustava za upravljanje opremom i resursima vrtića.

* Praćenje inventara i analiza potreba za nabavkom.

#### F12: Grafički prikaz statističkih podataka

* Integracija statističkih alata s ostalim modulima sustava.

![image](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/assets/126493500/6253b9a5-d206-436c-8531-6c1224fb622a)

#### F01: Prijavljivanje i registriranje zaposlenika u sustav

* Razvoj i implementacija funkcionalnosti prijave i registracije za zaposlenike.

* Osiguravanje sigurnosti i povjerljivosti pristupnih podataka.

#### F03: Administriranje zaposlenika i djece

* Razvoj i održavanje sustava za upravljanje korisničkim računima.

* Nadzor nad pravima pristupa i sigurnosnim politikama.

#### F06: Evidentiranje dolazaka djece

* Implementacija i održavanje modula za praćenje prisutnosti djece.

* Osiguravanje točnosti i pouzdanosti evidencije dolazaka.


![image](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/assets/126493500/6ab8bc59-3cad-47c8-a23c-c26d20d82b2a)

#### F05: Kreiranje rasporeda aktivnosti

* Implementacija i upravljanje rasporedima aktivnosti unutar vrtića.

* Koordinacija s osobljem vrtića za učinkovito planiranje aktivnosti.

#### F08: Vrednovanje djece bilješkom

* Razvoj sustava za bilježenje i praćenje napretka djece.

* Integracija s modulom za izvještavanje i analizu podataka.

#### F10: Otvaranje i upravljanje vrtićkom godinom

* Razvoj i održavanje funkcionalnosti za upravljanje vrtićkim godinama.

* Koordinacija s administracijom vrtića za planiranje i implementaciju godišnjih aktivnosti.



## 3.4. Izračun troškova

Izračun troškova za projekt razvoja softvera za praćenje rada dječjeg vrtića uključuje različite aspekte financiranja projekta, od ljudskih resursa do softverskih alata i infrastrukture. Ovdje je detaljan pregled procjene troškova:<br>

**1. Ljudski resursi**

* Razvojni Tim (Programeri, Dizajneri, Tester Kvalitete, itd.):

  * Satnica: X€ po satu

  * Ukupno radnih sati: Y sati

 Ukupni trošak za razvojni tim: X€ * Y = $[Iznos]

* Voditelj Projekta
  * Satnica: A€ po satu

  * Ukupno radnih sati: B sati

Ukupni trošak za voditelja projekta: A€ * B = $[Iznos]

**2.Softverski Alati i Licencije**
* Razvojni Alati (Visual Studio, GitHub, itd.): €[Cijena]


**3. Infrastruktura**
* Serveri i Hosting:

  *  Cijena po mjesecu: €D

  * Ukupno trajanje projekta: E mjeseci
Ukupni trošak za servere i hosting: €D * E = $[Iznos]


* Oprema (Računala, Periferije): €[Cijena]


* Ostali troškovi:
  * Obuka i Edukacija Timova: €[Cijena]
  * Putni i Administrativni Troškovi: €[Cijena]
  * Rezerva za Nepredviđene Troškove: €[Cijena] (preporuka 15-20%)


***
Ukupni troškovi:

**Ukupno Ljudski Resursi: €[Iznos]**

**Ukupno Softverski Alati i Licencije: €[Iznos]**

**Ukupno Infrastruktura: €[Iznos]**

**Ukupno Ostali Troškovi: €[Iznos]**

***

#### UKUPNO: €[IZNOS]


***


## 3.5. Ponuda naručitelju

**Naziv projekta: Preschool Managment Software**

**Izvođač projekta:<br>** Matej Banović

**Opis:** 
Ovaj projekt predstavlja razvoj inovativnog softverskog rješenja namijenjenog za učinkovito upravljanje i praćenje svih ključnih 
aspekata rada dječjeg vrtića. Naš pristup integrira najnovije tehnološke trendove s potrebama dječjeg vrtića, pružajući
personalizirano i sigurno korisničko iskustvo.

**Ključne funkcionalnosti:**
Projekt razvoja softvera za praćenje rada dječjeg vrtića uključuje niz ključnih funkcionalnosti koje su dizajnirane da poboljšaju i olakšaju svakodnevno upravljanje vrtićem. Ove funkcionalnosti omogućuju sigurniji i učinkovitiji rad, kao i poboljšanu komunikaciju između vrtića i roditelja.
- Prijavljivanje i registriranje zaposlenika <br>
Ova funkcionalnost osigurava da se svi zaposlenici mogu sigurno prijaviti i registrirati u sustavu. Koristi se set pristupnih podataka dodijeljenih prilikom zapošljavanja, a administratori imaju poseban proces za prvu prijavu, što garantira dodatnu razinu sigurnosti.

- Upisivanje djece <br>
Efikasan digitalni proces upisa omogućuje jednostavno i sigurno upisivanje djece u vrtić. Sustav automatski dodjeljuje jedinstveni identifikacijski broj svakom djetetu i pohranjuje sve relevantne informacije.

- Administriranje zaposlenika i djece <br>
Pruža administratorima potpunu kontrolu nad korisničkim računima zaposlenika i djece, uključujući mogućnost stvaranja, uređivanja, i brisanja računa, kao i definiranje prava pristupa.

- Kreiranje i pregled rasporeda <br>
Ovaj modul omogućava administratorima i zaposlenicima planiranje i pregled rasporeda rada. Uključuje alate za izradu specifičnih radnih smjena i termina, kao i funkcionalnost za automatsko generiranje rasporeda.

- Evidencija dolazaka djece <br>
Ova funkcionalnost omogućava precizno praćenje prisutnosti djece, što je ključno za sigurnost i pouzdanost njihove prisutnosti u vrtiću.

- Komunikacija s roditeljima <br>
Sustav omogućuje automatsko kreiranje i slanje obavijesti roditeljima, što uključuje važne informacije o događanjima, napretku djece, i drugim relevantnim temama.

Sve ove funkcionalnosti zajedno čine robustan i sveobuhvatan sustav koji ne samo da unaprjeđuje upravljanje vrtićem, već i povećava zadovoljstvo roditelja i osoblja kroz poboljšanu transparentnost i efikasnost operacija.

**Prednosti našeg rješenja:** <br>
Naš projekt razvoja softvera za praćenje rada dječjeg vrtića nudi brojne prednosti koje će značajno poboljšati efikasnost, sigurnost i kvalitetu usluga unutar vrtića. Ove prednosti su ključne za modernizaciju i optimizaciju svakodnevnih operacija vrtića, te uključuju:
- Povećana efikasnost operacija: <br>
Implementacijom ovog softvera, procesi unutar vrtića postaju digitalizirani i automatizirani, što smanjuje potrebu za ručnim i papirološkim radom. To omogućuje osoblju da se više usredotoči na pedagoški rad i interakciju s djecom, umjesto na administrativne zadatke.

- Visoka razina sigurnosti podataka:<br>
Softver je dizajniran s naglaskom na sigurnost podataka, štiteći tako osjetljive informacije o djeci, roditeljima i zaposlenicima. Ovo uključuje sigurno pohranjivanje podataka, šifriranje komunikacije i stroge protokole pristupa.

- Transparentnost i bolja komunikacija: <br>
Sustav omogućuje jasnu i otvorenu komunikaciju između vrtića i roditelja. Automatizirane obavijesti i izvještaji o napretku i aktivnostima djece osiguravaju da su roditelji redovito informirani i uključeni u odgojno-obrazovni proces.

- Prilagodljivost individualnim potrebama: <br>
Razumijemo da svaki vrtić ima svoje jedinstvene potrebe i izazove. Stoga je naš softver dizajniran s mogućnošću prilagodbe funkcionalnosti i sučelja kako bi se najbolje odgovorilo na specifične zahtjeve i preferencije svakog vrtića.

- Podrška i održavanje: <br>
Pružamo kontinuiranu tehničku podršku i održavanje softvera kako bi se osiguralo njegovo nesmetano funkcioniranje. Redoviti update-i i nadogradnje osiguravaju da se softver stalno razvija i prilagođava promjenjivim zahtjevima i tehnološkim trendovima.


**Financijski aspekti**

- Ukupni troškovi projekta: €[Ukupni Iznos]

- Uvjeti plaćanja: Fleksibilni plan plaćanja prilagođen potrebama naručitelja.

- Dodatne usluge: Opcije održavanja i tehničke podrške.


**Završna napomena**
Naš tim je predan pružanju visokokvalitetnog softverskog rješenja koje će unaprijediti svakodnevno funkcioniranje Vašeg dječjeg vrtića. Izražavamo spremnost za daljnje razgovore i prilagodbe projekta sukladno Vašim specifičnim potrebama.


***

**Kontakt informacije**:

Matej Banović, voditelj

mbanovic21@student.foi.hr

+385992361810

# 4. Izvješća o provedbi

# 5. Specifikacija korisničkih/softverskih zahtjeva

## 5.1. Uvod

### 5.1.1. Svrha

Ovaj dokument predstavlja dubinsku analizu specifičnosti softverskog rješenja osmišljenog za precizno praćenje svakodnevnih aktivnosti dječjeg vrtića. Razvijen je s ciljem pružanja temelja projekt menadžerima, koji će koordinirati razvojni tim, programerima odgovornima za implementaciju sofisticiranog softvera, dizajnerima koji će oblikovati sučelje prilagođeno korisnicima, te vlasnicima vrtića i njihovim zaposlenicima koji će temeljito testirati i ocijeniti svaki aspekt softverskog rješenja. Suština dokumenta leži u preciznom definiranju zahtjeva, pružajući članovima tima jasno i zajedničko razumijevanje duboko usađenih ciljeva projekta.

Dokument je koncipiran prema uzoru na dokument sa kolegija Programsko inženjerstvo - "_Model praćenja APP - Korisnički zahtjevi_", pridržavajući se strukture preporučene u "_IEEE 830-1998 Recommended Practice for Software Requirements Specifications_".

### 5.1.2. Opseg

_Preschool Management Software v1.0_ predstavlja inovativno rješenje usmjereno na poboljšanje i optimizaciju operacija u vrtićkim ustanovama. Osnovne funkcionalnosti softvera uključuju prijavljivanje i registriranje zaposlenika u sustav, upisivanje djece, administriranje zaposlenika i djece, kreiranje i pregled rasporeda za zaposlenike, kreiranje rasporeda aktivnosti, evidentiranje dolazaka djece, te kreiranje i distribuciju obavijesti za roditelje i zaposlenike.

Softver ima ambicioznu svrhu zamijeniti trenutni sustav rukovanja podacima, koji se oslanja na tradicionalne metode i ručno vođenje evidencija. Kroz svoje funkcionalnosti, softver pruža sveobuhvatan pregled zaposlenika, djece i ključnih informacija, s naglaskom na unaprjeđenje komunikacije između vlasnika vrtića, zaposlenika i roditelja.

Administratorima vrtića omogućuje dodavanje, praćenje i učinkovito upravljanje zaposlenicima i djecom, čime se osigurava kontrola i sigurnost pristupa osjetljivim podacima. Suvremeno korisničko sučelje olakšava vođenje evidencije o osoblju, omogućujući brz i jednostavan pristup informacijama o radnicima, radnim satima i osobnim podacima. Softver također omogućuje definiranje različitih razina pristupa kako bi se osigurala odgovarajuća hijerarhija u očuvanju privatnosti i sigurnosti podataka.

Dodatno, softver pruža funkcionalnosti poput vrednovanja djece bilješkom, izrade izvještaja, otvaranja i upravljanja vrtićkom godinom, upravljanja opremom i resursima, te grafičkog prikaza statističkih podataka. Automatizira komunikaciju zadataka zaposlenicima, uključujući automatsko kreiranje rasporeda za svakog zaposlenika. Svaki zaposlenik ima uvid u vlastiti raspored s informacijama o vremenu i lokaciji obavljanja aktivnosti, suradnicima i vrsti usluge, te ima mogućnost pojedinačne prijave vremena početka i završetka obavljanja usluge.

Osim toga, softver pruža podsjetnike roditeljima i zaposlenicima o nadolazećim aktivnostima nekoliko dana, te posljednji podsjetnik dan prije dogovorenog termina. Unaprjeđuje organizaciju i rad vrtića, pruža raznolike izvještaje o obavljenim aktivnostima, povećava broj djece i roditelja, preciznije procjenjuje vrijeme potrebno za zadatke te prati napredak u radu zaposlenika. Sposobnost učinkovitog praćenja i upravljanja poslovnim procesima olakšava administratorima fokus na druge aspekte poslovanja, koristeći svoje vrijeme i resurse na najproduktivniji način.

U konačnici, _Preschool Management Software v1.0_ ne samo da ima ambiciju transformirati način vođenja vrtićkih ustanova, već i unaprijediti iskustvo roditelja, zaposlenika i, prije svega, djece. Ovaj nezamjenjiv alat pridonosi boljoj organizaciji, povećava efikasnost i kvalitetu pružanja usluga u vrtićima, istovremeno smanjujući stres i povećavajući zadovoljstvo svih dionika uključenih u proces vođenja vrtića.

### 5.1.3. Definicije, akronimi, skraćenice

* **_Inkrementalni pristup_** - postupno dodavanje funkcionalnosti kroz manje, funkcionalno potpune dijelove radi brže isporuke i ranog povratka korisnika. Smanjuje rizik i omogućuje korisnicima korist od dijelova softvera prije potpune izgradnje.

* **_Preschool Management Software v1.0_** - inovativni softver osmišljen kao programsko rješenje na zadanu problemsku domenu i zahtjeve vrtića

* **_Tradicionalne metode_** - manualno vođenje bilješki i upravljanje podacima pomoću papirnatih dokumenata ili drugih analogno-baziranih sustava

* **_Dodavanje korisnika u sustav_** - softverska opcija kojom isključivo administrator ima mogućnost dodavanja osobnih podataka  budućeg korisnika softvera u softverski sustav, primjerice dodavanje zaposlenikovih podataka prilikom zapošljavanja.

* **_Osjetljivi podaci_** - obuhvaćaju privatne informacije koje zahtijevaju posebnu zaštitu, uključujući osobne identifikacijske podatke i medicinske informacije, radi očuvanja privatnosti pojedinaca i sprječavanja neovlaštenog pristupa.

* **_GDPR (hrv. Opća uredba o zaštiti podataka)_** - zakon Europske unije koji regulira prikupljanje, obradu i pohranu osobnih podataka građana EU radi zaštite njihove privatnosti i prava na kontrolu nad vlastitim podacima. GDPR postavlja standarde za organizacije u vezi s transparentnošću, sigurnošću i pravilnim postupanjem s osobnim podacima.

### 5.1.4. Reference

1. _“830-1998 - IEEE Recommended Practice for Software Requirements Specifications.”_ IEEE, 1998. [Online]. <br> Dostupno na: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

2. Dokument osnova izrade GitHub Wiki stranica _"GitHub Wiki"_ objavljen na moodle-u. <br> Dostupno na:
https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/GitHub%20Wiki.pdf

3. Dokument _"Smjernice za izradu dokumentacije"_ objavljen na moodle-u. <br> Dostupno na:
https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/Smjernice%20za%20izradu%20dokumentacije.pdf

4. Dokument _"Upravljanje projektima na GitHubu"_ objavljen na moodle-u. <br> Dostupno na:
https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/Upravljanje%20projektima%20na%20GitHubu.pdf

### 5.1.5. Struktura dokumenta

U nastavku dokumenta započinje se s definiranjem perspektive proizvoda, naglašavajući okruženje u kojem će softver funkcionirati i integrirati s postojećim sustavima. Nakon toga, fokus se usmjerava na ključne funkcionalnosti proizvoda, pružajući detaljan opis zadaća poput praćenja prisutnosti, upravljanja osobljem, kreiranja rasporeda i komunikacije s roditeljima. Ovo stvara osnovu za tehnički dizajn.

Karakteristike korisnika detaljno identificiraju uloge i ovlasti različitih korisničkih skupina, što će informirati dizajn korisničkog sučelja. Ograničenja i pretpostavke definiraju faktore koji će utjecati na dizajn i implementaciju, uz razmatranje financijskih, tehničkih i drugih ograničenja.

Funkcionalni zahtjevi precizno opisuju sve funkcije koje softver mora pružiti, osiguravajući jasnoću tijekom implementacije. Nefunkcionalni zahtjevi dalje specificiraju izgled, upotrebljivost, performanse, sigurnost i privatnost, postavljajući standarde za kvalitetu proizvoda.

Skice zaslona vizualno prikazuju očekivani izgled korisničkog sučelja, pridonoseći boljem razumijevanju dizajna. Dizajn softverskog sustava detaljno opisuje arhitekturu, strukturu i odnose komponenata sustava, koristeći dijagrame razreda i baza podataka.

Podaci o testiranju definiraju planove i scenarije testiranja, dok se odjeljak o podešavanju razvojne okoline bavi postavljanjem uvjeta za učinkovit razvoj i testiranje. Plan uvođenja programa u rad razrađuje korake migracije i edukacije korisnika, a korisnička dokumentacija pruža informacije za samostalno korištenje softvera.

## 5.2. Općeniti opis

### 5.2.1. Perspektiva proizvoda

_Preschool Management Software v1.0_ je inovativno i potpuno samostalno softversko rješenje koje se izdvaja u svojoj sposobnosti autonomnog upravljanja dječjim vrtićem, bez potrebe za integracijom s drugim većim sustavima. Osnovna svrha ovog softvera je pružiti učinkovito vođenje vrtića, istovremeno pružajući korisnicima slobodu rada bez suvišnih vanjskih ovisnosti.

_Preschool Management Software v1.0_ koristi online server za pohranu podataka o radnicima, djeci i roditeljima vrtića. Ova online baza podataka omogućuje centralizirani pristup informacijama, čime se olakšava upravljanje podacima iz različitih lokacija. Ovakva konfiguracija ne samo da unaprjeđuje dostupnost informacija nego i optimizira cjelokupno vođenje vrtića, stvarajući sigurno i praktično okruženje.

Ono što _Preschool Management Software v1.0_ čini posebnim je njegova potpuna neovisnost - nije dio većeg sustava i ne zahtijeva složena sučelja s drugim sustavima. Sposobnost autonomnog upravljanja svim ključnim aspektima dječjeg vrtića čini ga intuitivnim i praktičnim rješenjem za vrtićke organizacije koje žele pojednostaviti svoje operacije.

_Preschool Management Software v1.0_ predstavlja platformu koja kombinira samostalnost, sigurnost podataka putem online servera te intuitivnost u upravljanju informacijama o radnicima, djeci i roditeljima dječjeg vrtića.

### 5.2.2. Funkcije proizvoda

* Softver će omogućiti korisnicima da unesu svoje pristupne podatke dodijeljene prilikom zapošljavanja te tako osigurati siguran pristup softveru

* Softver će omogućiti administratorima jednostavno i sigurno upisivanje djece u vrtić, pružajući podatke o djeci, kontakt informacije, medicinske informacije i druge relevantne podatke.

* Softver će omogućiti administratorima potpunu kontrolu nad korisnicima u sustavu odnosno nad zaposlenicima i upisanom djecom u vrtiću.

* Softver će omogućiti administratorima detaljno planiranje, kreiranje i pregledavanje rasporeda rada u dječjem vrtiću.

* Softver će omogućiti zaposlenicima stvaranje vlastitog rasporeda i upravljanje istim odnosno kreiranje rasporeda svih aktivnosti i obveza unutar vrtića tijekom odabranog dana.

* Softver će omogućiti evidenciju dolazaka djece u vrtić.

* Softver će omogućiti administratorima izradu obavijesti namijenjenih roditeljima čija su djeca dio sustava, kao i zaposlenicima, uz korištenje strukturiranih obrazaca ili formulara.

* Softver će omogućiti osoblju vrtića da sustavno bilježi i prati napredak i ponašanje svakog djeteta.

* Softver će omogućiti  generiranje i preuzimanje izvještaje u PDF formatu.

* Softver će omogućiti administratorima kontrolu i upravljanje vrtićkim godinama, slično konceptu školskih i akademskih godina.

* Softver će omogućiti zaposlenicima učinkovito praćenje i upravljanje svom opremom, igračkama, knjigama i drugim ključnim resursima unutar vrtića.

* Softver će omogućiti administratorima da generiraju i prikažu grafičke prikaze statističkih podataka.


### 5.2.3. Karakteristike korisnika

**Administrator:**
Administratori su ključni korisnici softverskog rješenja za dječji vrtić. Očekuje se da imaju visoku razinu tehničke pismenosti i poznavanja rada s računalima. Njihova uloga obuhvaća širok spektar zaduženja, uključujući stvaranje, uređivanje i brisanje korisničkih računa zaposlenika i djece, definiranje prava pristupa, upravljanje vrtićkim godinama te kontrolu i upravljanje opremom i resursima vrtića. Administratori imaju ovlasti za kreiranje i pregledavanje izvještaja, što ih čini ključnim za donošenje informiranih odluka o funkcioniranju vrtića.

**Odgajateljice:**
Odgajateljice su svakodnevni korisnici softverskog rješenja, čija je glavna odgovornost skrb i obrazovanje djece. Očekuje se da imaju srednju razinu tehničke pismenosti i iskustva s računalima. Njihove uloge uključuju evidentiranje dolazaka djece, stvaranje i pregledavanje rasporeda aktivnosti te vrednovanje djece bilješkom. Odgajateljice koriste softver redovito, često tijekom dana, kako bi pratile i ažurirale informacije o djeci te komunicirale s roditeljima putem sustava. Njihove ovlasti su prilagođene specifičnim zadacima skrbi za djecu, uz fokus na praćenju napretka i ponašanja svakog djeteta.


### 5.2.4. Ograničenja

**Aspekti problemske domene:** <br>
_**Zakonski i korporativni propisi:**_
Softversko rješenje za vrtić mora poštovati važeće zakonske propise, s naglaskom na zaštiti privatnosti podataka djece i zaposlenika. Ključna je potreba za usklađenošću s Općom uredbom o zaštiti podataka (GDPR), što zahtijeva implementaciju posebnih sigurnosnih i transparentnosti mjera u rukovanju osjetljivim informacijama.
_**Sigurnosna kritičnost aplikacije:**_
Budući da softver sadrži osjetljive informacije o djeci, njegova sigurnosna razina mora zadovoljiti visoke standarde kako bi spriječila neovlaštene pristupe podacima. Ova sigurnosna kritičnost postaje posebno važna s obzirom na povjerljivost medicinskih podataka i drugih informacija o djeci.

**Aspekti samog rješenja:** <br>
_**Hardverska ograničenja:**_
Softver treba biti optimiziran i prilagođen tako da ne postavlja prevelike zahtjeve na hardverske resurse. Ovo je važno kako bi se osiguralo široku dostupnost i funkcionalnost softvera, posebno uzimajući u obzir da bi se softver mogao koristiti na različitim uređajima s različitim hardverskim specifikacijama.
_**Sigurnosne politike:**_
Implementacija strojnih i programskih sigurnosnih politika ključna je prilikom pristupa osobnim podacima. Ovo uključuje snažno upravljanje identitetom i pristupom, osiguravajući da samo ovlaštene osobe imaju pristup određenim informacijama. Sustav treba podržavati autentifikaciju, autorizaciju i praćenje aktivnosti kako bi spriječio i otkrio moguće sigurnosne prijetnje.


### 5.2.5. Pretpostavke i ovisnosti

**Otvorena pitanja:** <br>
_**Promjene u pedagoškim smjernicama**_: Ako dođe do promjena u pedagoškim smjernicama ili pristupima obrazovanju djece predškolske dobi, moglo bi biti potrebno prilagoditi funkcionalnosti softverskog rješenja kako bi se odrazile nove metode ili zahtjevi.
Suradnja s drugim institucijama: Ako dođe do promjena u suradnji s drugim institucijama, poput škola, zdravstvenih ustanova ili lokalnih vlasti, mogu se pojaviti nove integracijske ili suradničke potrebe koje treba uzeti u obzir u razvoju softvera.


### 5.2.6. Ostalo

Nije potrebno deklarirati bilo kakve dodatne aspekte.