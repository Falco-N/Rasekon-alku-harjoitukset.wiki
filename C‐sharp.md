# C#

C# on C-kielten perheeseen kuuluva käänettävä ohjelmointikieli. Se on rakennettu alunperin Microsoftin ekosysteemiä ajatellen. Alkuperäisenä ajatuksena on ollu luoda perus C-kieltä joustavampi, mutta C++ -kieltä yksinkeraisempi ohjelmointikieli kaupallishallinnollisten sovellusten rakentamiseen. Nykyisin kielellä voi tehdä myös pelejä.

Kielellö voi luoda Konsolisovelluksia (console application) ja graafisen käyttöliittymän omaavia ohjelmia. Windows ekosysteemissä käytetään kahta eri työvälinettä Windows Forms perinteisiin toimistosovelluksiin Windows-alustalle ja Windows Presentation Foundation (WPF).

C# on oliokieli (Object Oriented Programming, POP). Siinä kaikki ohjelmointi tehdään luokkien (class) avulla. Ne ovat myöhemmin muodostettavien olioiden malleja. Olioilla on ominaisuuksia (property) ja metodeja (method). 
Esim. voimme määritellä luokan ihmisille ja määritellä, että hänellä on ominaisuuksia, kuten:
* ikä
* pituus
* paino
* silmien väri

Terminologisesti luokassa ominaisuuksia kutsutaan kantiksi (field) ja vasta luokasta jodetussa (initiatedd) oliossa niitä kutsutaan ominaisuuksiksi. Luokan voidaan myös määritellä funktioita, joita olio-ohjelmoinissa kutsutaan metodeiksi (method) Metodin avulla olio tekee jotain: suorittaa laskutoimituksen, tallentaa tietoja tiedostoon tms.

Kun luokan tai ylipäänsä  C#-ohjelmaan määritellään ominaisuuksia ne ovat muuttujia (variable). käännettävissä ohjelmointikielissä muuttujien tietotyyppi on määriteltävä (type definition) ennen kuin muuttujalle annetaan arvo. useimissa tulkinkielissä tyyppi määräytyy silloin, kun muuttujalle annetaan arvo (set value).

| Englanti | Suomi | Käyttötarkoitus |
| --- | --- | --- |
int | kokonaisluku 32-bit | numerot ilman desimaalia, esim. 5
long | kokonaisluku 64-bit |
char | kirjain | yksittäinen merkki, esim. "k", huomaa kirjoitusasun lainamerkit
string | merkkijono |useammasta kirjaimesta koostuva teksti, esim. "abc" voidaan myös käyttää puolilainausmerkkejä tarvittaessa, esim. ´Abc "ABC" Cba´ "Abc´s favorite language is Python"
bool | totuusarvo | Boolen algebran totuusarvot true (tosi) ja false (epätosi)
decimal | decimaaliluku | suuri numeerinen tarkkuus max 29 numeroa
float | perustarkkuuden liukuluku | tarkkuus max 9 numeroa
double | kaksoistarkkuuden liukuluku | tarkkuus max 17 numeroa


> :bulb: kokonaislukuja on useita. Jos haluaa pelkästään positiivisia lukuja voi lisätä tietotyypin eteen u-kirjaimen (unsigned, etumerkitön). tämän eteen voi vielä lisätä n-kirjaimen (native), jolloin saadaan käyttöjärjestelmän maksimi.

Täydellinen dokumentaatio löytyy: https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types