Java környezet- és programnyelv: 

IDE: 
Integrált fejlesztői környezet(szoftvereszköz), amelyet fejlesztők használnak szoftverfejlesztéshez. Fordítás, hibakezelés és keresés, projektkezelés, kódszerkesztés, tesztelés, integráció,pluginok, dokoumentációkhoz való hozzárférés. Pl.Eqlipse, VS code, Intellij Idea…(Ultimate fejlettebb)

A fordító (compiler) egy olyan szoftver vagy eszköz, amely a magas szintű programozási nyelven írt forráskódot átalakítja olyan alacsony szintű gépi kódra vagy köztes kódra, amelyet a számítógép vagy virtuális gép értelmezni és futtatni tud. Java forráskód lefordul alacsonyabb szintű gépi kódra vagy köztes bytecode-ra, amelyet a Java Virtuális Gép (JVM) értelmez.
Szintaktikai hiba: elírás, a nyelv szabályait sértő kód (pl. hiányzó ;). A fordító jelzi, a program el sem indul.
A szemantikai hiba (logikai hiba) azt jelenti: a program lefordul és lefut, de nem azt csinálja, amit szeretnél. A kód szabályos, de a jelentése (logikája) rossz.Kód helyesen van e struktúrálva és




Memóriakezelés:  
Java nyelvben a JVM- Java virtuális gép végzi a a memóriakezelést.

Stack (verem) metódushívások és lokális változók itt kerülnek tárolásra , referenciák
LIFO működés: a legutoljára hozzáadott elem kerül először eltávolításra.
Metódus működése alatt élnek csak ,majd automata eltávra kerülnek.
Metódus adatai, vissz.érték, paraméterek kitörlődnek.
Primitív típusok és referenciák kerülnek oda.

Heap (kupac) objektumokat tárol, osztályok példányai is ide jönnek létre. Ha már nincsen rájuk referencia, hivatkozás(célzás)akkor kitörlődik az objektum és tartalma.
Osztályváltozó, lokális változó ha van rá referencia,marad ha nincsen akkor  szemétgyűjtő törli.

String pool: egy speciális terület a HEAP memóriában
Az alapértelmzetett karakterlácokat tartalmazza.String osztály segítségével karakterláncot létrehozva ellenőrzi van e már olyan string, ha nincs akkor nme hoz létre újat. Viszont ha  a new -val hozom létre, akkor mindig új string jön létre.
Garbage collector: szemétgyűjtő automatikusan ismeri fel azokat a memóriaterületeket, amelyekre már nincsen szükség.

Null referenciásokra már nincsen szükség. A referencia egy hivatkozás, amely megmondja hol van az objektum a kupacban, mint egy cím vagy egy mutató.
my object=  new My Object();
obj= null -> megy a szemétbe

két technika, hogy hatékonyabban tudjuk kezelni az objektumokat.
Weak referenz: objektum mar nem erősen elérhető,addig tartja életben , tehát gyenge.
Soft referez: a szemétgyűjtő csak akkor törli ha kevés a memória.
Segít a JVM-nek a memóriakezelésben, lehetővé teszi az objektumok automatikus felszabadításást.
Lokális változó: olyan változó, amit egy blokkon belül hozok létre, csak ott létezik.
Implementáslás: megvalósítás, kódban leprogramozom amit előre elterveztem.
Resorce: fájl, hálózati kapcsolat,adatbázis-kapcsolat. Erőforrások.

Try with resorce erőforrás kapcsolatot automatikusan lezárja.Try catch blokk végén.

Az OutOfMemoryError azt jelenti: elfogyott a memória. A JVM nem tud több helyet adni a kupacban (heap) egy új objektumnak, még a szemétgyűjtés után sem.


JAVA KULCSSZAVAK: 
public: A "public" kulcsszó azt jelzi, hogy egy osztály, metódus vagy változó nyilvánosan hozzáférhető más osztályok számára.
private: A "private" kulcsszó azt jelenti, hogy egy osztály, metódus vagy változó csak az adott osztályon belül látható, és más osztályok nem férhetnek hozzá.

protected: A "protected" módosítóval ellátott elemekre csak azok a származtatott osztályok férhetnek hozzá, amelyek az adott osztályból származnak. Ez egyfajta korlátozott hozzáférést biztosít az öröklési hierarchiában.

static: A "static" kulcsszó azt jelzi, hogy egy metódus vagy változó osztályszinten van definiálva, és nem szükséges az osztály példányosítása ahhoz, hogy elérhető legyen.
final: A "final" kulcsszó azt jelenti, hogy egy osztály nem öröklődhet más osztályok által, vagy egy változó értéke nem változhat.
class:  A "class" kulcsszóval definiáljuk a Java osztályokat, amelyek az objektumorientált programozás alapvető építőelemei.

