# Specifikacija softverskih zahtjeva za Sustav za praćenje osobnih financija

Kolegij: Programsko inženjerstvo

Akademska godina: 2024./2025.

Autor: Marino Barnjak

Datum: 24.3.2025.

# 1. Uvod

## 1.1. Svrha

Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za sustav za praćenje osobnih financija, namijenjen prvenstveno studentima koji se po prvi put suočavaju s financijskom samostalnošću. Specifikacija je izrađena na temelju analize problema praćenja osobne potrošnje i potreba krajnjih korisnika za jasnim uvidom u vlastite prihode, rashode i mogućnosti štednje.


Cilj dokumenta je služiti kao vodič svim sudionicima u razvoju softverskog rješenja. Dakle od dizajnera i programera, do testera i voditelja projekta, kako bi svi imali jasno definirane funkcionalnosti i ciljeve sustava.

## 1.2. Opseg

Softversko rješenje pod nazivom FinTrack osmišljeno je kao desktop aplikacija koja studentima omogućuje jednostavno i učinkovito upravljanje osobnim financijama. Rješenje je namijenjeno studentima koji žele pratiti svoje prihode, rashode, potrošnju po kategorijama te financijske navike kroz vremenski period.

FinTrack predstavlja potpuno novo rješenje i korisnicima omogućuje:

- unos i kategorizaciju prihoda i rashoda,
- prikaz financijskih podataka i statistika,
- postavljanje limita potrošnje i ciljeva štednje,
- praćenje financijske povijesti.

Aplikacija neće sadržavati napredne financijske funkcije poput automatskog povezivanja s bankama, investiranja ili vođenja zajedničkih budžeta za više korisnika.

Očekuje se da će FinTrack značajno unaprijediti svakodnevno upravljanje financijama korisnika pružajući bolji pregled potrošnje, potičući svijest o štednji i omogućujući donošenje pametnijih odluka u vezi osobnih financija.

## 1.3. Definicije, akronimi i skraćenice

- FinTrack – naziv softverskog rješenja za praćenje osobnih financija.
- Prihodi – svi financijski priljevi korisnika, poput stipendije, studentskog posla, poklona i drugih izvora.
- Rashodi – svi financijski odljevi korisnika, uključujući troškove poput hrane, stanarine, režija, zabave i prijevoza.
- Kategorija troška – unaprijed definirana ili korisnički definirana oznaka kojom se rashod svrsta u određenu grupu (npr. hrana, prijevoz, zabava).
- Limit potrošnje – iznos koji korisnik postavi kao gornju granicu potrošnje za određenu kategoriju ili vremenski period.
- Cilj štednje – željeni iznos koji korisnik želi uštedjeti u određenom vremenskom razdoblju.

## 1.4. Reference

1\. Dokument „Korisnički zahtjevi - Softver za praćenje osobnih financija“

2\. Dokument „2.2. Smjernice za pisanje zahtjeva“

3\. IEEE 830-1998 – Recommended Practice for Software Requirements Specifications [Online]

## 1.5. Struktura dokumenta

Poglavlje 2 – Općeniti opis

Opisuje kontekst sustava, funkcionalnosti na visokoj razini, korisnike sustava, ograničenja te pretpostavke i ovisnosti vezane uz razvoj aplikacije.

Poglavlje 3 – Specifični funkcionalni zahtjevi

Detaljno navodi sve funkcionalne zahtjeve koje softver mora zadovoljiti, uključujući i one vezane za unos, prikaz, obradu i pohranu podataka.

Poglavlje 4 – Nefunkcionalni zahtjevi

Obuhvaća zahtjeve koji se ne odnose direktno na funkcionalnosti, poput izgleda korisničkog sučelja, performansi, sigurnosti i tehničkih ograničenja.

Poglavlje 5 – Skice zaslona

Prikazuje nacrte korisničkog sučelja kako bi se vizualno dočarao izgled i način interakcije s aplikacijom.

