# Specifikacija dizajna programskog proizvoda Sustav za praćenje osobnih financija

**Kolegij:** Programsko inženjerstvo  

**Akademska godina:** 2024./2025.  

**Autor:** Marino Barnjak  

## 2.1. Opis slučajeva korištenja

U nastavku je prikazan dijagram slučajeva korištenja (engl. Use Case Diagram) za aplikaciju FinTrack, koja omogućuje korisnicima praćenje osobnih prihoda i troškova.

Sustav koristi jednog aktera, student (odnosno korisnik aplikacije), koji može pristupiti svim funkcionalnostima unutar sustava. Funkcionalnosti obuhvaćaju unos, pregled, uređivanje i brisanje financijskih transakcija, definiranje financijskih ciljeva, postavljanje limita potrošnje te generiranje izvještaja i vizualizacija podataka.

Dijagram prikazuje međusobne odnose između korisnika i funkcionalnosti, uključujući i odnose `<<include>>` i `<<extend>>`, koji označavaju ovisnosti među funkcijama.

Identificirani slučajevi korištenja uključuju:

- Prijava korisnika  
- Unos prihoda ili troška  
- Pregled transakcija  
- Ažuriranje transakcije  
- Brisanje transakcije  
- Postavljanje limita potrošnje  
- Postavljanje cilja štednje  
- Generiranje mjesečnog izvještaja  
- Prikaz statistike 
- Prikaz financijske povijesti  

Dio funkcionalnosti sadrži veze `<<include>>` prema osnovnim funkcijama (npr. pregled transakcija), dok su opcionalne radnje (poput ažuriranja ili brisanja transakcija) označene kao `<<extend>>`.

![skica UC1](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20UC1.jpg)

## 2.2. Specifikacija slučaja korištenja - Unos prihoda ili troška

### 2.2.1. Detaljna specifikacija slučaja korištenja – Unos prihoda ili troška

| Naziv | Unos prihoda ili troška |
|-------|--------------------------|
| Kratki opis | Korisnik unosi podatke o novoj financijskoj transakciji – bilo prihodu ili trošku. Podaci uključuju iznos, kategoriju, datum, opis i vrstu transakcije. Sustav provodi validaciju i sprema zapis u bazu podataka. |
| Sudionici | Student |
| Okidač | Student odabire opciju za unos nove transakcije u sučelju aplikacije |
| Preduvjet | Korisnik mora biti prijavljen u sustav |
| Stanje sustava nakon uspješnog izvršenja | Transakcija je uspješno pohranjena i prikazana u pregledu svih transakcija |
| Iznimke | Nisu uneseni svi obavezni podaci ili podaci nisu valjani |
| Stanje sustava nakon pojave iznimke | Sustav prikazuje poruku o grešci i korisniku omogućuje ispravak podataka |
| Standardni proces | (1) Korisnik odabire opciju za unos transakcije  <br> (2) Sustav prikazuje formu za unos  <br> (3) Korisnik unosi podatke (iznos, datum, opis, kategorija, tip)  <br> (4) Korisnik potvrđuje unos  <br> (5) Sustav provodi validaciju podataka  <br> (6) Ako su podaci ispravni, transakcija se sprema  <br> (7) Prikazuje se poruka o uspješnom unosu |
| Alternativni procesi | A – Podaci nisu ispravno uneseni  <br> (5a) Sustav prikazuje poruku o grešci  <br> (6a) Korisnik ispravlja podatke i ponovno potvrđuje unos |


### 2.2.2. Skice ekrana uključenih u - Unos prihoda ili troška

U nastavku je prikazana skica ekrana koji je uključen u slučaj korištenja **Unos prihoda ili troška**.

Korisnik unosi osnovne podatke o financijskoj transakciji putem forme koja sadrži sljedeća polja:

- Vrsta transakcije (prihod ili rashod)
- Kategorija (odabir iz unaprijed definiranih stavki)
- Iznos (brojčana vrijednost)
- Datum
- Opis (neobavezno)

Nakon popunjavanja podataka, korisnik potvrđuje unos klikom na gumb **POTVRDI**.

**Prikaz forme:**

![skica 2 Novi unos](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/Novi%20unos1.jpg)


### 2.2.3. Dijagram slijeda - Unos prihoda ili troška

Dijagram slijeda prikazuje interakciju između korisnika (studenta) i sustava tijekom procesa unosa nove transakcije.  
Sudionici uključuju korisnika, korisničko sučelje (UI), kontroler koji upravlja logikom, servis koji provodi validaciju i komunikaciju s bazom, te samu bazu podataka.

