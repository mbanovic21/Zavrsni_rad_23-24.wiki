## 5.3. Funkcionalni zahtjevi

| Identifikator   | F01 |
| --------------- | ---- |
| **Zahtjev**         | Sustav će omogućiti prijavljivanje i registriranje zaposlenika uz primjenu sigurnosnih protokola. Ova funkcionalnost uključuje stvaranje korisničkih računa za nove zaposlenike, omogućujući im pristup sustavu prema dodijeljenoj ulozi (npr. administrator, učitelj). Također, sustav će podržavati proces prijave postojećih zaposlenika, koristeći sigurne metode autentifikacije. Svaki korisnički račun će imati jedinstveno korisničko ime i lozinku.Osim toga, sustav će automatski prilagoditi razinu pristupa i funkcionalnosti unutar aplikacije ovisno o ulozi i ovlastima korisnika, čime se osigurava pravilna raspodjela pristupa i odgovornosti unutar sustava.  |
| **Obrazloženje**    | <p align="justify">Ovaj zahtjev je ključan za održavanje visoke razine sigurnosti unutar sustava za upravljanje dječjim vrtićem. Siguran proces prijave i registracije osigurava da samo ovlašteni korisnici imaju pristup osjetljivim informacijama i funkcionalnostima sustava. To uključuje zaštitu osobnih podataka zaposlenika i djece, kao i pristup administrativnim značajkama. Administratori imaju poseban proces prve prijave u sustav kako bi osigurali sigurnost i jednostavnost stvaranja korisničkog računa. Ovaj proces ne samo da sprječava neautorizirani pristup podacima, već i osigurava da svaki korisnik sustava ima prilagođen pristup sukladno svojoj ulozi i odgovornostima. Dodatno, ovaj proces doprinosi usklađenosti s pravnim i regulatornim zahtjevima vezanim za zaštitu podataka, što je od izuzetne važnosti u radu s djecom i njihovim osobnim podacima. Ova funkcionalnost također olakšava praćenje aktivnosti unutar sustava, pružajući jasnu evidenciju o korisničkim sesijama i pristupima, što je ključno za praćenje i rješavanje bilo kakvih sigurnosnih pitanja.</p> |
| **Način provjere**  | <p align="justify">Test prijave i registracije s provjerom sigurnosnih protokola. Testiranje će uključivati provjeru ispravnosti autentifikacijskih podataka </p> |
| **Prioritet [1-5]** | 1 |
| **Izvor**           | Zahtjev od upravitelja vrtića |


| Identifikator   | F02 |
| --------------- | ---- |
| **Zahtjev**         | Upisivanje djece |
| **Obrazloženje**    | <p align="justify">Sustav treba omogućiti administratorima siguran i jednostavan unos podataka o djeci koja se upisuju u vrtić. Svako dijete će imati vlastiti profil koji uključuje osnovne informacije, kontaktne podatke, medicinske podatke te druge relevantne informacije o djetetu. Prilikom unosa, sustav će osigurati provjeru valjanosti podataka kako bi se spriječile pogreške u unosu.</p><p align="justify"> Administrator će moći pregledavati i ažurirati informacije o upisanoj djeci, uključujući izmjene u kontaktima, medicinskim uvjetima ili drugim relevantnim podacima. Osim toga, sustav će automatski generirati jedinstveni identifikator za svako dijete kako bi se olakšala jednostavna identifikacija i upravljanje podacima.</p> |
| **Način provjere**  | <p align="justify">Administrator vrtića će se prijaviti u sustav, unijeti podatke o djetetu, provjeriti valjanost unesenih podataka te potvrditi unos. Nakon toga će pregledati profil unesenog djeteta i ažurirati ga po potrebi.</p> |
| **Prioritet [1-5]** | 1 |
| **Izvor**           | Zaposlenici vrtića |


| Identifikator   | F03 |
| --------------- | ---- |
| **Zahtjev**         | <p align="justify">Sustav će omogućiti administriranje korisničkih računa zaposlenika i djece uz pridržavanje pravila o privatnosti i sigurnosnih standarda.Administriranje korisničkih računa zaposlenika i djece, uključujući kreiranje, ažuriranje, i brisanje računa, te dodjelu i upravljanje ulogama i pristupnim pravima. Ova funkcionalnost također uključuje upravljanje osobnim informacijama i pristupom podacima, pružajući različite razine pristupa ovisno o ulozi korisnika unutar vrtića. Administratori sustava će imati mogućnost pregleda i kontrole korisničkih računa, uključujući praćenje aktivnosti korisnika i reviziju sigurnosnih postavki. Sustav će također integrirati sigurnosne mehanizme za zaštitu privatnosti i osobnih podataka, posebno za djecu, te osigurati usklađenost s relevantnim pravnim i regulatornim standardima.</p> |
| **Obrazloženje**    | <p align="justify">Ova funkcionalnost je ključna za učinkovito i sigurno upravljanje vrtićem, omogućujući detaljno praćenje i upravljanje korisničkim računima. Administracija uključuje kreiranje, ažuriranje i brisanje računa, dodjelu specifičnih uloga i pristupnih prava, kao i praćenje aktivnosti korisnika unutar sustava. Posebna pažnja posvećena je zaštiti osobnih podataka, osobito onih koji se odnose na djecu, u skladu s pravnim normama i najboljim praksama zaštite podataka. Osim toga, sustav omogućuje segmentaciju pristupa temeljenu na ulogama, pružajući administratorima, odgajateljima i ostalom osoblju pristup samo onim područjima sustava koja su relevantna za njihove funkcije. Ova segmentacija pristupa ključna je za održavanje organizacijske strukture i efikasnosti, osiguravajući da svaki zaposlenik ima pristup alatima i informacijama potrebnim za obavljanje svojih zadataka, dok istovremeno ograničava pristup osjetljivim podacima.</p>  |
| **Način provjere**  | <p align="justify">Provjera kroz scenarije upravljanja korisničkim računima, uključujući dodjelu uloga, promjene pristupnih prava i testiranje sigurnosnih protokola.</p> |
| **Prioritet [1-5]** | 2 |
| **Izvor**           | Zahtjev od strane upravitelja vrtića |


