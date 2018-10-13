### UI Test 
Előző hétről maradt feladatom volt UI teszt készítése, mivel ez nem a JUnit test része. 
Az első próbóbálkozásomhoz a választás a RCPTT-re eset, amire része az Eclipse Foundation-nak. Eclipse marketplaceb-ből egyszerűen letöltöttem. Innen kezdve viszont nem jutottam vele semmire, úgyhogy pár próbálkozás után feladtam és úgy döntöttem mást keresek helyette, amivel hátha több dolgot i el fogok érni.

Ezután találtam meg a [Jubula](http://www.eclipse.org/jubula/)-t. Ez egy Functional Testing tool, lehetőséget nyújt automatikus GUI tesztek készítésére, nagyon kevés vagy semmi kód megírásával. 
Ezt is , hasonlóan az előzőhöz a MarketPlace-ből töltöttem le. 
A használata számomra elsőre nem volt túl egyértelmű, viszonylag hamar találtam viszont egy nagyon hasznos oldalt, ami egy kis példán szépen bemutatja a használatát: https://www.softwaretestinghelp.com/jubula-functional-testing-tool/#Recommended_Reading
Ennek értelmezése után láttam neki a saját tesztjeim elkészítéséhez. 

A testeket készítése viszonylag egyszerű, először TestCase-t hozunk létre , ehhez hozzáadjuk drag and drop-pal a szükséges test actionokat, ehhez a test case-hez készítünk egy TestSuite-t. Ha mindent jól beállítottuk csak futtatjuk a tesztet, ő automatikusan elvégzi a teszteket, és kapunk egy teszteredményt, ami mutatja, hogy siekeres volt a teszt vagy sem.
Két teszt eredményéről csatolok képet az alábbiakban:

![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/43880184_267024347165986_1251315382837313536_n.png?_nc_cat=100&oh=ca70e1a8889cfe6bfc843b98209be713&oe=5C48B9E7)
Ez két gomban a tesztelése, az alkalmazás egyik oldalára lépés , majd onnan vissza a menübe. A teszt sikeresen lefutott.

![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/44074142_244912352824103_1884790606224424960_n.png?_nc_cat=105&oh=bb1b95c488bee43ef9d7d0fbe8512aa1&oe=5C4ACA85)
Itt a keybord inputot tesztelem, a program beírja azt az értéket amit én megadok neki, ennek sikerességét ellenőrzi(i guess) 

Ez is tartalmaz parametrizálási lehetőéséget, ezt még én nem próbáltam ki.