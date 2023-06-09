
![baza123123123](https://github.com/marko-tanackovic/api/assets/98919650/dca940f3-9219-4361-96f7-c5efdaca7891)

Baza koja predstavlja prodavnicu patika sa porudzbinama. Omoguceno je ostavljenje komentara(recenzija) na svakom proizvodu. 

Vecina funkcionalnosti je dozvoljena samo autorizovanim korisnicima, dok je neautorizovanim korisnicima dozvoljeno samo pregledanje proizvoda, brendova i registracija.

Popunjavanje baze podataka je realizovan pomocu DatabaseController-a koriscenjem metoda POST. 
Realizovana je paginacija prilikom listanja porudzbina, a prilikom registracije i porucivanja se salje potvrdni mejl.
Pracenje svih aktivnosti je realizovano preko LogEntries tabele u bazi.
Uradjen je i upload fajlova koji se smesteni u foldere users i products u zavisnosti od unosa.

Funkcionalnost:
1. Users 
* mogucnost registracije neautorizovanog korisnika uz slanje mejla koje ne radi
* mogucnost prikaza svih korisnika uz pretragu po Keyword-u, recenzijama, broju porudzbina
* mogucnost prikaza jednog korisnika po ID-u
* brisanje korisnika
* azuriranje korisnika(obavezno ime i prezime, opciono username,lozinka i slika)
2. Brands
* mogucnost prikaza svih brandova
* mogucnost prikaza jednog brenda po ID-u
* dodavanje novog branda uz validaciju
* azuriranje imena brenda
* brisanje brenda
3. Colors  
* mogucnost prikaza svih boja
* mogucnost prikaza jedne boja po ID-u
* dodavanje nove boje uz validaciju
* azuriranje imena boje
* brisanje boje
4. SizeCategories 
* mogucnost prikaza svih kategorija
* mogucnost prikaza jedne kategorije po ID-u
* dodavanje nove kategorije uz validaciju
* azuriranje imena kategorije
* brisanje kategorije
5. Sizes 
* mogucnost prikaza svih velicina
* mogucnost prikaza jedne velicine po ID-u
* dodavanje nove velicine uz validaciju(u istoj kategoriji ne mogu dva ista broja)
* azuriranje velicine
* brisanje velicine
6. Cities
* mogucnost prikaza svih gradova
* mogucnost prikaza jednog grada po ID-u
* dodavanje novog grada uz validaciju
* azuriranje grada
* brisanje grada
7. Stores
* mogucnost prikaza svih prodavnica uz pretragu po imenu
* mogucnost prikaza jedne prodavnice po ID-u
* dodavanje nove prodavnice uz validaciju(ne mogu dve prodavnice u istom gradu na istoj adresi)
* azuriranje prodavnice
* brisanje prodavnice
8. Roles
* mogucnost prikaza svih uloga
* promena uloge korisnicima
9. Products
* prikaz svih proizvoda uz filtriranje
* prikaz jednog proizvoda po ID-u
* dodavanje novog proizvoda uz validaciju i upload slike
* azuriranje proizvoda uz validaciju
* brisanje proizvoda
10. Reviews
* prikaz svih recenzija(komentara)
* prikaz jedne recenzije po ID-u
* dodavanje nove recenzije(ako postoji roditelj ne treba productId)
* azuriranje recenzije
* brisanje recenzije
11. Orders
* prikaz svih porudzbina sa paginacijom
* prikaz jedne porudzbine po ID-u
* dodavanje nove porudzbine uz slanje maila koje ne radi
* azuriranje statusa porudzbine i u slucaja da je stigla datuma
* brisanje porudzbine
12. ProductSize
* dodavanje novih kombinacija patika i velicina u radnjama
* azuriranje kolicine odredjenog proizvoda u prodavnicama
13. LogEntries
* mogucnost pretrage logova po actor-u, datumu i imenu slucaja