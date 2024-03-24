FOI StudentFeed <br>
Softver za praćenje narudžbi u studentskom restoranu

**Kolegij**: Programsko inženjerstvo<br>
**Akademska godina**: 2023/2024<br>
**Autor**: Andrija Novaković<br>
**Datum**: 23.03.2024.<br>


# 1. Uvod

## 1.1. Svrha
Ovaj dokument ima za cilj jasno definirati potrebe i zahtjeve korisnika za izradu programskog rješenja te opisati funkcionalnosti i karakteristike novog informacijskog sustava koji će podržati rad SCVZ-a.  Ciljane skupine kojima je ovaj dokument namijenjen su svi dionici uključeni u razvoj, implementaciju i korištenje ovog sustava, uključujući voditelje menze, zaposlenike, kao i samu studentsku populaciju. Specifikacija zahtjeva precizno definiranja zahtjeva korisnika, uključujući funkcionalne i nefunkcionalne zahtjeve, kako bi se osiguralo da novi sustav odgovara potrebama korisnika. Sustav detaljno opisuje sve mogućnosti koje sustav treba pružiti, uključujući mogućnosti recenziranja obroka, praćenja narudžbi, evidencije uobičajenih narudžbi i generiranja izvještaja. Struktura dokumenta se temelji na tehničkom predlošku definiranja softverskih zahtjeva IEEE 830-1998 Recommended Practice for Software Requirements Specifications.

## 1.2. Opseg
Prilikom vođenja bolje uslužne djelatnosti u varaždinskom studentskom restoranu potreba vlasnika/ce je svoje podatke organizirati i omogućiti bolje upravljanje istima. Proces započinje tako što će student naruči neki svoj meni koji mu odgovara, te će imati mogućnost ocjenjivanja tog cijeloga meni-a uz prvu ocjenu namijenjenu za okus samoga jela, a druga ocjena će biti namijenjena količini meni-a, ali za mogućnost davanja svojega mišljenja ta narudžba ne smije biti starija od 24h. Obroci će se ocjenjivati na skali od 1 do 5. Opcionalno će korisnici na kraju moći dati i svoj komentar. Nakon stvaranja recenzije korisnicima se poklanjaju poklon bodovi koje se mogu pretvoriti u kupone. Kuponom će se smanjiti saldo narudžbe studenta. Također novi sustav trebao poboljšati zadovoljstvo korisnika menze, na način da se smanjilo čekanje u menzi. Bilo bi omogućeno naručivanje kroz aplikaciju umjesto naručivanja na blagajni menze, Kako bi se olakšao protok narudžbi, studentski dio aplikacije omogućit će praćenje statusa narudžbe. Aplikacija će omogućiti samo upis narudžbe cijelog menija te neće biti moguće
naručivati pojedine stavke. narudžba može imati jedan od definiranih statusa, a prilikom promjene
svakog od njih bit će zabilježeno trenutno vrijeme u svrhu praćenja.


Imamo 4 moguća statusa prilikom posluge narudžbe:


![1](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/fb6f88cc-bd6d-4c7d-a2af-52bfa1ad472a)

Zaposlenici menze moći će definirati katalog svih dostupnih jela. Kako bi se zaposlenicima omogućio lakši uvid u stanje, kroz modul za izvještavanje bit će
omogućeno praćenje najpopularnijih jela za taj dan/tjedan/mjesec te će se voditi računa o izvještaju o brzini pripreme neke narudžbe. 


Za svaki dan u tjednu definirat će se tri menija, gdje će svaki od njih morat imati po jednu od stavki iz svake od sljedećih kategorija:


![2](https://github.com/foivz/pi2024-zadace-anovakovic19/assets/126497525/a1aad682-867d-464f-85b6-27f89b4088fe)

Studenti će se u aplikaciju moći prijavljivati s pomoću X-ice ili ručno na temelju JMBAG-a i unaprijed zadane lozinke. Valjanost studentskih prava provjerava se u skladu s ISSP-om. Analizom ovih problema i korisničkih potreba, predlažemo izradu novog softversko rješenja nazvanog FOI SF. Bitno je naglasiti da je ovo interni program za praćenje narudžbi u studentskom restoranu kojemu je cilj smanjiti gužve te poboljšati kvalitetu usluge. U njega će se moći prijaviti radnici i studenti, studenti kako bi dali svoj utisak na hranu i poslugu koja uvijek može biti bolja, a radnici kao evidenciju narudžbi.


## 1.3. Definicije, akronimi i skraćenice
SCVZ - Studentski centar Varaždin<br>
ISSP - Informacijski sustav studentskih prava<br>
FOI SF - FOI StudentFeed<br>

## 1.4. Reference

* “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online].<br>
Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841
*  Dokument opisa problemske domene
* Skice izrađene u alatu Wireframe.cc - https://wireframe.cc

## 1.5. Struktura dokumenta
U **prvom poglavlju** dokumenta objasnili smo sve problemske domene projekta i definirali potrebne korisničke zahtjeve
prema željenom softveru. 


U **drugom poglavlju** detaljnije ćemo se baviti perspektivom proizvoda i funkcijom proizvoda s korisnicima i drugim sustavima potrebnima
za izradu ovoga programskog rješenja. Bavit ćemo se opširnijim opisom karakteristike krajnjih korisnika i funkcije koje će naš
program izvršavati. Mora će biti i opisana ograničenja na koja se mora paziti prilikom same izrade softvera.

U **Trećem poglavlju** ćemo detaljno definira sve funkcionalne zahtjeve za FOI SF potrebne nekim dizajnerima i programerima kojima trebamo navesti što 
uzeti u obzir pri rješavanju problema. U tome poglavlju mogu se naći smjernice za početak osmišljavanja samoga programa. Poglavlje sadrži potrebne zahtjeve, detaljna objašnjenja zahtjeva, obrazloženja, prioritet, načine provjere i izvore.

U **četvrtom poglavlju** specificiramo nefunkcionalne zahtjeve za FOI SF koje bi programeri i dizajneri trebali morali uzimati u obzir prilikom odabira pristupa rješavanja problema i dizajniranja ,a ključne su za ispravan, kvalitetan i siguran rad softvera

U **petom poglavlju** vizualno skiciramo, dizajn FOI SF-a u trenutku kada ga neki korisnik upotrebljava. Ovim poglavljem ističemo samo vizualizaciju aplikacije, ne i njezin krajnji dizajn.

# 2. OPĆENITI OPIS

## 2.1. Perspektiva prozvoda

## 2.2 Funkcija proizvoda

## 2.3 Karakteristike korisnika

## 2.4. Ograničenja

## 2.5 Pretpostavke i ovisnosti

## 2.6 Ostalo
Nema potrebe za navođenjem dodatnih informacija.

# 3. FUNKCIONALNI ZAHTJEVI


## 3.1 Dinamika realizacije zahtjeva

# 4. NEFUNCIONALNI ZAHTJEVI

## 4.1. Izgled softvera

## 4.2. Upotrebljivost softvera

## 4.3. Performanse softvera

## 4.4 Izvođenje softvera i okruženje

## 4.5 Sigurnost i privatnost

## 4.6. Ostalo
Nema potrebe za definiranjem dodatnih nefunkcionalnih zahtjeva.

# 5. SKICE ZASLONA
