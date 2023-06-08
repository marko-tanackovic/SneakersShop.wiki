
![baza123123123](https://github.com/marko-tanackovic/api/assets/98919650/dca940f3-9219-4361-96f7-c5efdaca7891)

Baza koja predstavlja prodavnicu patika sa porudzbinama. Omoguceno je ostavljenje komentara(recenzija) na svakom proizvodu. 

Vecina funkcionalnosti je dozvoljena samo autorizovanim korisnicima, dok je neautorizovanim korisnicima dozvoljeno samo pregledanje proizvoda, brendova i registracija.

Popunjavanje baze podataka je realizovan pomocu DatabaseController-a koriscenjem metoda POST. 
Realizovana je paginacija prilikom listanja porudzbina, a prilikom registracije i porucivanja se salje potvrdni mejl.
Pracenje svih aktivnosti je realizovano preko LogEntries tabele u bazi.
Uradjen je i upload fajlova koji se smesteni u foldere users i products u zavisnosti od unosa.

Funkcionalnost:
Users - mogucnost registracije neautorizovanog korisnika
      - mogucnost prikaza svih korisnika uz pretragu po Keyword-u, recenzijama, broju porudzbina
      - mogucnost prikaza jednog korisnika po ID-u
      - brisanje korisnika
      - azuriranje korisnika(obavezno ime i prezime, opciono username,lozinka i slika)
Brands - mogucnost prikaza svih brandova
       - mogucnost prikaza jednog brenda po ID-u
       - dodavanje novog branda uz validaciju
       - azuriranje imena brenda
       - brisanje brenda
Colors - mogucnost prikaza svih boja
       - mogucnost prikaza jedne boja po ID-u
       - dodavanje nove boje uz validaciju
       - azuriranje imena boje
       - brisanje boje
SizeCategories - mogucnost prikaza svih kategorija
               - mogucnost prikaza jedne kateogirje po ID-u
               - dodavanje nove kategorije uz validaciju
               - azuriranje imena kategorije
               - brisanje kategorije
Sizes - mogucnost prikaza svih velicina
      - 