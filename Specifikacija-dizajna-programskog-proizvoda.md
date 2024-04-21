# 2. Specifikacija dizajna programskog proizvoda

FOI StudentFeed<br>
Softver za praćenje narudžbi u studentskom restoranu<br>
<br>
Kolegij: Programsko inženjerstvo<br>
Akademska godina: 2023/2024<br>
Autor: Andrija Novaković<br>
Datum: 23.03.2024.<br>

## **2.1. Opis slučajeva korištenja**

Dijagram slučajeva korištenja opisuje sve funkcionalne zahtjeve navedene u specifikaciji korisničkih zahtjeva, točnije njih osam koji su obrađeni te su na dijagramu zapisani su u obliku koji je kraći i razumljiviji. Ti funkcionalni zahtjevi su:

* Sustav će omogućiti prijavu korisnika u sustav (FZ-1)
* Sustav će omogućiti unos novih korisnika, brisanje starih i uređivanje postojećih (FZ-2)
* Naknadno dodano kako bi detaljnije obraznožili utjecajnost uvida u ustav (FZ-2.1)
* Sustav će omogućiti praćenje narudžbe (FZ-3)
* Sustav će omogućiti izradu povratnih komentara (FZ-4)
* Sustav će omogućiti prikupljanje bodova (FZ-5)
* Sustav će omogućiti uvid u današnji meni (FZ-6)
* Sustav će omogućiti praćenje najpopularnijih jela (FZ-7)
* Sustav će omogućiti ocjenjivanje jela i količine jela (FZ-8)

Pomoću funkcionalnih zahtjeva kreirali smo dijagram koji izgleda ovako:

![1](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/51866283-7b55-4c1c-ac33-9036814af7c6)


## **2.2. Specifikacija slučaja korištenja UC1.**
<br>
Za 1. slučaja korištenja smo uzeli povratni komentari (FZ-4)<br>

![1 1](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/ec4985c9-769b-4f18-a9f7-ce9ed221c630)

### 2.2.1. Detaljna specifikacija UC1

Naziv  | ocjenjivanje jela i količine jela "FOI StudentFeed"
-|-
Kratki opis | Prije početka ocjejivanja, Student vrši prijavu u sustav kako bi mogao pristupiti sustavu i koristiti sav njegov potencijal. Te nakon kupnje nekoga jela mogu mu dati ocjenu od 1(najmanje) do 5(najviše).
Sudionici | Student i voditelj menze
Okidač | Korisniku je potreban pristup u sustavu.
Preduvjet | Student mora biti student kako bi imao pravo na prijavu u sustav
Stanje sustava nakon uspješnog izvršenja | Student dobiva mail zahvale za povratnu informaciju
Iznimke | Ukoliko student nije prijavljen znači da nije konzumirao obrok unutar posljednjih 24 sata
Stanje sustava nakon pojave iznimke | Studentu ne dobiva prikaz obroka
Standardni proces | Sustav prikazuje studentu zadnje konzumirane obroke(1). Student ima mogućnost odabira obrok iz dobivenog popisa koji je sustav ispisao(2). sustav generira formu povratnih informacija za odabrano jelo(3). Ako je student voljan ima mogućnost unosa ocjene za kvalitetu i količinu nekog obroka, te sustav sprema promjene(4). Sustav provjerava ispravnost unosa ocjena(5) Sustav šalje podatke u bazu podataka o ocjenama(6). Baza podataka sprema podatke na za to predviđeno mjesto(7) Sustav na mail šalje student poruku zahvale za ocjenjivanje jela(8)
Alternativni proces | Sustav javlja korisniku kako ne postoje obroci koji su konzumirani unutar posljenjih 24 sata (1)<br>(2-5) Kao i u standardnom procesu <br>Sustav izbacuje grešku oko ocjenjivanja ukoliko nije dobro upisana (6) <br>(7) i (8) Kao i u standardnom procesu



### 2.2.2. Skice ekrana uključenih u UC1