**Sudionici:**
- Student: inicira proces unosa
- UI (Korisničko sučelje): prikazuje formu i rezultate
- Kontroler: obrađuje unos i koordinira validaciju
- Servis: validira podatke i sprema u bazu
- Baza: trajno pohranjuje podatke

**Glavni tok:**
- Student odabire opciju "Unos transakcije"
- UI prikazuje formu
- Student unosi podatke i potvrđuje
- UI šalje podatke kontroleru
- Kontroler prosljeđuje podatke servisu
- Servis provodi validaciju i šalje podatke u bazu
- Baza vraća potvrdu ili grešku
- Servis vraća rezultat kontroleru
- Kontroler vraća rezultat UI-ju
- UI prikazuje poruku studentu (uspjeh/neuspjeh)


![skica DS1](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DS1.jpg)


### 2.2.4. Dijagram aktivnosti – Unos prihoda ili troška

Dijagram aktivnosti prikazuje tijek koraka koje korisnik i sustav izvršavaju u okviru slučaja korištenja **Unos prihoda ili troška**.  
Korištene su dvije swimlane trake:  
- **Student:** korisnik koji inicira i unosi podatke  
- **Sustav:** komponente koje obrađuju unos i daju povratne informacije

**Glavni tok aktivnosti:**

1. Student započinje aktivnost odabirom opcije za unos transakcije.
2. Sustav prikazuje formu za unos podataka.
3. Student unosi podatke i potvrđuje.
4. Sustav validira unesene podatke.
5. Dijagram uključuje grananje:
     - Ako su podaci ispravni:
     - Sustav sprema transakciju u bazu
     - Prikazuje se poruka o uspješno spremljenoj transakciji
     - Prikazuje se poruka o grešci, ako podaci nisu ispravni

Oba toka završavaju završnim čvorom.

**Dijagram aktivnosti:**

![skica DA1](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DA1.jpg)


### 2.2.5. Dijagram klasa – Unos prihoda ili troška

Dijagram klasa prikazuje statičku strukturu sustava FinTrack relevantnu za slučaj korištenja **Unos prihoda ili troška**, uključujući sve povezane entitete i njihove odnose.

**Klase:**

- **Unos** – predstavlja jedan financijski zapis, koji može biti prihod ili trošak. Sadrži atribute kao što su iznos, vrsta, opis, datum i referencu na kategoriju.
- **Kategorija** – unaprijed definirana grupa kojoj `Unos` pripada (npr. Hrana, Prijevoz). Sadrži identifikator i naziv.
- **UnosRepository** – servisna klasa zadužena za upravljanje unosima. Sadrži metode za dohvat, unos, brisanje, ažuriranje i pretraživanje unosa.
- **KategorijaRepository** – servisna klasa za dohvat svih kategorija iz baze.
- **Baza podataka** – sloj koji omogućuje komunikaciju s fizičkom bazom putem metode `dohvatiPodatke()`. Koriste ga sve servisne klase.

**Ključni odnosi:**

- Jedan **Unos** pripada jednoj **Kategoriji** (`1 — 0..*`, agregacija)
- Jedan **UnosRepository** upravlja s više **Unosa** (`1 — 0..*`, kompozicija)
- Jedan **UnosRepository** koristi **Bazu podataka** (`1 — 1`, agregacija)
- Jedan **KategorijaRepository** koristi **Bazu podataka** (`1 — 1`, agregacija)

**Dijagram klasa:**

![skica DK1](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DK1.jpg)


## 2.3. Specifikacija slučaja korištenja - Prikaz statistike

## 2.3.1. Detaljna specifikacija slučaja korištenja – Prikaz statistike 

| Naziv | Prikaz statistike |
|-------|-------------------------------|
| Kratki opis | Korisnik pregledava statistički prikaz svojih prihoda i troškova za odabrani mjesec u obliku tablice. Prikaz uključuje podjelu po kategorijama te omogućuje vizualni uvid u strukturu potrošnje. |
| Sudionici | Student |
| Okidač | Korisnik otvara modul za statistiku i odabire vremensko razdoblje |
| Preduvjet | Korisnik mora biti prijavljen te mora imati barem jednu transakciju u odabranom razdoblju |
| Stanje sustava nakon uspješnog izvršenja | Prikazana je tablica sa statistikom potrošnje prema kategorijama |
| Iznimke | Za odabrani mjesec ne postoji nijedna transakcija |
| Stanje sustava nakon pojave iznimke | Prikazuje se poruka "Nema dostupnih podataka za prikaz statistike" |
| Standardni proces | (1) Korisnik otvara modul za statistiku  <br> (2) Sustav prikazuje izbornik za odabir razdoblja  <br> (3) Korisnik odabire mjesec i godinu  <br> (4) Sustav dohvaća podatke o transakcijama  <br> (5) Sustav izračunava udjele po kategorijama  <br> (6) Sustav prikazuje tablicu |
| Alternativni procesi | A – Nema transakcija za odabrano razdoblje  <br> (4a) Sustav ne pronalazi podatke  <br> (5a) Prikazuje se poruka o nedostatku podataka  <br> (6a) Korisnik može odabrati drugo razdoblje |



