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
* Sustav će omogućiti praćenje narudžbe (FZ-3)
* Sustav će omogućiti izradu povratnih komentara (FZ-4)
* Sustav će omogućiti prikupljanje bodova (FZ-5)
* Sustav će omogućiti uvid u današnji meni (FZ-6)
* Sustav će omogućiti praćenje najpopularnijih jela (FZ-7)
* Sustav će omogućiti ocjenjivanje jela i količine jela (FZ-8)

Pomoću funkcionalnih zahtjeva kreirali smo dijagram koji izgleda ovako:

![1](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/2b13b93f-a220-47ec-8de9-2a14a878b2fc)


## **2.2. Specifikacija slučaja korištenja UC1. (naziv UC1)**

Naziv  | Prijava u sustav "FOI StudentFeed"
-|-
Kratki opis | Prije početka kreiranja samog upita, student i djelatnik vrše prijavu u sustav kako bi mogli pristupiti sustavu i koristiti sav njegov potencijal. Student prije prijave u sustav treba postojati u studentskom sustavu kako bi uopće imao pravo prijave u sustav. Dok djelatnik mora postojati kao djelatnik s posebnim podatcima za prijavu, kada steknu pravo u sustav mogu se registrirati i zatim prijaviti.
Sudionici | Student, Djelatnik, SCVZ centar
Okidač | Korisniku je potreban pristup u sustavu.
Preduvjet | Student mora biti student kako bi imao pravo na prijavu u sustav <br>djelatnik mora biti u radnom odnosu za ulazak u sustav 
Stanje sustava nakon uspješnog izvršenja | Korisnik aplikacije ima uvid u sva jela koje menza taj dan priprema(kao i vremenske informacije o dostupnosti tih jela) 
Iznimke | Registracija svakog studenta je jednaka <br>Svaki djelatnik ima svoje posebne podatke za prijavu u sustav
Stanje sustava nakon pojave iznimke | Sustav javlja grešku te upozorava korisnika za ispravan unos podataka ili obavezno ispunjavanje polja ovisno o situaciji
Standardni proces | Korisnik unosi potrebne podatke za registraciju(1). Samim unosom podataka korisnik želi pristup sustavu (2). sustav dobiva podatke za registraciju(3). Sustav vrši provjeru unesenih podataka podataka u sustav(4). Nakon obrade podataka sustav obavijesti korisnika o neuspješnoj ili uspješnoj registraciji u sustav(5). Ako je uspješna prijava korisnik vrši prijavu u sustav unosnom korisničkog imena i lozinke(6). Ako je neuspješna prijava korisnik dobiva povratnu poruku o grešci te ga traži ponovan unos podataka(7). Sustav obavještava korisnika o uspješnoj prijavi i omogućuje ulaz u sustav (8)
Alternativni proces |  (2-5) procesi su nužni, ali mogu se preskočiti ako je student već registrirani korisnik sustava.  (1. i 8. procesi) korisniku omogućuju direktan ulaz u sustav.

### 2.2.1. Detaljna specifikacija UC1



### 2.2.2. Skice ekrana uključenih u UC1



### 2.2.3. Dijagram slijeda UC1



### 2.2.4. Dijagram aktivnosti UC1


### 2.2.5. Dijagram klasa UC1



## **2.3. Specifikacija slučaja korištenja UC2. (naziv UC2)**



### 2.3.1. Detaljna specifikacija UC2



### 2.3.2. Skice ekrana uključenih u UC2



### 2.3.3. Dijagram slijeda UC2



### 2.3.4. Dijagram aktivnosti UC2


### 2.3.5. Dijagram klasa UC2



## **2.4. Kompletan dijagram klasa**


## **2.5. Kompletan model podataka (ERA dijagram)**



