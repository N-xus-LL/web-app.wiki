# Izvedene lastnosti

## Spletna aplikacija

### Avtentikacija uporabnika

#### Namen

Funkcionalnost omogoča varno registracijo, prijavo in odjavo uporabnikov.

#### Implementacija

Registracija poteka preko obrazca. Podatke validira zaledni del in ustvari novega uporabnika.

Uporabnik se prijavi z uporabniškim imenom/email-om in geslom, ki jih preveri zaledni del. Po uspešni prijavi sistem uporabniku dodeli JWT žeton, ki se uporablja za avtentikacijo nadaljnjih zahtevkov. Dostop do nekaterih strani je možno samo prijavljenim uporabnikom. Ob odjavi se avtentikacijski žeton odstrani in uporabnik izgubi dostop do teh strani.

Gesla se v podatkovni bazi ne shranjujejo kot besedilo, temveč so hashirana.

#### Uporaba

Registracija

* Uporabnik odpre spustni meni "Menu" in izbere "Register"
* Izpolni polja za uporabniško ime, email, geslo, ime in priimek
* Se registrira

Prijava

* Uporabnik odpre spustni meni "Menu" in izbere "Login"
* Vstavi uporabniško ime/email in geslo
* Se prijavi

### Upravljanje uporabniških profilov

#### Namen

Funkcionalnost omogoča uporabnikom, da lahko vidijo in spreminjajo svoj uporabniški profil. Uporabnik lahko spremeni svoje ime in priimek, uporabniško ime, email in geslo. Svoj uporabniški račun lahko tudi izbriše.

#### Implementacija

Stran za upravljanje s profilom je implementirana v knjižnici React. Omogočeno je spremenjanje imena, priimka, uporabniškega imena, email-a in gesla s pomočjo obrazcev. Ko uporabnik poskusi izbrisati svoj profil se pojavi okno, ki prosi za potrditev.

Shranjevanje sprememb in brisanje profila se izvaja preko REST API klicev na zaledni sistem. Pred shranjevanjem sprememb sistem preveri veljavnost vnesenih podatkov. Informacije o uporabniku se dinamično posodobijo po spremembi.

#### Uporaba

* Uporabnik odpre spustni meni "Menu" in izbere "Profile"
* Izpolni vsa polja, ki jih želi spremeniti
* Shrani spremembe profila
* Po potrebi zbriše svoj profil

### REST API

### Iskanje in filtriranje predmetov

#### Namen

Funkcionalnost omogoča uporabnikom, da iščejo predmete glede na ime in lokacijo. Uporabnik lahko poišče najbližji predmet ali vse predmete v določeni oddaljenosti od izbrane lokacije. Rezultate je mogoče prikazati tudi na zemljevidu.

#### Implementacija

Stran za iskanje predmetov je implementirana v knjižnici React. Seznam predmetov se dinamično posodablja glede na izbrane filtre.

Filtriranje po imenu se izvaja na strani odjemalca, medtem ko se prostorska iskanja izvajajo preko REST API klicev na zaledni sistem. Sistem omogoča iskanje najbližjega predmeta od izbrane lokacije ter iskanje vseh predmetov znotraj podanega radija.

Rezultate iskanja je mogoče prenesti tudi na stran z zemljevidom, kjer se prikažejo samo predmeti, ki ustrezajo trenutno izbranim kriterijem.

#### Uporaba

* Uporabnik odpre stran "Items"
* Po želji filtrira predmete po imenu
* Izbere lokacijo z vnosom naslova ali uporabo trenutne lokacije
* Določi radij iskanja
* Izvede iskanje najbližjega predmeta ali iskanje vseh predmetov v okolici
* Po potrebi prikaže rezultate na zemljevidu

### Izposoja predmeta

### Prikaz na zemljevidu

### Vizualizacija statistike

## Namizna aplikacija

### Parsanje podatkov

### Generator podatkov