# 2. Općeniti opis

## 2.1. Perspektiva proizvoda

Softversko rješenje FinTrack zamišljeno je kao samostalna desktop aplikacija. Radi se o potpuno novom softverskom proizvodu razvijenom s ciljem rješavanja konkretnih problema upravljanja osobnih financija.

Sav unos i obrada podataka odvija se lokalno, unutar same aplikacije.

FinTrack se može koristiti na Windows 10 i novije verzije, te macOS Big Sur i novije verzije. Što se tiče baze podataka koristi se DMBS(Sustav za upravljanje bazom podataka), točnije lokalna SQLlite baza za pohranu korisničkih podataka, u kojoj se bilježe svi korisnički podaci – prihodi, rashodi, financijske kategorije, ciljevi štednje i drugi zapisi.

## 2.2. Funkcije proizvoda

Budući korisnici softverskog rješenja FinTrack očekuju od aplikacije sljedeće mogućnosti:

- Prikaz liste svih unesenih prihoda i rashoda
- Unos novog prihoda ili troška
- Generiranje mjesečnog izvještaja o potrošnji
- Prikaz udjela troškova po kategorijama (pie chart)
- Postavljanje limita potrošnje po kategorijama
- Postavljanje cilja štednje
- Prikaz financijske povijesti
- Prijava korisnika.

## 2.3. Karakteristike korisnika

Korisnici koji će koristiti softversko rješenje FinTrack su studenti koji žele voditi evidenciju o svojim osobnim financijama.

Studenti koji koriste aplikaciju imaju osnovnu do srednju razinu računalne pismenosti te su svakodnevni korisnici digitalnih alata. Od korisnika se ne očekuje tehničko predznanje, a aplikacija je dizajnirana da bude jednostavna i intuitivna za korištenje. Predviđa se da će korisnici aplikaciju koristiti redovito, najčešće dnevno ili tjedno, ovisno o dinamici financijskih aktivnosti.

## 2.4. Ograničenja

S obzirom da softversko rješenje FinTrack podrazumijeva rad s osobnim financijskim podacima korisnika (prihodi, rashodi, štednja), preporučuje se da se ti podaci pohranjuju i čuvaju na siguran način. Korisnički podaci ostaju pohranjeni lokalno, a aplikacija ne koristi mrežnu povezanost niti vanjske servise.

S obzirom na problemsku domenu i karakteristike rješenja, nije uočeno postojanje dodatnih značajnih ograničenja. Ne radi se o sigurnosno kritičnoj aplikaciji, interakcija s drugim sustavima ne postoji, čime se smanjuje složenost integracije i rizik od nekompatibilnosti i hardverske karakteristike današnjih osobnih računala (Windows/macOS) više su nego dovoljne za nesmetani rad aplikacije.

## 2.5. Pretpostavke i ovisnosti

Model korištenja softverskog rješenja FinTrack temelji se na radu jednog korisnika (studenta) koji lokalno vodi evidenciju o svojim osobnim financijama. Pretpostavlja se da korisnički obrasci unosa i praćenja financija ostaju stabilni i da u vremenskom periodu izrade softverskog rješenja neće doći do promjena koje bi zahtijevale prilagodbu definiranih zahtjeva.

Također, u navedenom vremenskom okviru ne očekuju se značajne promjene u operacijskim sustavima (Windows i macOS) ni u korištenim tehnologijama (npr. SQLite baza) koje bi utjecale na funkcionalnost aplikacije. Ukoliko dođe do promjena u tehnologiji na strani operacijskog sustava ili podrške za rad s lokalnim bazama, moguće je da će se određeni zahtjevi morati naknadno prilagoditi.

S obzirom da aplikacija ne komunicira s vanjskim servisima ni regulatornim tijelima, ne očekuju se zakonske ili tehničke promjene koje bi mogle utjecati na izvedbu rješenja u trenutnoj fazi razvoja.