A rekurzió (recursion) az, amikor egy függvény saját magát hívja meg, amíg el nem ér egy megállási pontot.
For ciklus: index, számoló alapú. kezdőérték, feltétel és egy iteráció, egy lépés, amely meghatározza, hogy hány ismétlés lesz.
Foreach ciklus: végigmegy a lista vagy tömb elemein
Ezeket akkor használjuk, ha ismétlődő feladatokat hajtunk végre.
# Backend-Jegyzet

enum: Egy elem ami lehetővé teszi, hogy egy konstans értéket hozzunk létre. 
Tehát minden egyes "enum" elem (tag) egy public, static és final attribútumként jelenik
meg az "enum" típusban

for: A "for" kulcsszóval ciklusokat hozhatunk létre a kódban.
► while: A "while" kulcsszóval egy feltétel alapján ismétlődő ciklusokat
hozhatunk létre.
► return: A "return" kulcsszóval visszatérési értéket adhatunk meg egy
metódusban. Void esetén nem használható return! DEEEE egy for ciklusból ki
tud lépni, visszatérési érték nélkül! Lásd későbbi példa!
► break: A "break" kulcsszó használata lehetővé teszi a programnak, hogy
azonnal kilépjen a legbelső ciklusból vagy a switch utasításból. Amikor a break
kulcsszót találja a program, a vezérlés azonnal átlép a következő utasításra a
cikluson kívül vagy a switch utasítás után.
► continue: A "continue" kulcsszó használata arra utasítja a programot, hogy az
aktuális ciklusiterációt ne fejezze be, hanem térjen vissza a ciklus
kezdetéhez, és folytassa a következő iterációt

new: A "new" kulcsszóval objektumokat hozunk létre egy osztály sablonjából.
► void: A "void" kulcsszó azt jelzi, hogy egy metódusnak nincs visszatérési értéke.
► if: Az "if" kulcsszóval feltételes elágazásokat hozhatunk létre a kódban.
► else if: ezt is vezérlési szerkezetben használják. Az "else if" lehetővé teszi több
feltétel sorban történő ellenőrzését, és csak az első igaz feltételhez tartozó ág
futtatását.
► else: Az "else" kulcsszóval egy "if" utasítást követő alternatív elágazást
definiálhatunk.

static: A "static" kulcsszó azt jelzi, hogy egy metódus vagy.
-kezdeti értéket kap általában
A statikus változók hasznosak például olyan esetekben, amikor egy értéket át kellene adni
két függvény között, de nem szeretnénk, hogy a függvények minden hívása során újra
inicializálódjon az érték. Az ilyen változók segíthetnek az adatok megőrzésében és a
program hatékonyabb működésében.

az interfész azt mondja meg, mit kell tudnia az osztálynak,

argumentum: konkrét érték a metódus hívásakor.
Paraméter: a változó a metódus definíciójában, ahová az érték kerül
JDK teljes telkjes fejlesztesi cosmag
JVK futtatási környezet hogy futhasson
JVM virtuális gép- kóddal kizárólag belül, ami kívül van arra nem tudunk ráhatni

rekurzió: a függvény önmagát hívja meg
A main a Java program belépési pontja: itt kezdődik a futás. Amikor elindítod a programot, a Java ezt a metódust keresi meg és hívja meg először.


string tömb: mérete fix! pontos típusát és méretét meg kell előre adni.
String osztály kezdeti értéke: null. string karakterek sorozata, karaktertömb funkcionál, main is
ctrl lenyomásával rákattintva infót kapunk
kezdeti értékek:
boolean: false
char: speckó jel
byte short int long :0
flat duble: tizedes pontos értékek , 0.0 a kezdő érték
Inicializálás: kezdeti értékkel hozunk létre egy változót.
deklarálás: nem adunk kezdeti értéket ,string name:

Part3:
változó: név, típus, láthatóság
A scope (hatókör) azt jelenti, hogy egy változó hol érhető el a kódban. Ha a hatókörén kívül próbálod használni, hibát kapsz.
ha a metóduson belül van definiálva egy név, akkor a metódus azt használja, ha nincsen vagy nincsen neki argument adva akkor a classon belüli vagyis a külső deifiniálást használja.
Az Integer egy wrapper osztály (csomagoló osztály): az int értéket "beleteszi egy dobozba", hogy objektumként lehessen kezelni.
Value of: valueOf() a csomagoló osztály statikus metódusa, ami a primitív értéket (vagy egy szöveget) becsomagolja egy objektum ba.
szamot szambol ami szovegkent van atadva parseint

refact extxra felhúzni pl leköveti a változásokat nem kell manuálisan
komment: /** ---*/--oracle.com shift2*
/* több soros komment*/
// egysoros komment
//TODO vmit tudsz /kell majd még itt csinálni