### 2.3.2. Skice ekrana uključenih u - Prikaz statistike 

U nastavku je prikazana skica ekrana koji je uključen u slučaj korištenja **Prikaz statistike **.

**Skica - Statistika troškova**

Korisniku se prikazuje kružni grafikon  koji vizualizira udio potrošnje po kategorijama za odabrani vremenski period.  
Svaki sektor grafikona prikazuje postotak koji određena kategorija (npr. Hrana i piće, Stanovanje, Prijevoz) zauzima u ukupnim troškovima.

Skica uključuje:
- Naslov “Statistika troškova”
- Prikaz podataka u postocima za svaku kategoriju
- Boje i oznake koje vizualno razlikuju kategorije


**Prikaz ekrana:**

![Statistika troškov](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/Prikaz%20statistike.jpg)


### 2.3.3. Dijagram slijeda - Prikaz statistike

Dijagram slijeda prikazuje komunikaciju između sudionika i komponenti sustava tijekom izvođenja slučaja korištenja **Prikaz statistike**.

**Kratak opis:**

1. Student inicira prikaz statistike otvaranjem odgovarajućeg modula.
2. UI prikazuje izbor za vremensko razdoblje, a korisnik odabire željeni mjesec/godinu.
3. Kontroler šalje zahtjev Servisu statistike, koji komunicira s bazom podataka.
4. Sustav dohvaća sve transakcije za zadano razdoblje i izračunava udjele po kategorijama.
5. Na temelju rezultata, sustav prikazuje tablicu ili poruku da nema dostupnih podataka.

**Alternativni tok:**

Ako za odabrano razdoblje **ne postoje podaci**, sustav vraća poruku umjesto prikaza grafikona.

**Dijagram slijeda:**

![skica DS2](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DS2.jpg)


### 2.3.4. Dijagram aktivnosti - Prikaz statistike

Dijagram aktivnosti prikazuje tok aktivnosti koje se odvijaju tijekom slučaja korištenja **Prikaz statistike**.  
Korisnik otvara modul za statistiku, odabire vremensko razdoblje, a sustav dohvaća relevantne podatke i prikazuje tablicu ili poruku da nema dostupnih podataka.

**Glavni tok aktivnosti:**

1. Otvaranje modula za statistiku  
2. Prikaz izbornika za odabir razdoblja  
3. Odabir razdoblja  
4. Dohvat podataka iz baze  
5. Grananje na temelju rezultata:
     - Ako postoje podaci:
     - Izračun udjela po kategorijama
     - Prikaz tablice
     - Ako nema podataka:
     - Prikaz poruke: "Nema podataka za prikaz"

**Dijagram aktivnosti:**

![skica DA2](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DA2.jpg)


### 2.3.5. Dijagram klasa - Prikaz statistike

Dijagram klasa prikazuje statičku strukturu sustava **FinTrack** relevantnu za slučaj korištenja **Prikaz statistike**, u kojem se korisniku prikazuju sažeti podaci o financijskim unosima, grupirani po kategorijama.

**Klase:**

- **Statistika** – model rezultata obrade podataka. Sadrži naziv kategorije, ukupan iznos i postotak udjela u ukupnoj potrošnji.
- **Unos** – predstavlja osnovnu jedinicu financijskog zapisa. Sadrži podatke poput vrste, opisa, iznosa i pripadajuće kategorije.
- **Kategorija** – sadrži identifikator i naziv kategorije kojoj unos pripada (npr. Hrana, Prijevoz).
- **StatistikaRepository** – servisna klasa koja izračunava statistiku na temelju svih unosa i vraća listu objekata tipa `Statistika`.
- **Baza podataka** – sloj koji omogućuje komunikaciju s fizičkom bazom podataka. Sadrži metodu `dohvatiPodatke()` koju koristi `StatistikaRepository`.

**Ključni odnosi:**

