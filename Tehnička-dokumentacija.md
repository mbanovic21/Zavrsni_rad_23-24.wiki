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

Skice će biti implementirane kasnije!

# 6. Dizajn softverskog sustava 
## 6.1. Višeslojna arhitektura

<p align="center">
  <a href="https://github.com/mbanovic21/Zavrsni_rad_23-24/blob/master-docs/Documentation/Viseslojna_arhitektura.png">
    <img src="https://github.com/mbanovic21/Zavrsni_rad_23-24/blob/master-docs/Documentation/Viseslojna_arhitektura.png" alt="Slojevi arhitekture">
  </a>
</p>

<p align="center">
<strong>Slika 1:</strong> Slojevi arhitekture
</p>

Prikazana višeslojna arhitektura je tipičan primjer arhitekture zasnovane na slojevima u aplikacijama razvijenim u okviru .NET Framework-a. Ova arhitektura ima četiri glavna sloja, svaki s određenim odgovornostima:

1. **Presentation Layer:**
   - _**VS Project: Windows Presentation Foundation (WPF)**_
   - _**Content: WPF + code behind**_
   - Sloj zadužen za korisničko sučelje (UI). Koristi Windows Presentation Foundation (WPF) za izgradnju korisničkog sučelja. Ovdje se nalazi kôd za ponašanje korisničkog sučelja, odnosno "code-behind". Ovaj sloj komunicira s Business Logic Layer-om kako bi dohvatio i prikazao podatke korisnicima ovisno o njihovim upitima i potrebama.

2. **Business Logic Layer:**
   - _**VS Project: Class library (.NET Framework)**_
   - _**Content: WPF + code behind**_
   - Sloj poslovne logike aplikacije. Sadrži kôd koji upravlja poslovnim pravilima, obradom podataka i logikom aplikacije. Komunicira s Presentation Layer-om kako bi prenio informacije o poslovnoj logici i dohvatio podatke iz Data Access Layer-a. Također, ovaj sloj koristi Entity Layer za rad s entitetima podataka.

3. **Data Access Layer:**
   - _**VS Project: Class library (.NET Framework)**_
   - _**Content: DbContext(EF) + Repositories**_
   - Sloj zadužen za pristup podacima i komunikaciju s bazom podataka. Koristi Entity Framework (EF) kao ORM (Object-Relational Mapping) alat za rad s bazom podataka. Sadrži DbContext koji predstavlja vezu s bazom podataka, te repositories (repozitorije) koji pružaju sloj apstrakcije za rad s entitetima.

4. **Entity Layer:**
   - _**VS Project: Class library (.NET Framework)**_
   - _**Content: Entity classes**_
   - Sloj koji sadrži entitete ili modele podataka. Svaki entitet predstavlja objekt koji se koristi za prijenos podataka između Business Logic Layer-a i Data Access Layer-a. Ovaj sloj često uključuje POCO (Plain Old CLR Objects) klase koje predstavljaju entitete u bazi podataka.

Odnos referenciranja između slojeva:
- **Presentation Layer referencira:** _Business Logic Layer_ i _Entity Layer_.
- **Business Logic Layer referencira:** _Data Access Layer_ i _Entity Layer_.
- **Data Access Layer referencira:** _Entity Layer_.

Ovaj pristup omogućuje jasno odvajanje odgovornosti između slojeva, olakšava održavanje, testiranje i omogućuje fleksibilnost prilikom mijenjanja baze podataka ili tehnologija u određenim slojevima.

## 6.2. ERA model

<p align="center">
  <a href="https://github.com/mbanovic21/Zavrsni_rad_23-24/blob/master-docs/Documentation/ERA_Model.png">
    <img src="https://github.com/mbanovic21/Zavrsni_rad_23-24/blob/master-docs/Documentation/ERA_Model.png" alt="ERA model">
  </a>
</p>

<p align="center">
<strong>Slika 2:</strong> ERA model
</p>

Sustav za praćenje rada dječjeg vrtića temelji se na pažljivo strukturiranom modelu entiteta i veza, pružajući sveobuhvatan okvir za učinkovito upravljanje svim relevantnim aspektima vrtićkog okruženja. Ključna komponenta sistema je _vrtićka godina_ (_PreschoolYear_), koja predstavlja osnovnu jedinicu vremena i organizacije. Ova godina je povezana s entitetima _Child_PreschoolYear_, _Group_PreschoolYear_ i _User_PreschoolYear_, pružajući strukturu koja omogućuje praćenje djece, grupa i korisnika u specifičnom vremenskom razdoblju.

Entitet _Child_PreschoolYear_ djeluje kao spona između svakog _djeteta_ (_Child_) i određene vrtićke godine, omogućujući precizno praćenje prisustva djece tijekom različitih godina vrtića. S druge strane, _Group_PreschoolYear_ omogućuje organizaciju djece u skupine, čime se olakšava bolje upravljanje odnosima unutar vrtića. _User_PreschoolYear_ povezuje _korisnike_ (_User_) s vrtićkim godinama, dodjeljujući im specifične uloge u skladu s njihovim odgovornostima i zadacima unutar sustava.

Sustav dodatno obuhvaća aspekte _evidencije prisutnosti_ putem entiteta _Attendance_, koji bilježi informacije o prisutnosti kako za djecu tako i za zaposlenike vrtića. Ovaj entitet pridonosi cjelovitom pregledu prisutnosti, ključnom elementu u sigurnom i organiziranom radu vrtića.

_Roditelji_ (_Parent_) su integrirani u sustav putem veze s djecom, omogućujući transparentno praćenje odnosa između roditelja i djece unutar vrtića. _Bilješke_ (_Note_) čine bitan alat za praćenje napretka i ponašanja djece, pružajući osoblju vrtića duboki uvid u individualne potrebe svakog djeteta.

Organizacija vremena i aktivnosti postignuta je kroz entitete _Day_ i _WeeklySchedule_. _Dnevne aktivnosti_ (_DailyActivity_) čine srž pedagoškog plana, a njihova povezanost s danima i resursima omogućuje precizno planiranje i praćenje svakodnevnih događanja u vrtiću.

Sustav također obuhvaća funkcionalnost praćenja opreme i resursa putem entiteta _Resurs_ i _Resurs_DailyActivity_. Ovaj aspekt pridonosi transparentnosti i učinkovitosti u upravljanju opremom, knjigama, igračkama i drugim ključnim resursima vrtića.

Grafički prikazi statističkih podataka predstavljaju vizualno privlačan način prezentacije ključnih informacija, omogućujući administratorima lakše interpretiranje statističkih podataka, identifikaciju trendova i donošenje informiranih odluka za daljnje unapređenje rada dječjeg vrtića. Sve navedene komponente čine ovaj sustav sveobuhvatnim rješenjem za kvalitetno vođenje vrtića i pružanje najbolje skrbi za djecu.

## 6.3. Razrada funkcionalnosti

Bit će implementirano kasnije.

# 7. Podaci o testiranju

Bit će implementirano kasnije.

# 8. Podešavanje razvojne okoline

Bit će implementirano kasnije.

# 9. Uvođenje programa u rad

Bit će implementirano kasnije.

# 10. Korisnička dokumentacija

Bit će implementirano kasnije.