| Identifikator   | F04 |
| --------------- | ---- |
| **Zahtjev**         |  Sustav će omogućiti administratorima i zaposlenicima detaljno planiranje, kreiranje i pregledavanje rasporeda rada u dječjem vrtiću. Administratorima će pružiti alat za izradu specifičnih radnih smjena i termina za svakog zaposlenika uz uzimanje u obzir individualnih preferencija i dostupnosti. Zaposlenicima će omogućiti pristup vlastitim rasporedima putem sučelja kako bi bili informirani o svojim obavezama i aktivnostima unaprijed. Također, sustav će automatski generirati rasporede na temelju definiranih parametara, pojednostavljujući proces planiranja i organizacije rada osoblja. |
| **Obrazloženje**    | <p align="justify">Ova funkcionalnost ima ključnu ulogu u olakšavanju kompleksnosti upravljanja radnim vremenom u dječjem vrtiću. Za administratore predstavlja efikasan alat za stvaranje, prilagodbu i nadzor radnih rasporeda, čime se postiže ravnoteža između individualnih preferencija zaposlenika, potreba vrtića i optimizacije resursa. Sposobnost automatskog generiranja rasporeda ubrzava proces planiranja, čime se osigurava optimalna organizacija rada, povećava efikasnost osoblja i poboljšava kvaliteta pruženih usluga. Za zaposlenike, omogućuje transparentnost i pravovremeno obavještavanje o radnim obavezama, što doprinosi njihovom zadovoljstvu i boljem upravljanju vlastitim vremenom.</p> |
| **Način provjere**  | <p align="justify">Provjera će se izvršiti putem testiranja sučelja sustava, fokusirajući se na funkcionalnosti izrade, uređivanja i pregleda rasporeda rada, te pristupa rasporedu za svakog zaposlenika. Testiranje će osigurati da sustav precizno implementira navedene značajke, pružajući korisnicima intuitivan i učinkovit alat za upravljanje rasporedima.</p> |
| **Prioritet [1-5]** | 2 |
| **Izvor**           | Zahtjev proizlazi iz analize potreba korisnika i zahtjeva uprave dječjeg vrtića, s ciljem poboljšanja organizacije rada i efikasnosti osoblja. |

| Identifikator   | F05 |
| --------------- | ---- |
| **Zahtjev**         | Sustav će omogućiti zaposlenicima stvaranje i upravljanje rasporedima svih aktivnosti i obveza unutar vrtića. Korisnici mogu definirati vremenske okvire, lokacije i odgovorne osobe za svaku aktivnost, uključujući nastavne satove, igre, obroke, i druge događaje. |
| **Obrazloženje**    | Ova funkcionalnost je ključna za postizanje transparentnosti u rasporedu aktivnosti za djecu i osoblje unutar vrtića. Omogućuje bolju organizaciju rada, olakšava komunikaciju među zaposlenicima te pridonosi učinkovitom planiranju dnevnih rutina unutar vrtića. |
| **Način provjere**  | Provjera ispunjenja zahtjeva može se izvršiti testiranjem mogućnosti stvaranja, uređivanja i brisanja rasporeda aktivnosti unutar sustava. Testni scenariji trebaju obuhvatiti definiranje vremenskih okvira i lokacija.  |
| **Prioritet [1-5]** | 3 |
| **Izvor**           | Zahtjev od strane upravitelja vrtića |

| Identifikator   | F06 |
| --------------- | ---- |
| **Zahtjev**         | <p align="justify">Sustav će omogućiti točno i pouzdano evidentiranje dolazaka i odlazaka djece iz vrtića, uz mogućnost praćenja vremena i datuma.Evidentiranje dolazaka djece u vrtić s preciznošću do minute, uključujući zabilježavanje vremena dolaska i odlaska svakog djeteta. Sustav će podržavati automatsko evidentiranje dolazaka putem digitalnih uređaja ili ručni unos od strane osoblja. Osim toga, sustav će omogućavati pregled povijesti dolazaka i odlazaka, kao i generiranje izvještaja za potrebe planiranja i komunikacije s roditeljima.</p>  |
| **Obrazloženje**    | <p align="justify">Sustav će omogućiti točno i pouzdano evidentiranje dolazaka i odlazaka djece iz vrtića, uz mogućnost praćenja vremena i datuma. Točna evidencija dolazaka i odlazaka djece izuzetno je važna za sigurno i učinkovito upravljanje dječjim vrtićem. Ovaj zahtjev osigurava da vrtić ima precizne i ažurne informacije o prisutnosti djece, što je ključno za planiranje aktivnosti, nadzor nad sigurnošću djece te pružanje odgovarajuće skrbi. U slučaju hitne situacije, pouzdani podaci o prisutnosti djece omogućuju brzu i učinkovitu reakciju osoblja vrtića. Osim toga, redovito evidentiranje dolazaka i odlazaka pomaže u komunikaciji s roditeljima, pružajući im redovite ažurirane informacije o prisutnosti njihovih djece u vrtiću. Implementacija ovog zahtjeva odražava predanost vrtića prema transparentnosti i odgovornosti u brizi o djeci, što dodatno jača povjerenje među roditeljima i institucijom.</p> |
| **Način provjere**  | <p align="justify">Testiranje sustava kroz simulaciju dolazaka i odlazaka djece, provjeravanje točnosti zabilježenih podataka i usporedba s ručno vođenim evidencijama. Testiranje će uključivati i provjeru funkcionalnosti u različitim scenarijima, kao što su dolasci i odlasci u vanrednim situacijama, kao i provjeru učinkovitosti sustava u izdavanju upozorenja ili obavijesti osoblju u slučaju neslaganja podataka</p> |
| **Prioritet [1-5]** | 1 |
| **Izvor**           | Zahtjev korisnika |

| Identifikator   | F07 |
| --------------- | ---- |
| **Zahtjev**         | Sustav će omogućiti administratorima izradu obavijesti namijenjenih roditeljima čija su djeca dio sustava, kao i zaposlenicima, uz korištenje strukturiranih obrazaca ili formulara. Obavijesti će se kreirati kako bi pružile važne informacije i distribuirati automatski putem e-maila. |
| **Obrazloženje**    | <p align="justify">Ova ključna funkcionalnost ima značajan utjecaj na poboljšanje komunikacije unutar dječjeg vrtića. Omogućuje administratorima da brzo i efikasno stvaraju obavijesti namijenjene roditeljima i zaposlenicima, koristeći strukturirane obrazce koji olakšavaju jasnoću i razumijevanje informacija. Za roditelje, ovo predstavlja sredstvo brze i precizne komunikacije s vrtićem, pružajući im važne informacije o događanjima, roditeljskim sastancima i drugim bitnim temama. Strukturirane obavijesti omogućuju roditeljima da jednostavno razumiju informacije i pravilno reagiraju na postavljena pitanja ili dostave tražene podatke.</p> <p align="justify">Za zaposlenike, ova funkcionalnost pojednostavljuje komunikaciju s administracijom, omogućujući brzo dijeljenje informacija o promjenama u rasporedu, specifičnim zadacima i drugim relevantnim temama. Strukturiranje obavijesti kao obrazaca dodatno pomaže u organizaciji informacija. Obje skupine korisnika, roditelji i zaposlenici, primit će obavijesti putem e-maila, što osigurava da su informirani i uključeni u relevantne aspekte rada dječjeg vrtića.</p> |
| **Način provjere**  | <p align="justify">Provjera će se sprovoditi kroz testiranje funkcionalnosti stvaranja, uređivanja i distribucije obavijesti putem sučelja sustava. Također će se testirati automatsko slanje obavijesti putem e-maila kako bi se potvrdila pravilna dostava informacija korisnicima. Ovim testiranjem osigurat će se da sustav precizno implementira i ispunjava navedene zahtjeve.</p> |
| **Prioritet [1-5]** | 4 |
| **Izvor**           | Zahtjev proizlazi iz identificirane potrebe za unaprjeđenjem komunikacije između vrtića, roditelja i zaposlenika, što je rezultat analize povratnih informacija korisnika i zahtjeva uprave dječjeg vrtića. |