- Jedan **Unos** pripada jednoj **Kategoriji** (`1 — 0..*`, agregacija)
- Jedan **StatistikaRepository** koristi više instanci **Unosa** kao ulazne podatke (`1 — 0..*`)
- Jedan **StatistikaRepository** vraća više instanci klase **Statistika** (`1 — 0..*`)
- Jedan **StatistikaRepository** koristi **Bazu podataka** (`1 — 1`, agregacija)

**Dijagram klasa:**

![skica DK2](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/skica%20DK2.jpg)


## 2.4. Kompletan dijagram klasa

Kompletan dijagram klasa prikazuje sve domenske i servisne klase sustava **FinTrack**, kao i njihove međusobne odnose i povezanost s bazom podataka. Obuhvaća funkcionalnosti oba slučaja korištenja: **Unos prihoda ili troška** i **Prikaz statistike**.

#### **Klase:**

- **Unos** – osnovna jedinica zapisa u sustavu. Sadrži atribute kao što su vrsta (prihod/trošak), datum, iznos, opis i referencu na kategoriju.
- **Kategorija** – predstavlja unaprijed definiranu grupu kojoj pripada unos, sadrži identifikator i naziv.
- **Statistika** – klasa za prikaz rezultata obrade podataka. Sadrži naziv kategorije, ukupan iznos i postotak u ukupnoj potrošnji.
- **UnosRepository** – servisna klasa koja upravlja unosima. Implementira operacije za dohvat, unos, ažuriranje, brisanje i pretraživanje.
- **KategorijaRepository** – servisna klasa za dohvat dostupnih kategorija iz baze podataka.
- **StatistikaRepository** – servisna klasa koja na temelju svih unosa izračunava sažetak po kategorijama i vraća popis `Statistika` objekata.
- **Baza podataka** – sloj koji omogućuje komunikaciju sa stvarnom bazom podataka. Koriste ga sve servisne klase putem metode `dohvatiPodatke()`.

#### **Ključni odnosi:**

- Jedan **Unos** pripada jednoj **Kategoriji** (`1 — 0..*`, agregacija)
- Jedan **UnosRepository** upravlja s više **Unosa** (`1 — 0..*`, kompozicija)
- Jedan **UnosRepository** koristi **Bazu podataka** (`1 — 1`, agregacija)
- Jedan **KategorijaRepository** koristi **Bazu podataka** (`1 — 1`, agregacija)
- Jedan **StatistikaRepository** koristi više **Unosa** (`1 — 0..*`, asocijacija)
- Jedan **StatistikaRepository** vraća više instanci klase **Statistika** (`1 — 0..*`, asocijacija)
- Jedan **StatistikaRepository** koristi **Bazu podataka** (`1 — 1`, agregacija)

**Dijagram:**

![Kompletan DK](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/kompletan%20DK.jpg)


## 2.5. Kompletan model podataka (ERA dijagram)

ERA model prikazuje strukturu baze podataka sustava **FinTrack**. Model se sastoji od tri osnovna entiteta: `Korisnik`, `Unos` i `Kategorija`, koji čine srž aplikacije za upravljanje osobnim financijama. Entiteti su povezani relacijama koje odražavaju logiku sustava.

**Entiteti:**

- **Korisnik**
  - `Id` (PK) – jedinstveni identifikator korisnika
  - `Email` – adresa korisnika
  - `KorisnickoIme` – korisničko ime
  - `Lozinka` – lozinka za prijavu

- **Unos**
  - `Id` (PK) – jedinstveni identifikator unosa
  - `Vrsta` – prihod ili trošak
  - `Datum` – datum unosa
  - `Opis` – opis unosa
  - `Iznos` – novčani iznos
  - `KorisnikId` (FK) – strani ključ koji povezuje unos s korisnikom
  - `KategorijaId` (FK) – strani ključ koji povezuje unos s kategorijom

- **Kategorija**
  - `Id` (PK) – jedinstveni identifikator kategorije
  - `Naziv` – naziv kategorije (npr. Hrana, Prijevoz, Stanarina)

**Relacije:**

- Jedan **Korisnik** može imati više **Unosa** (`1 — *`)
- Jedna **Kategorija** može biti povezana s više **Unosa** (`1 — *`)

**Napomena:**
Entitet `Statistika` **nije uključen** u ERA model jer se ne pohranjuje u bazu podataka. Riječ je o privremenoj strukturi koja se koristi isključivo za prikaz rezultata unutar aplikacije i računa se iz postojećih podataka.

**ERA dijagram:**

![ERA](https://github.com/foivz/pi2025-zadace-mbarnjak23/blob/master/Documentation/ERA.jpg)


