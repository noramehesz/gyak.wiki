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


### Travis CI

Az e-mailben linkelt oldal alapján kezdtem neki, mely során az első lépés a regisztrálás volt az oldalra a github-os felhasználómmal, majd a témalaboros repo-m szinkronizáltam. Már az első git push előtt hozzááadtam a projektem gyökérkönyvtárához egy .travis.yml file-t melynek egyetlen egy sora volt, a 'language: java'. 

Az első git push parancs után a faild lett az eredmény, 'Your build exited with 1' error-ral. A hiba az volt, hogy nem volt build.xml file-om. Ezt az eclipse felületén egy pár kattintással létre is hoztam. Egy git push után már minden sikeres volt.
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/43878497_482230215607003_3096298192052944896_n.png?_nc_cat=110&oh=90ea36687b6511f286af136d446bbe9d&oe=5C547B0C)

Ezek után már csak annyit csináltam, hogy a .travi.yml file-om egy sorral mág kiegészítettem, azt olvastam, hogy ez még ajánlott: 

```ruby
language: java

script: ant build
```