## 2.6. Ostalo

Nema dodatnih elemenata koji zahtijevaju posebnu razradu.

# 3. FUNKCIONALNI ZAHTJEVI

| Identifikator | FZ-1 |
| --- | --- |
| Zahtjev | Sustav će omogućiti prikaz liste unesenih prihoda i rashoda korisniku. |
| Obrazloženje | Korisniku je potreban jasan pregled svih prethodnih transakcija kako bi mogao analizirati potrošnju i planirati financije. |
| Način provjere | Nakon unosa podataka, korisnik može pregledati popis svih zapisa u obliku tablice ili liste. |
| Prioritet \[1-5\] | 1   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-2 |
| --- | --- |
| Zahtjev | Sustav će omogućiti unos novog prihoda ili troška od strane korisnika. |
| Obrazloženje | Evidentiranje transakcija je osnovna funkcionalnost aplikacije bez koje sustav ne bi imao svrhu. |
| Način provjere | Nakon unosa podataka kroz formu, novi zapis mora biti vidljiv u prikazu svih transakcija. |
| Prioritet \[1-5\] | 1   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-3 |
| --- | --- |
| Zahtjev | Sustav će omogućiti prikaz udjela troškova po kategorijama u obliku pie charta. |
| Obrazloženje | Vizualni prikaz potrošnje korisnicima omogućuje lakše razumijevanje financijskih navika. |
| Način provjere | Nakon unosa više troškova u različitim kategorijama, pie chart mora prikazivati njihov udio. |
| Prioritet \[1-5\] | 2   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-4 |
| --- | --- |
| Zahtjev | Sustav će omogućiti korisniku postavljanje limita potrošnje za pojedine kategorije. |
| Obrazloženje | Limit potrošnje pomaže korisniku da zadrži kontrolu nad troškovima i izbjegne prekomjernu potrošnju. |
| Način provjere | Nakon što korisnik postavi limit, aplikacija mora upozoriti kada se on premaši. |
| Prioritet \[1-5\] | 2   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-5 |
| --- | --- |
| Zahtjev | Sustav će omogućiti postavljanje cilja štednje za određeno vremensko razdoblje. |
| Obrazloženje | Postavljanje cilja štednje potiče korisnika na odgovorno upravljanje financijama i planiranje. |
| Način provjere | Nakon definiranja cilja, aplikacija prikazuje napredak u ostvarenju štednje. |
| Prioritet \[1-5\] | 3   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-6 |
| --- | --- |
| Zahtjev | Sustav će omogućiti prikaz financijske povijesti korisnika. |
| Obrazloženje | Pregled prethodnih mjeseci pomaže korisniku u analizi potrošačkih navika i prepoznavanju financijskih obrazaca. |
| Način provjere | Korisnik može odabrati vremensko razdoblje i pregledati prethodne transakcije u tom periodu. |
| Prioritet \[1-5\] | 3   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-7 |
| --- | --- |
| Zahtjev | Sustav će omogućiti korisniku da se prijavi u aplikaciju putem obrasca za prijavu. |
| Obrazloženje | Prijava korisnika može biti korisna za zaštitu podataka i eventualno proširenje aplikacije za više korisnika. |
| Način provjere | Sustav prikazuje početni zaslon aplikacije samo ako su uneseni točni korisnički podaci. |
| Prioritet \[1-5\] | 4   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

| Identifikator | FZ-8 |
| --- | --- |
| Zahtjev | Sustav će omogućiti generiranje mjesečnog izvještaja o potrošnji. |
| Obrazloženje | Izvještaj će sadržavati ukupan iznos prihoda i rashoda, pregled troškova po kategorijama te usporedbu s prethodnim mjesecima. Bit će prikazan u kombinaciji tabličnog prikaza i pie charta, kako bi korisnik lako razumio strukturu i kretanje potrošnje. |
| Način provjere | Nakon unosa podataka kroz formu, novi zapis mora biti vidljiv u prikazu svih transakcija. |
| Prioritet \[1-5\] | 1   |
| Izvor/Porijeklo |Korisnički zahtjevi - student |