| Identifikator   | F08 |
| --------------- | ---- |
| **Zahtjev**         | Sustav će omogućiti osoblju vrtića sustavno bilježenje i praćenje napretka i ponašanja svakog djeteta, uključujući unos i ažuriranje komentara i povratnih informacija vezanih uz djetetovu edukaciju i ponašanje. |
| **Obrazloženje**    |Ova funkcionalnost je ključna za pružanje sustavnog i personaliziranog praćenja razvoja svakog djeteta u vrtiću. Ove informacije koriste se za praćenje razvoja, pružaju roditeljima vrijedne informacije o djetetovom napretku te pomažu vrtiću u kontinuiranom poboljšanju programa i pristupa obrazovanju. Sustavna primjena ove funkcionalnosti osigurava kontinuirano praćenje i evaluaciju rada vrtića, što rezultira boljim iskustvom i sveobuhvatnim razvojem djece. |
| **Način provjere**  | Provjera ispunjenja zahtjeva može se postići testiranjem funkcionalnosti unosa, ažuriranja i brisanja bilješki o djetetovom napretku.  |
| **Prioritet [1-5]** | 3 |
| **Izvor**           |Zahtjev od strane odgojitelja i pedagoga u vrtiću |

| Identifikator   | F09 |
| --------------- | ---- |
| **Zahtjev**         | Sustav će omogućiti korisnicima, uključujući administratore i zaposlenike, generiranje i preuzimanje izvještaja u formatu PDF-a. Korisnici će moći pregledavati i generirati različite vrste izvještaja, kao što su evidencija prisutnosti, financijski izvještaji, raspored aktivnosti ili izvještaji o individualnoj djeci. Izvještaji će biti zaštićeni ulogom korisnika u sustavu, prilagođeni njihovim ovlastima, te neće biti vidljivi svim korisnicima. Automatsko formatiranje izvještaja u PDF dokumente omogućuje jednostavno pregledavanje i dijeljenje informacija, čuvajući pritom izvorni izgled i strukturu izvještaja. |
| **Obrazloženje**    | <p align="justify">Ova funkcionalnost ima za cilj unaprijediti pristup relevantnim informacijama za sve korisnike sustava. Omogućuje korisnicima, uključujući administratore, zaposlenike i roditelje, da brzo i jednostavno generiraju izvještaje u formatu PDF-a. Različite vrste izvještaja, poput evidencije prisutnosti, financijskih izvještaja i izvještaja o rasporedu aktivnosti, pružaju korisnicima širok spektar informacija prema njihovim potrebama i ulozi u sustavu. Ova funkcionalnost također osigurava sigurnost i pristup izvještajima samo onima koji imaju odgovarajuće ovlasti. Automatsko formatiranje u PDF omogućuje praktičnost u dijeljenju i čuvanju izvještaja, čime se pridonosi efikasnosti i organiziranosti rada vrtića.</p> |
| **Način provjere**  | <p align="justify">Provjera će uključivati testiranje mogućnosti korisnika da generiraju različite vrste izvještaja, pristupe izvještajima sukladno njihovim ovlastima te ih preuzmu u formatu PDF-a. Također će se provjeriti automatsko formatiranje izvještaja kako bi se osigurala očuvanost izvornog izgleda i strukture izvještaja. Testiranjem će se potvrditi da sustav ispravno implementira funkcionalnost generiranja i preuzimanja izvještaja.</p> |
| **Prioritet [1-5]** | 5 |
| **Izvor**           | Zahtjev proizlazi iz identificirane potrebe korisnika za brzim i pristupačnim generiranjem izvještaja, kako bi dobili relevantne informacije u formatu prikladnom za daljnje dijeljenje i pohranu. |

| Identifikator   | F10 |
| --------------- | ---- |
| **Zahtjev**         | Sustav će omogućiti administratorima kontrolu i upravljanje vrtićkim godinama, slično konceptu školskih i akademskih godina. Proces otvaranja nove vrtićke godine postaje olakšan i organiziran. |
| **Obrazloženje**    | Ova funkcionalnost je ključna za efikasno funkcioniranje vrtića, pružanje kvalitetnih usluga djeci i optimalno upravljanje resursima. Omogućuje administratorima stvaranje novih vrtićkih skupina za svaku godinu, prebacivanje postojećih skupina u novu godinu te obavljanje drugih relevantnih operacija. Precizno definiranje parametara, poput popisa vrtićkih skupina, povezivanje djece s odgovarajućim skupinama, pridonosi organizaciji rada u vrtiću. |
| **Način provjere**  | Provjera ispunjenja zahtjeva obuhvatit će testiranje mogućnosti otvaranja nove vrtićke godine, stvaranja i upravljanja skupinama te povezivanja djece s odgovarajućim godinama. Testni scenariji će uključivati i precizno definiranje parametara za svaku godinu. |
| **Prioritet [1-5]** | 1 |
| **Izvor**           | Zahtjev od strane administratora vrtića |

| Identifikator   | F11 |
| --------------- | ---- |
| **Zahtjev**         | Upravljanje opremom i resursima |
| **Obrazloženje**    | <p align="justify">Sustav treba omogućiti administratorima praćenje i evidenciju svake stavke opreme, uključujući informacije o broju, trenutačnom stanju, datumu nabave te o potrebama za održavanjem. Ovo će omogućiti transparentnost u upravljanju potrošnim materijalima, pružajući obavijesti o potrebi zamjene kada su resursi pri kraju ili su oštećeni.</p><p align="justify"> Dodatno, sustav će omogućiti analizu korištenja resursa kako bi administracija mogla bolje planirati budžet za nabavku nove opreme i resursa. Svaka stavka opreme bit će označena jedinstvenim identifikatorom radi lakšeg praćenja.</p> |
| **Način provjere**  | <p align="justify">Administrator će unijeti podatke o svakoj stavki opreme, uključujući informacije o stanju, datumu nabave i potrebama za održavanjem. Nakon unosa, sustav će automatski generirati obavijesti o potrebnoj zamjeni ili održavanju kada to postane relevantno.</p> |
| **Prioritet [1-5]** | 3 |
| **Izvor**           | Zaposlenici vrtića |


| Identifikator   | F12 |
| --------------- | ---- |
| **Zahtjev**         | Grafički prikaz statističkih podataka |
| **Obrazloženje**    | <p align="justify">Sustav treba omogućiti generiranje i prikaz grafičkih prikaza statističkih podataka povezanih s radom dječjeg vrtića. Ova funkcionalnost uključuje upotrebu različitih grafičkih elemenata poput grafikona, dijagrama i tablica kako bi se informacije prezentirale na vizualno privlačan način.</p><p align="justify"> Grafički prikazi će obuhvatiti statistike o broju upisane djece, prisutnosti, financijskim izvještajima, popunjenosti različitih odjela, te druge relevantne informacije. Ova funkcionalnost olakšava bolje razumijevanje i praćenje ključnih informacija, pridonosi donošenju odluka te pruža korisnicima vizualno privlačan način prezentacije podataka.</p> |
| **Način provjere**  | <p align="justify">Korisnici će pristupiti statističkim podacima putem sustava te pregledati različite grafičke prikaze kako bi provjerili relevantnost i točnost informacija. Također će testirati interaktivne funkcionalnosti grafičkih prikaza, kao što su filtriranje ili promjena vremenskog razdoblja.</p> |
| **Prioritet [1-5]** | 4 |
| **Izvor**           | Zaposlenici vrtića |

