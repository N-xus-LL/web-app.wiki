# Projektne Specifikacije

## Namen projekta

V sodobnih skupnostih pogosto obstaja veliko predmetov (npr. električno orodje, športna oprema, knjige), ki jih ljudje uporabijo le redko – večino časa pa stojijo neizkoriščeni. Hkrati si drugi člani skupnosti želijo tak predmet začasno izposoditi, vendar ga ne morejo najti, ne vedo komu zaupati, ali pa je nakup novega predmeta predraga in neekološka izbira.

Namen projekta je ustvariti varno platformo za začasno izposojo predmetov, kjer lahko uporabniki svoje predmete dodajo v sistem, ki si jih lahko potem drugi uporabniki izposodijo.

## Pregled rešitve problema

LendLoop je platforma, ki omogoča uporabnikom, da svoje fizične predmete registrirajo (vsak predmet dobi digitalno identiteto) in jih uporabijo kot zavarovanje za mikroposojila ali za lokalno izposojo znotraj skupnosti.

Spletna aplikacija omogoča prijavo v sistem, kjer lahko uporabniki dodajo svoj predmet, ki je nato prikazan na zemljevidu. Uporabniki lahko iščejo predmete, ki jih potrebujejo, in si jih rezervirajo ali izposodijo za določen čas. Sistem vodi evidenco transakcij in zgodovine izposoje. Za zagotavljanje transparentnosti se uporablja tehnologija veriženja blokov. Programska rešitev temelji na sodobni večslojni arhitekturi, ki jasno ločuje čelni del, zaledni del in podatkovno bazo. Takšen pristop zagotavlja visoko modularnost, lažje vzdrževanje in skalabilnost sistema.

Poleg spletne aplikacije rešitev vključuje tudi namizno aplikacijo, ki služi kot orodje za upravljanje podatkov in generiranje testnih podatkov za podatkovno bazo. Namizna aplikacija ni namenjena končnim uporabnikom, temveč je namenjena administraciji. Administrator lahko ročno doda nove podatke, generira testne primere ali pa uredi podatke pridobljene iz interneta. Podatke v podatkovni bazi je možno spreminjati in brisati. Namizna aplikacija za upravljanje s podatkovno bazo uporablja REST API, ki jo omogoča spletna aplikacija.

### Tehnološki pregled rešitve

Glavne uporabljene tehnologije:

* Čelni del spletne aplikacije: React (JavaScript)
* Zaledni del spletne aplikacije: Kotlin z ogrodjem Ktor
* Namizna aplikacija: Kotlin
* Podatkovna baza: PostgreSQL s razširitvijo PostGIS
* Spletni strežnik: Nginx kot reverse proxy
* Gradnja in razvoj: Vite, pnpm

## Funkcionalne zahteve

* Sistem omogoča registracijo in prijavo uporabnikov
* Uporabniki lahko ustvarijo, urejajo in brišejo predmete v svojem profilu
* Sistem omogoča prikaz predmeta na interaktivnem zemljevidu
* Uporabniki lahko iščejo in filtrirajo predmete
* Uporabniki si lahko izposodijo predmet
* Sistem omogoča izbiro lokacije izposoje
* Sistem vodi zgodovino izposoj in transakcij
* Sistem omogoča urejanje uporabniških profilov in pregledovanje predmetov
* Zaledni del omogoča komunikacijo preko REST API

## Sistemske zahteve

### Splošne zahteve

* Sistem zahteva internetno povezavo
* Sistem omogoča komunikacijo preko REST API arhitekture
* Podatki so shranjeni v relacijski podatkovni bazi PostgreSQL

### Zahteve spletne aplikacije

* Podprti brskalniki: Chrome, Firefox, Edge
* Za prikaz lokacije uporabnika na zemljevidu mora biti dovoljen dostop do lokacije
* Uporabnik mora imeti omogočen JavaScript v brskalniku

### Zahteve namizne aplikacije

* Aplikacija deluje na operacijskem sistemu Windows, Unix in Mac OS
* Zahteva nameščen Kotlin runtime
* Za delovanje scraping funkcionalnosti zahteva dostop do interneta