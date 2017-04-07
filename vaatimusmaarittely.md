# Vaatimusmäärittely


## Sisällysluettelo

* [Johdanto](#johdanto)
* [Asiakastarina](#asiakastarina)
* [Sidosryhmät ja profiilikuvaukset](#sidosryhmät-ja-profiilikuvaukset)
* [Asiakaspolku](#asiakaspolku)
* [Tarttumapintakaavio](#tarttumapintakaavio)
* [Käyttötapaus](#käyttötapaus)
* [Toiminnalliset vaatimukset](#toiminnalliset-vaatimukset)
* [Ei-toiminnalliset vaatimukset](#ei-toiminnalliset-vaatimukset)
* [Prototyyppi](#prototyyppi)
* [Ominaisuudet](#ominaisuudet)
* [Testitapaukset](#testitapaukset)

## Johdanto

Tilaaja Karo haluaa, että hänellä suunnitellaan opinnäytetyöprosessiin sopiva järjestelmä.  
Karo on tehnyt itseisarviointiin jonkunlaisen alkeellisen version. Tilaaja haluaa, että järjestelmä on mahdollisimman automaattinen.  
Järjestelmällä tulisi pystyä tekemään vähintään nykyisen opinnäytetyöprosessin mukaiset toiminpiteet.  

## Asiakastarina
Opiskelija palauttaa opinnäytetyönsä arviointisovellukseen. Määritetyt arvioijat arviovat ja opiskelijalle tulee sähköpostia, että nyt arviointisovellukseen on tullut arvioijilta kommentteja ja parannusehdotuksia. Opiskelija tekee ehdotetut muutokset ja palauttaa päivitetyn version. Opiskelija saa sähköpostiinsa ilmoituksen, kun opinnäytetyö on mahdollisesti hyväksytty ja arvioitu.

## Sidosryhmät ja profiilikuvaukset
![](https://github.com/sirz/TTOS0100/wiki/sidosryhmat.png)
* Opiskelijat - Opinnäytetyö edessä. Käyttävät palvelua opparinsa arvoitavaksi annettavaksi, sekä itse- ja vertaisarviointiin.  
..*[Profiili 1 - Opiskelija Petri](profiili-1-opiskelija-Petri)  
..*[Profiili 2 - Vertaisarvioija Olli](profiili-2-vertaisarvioija-Olli)  
* Ohjaajat - Ohjaa opinnäytetyön etenemistä ja osallistuu arviointiin.  
..*[Profiili 3 - 1. Ohjaaja Sakke](profiili-3-ohjaaja-sakke)  
..*[Profiili 4 - 2. Ohjaaja Vimppa](profiili-4-ohjaaja-vimppa)  
* Tilaaja  
..*[Profiili 5 - Tilaaja Samuel](profiili-5-tilaaja-samuel)  
* Koulutusvastaava  - Hyväksyy aiheen ja määrää ohjaajat. Osallistuu työn arviointiin lopuksi.  
..*[Profiili 6 - Koulutusvastaava Matias](profiili-6-vastaava-matias)  

## Asiakaspolku
Opiskelija Petrin asiakaspolku.
![](https://github.com/sirz/TTOS0100/wiki/polkua.png)  

## Tarttumapintakaavio
![](https://github.com/sirz/TTOS0100/wiki/tarttuma.png)  

## Käyttötapaus
* [Käyttötapaus 1 - Sisäänkirjautuminen](käyttötapaus-1-kirjautuminen)  
* [Käyttötapaus 2 - Arviointi](käyttötapaus-2-arviointi)  

## Yleiset toiminnalliset vaatimukset

| id        | Vaatimuksen kuvaus           
| ------------- |:-------------:|
| YTV0001     | Palvelun on heitettävä ulos jos on kauan toimettomana |
| YTV0002     | Kirjautuminen täytyy toimia koulun tunnareilla |
| YTV0003     | Palvelussa pitää olla suomi, englanti ja ruotsi mahdollisina kielinä |
| YTV0004     | Opinnäytetyö pitää olla luettavissa palvelusta |
| YTV0005     | Opiskelijoiden ei pidä kyetä näkemään muiden töitä |
| YTV0006     | Arvioinnin pausettaminen ja jatkaminen myöhemmin pitää olla mahdollista |
| YTV0007     | Eri vaiheiden valmistumisen ilmoitukset lähettäminen osallisille |
| YTV0008     | Arvostelukriteerit pitää olla näkyvillä arvosteluvaiheessa |
| YTV0009     | Tilaajan on pystyttävä osallistumaan arviointiin ilman rekisteröitymistä erillisen henkilökohtaisen linkin kautta |
| YTV0010     | Opiskelija voi palauttaa työn docx tai pdf muodossa |

## Ei-toiminnalliset vaatimukset

| id        | Vaatimuksen kuvaus  | Kategoria           
| ------------- |:-------------:|
| ETV0001     | HTTPS-yhteys | Tietoturva |
| ETV0002     | Tietokannassa kaiken pitää olla salattuna | Tietoturva |
| ETV0003     | Ei saa olla resurssiahne | Suorituskyky |
| ETV0004     | Palvelun pitää kyetä toimimaan 1000 yhtäaikaisen henkilön kuormalla | Suorituskyky |
| ETV0005     | Pitää toimia labranetin ulkopuolelta | Muu |
| ETV0006     | Mobiilituki yleisille mobiilikäyttöjärjestelmille | Muu |
| ETV0007     | Täytyy toimia kaikissa oleellisissa selaimissa | Muu |
| ETV0008     | Käyttöliittymän on oltava helppokäyttöinen | Muu |
| ETV0009     | Mobiililaitetuki | Muu |

## Prototyyppi

## Ominaisuudet

## Testitapaukset