Adattípusok: 
byte: terjedelme: -128 – 127 ig , ha 128 akkor átfordul – 128ra. Addig tárolja csak bitben. azon kívül shortba vagy intbe.  1byte az 8bit 





 
deklaráció nem adunk kezdeti értéket, csak létrehozom a változót, az inicializálással adok neki kezdeti értéket.Metóduson pl mainen belül nincsen alapérték,kivéve amikor üres sring de metóduson kívül van.

Típus	Alapérték (csak mezőknél)
int	0
double	0.0
boolean	false
char	'\u0000' (üres karakter)
String és más objektumok	null





Metódusnál van visszatérési érték.
psvm: static void main
userrel interaktál: a felhasználóval komunikál a program
ha tobb adatot kerunk be user neve eletkora stb akkor scanner = new scanner, amugy meg string name= new Scanner (system.in). nextline();
A .formatted() Javában egy szöveg formázó metódus (Java 15-től). Egy szövegbe beilleszt értékeket a megadott helyekre.


Main:
A többi metódus (pl. greet) magától nem fut le, csak ha a main (vagy egy másik metódus) meghívja. A main nélkül a többi metódus nem fut le. A program belépési pontja a main. Main beszél az órai példában a felhasználóval, a greet dönt.

lamdba ->case végén rövidítés
Javaban a constructor az osztály nevével megyegyező nagybetűvel írt metódus  

A static mező minden osztálynál ugynaazt az értéket mutatja ha statikus mindenki ugyanazt az értéket fogja látni. Ha statikus akkor nem kell példányosítani.

amíg szó ha benne  van akkor while loop , nem for. while do while menjen e végig vagy csakkkor menjen vegig ha megfelel a feltételnek

A rekurzió az, amikor egy függvény saját magát hívja meg, hogy egy nagyobb feladatot kisebb, hasonló feladatokra bontson.
length és size() Javában

Mindkettő azt mondja meg, hány elem van valamiben. A különbség az, hogy min használod:

Mire?	Hogyan?	Mit ad vissza?
Tömb (array)	tomb.length (nincs zárójel)	a tömb méretét
Szöveg (String)	szoveg.length()	a karakterek számát
Lista, Set, Map	lista.size()	a benne lévő elemek számát
java
// Tömb
int[] szamok = {10, 20, 30};
System.out.println(szamok.length);   // 3

// String
String nev = "Anna";
System.out.println(nev.length());    // 4

// Lista
List<String> lista = new ArrayList<>();
lista.add("alma");
lista.add("körte");
System.out.println(lista.size());    // 2

hossz -1 utolsó indexet kapom meg
Az utolsó elem indexe mindig eggyel kisebb: szamok[szamok.length - 1]


for: ezzel a kulcsszóval ciklusokat hozhatunk létre
while: egy feltétel alapján ismétlődő ciklust hohatunk létre
return: metódusban visszatérési értéket adhatunk meg. For ciklusból a return ki fog tudni lépni visszatérési érték nélkül. Void esetén nincsen return.
break: lehetővé teszi a programnak, hogy azonnal kilépjen a legbelső ciklusból vagy a switsből. Azonnal átlép a következő utasításra
continue: ne fejezze be az aktuális iterációt, hanem térjen vissza a ciklus elejéhez és folytassa a következő iterációt.
foreach: Igen, ennyi a lényeg: a for-each sorban végigmegy az összes elemen, és közvetlenül az elemet adja a kezedbe, nem az indexét.
Ökölszabály: ha csak olvasod az elemeket, használj for-eachet. Ha kell az index vagy átírod az elemeket, akkor for i.
Iteráció (ismétlés, bejárás)
Az iteráció azt jelenti, hogy ugyanazt többször megismétled, például végigmész egy lista összes elemén. Egy kör = egy iteráció. Erre valók a ciklusok.

i = 2;     // értékadás: i legyen 2
i == 2;    // kérdés: i egyenlő 2-vel?  (if-ben használod)
if (nev.equals("Anna")) { ... } szövegeket equals-sal.

Print metódus kiirat, de nem tér vissza semmivel.

A formatted egy String metódus, amivel egy szövegbe behelyettesítesz értékeket. A szövegben a %s jelzi a helyet, ahová az érték kerül.
java
String text = "Szia %s, üdv a szalonban!";
String name = "Anna";

String uzenet = text.formatted(name);
System.out.println(uzenet);   // Szia Anna, üdv a szalonban!

PART5

system.in: bemenet bekér a konsolról scannerrel beolvas  std in terminál ablakra bejövő infó 
system.out.printIn -kiír a konzolra std out
tehat a java alapszabalya hogy az igaznal megall es a tobbit nem futtatja le ha hamis akkor addig megy amig igazat nem talall