## 5.4. Nefunkcionalni zahtjevi

### 5.4.1. Izgled softvera
**NFZ-1** - Sustav će provoditi interakciju s korisnikom kroz grafičko sučelje.<br>
**NFZ-2** - Sustav će imati moderan stil grafičkog sučelja.

### 5.4.2. Upotrebljivost softvera
**NFZ-3** - Softver će ponuditi raznorazne mehanizme kojima će se smanjiti mogućnost pogreške prilikom unosa podataka. Primjerice, raznorazni padajući izbornici i javljanje greške ako se u prostor (textbox) za telefonski kontakt unese slovo, a ne broj. <br>

### 5.4.3. Performanse softvera
**NFZ-4** - Softver će imati mogućnost zaokruživanja numeričkih podataka na 4 decimale.<br>
**NFZ-5** - Softver će imati mogućnost prebacivanja podataka iz decimalnog dijela u postotke prilikom grafičkih prikazivanja podataka.<br>
**NFZ-6** - Sustav će osigurati simultano korištenje minimalno 4 korisnika.

### 5.4.4. Izvođenje softvera i okruženje
**NFZ-7** - Softver će biti kompatibilan sa operacijskim sustavom _Windows 7_ i novijim verzijama.

### 5.4.5. Sigurnost i privatnost
**NFZ-8** - Sustav će veliku pažnju posvetiti pravima korištenosti podataka zbog odrednice GDPR-a.<br>
**NFZ-9** - Sustav će isključivo zaposlenima u vrtiću omogućiti pristup.

## 5.5. Skice zaslona