Imamo 3. skice, (skica 1 i 2) koje se sastoje od odabira ocjene za okus i ocjena za količinu hrane. Nakon odabira ocjene postoji mogućnost pisanja komentara na određeni obrok. Slika 1 Prikazuje ocjenjivanje okusa jela kojega je student konzumirao(nije nužno polje, ako student nije u mogućnost davanja povratne informacije ili ocjene postoji tipka nazad u ovakvome obliku "<-"). Slika 2 Prikazuje ocjenjivanje količine jela kojega je student konzumirao(nije nužno polje, ako student nije u mogućnost davanja povratne informacije ili ocjene postoji tipka nazad u ovakvome obliku "<-"). Slika 3 prikazuje pisanje povratne napomene za određeno jelo(nije nužno polje, ako student nije u mogućnost davanja povratne informacije postoji tipka nazad u ovakvome obliku "<-")

![2](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/050d187c-f093-42e3-a857-5c4ce5cdb7dc)

![3](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/d623fda1-5886-4884-bac5-0b50f95cea7c)

![4](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/1e2da9f0-05e4-4dee-b5d6-3fa0d0b78730)


### 2.2.3. Dijagram slijeda UC1

![5](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/7806d344-c6ba-4495-8239-00082a5eb5d7)


### 2.2.4. Dijagram aktivnosti UC1

![6](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/9b6d4fe2-1a04-44eb-ba4c-ef53eddb2f64)


### 2.2.5. Dijagram klasa UC1

![7](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/80008d92-aaec-47e4-b9c2-ead8967c8c75)


## **2.3. Specifikacija slučaja korištenja UC2.**
<br>
Za 2. slučaja korištenja smo uzeli Prijavu u sustav (FZ-1)<br>

![1 2](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/92baab88-c6f7-44de-828b-6f1a8cc0c7bd)

### 2.3.1. Detaljna specifikacija UC2

Naziv  | Prijava u sustav "FOI StudentFeed"
-|-
Kratki opis | Prije početka ocjejivanja, Student vrši prijavu u sustav kako bi mogao pristupiti sustavu i koristiti sav njegov potencijal. Te nakon kupnje nekoga jela mogu mu dati ocjenu od 1(najmanje) do 5(najviše).
Sudionici | Student i voditelj menze
Okidač | Korisniku je potreban pristup u sustavu.
Preduvjet | Student mora biti student kako bi imao pravo na prijavu u sustav
Stanje sustava nakon uspješnog izvršenja | Student dobiva mail zahvale za povratnu informaciju
Iznimke | Ukoliko student nije prijavljen znači da nije konzumirao obrok unutar posljednjih 24 sata
Stanje sustava nakon pojave iznimke | Studentu ne dobiva prikaz obroka
Standardni proces | Sustav prikazuje studentu zadnje konzumirane obroke(1). Student ima mogućnost odabira obrok iz dobivenog popisa koji je sustav ispisao(2). sustav generira formu povratnih informacija za odabrano jelo(3). Ako je student voljan ima mogućnost unosa ocjene za kvalitetu i količinu nekog obroka, te sustav sprema promjene(4). Sustav provjerava ispravnost unosa ocjena(5) Sustav šalje podatke u bazu podataka o ocjenama(6). Baza podataka sprema podatke na za to predviđeno mjesto(7) Sustav na mail šalje student poruku zahvale za ocjenjivanje jela(8)
Alternativni proces | Sustav javlja korisniku kako ne postoje obroci koji su konzumirani unutar posljenjih 24 sata (1)<br>(2-5) Kao i u standardnom procesu <br>Sustav izbacuje grešku oko ocjenjivanja ukoliko nije dobro upisana (6) <br>(7) i (8) Kao i u standardnom procesu

### 2.3.2. Skice ekrana uključenih u UC2



### 2.3.3. Dijagram slijeda UC2



### 2.3.4. Dijagram aktivnosti UC2


### 2.3.5. Dijagram klasa UC2



## **2.4. Kompletan dijagram klasa**


## **2.5. Kompletan model podataka (ERA dijagram)**



