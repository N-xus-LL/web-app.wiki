# Izvedene lastnosti

## Spletna aplikacija

### Avtentikacija uporabnika

### Upravljanje uporabniških profilov

### REST API

### Iskanje in filtriranje predmetov

#### Namen

Omogoča uporabnikom, da iščejo predmete glede na ime in lokacijo. Uporabnik lahko poišče najbližji predmet ali vse predmete v določeni oddaljenosti od izbrane lokacije. Rezultate je mogoče prikazati tudi na zemljevidu.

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