## 3.1. Dinamika realizacije zahtjeva (engl. Apportioning of requirements)

U inicijalnoj verziji softverskog rješenja FinTrack planirana je realizacija osnovnih funkcionalnosti koje su nužne za osnovno korištenje aplikacije. Fokus je na jednostavnom unosu, prikazu i analizi financijskih podataka korisnika.

U prvoj verziji bit će implementirani sljedeći funkcionalni zahtjevi:

- FZ-1 – Prikaz liste svih unesenih prihoda i rashoda
- FZ-2 – Unos novog prihoda ili troška
- FZ-3 – Prikaz udjela troškova po kategorijama (pie chart)
- FZ-4 – Postavljanje limita potrošnje po kategorijama
- FZ-6 – Prikaz financijske povijesti
- FZ-7 – Prijava korisnika

U narednim verzijama planira se realizacija sljedećih zahtjeva:

- FZ-5 – Postavljanje cilja štednje
- FZ-8 – Generiranje mjesečnog izvještaja o potrošnji

Također, u budućnosti se razmatra proširenje aplikacije s dodatnim funkcionalnostima, kao što su:

- Višekorisnički način rada
- Mogućnost sinkronizacije podataka putem oblaka
- Izvoz financijskih izvještaja u PDF/Excel formatu
- Naprednija analitika i predikcija potrošnje

# 4. NEFUNKCIONALNI ZAHTJEVI

## 4.1. Izgled softvera

NFZ-1 – Sustav će interakciju s korisnikom provoditi putem grafičkog korisničkog sučelja (GUI).

NFZ-2 – Sustav će pratiti minimalistički i moderan stil grafičkog sučelja, prilagođen studentima.

NFZ-3 – Sučelje će koristiti jednostavnu paletu boja i pregledne kontrole radi bolje čitljivosti i jednostavnosti korištenja.

## 4.2. Upotrebljivost softvera

NFZ-4 – Sustav će omogućiti korisniku brz i jednostavan unos podataka o prihodima i rashodima putem pregledne forme.

NFZ-5 – Sustav će koristiti jasne nazive, ikone i oznake kako bi korisniku omogućio intuitivno snalaženje u aplikaciji.

NFZ-6 – Sustav će omogućiti unos podataka bez potrebe za tehničkim predznanjem.

## 4.3. Performanse softvera

NFZ-7 – Sustav će omogućiti prikaz i pohranu podataka u roku kraćem od 2 sekunde nakon korisničke akcije.

NFZ-8 – Sustav će koristiti lokalnu bazu podataka koja ne zahtijeva stalnu internetsku vezu.

## 4.4. Izvođenje softvera i okruženje

NFZ-9 – Sustav će raditi na računalima s instaliranim Windows 10 ili novijim operacijskim sustavom, kao i na  macOS 11 Big Sur i novijim verzijama.

## 4.5. Sigurnost i privatnost

NFZ-10 – Sustav će pohranjivati sve korisničke podatke isključivo lokalno, bez slanja trećim stranama.

## 4.6. Ostalo

Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

# 5. Skice zaslona

## 5.1. Skica zaslona Prijava u sustav

![skica 1 Prijava u sustav](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Prijava%20korisnika.png)

## 5.2. Skica zaslona Novi unos

![skica 2 Novi unos](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Novi%20unos.png)

## 5.3. Skica zaslona Statistika troškova (pie chart)

![skica 3 Statistika troškova (pie chart)](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/00b2fe95134c89442abcd5b41960d6d31fa32e55/Documentation/Statistika%20tro%C5%A1kova%20(pie%20chart).png)