[![Skica](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/Marta4.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/Marta4.jpeg)

[![Slojevi arhitekture](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/Marta3.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/Marta4.jpeg)


# 6. Dizajn softverskog sustava 
## Višeslojna arhitektura

<p align="center">
  <a href="https://github.com/mbanovic21/Zavrsni_rad_23-24/blob/master-docs/Documentation/Viseslojna_arhitektura.png">
    <img width="600" src="https://github.com/mbanovic21/Zavrsni_rad_23-24/blob/master-docs/Documentation/Viseslojna_arhitektura.png" alt="Slojevi arhitekture">
  </a>
</p>

<p align="center">
<strong>Slika 1:</strong> Slojevi arhitekture
</p>

Prikazana višeslojna arhitektura je tipičan primjer arhitekture zasnovane na slojevima u aplikacijama razvijenim u okviru .NET Framework-a. Ova arhitektura ima četiri glavna sloja, svaki s određenim odgovornostima:

1. **Presentation Layer:**
   - _**Vs Project: Windows Presentation Foundation (WPF)**_
   - _**Content: WPF + code behind**_
   - Sloj zadužen za korisničko sučelje (UI). Koristi Windows Presentation Foundation (WPF) za izgradnju korisničkog sučelja. Ovdje se nalazi kôd za ponašanje korisničkog sučelja, odnosno "code-behind". Ovaj sloj komunicira s Business Logic Layer-om kako bi dohvatio i prikazao podatke korisnicima ovisno o njihovim upitima i potrebama.

2. **Business Logic Layer:**
   - _**Vs Project: Class library (.NET Framework)**_
   - _**Content: WPF + code behind**_
   - Sloj poslovne logike aplikacije. Sadrži kôd koji upravlja poslovnim pravilima, obradom podataka i logikom aplikacije. Komunicira s Presentation Layer-om kako bi prenio informacije o poslovnoj logici i dohvatio podatke iz Data Access Layer-a. Također, ovaj sloj koristi Entity Layer za rad s entitetima podataka.

3. **Data Access Layer:**
   - _**Vs Project: Class library (.NET Framework)**_
   - _**Content: DbContext(EF) + Repositories**_
   - Sloj zadužen za pristup podacima i komunikaciju s bazom podataka. Koristi Entity Framework (EF) kao ORM (Object-Relational Mapping) alat za rad s bazom podataka. Sadrži DbContext koji predstavlja vezu s bazom podataka, te repositories (repozitorije) koji pružaju sloj apstrakcije za rad s entitetima.

4. **Entity Layer:**
   - _**Vs Project: Class library (.NET Framework)_**
   - _**Content: Entity classes**_
   - Sloj koji sadrži entitete ili modele podataka. Svaki entitet predstavlja objekt koji se koristi za prijenos podataka između Business Logic Layer-a i Data Access Layer-a. Ovaj sloj često uključuje POCO (Plain Old CLR Objects) klase koje predstavljaju entitete u bazi podataka.

Odnos referenciranja između slojeva:
- **Presentation Layer referencira:** _**Business Logic Layer**_ i _**Entity Layer**_.
- **Business Logic Layer referencira:**_** Data Access Layer**_ i _**Entity Layer**_.
- **Data Access Layer referencira:** _**Entity Layer**_.

Ovaj pristup omogućuje jasno odvajanje odgovornosti između slojeva, olakšava održavanje, testiranje i omogućuje fleksibilnost prilikom mijenjanja baze podataka ili tehnologija u određenim slojevima.

[![ERA model](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_Model.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_Model.png)

<p align="center">
<strong>Slika 1:</strong> ERA model
</p>

### 6.1. F01- Prijavljivanje i registriranje zaposlenika u sustav

[![Dijagram klasa - F01](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_FrmLogin.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_FrmLogin.drawio.png)

<p align="center">
<strong>Slika 2:</strong> Dijagram klasa - F01
</p>

<p align="justify">Centralna komponenta sustava je DatabaseContext, koji služi kao poveznica s bazom podataka, omogućavajući osnovne operacije poput povezivanja, odspajanja i izvršavanja SQL upita, dok istovremeno implementira IDisposable sučelje za upravljanje resursima. Model sloj se povezuje s DatabaseContext i sadrži skupove entiteta poput DbSet<User>, što omogućuje upravljanje korisničkim podacima unutar baze.
Korisnici su predstavljeni kroz User klasu koja sadrži osobne identifikacijske informacije kao što su ID, korisničko ime, lozinka i uloga. Ova klasa služi kao temelj za autentikaciju i autorizaciju unutar sustava. Na repository sloju, Repository je apstraktna klasa koja definira generički skup CRUD operacija za manipulaciju entitetima u bazi podataka, a UserRepository je specijalizacija koja pruža metodu getUserByUsernameAndPassword(). Ova metoda vraća kolekciju korisnika koja je IQueryable<User>, omogućujući efikasno pretraživanje korisnika na temelju njihovih akreditiva.
LoginService je servisna klasa koja implementira poslovnu logiku vezanu uz proces prijave. Unutar ove klase, metoda authenticateUser() služi za provjeru identiteta korisnika, dok determineUserRole() dohvaća ulogu korisnika nakon uspješne potvrde njegovog postojanja u bazi, vraća string odnosno sam naziv forme koja mu se otvara. Na korisničkom sučelju, FrmLogin forma sadrži korisnička tekstualna polja txtEmail i txtPassword te gumb btnLogin, omogućujući korisnicima da unesu svoje podatke za prijavu. Forma također uključuje metode poput Login() koja aktivira proces prijave koristeći LoginService, i loadFrm() koja upravlja učitavanjem i prikazom forme. Zajedno, ove komponente dijagrama formiraju slojevitu arhitekturu koja razdvaja pristup podacima od poslovne logike i korisničkog sučelja, čime se pojednostavljuje razvoj, testiranje i održavanje aplikacije. Veze između klasa jasno definiraju tok podataka i odgovornosti, omogućujući da se korisnički podaci sigurno prenose kroz sustav i da se korisnici efikasno autentificiraju i autoriziraju prema njihovim ulogama.</p>

[![Dijagram Slijeda - F01](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/loginmodel.jpg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/loginmodel.jpg)

<p align="center">
<strong>Slika x:</strong> Dijagram Slijeda - F01
</p>

Ovaj dijagram sekvenci opisuje proces prijave korisnika u sustav. Proces počinje kada korisnik unese korisničko ime i lozinku te klikne na gumb "Login" na formi za prijavu (FrmLogin).

1. Korisnik unosi korisničko ime i lozinku.
2. Korisnik klikne "Login", čime se pokreće proces autentifikacije.
3. FrmLogin prosleđuje unete podatke servisu zaduženom za korisnike (UserService).
4. UserService zatim poziva UserRepository kako bi dobio korisnika na osnovu unetog korisničkog imena i lozinke. UserRepository koristi klasu DataBaseContext kako bi se povezao s bazom podataka i izvršio upit. DataBaseContext uspostavlja vezu s bazom podataka (Connect).Izvršava se SQL upit (executeQuery()) koji vraća rezultate (ResultSet).
Nakon dobijanja rezultata, DataBaseContext prekida vezu s bazom podataka (Disconnect).
5. UserRepository vraća rezultate UserService-u.
6. UserService izvršava metodu authenticateUser() da potvrdi identitet korisnika i metodu determineUser() da odredi ulogu korisnika u sustavu.
Na kraju, FrmLogin dobija povratnu informaciju - korisnik je autentifikovan i identifikovana je njegova uloga u sustavu, što završava proces prijave.

[![Dijagram podataka - F01](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/model_podataka_login.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/model_podataka_login.jpeg)

<p align="center">
<strong>Slika 1:</strong> Dijagram podataka - F01
</p>

### 6.2. F02- Upisivanje djece
[![Dijagram klasa - F02](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/f02.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/f02.jpeg)

<p align="center">
<strong>Slika 2:</strong> Dijagram klasa - F02
</p>




### 6.3. F03- Administriranje zaposlenika

[![Dijagram klasa - F03](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/administriranje.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/administriranje.drawio.png)

<p align="center">
<strong>Slika 3:</strong> Dijagram klasa - F03
</p>

<p align="justify">Priloženi dijagram klasa detaljno prikazuje arhitekturu i interakciju između ključnih komponenata sustava namijenjenog administraciji korisničkih računa unutar aplikacije za upravljanje dječjim vrtićem. U središtu sustava je DatabaseContext, ključna klasa koja upravlja povezivanjem, odspajanjem i izvođenjem upita prema bazi podataka. Model je direktno povezan s DatabaseContext i sadrži skup Users, reprezentirajući korisničke račune koji se upravljaju unutar aplikacije. Entiteti korisnika su modelirani kroz User klasu koja definira osnovne atribute korisnika kao što su identifikacijski broj, korisničko ime, lozinka i uloga unutar sustava. Repository, apstraktna klasa, pruža osnovu za definiranje uobičajenih CRUD operacija, a UserRepository je njezina konkretizacija koja implementira metode prilagođene specifičnim potrebama upravljanja korisničkim računima. Na drugom kraju, UserService djeluje kao posrednik između korisničkog sučelja i repozitorija, provodeći poslovnu logiku i operacije neophodne za upravljanje korisničkim računima, uključujući stvaranje, brisanje i pretragu korisnika.
Korisničko sučelje je podijeljeno na tri odvojene forme: FrmAdd, FrmEditUser, i FrmDeleteUser, svaka s jasno definiranom svrhom i kontrolama. FrmAdd omogućava unos novih korisnika, FrmEditUser nudi funkcionalnosti za ažuriranje postojećih korisnika, dok FrmDeleteUser pruža mogućnost uklanjanja korisnika iz sustava. Ove forme se oslanjaju na UserService kako bi izvršile potrebne akcije, koristeći metode kao što su createUser(), editUser() i removeUser() za manipulaciju korisničkih podataka.
Dijagram jasno ilustrira kako su različiti slojevi aplikacije modularno organizirani i međusobno povezani, čime se olakšava razvoj, održavanje i skaliranje sustava. Svaka klasa ima definiranu odgovornost, od upravljanja podacima u DatabaseContext i UserRepository, do poslovne logike u UserService i interakcije s korisnikom na formama, čime se postiže visok stupanj kohezije i čitljivosti koda.</p>


[![Dijagram Aktivnosti - F03](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/dijagramaktivnostiadministriranjezaposlenika.jpg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/dijagramaktivnostiadministriranjezaposlenika.jpg)

<p align="center">
<strong>Slika 4:</strong> Dijagram Aktivnosti - F03
</p>

<p align="justify">Dijagram aktivnosti koji ste priložili predstavlja proces administriranja zaposlenika unutar sustava. Proces počinje kada korisnik pristupi sustavu i odabere opciju "Manage Profiles" (Upravljanje profilima). Nakon toga, korisnik otvara formular koji je namijenjen za upravljanje zaposlenicima. Na formi se prikazuju podaci, gdje korisnik može odabrati jednu od nekoliko opcija: dodavanje novog zaposlenika, ažuriranje postojećih podataka ili brisanje podataka zaposlenika. Ako korisnik odabere opciju dodavanja, unosi informacije o novom zaposleniku. Ako odabere ažuriranje, mijenja podatke o postojećem zaposleniku. U slučaju da korisnik želi obrisati podatke, sistem ga pita da potvrdi svoju odluku o brisanju. Kada su podaci uneseni, izmijenjeni ili izbrisani, korisnik sprema informacije u sustav. Na kraju, sustav prikuplja rezultate aktivnosti i korisnik sprema promjene. Ovaj dijagram jasno prikazuje korake koje korisnik mora slijediti da bi uspješno upravljao profilima zaposlenika unutar sustava, čime se osigurava efikasnost i organiziranost u administrativnim procedurama.</p>


[![Dijagram podataka - F03](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/modelpodataka_administriranje.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/modelpodataka_administriranje.jpeg)

<p align="center">
<strong>Slika 5:</strong> Dijagram podataka - F03
</p>

### 6.4. F04 - Kreiranje i pregled rasporeda za zaposlenike

[![Dijagram klasa - F04](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_WeeklySchedule.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_WeeklySchedule.drawio.png)

<p align="center">
<strong>Slika 6:</strong> Dijagram klasa - F04
</p>

<p align="justify">Na priloženom dijagramu klasa, vidimo kompleksnu arhitekturu softverskog sustava dizajniranog za upravljanje tjednim rasporedima aktivnosti, unutar dječjeg vrtića. Sloj pristupa podacima (Data Access Layer) se sastoji od klase DatabaseContext, koja upravlja svim interakcijama s bazom podataka, uključujući uspostavljanje veze, njezino prekidanje i izvođenje upita. Ovaj sloj također uključuje repozitorije DayRepository i WeeklyScheduleRepository, koji nude specijalizirane metode za manipulaciju podacima vezanim za dnevne i tjedne rasporede, kao što su dohvat, dodavanje i ažuriranje informacija.
Entitetski sloj (Entity Layer) obuhvaća klase Day i WeeklySchedule, koje predstavljaju strukturalne komponente baze podataka i definiraju kako se podaci o pojedinim danima i rasporedima čuvaju i obrađuju. Model sloj se nadovezuje na entitetski sloj, sadržeći kolekcije DbSet koje DatabaseContext koristi za upravljanje entitetima dana i tjednih rasporeda. Na poslovnom sloju (Business Logic Layer), nalaze se DayService i WeeklyScheduleService, klase koje implementiraju poslovnu logiku sustava. Ove klase posreduju između repozitorija i prezentacijskog sloja, pružajući metode za dohvat, dodavanje i ažuriranje informacija o dnevnim i tjednim aktivnostima.
Prezentacijski sloj (Presentation Layer) se sastoji od korisničkih formi poput frmWeeklySchedule, frmUpdateSchedule, i frmAddNewSchedule, koje služe kao sučelje preko kojeg korisnici mogu pregledati, ažurirati i unositi nove podatke o svojim rasporedima i aktivnostima. Svaka forma je opremljena s kontrolama koje korisnicima omogućavaju interaktivnu komunikaciju s poslovnim slojem, koristeći servise za izvršavanje zadataka kao što su prikaz tjednih rasporeda, dodavanje novih dana ili ažuriranje postojećih aktivnosti. Sustav je jasno strukturiran i prikazuje modularni dizajn koji omogućuje razvojnim timovima da efikasno razvijaju, testiraju i održavaju svaku komponentu nezavisno, osiguravajući da su sve funkcionalnosti lako prilagodljive i skalabilne u skladu s potrebama korisnika i rastom institucije.</p>

[![ERA - F04](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_04.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_04.png)

<p align="center">
<strong>Slika 7:</strong> ERA - F04
</p>

[![BPMN - F04](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/BPMN_WeeklySchedule.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/BPMN_WeeklySchedule.drawio.png)

<p align="center">
<strong>Slika 8:</strong> BPMN - F04
</p>

### 6.5. F05 - Kreiranje rasporeda aktivnosti

[![Dijagram klasa - F05](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_DailyActivity.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_DailyActivity.png)

<p align="center">
<strong>Slika 9:</strong> Dijagram klasa - F05
</p>

[![Dijagram slijeda - F05](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/SD_DailyActivity.jpg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/SD_DailyActivity.jpg)

<p align="center">
<strong>Slika 10:</strong> Dijagram slijeda - F05
</p>

[![Dijagram podataka - F05](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_Activity.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_Activity.png)

<p align="center">
<strong>Slika 11:</strong> Dijagram podataka - F05
</p>

<p align="justify">Priloženi dijagram klasa ilustrira arhitekturu softvera namijenjenog za organizaciju i praćenje dnevnih aktivnosti, unutar dječjeg vrtića. Na dnu strukture nalazi se DatabaseContext, ključna klasa zadužena za upravljanje interakcijom s bazom podataka, koja nudi metode za uspostavljanje veze, prekid veze i izvođenje upita. U sklopu modela, imamo kolekcije Users i DailyActivities koje DatabaseContext koristi za manipulaciju podacima unutar aplikacije.
Na entitetskom sloju, imamo definirane klase Day i DailyActivity, koje čuvaju informacije o pojedinim danima i pripadajućim aktivnostima, uključujući datume, vremena i opise. Ove klase formiraju osnovu podataka kojima će se upravljati kroz aplikaciju. Repozitorijski sloj sadrži DailyActivityRepository i DayRepository, specijalizirane klase koje pružaju metode za interakciju sa specifičnim skupovima podataka, kao što su dohvat i dodavanje novih aktivnosti ili dana.
Na poslovnom sloju nalaze se DayService i DailyActivityService, klase koje implementiraju logiku aplikacije i pružaju sučelje između repozitorija i korisničkog sučelja. Ovi servisi nude metode za upravljanje i pristup podacima potrebnim za prikaz i unos u korisničkim formama.
Sloj prezentacije sastoji se od više korisničkih sučelja: FrmUserSchedule, FrmDailyActivitiesForDay, i FrmAddNewActivity. Svaka od ovih formi služi specifičnoj svrsi - od prikaza tjednog rasporeda korisnika, preko upravljanja dnevnim aktivnostima, do dodavanja novih aktivnosti. Ove forme su direktno povezane s poslovnim slojem i koriste servise za izvršavanje zadataka, poput prikaza i ažuriranja podataka o aktivnostima.
Dijagram pokazuje jasnu podjelu odgovornosti unutar aplikacije, gdje svaki sloj ima svoje zadaće i komunicira s ostalim slojevima preko dobro definiranih sučelja. Ovaj pristup ne samo da pojednostavljuje razvoj i održavanje softvera već također pruža skalabilnu i efikasnu platformu za korisnike koji upravljaju dnevnim aktivnostima u obrazovnoj ustanovi.</p>

### 6.6 F06- Evidentiranje dolazaka djece

[![Dijagram klasa - F06](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/attendence.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/attendence.drawio.png)

<p align="center">
<strong>Slika 12:</strong> Dijagram klasa - F06
</p>


<p align="justify">Na priloženom dijagramu klasa prikazana je struktura softverskog sustava za evidenciju prisutnosti djece u vrtiću, koji koristi slojevitu arhitekturu za odvajanje pristupa podacima, poslovne logike i korisničkog sučelja.
Model sloj sastoji se od tri ključne klase: User, Child, i Attendance, koje predstavljaju entitete unutar sustava. User klasa sadrži identifikacijske podatke korisnika zajedno s njihovim ulogama koje mogu biti administrator ili standardni korisnik. Child klasa skladišti osobne podatke djece upisane u vrtić, dok Attendance klasa drži evidenciju o prisutnosti djece, označavajući je li dijete prisutno ili ne.
DatabaseContext klasa djeluje kao središnji pristupnik bazi podataka, sadržeći metode za povezivanje i izvršavanje upita, te služi kao kontekst definirajući DbSet za svaku od entitetnih klasa.
Repository sloj je apstraktan i definira osnovne CRUD operacije kroz generičku Repository klasu. Ovaj sloj je specijaliziran kroz AttendanceRepository i ChildRepository, koji nasljeđuju osnovne operacije i proširuju ih sa specifičnim metodama potrebnim za rad s prisutnošću i podacima djece. Na primjer, AttendanceRepository omogućuje dodavanje novih zapisa prisutnosti, ažuriranje i dohvat informacija o prisutnosti za pojedino dijete, dok ChildRepository upravlja operacijama vezanim uz djecu, poput dodavanja i ažuriranja profila djece.
Service sloj sastoji se od AttendanceService i ChildService, koji implementiraju poslovnu logiku i koriste repozitorije za manipulaciju podacima. AttendanceService sadrži logiku za evidenciju dolaska, dohvat i ažuriranje evidencija prisutnosti. ChildService upravlja logikom kreiranja, ažuriranja i brisanja podataka o djeci.
Na korisničkom sučelju, FrmAttendance forma prikuplja korisnički unos i interagira s AttendanceService za izvršavanje akcija kao što su zabilježivanje prisutnosti. Forma sadrži kontrolne elemente poput tekstualnih polja i gumba, gdje txtFirstName, txtLastName, txtDate i txtTime omogućuju unos relevantnih podataka, a btnSave gumb pokreće metodu RecordAttendance() za snimanje novih podataka o prisutnosti.
Veze između klasa na dijagramu odražavaju odnose poput upotrebe (service klasa koristi repozitorij) i nasljeđivanja (konkretan repozitorij nasljeđuje apstraktni repozitorij), što omogućuje jasnu organizaciju koda i olakšava održavanje i testiranje aplikacije.</p>


[![Dijagram Aktivnosti - F06](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/dijagramaktivnostiattendece.jpg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/dijagramaktivnostiattendece.jpg)

<p align="center">
<strong>Slika 13:</strong> Dijagram Aktivnosti - F06
</p>

Ovaj dijagram aktivnosti prikazuje proces evidencije prisustva, koji započinje kada korisnik pristupa formi za registraciju prisustva. Proces se odvija kroz nekoliko koraka:

1. Korisnik prvo otvara formu za evidenciju prisustva.
2. Nakon pristupa formularu, korisnik ima mogućnost pregleda prethodnih bilješki ili unos novih podataka na formu.
3. Ako se odluči za unos podataka, korisnik unosi podatke o prisustvu djeteta koje potom sustav preuzima iz baze podataka.
4. Korisnik zatim bira jednu od tri operacije nad unesenim podacima: uređivanje (Edit), dodavanje novog prisustva (Add) ili brisanje prisustva (Delete).
5. Ako korisnik izabere opciju "Edit", uređuje već postojeće zabilježeno prisustvo.
6. Ako korisnik izabere "Add", snima novu evidenciju prisustva.
7. Ako korisnik izabere "Delete", briše postojeću evidenciju prisustva.
Nakon odabira operacije, sustav pohranjuje promjene u podatke o prisustvu.
Na kraju, korisnik sprema promjene koje su napravljene u bazi podataka.
Dijagram aktivnosti jasno prikazuje korake koje korisnik mora slijediti za uspješnu evidenciju prisustva, omogućavajući također i lako praćenje i reviziju prisustva. Ovaj proces osigurava da su svi podaci o prisustvu ažurirani, točni i lako dostupni za daljnje analize ili izvještavanje.

[![Dijagram podataka - F03](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/modelpodataka_attendence.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/modelpodataka_attendence.jpeg)

<p align="center">
<strong>Slika 14:</strong> Dijagram podataka - F06
</p>


### 6.7. F07 - Kreiranje i distribucija obavijesti za roditelje i zaposlenike

[![Dijagram klasa - F07](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_Obavjesti.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_Obavjesti.drawio.png)

<p align="center">
<strong>Slika 15:</strong> Dijagram klasa - F07 
</p>

[![ERA - F07](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_F07.1.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_F07.1.png)

<p align="center">
<strong>Slika 16:</strong> ERA_Parent - F07
</p>

[![ERA - F07](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/F07.1.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/F07.1.png)

<p align="center">
<strong>Slika 17:</strong> ERA_User - F07
</p>

<p align="justify">Na donjem sloju sustava nalazi se DatabaseContext, ključna komponenta za interakciju s bazom podataka, opremljena funkcionalnostima za uspostavu, prekid veze i izvršavanje SQL upita. Uz to, repozitoriji ParentRepository i UserRepository pružaju metode za dohvat e-mail adresa korisnika i roditelja iz baze podataka, što je ključno za funkcionalnost slanja obavijesti. Entitetne klase User i Parent definirane u sloju entiteta (Entity Layer) sadrže sve potrebne informacije o korisnicima i roditeljima, uključujući imena, prezimena, lozinke i kontakt podatke. Te informacije su temelj za rad sloja poslovne logike, gdje NotificationService upotrebljava repozitorije za obradu podataka te nudi funkcije kao što su dohvat e-mail adresa i provjera ispravnosti lozinki.
Konačno, na sloju prezentacije, forma frmNotification služi kao korisničko sučelje kroz koji se inicira slanje obavijesti, s ugrađenim kontrolama poput gumba, padajućih izbornika i tekstualnih polja potrebnih za unos i obradu informacija potrebnih za obavijesti. Veze između repozitorija, servisa i korisničkog sučelja omogućuju fluidan protok informacija i interakcija s korisnicima, osiguravajući da proces slanja obavijesti bude efikasan i bez grešaka. Ovaj organizirani pristup ne samo da pojednostavljuje slanje obavijesti, već također povećava točnost i pouzdanost komunikacije između institucije i njenih korisnika.</p>

### 6.8. F08 - Vrednovanje djece bilješkom

[![Dijagram klasa - F08](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_ChildNote.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_ChildNote.png)

<p align="center">
<strong>Slika 18:</strong> Dijagram klasa - F08
</p>

[![Dijagram Slijeda - F08](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/SD_Note.jpg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/SD_Note.jpg)

<p align="center">
<strong>Slika 19:</strong> Dijagram Slijeda - F08
</p>

[![Dijagram podataka - F08](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_Note.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_Note.png)

<p align="center">
<strong>Slika 20:</strong> Dijagram podataka - F08
</p>

<p align="justify">Na dijagramu je prikazana slojevita arhitektura softvera za evidenciju i upravljanje podacima o djeci i njihovim bilješkama unutar dječjeg vrtića. Na temelju sloja baze podataka, DatabaseContext je osnovna klasa koja omogućava povezivanje, prekid veze i izvršavanje upita u bazi, implementirajući IDisposable interface za pravilno upravljanje resursima. Entitetni sloj sadrži definicije za Child i Note entitete, detaljno opisujući atribute koji će se koristiti i pohranjivati, kao što su identifikacijski brojevi, imena, adrese, i posebne bilješke koje se odnose na ponašanje i razvoj djece. Model sloj je povezan s entitetnim slojem i koristi se za definiranje kolekcija entiteta poput DbSet<Child> i DbSet<Note> koje DatabaseContext upravlja. Ovo omogućava mapiranje objekata aplikacije na tablice baze podataka. U repozitorijskom sloju, ChildRepository i NoteRepository pružaju specijalizirane metode za interakciju s podacima, omogućujući operacije kao što su dodavanje, ažuriranje i brisanje dječjih profila i bilješki.
U poslovnom sloju, ChildService i NoteService djeluju kao posrednici između repozitorijskog sloja i korisničkog sučelja, provodeći poslovnu logiku i pravila aplikacije. Konačno, u sloju prezentacije, forme poput FrmNewAddNote pružaju grafičko sučelje kroz koje korisnici interaktivno dodaju i pregledavaju podatke o djeci i bilješkama.
Dijagram također prikazuje kako su forme strukturirane sa svojim korisničkim kontrolama i kako su metode iz poslovnog sloja povezane s ovim kontrolama, omogućujući korisničke interakcije kao što su unos novih bilješki i pregled postojećih informacija. Ovaj pristup omogućava čisto odvajanje i modularnost svakog sloja aplikacije, što pojednostavljuje razvoj i održavanje, a time i unapređenje funkcionalnosti i kvalitete softvera.</p>

### 6.9. F09 - Izrada izvještaja

[![Dijagram klasa - F09](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_IzradaIzvjestaja.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_IzradaIzvjestaja.drawio.png)

<p align="center">
<strong>Slika 21:</strong> Dijagram klasa - F09
</p>

[![ERA - F09](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_09.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_09.png)

<p align="center">
<strong>Slika 22:</strong> ERA - F09
</p>

<p align="justify">Dijagram klasa prikazuje sofisticiranu strukturu softverskog sustava namijenjenog za upravljanje informacijama o djeci u vrtiću, s posebnim fokusom na izradu izvještaja. U temelju sustava je DatabaseContext, ključna komponenta zadužena za uspostavu veze s bazom podataka, te izvođenje i upravljanje SQL upitima. Kroz Model sloj, DatabaseContext upravlja kolekcijom Children, koja sadrži podatke o svakom djetetu, poput imena, datuma rođenja i ostalih osobnih informacija, modeliranih unutar entitetske klase Child. ChildRepository je specijalizirana klasa unutar sloja pristupa podacima koja nudi raznovrsne metode za dohvat, ažuriranje i dodavanje informacija o djeci, čime se omogućuje precizno upravljanje podacima. Na poslovnom sloju, ChildService implementira ključne poslovne procese i logiku, omogućavajući kreiranje, brisanje i uređivanje profila djece, te dohvat specifičnih segmenata podataka, kao što su liste djece po grupama ili prezimenu. Na sloju prezentacije, frmReport forma služi kao interaktivno korisničko sučelje za kreiranje izvještaja. Opremljena je kontrolama kao što su gumbi i padajući izbornici koji korisnicima omogućavaju selektivni dohvat podataka o djeci na temelju različitih parametara. Kroz ovu formu, korisnik može pokrenuti funkcije koje generiraju izvještaje, koristeći pri tome metode definirane u ChildService.
Cijeli sustav je dizajniran s jasnom podjelom odgovornosti između slojeva, omogućavajući efikasno i logično upravljanje podacima i korisničkim zahtjevima. Slojevita arhitektura ne samo da pojednostavljuje razvoj i održavanje softvera, već također pruža intuitivan način za korisnike da stvaraju i upravljaju izvještajima o djeci u vrtiću, što je ključno za praćenje i osiguravanje njihovog razvoja i dobrobiti.</p>

### 6.10. F10 - Otvaranje i upravljanje vrtićkom godinom

[![Dijagram klasa - F10](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_NewPreschoolYear.drawio.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/DC_NewPreschoolYear.drawio.png)

<p align="center">
<strong>Slika 23:</strong> Dijagram klasa - F10
</p>

[![Dijagram Podataka - F10](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_PreschoolYear.png)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/ERA_PreschoolYear.png)

<p align="center">
<strong>Slika 24:</strong> Dijagram Podataka - F10
</p>

<p align="justify">Dijagram klasa ilustrira složeni softverski sustav dizajniran za upravljanje podacima vezanim za predškolsku godinu unutar vrtića. Sloj pristupa podacima sastoji se od DatabaseContext klase koja upravlja konekcijama s bazom podataka, te omogućuje izvršavanje SQL upita. Repozitoriji kao što su GroupRepository, ChildRepository i UserRepository pružaju specijalizirane metode za interakciju s odgovarajućim setovima podataka.
Model sloj definira strukturu podataka kroz DbSet kolekcije, koje uključuju korisnike, djecu, predškolske godine i grupe, čime se omogućuje organizirano upravljanje entitetima. Entitetski sloj sadrži klase poput Child, Group, User i PreschoolYear, koje opisuju podatke relevantne za svaku entitetu i sadrže neophodne atribute kao što su ime, prezime i druge osobne informacije. Poslovni sloj uključuje usluge kao što su GroupService, ChildService, PreschoolYearService i UserService, koje implementiraju poslovnu logiku i obradu podataka. Pružaju funkcije za dohvat, dodavanje, ažuriranje i specijalizirane metode koje omogućuju aplikaciji da odgovori na zahtjeve korisnika u skladu s poslovnim pravilima.
Na prezentacijskom sloju, korisničke forme kao što su FrmPreschoolYears, FrmAddChildrenYear, FrmAddNewYear i FrmExistingGroup služe kao sučelje za korisničku interakciju. Opremljene su elementima poput tekstualnih polja, gumba i padajućih izbornika koji omogućuju unos, prikaz i manipulaciju podacima. Cjelokupna struktura sustava omogućava jasno razgraničenje odgovornosti između slojeva, što olakšava razvoj, testiranje i održavanje pojedinih komponenti, te osigurava učinkovitu obradu i prezentaciju informacija korisnicima. Ovaj sustav ne samo da pojednostavljuje administraciju podataka vezanih za predškolske godine, grupe, djecu i korisnike, već također pruža efikasan i organiziran način za praćenje i upravljanje obrazovnim procesom unutar institucije.</p>

### 6.11. F011- Upravljanje opremom i resursima
[![Dijagram klasa - F11](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/f11_klase.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/f11_klase.jpeg)

<p align="center">
<strong>Slika 25:</strong> Dijagram klasa - F11
</p>

[![Dijagram Aktivnosti - F11](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/f11.jpeg)](https://github.com/foivz/rpp23-project-mkovac21-kkulier21-mbanovic21-vdimoti21/blob/master-docs/Documentation/f11.jpeg)

<p align="center">
<strong>Slika 26:</strong> Dijagram Aktivnosti - F11
</p>


# 7. Podaci o testiranju

# 8. Podešavanje razvojne okoline

# 9. Uvođenje programa u rad

# 10. Korisnička dokumentacija
