Feladatként azt kaptam, hogy az egyik alkalommal bemutatott példaalkalmazáshoz rakjak össze Travis vagy Jenkins segtségével egy automatizált bulild folyamatot( a Jenkinst választottam) , majd hogy commit után buildelődjön a projekt végül pedig , hogy a buildet futtatni lehessen külön branch-ekre és pull requestekre. 
Röviden összefoglalva ott tartok, hogy git push parancsra buildelődik, már csak a a feladat második részét kéne megvalósítani. 
Ehhez annyit csináltam, hogy a git-es repobana webhook beállításakor kiválasztottam, hogy mi triggerelje, az alábbiak: 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/46821415_2216653011881487_8243457316783915008_n.png?_nc_cat=109&_nc_ht=scontent-vie1-1.xx&oh=1e036154d77f97caddcaa08d09233de2&oe=5C69A678)


***
## Dokumentáció
A feladatom az egyik kozuktáció alkalmával bemutatott példaprogramhoz való automatikus build folyamat elkészítése, továbbá, hogy a build triggerelődjön git commit-ra/push-ra és , hogy futtatni lehessen külön branch-ekre , és pull requestek-re. 
A folytonos integráció (continuous integration, CI) azzal segíti a fejlesztők közötti interakciót, hogy központilag és rendszeresen végzi el az integrációt. Így az esetleges hibák hamar kiderülnek, illetve nem az összes fejlesztő feladata ennek javítása. 

Elsőként egy saját git-es [repository](https://github.com/noramehesz/vertxdemo)-ba töltöttem fel a programot.  

Ezek után a félév során már tanultak alapján kezdem hozzá a CI folyamat összeállításához, Jenkins-t használva.
Dockerből futtatam a jenkins-t az alábbi paranccsal:

`docker run -d -v jenkins_home:/var/jenkins_home -p 802:8080 jenkins/jenkins:lts`

A localhost:802-n boöngészőből értem el a Jenkins felületét, installáltam az auth secret megadásával, mely a létrejött container logs-jában található.

A Jenkins megfelelő beállításaival a build sikeresen lefutott. Ezek részleteseben:
Job létrehozásánal a Freestyle projektet választottam ki. 

A Job általános beállításánál:
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47310114_790297984647031_5101331342646312960_n.png?_nc_cat=111&_nc_ht=scontent-vie1-1.xx&oh=b03f8078509a94932b2e5d44d9b84f83&oe=5CA2CDCA)

Verziókezelés:
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47239591_294207201205480_9061239735850106880_n.png?_nc_cat=110&_nc_ht=scontent-vie1-1.xx&oh=f4bf91b062c7fd9d01ce9ee811be3eed&oe=5C6E6FC9)

Build Triggerek:
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47319651_1453654364769993_100773006644609024_n.png?_nc_cat=109&_nc_ht=scontent-vie1-1.xx&oh=7978714747fd9b742c4b15c1d549b18a&oe=5CA81477)

Itt már látható a GitHub Pull Request Builder lehetőség, ez alapból nem található itt, a későbbiekben lesz szó erről.

Build és Post-build Action:
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47375805_500827227068209_4000329962514022400_n.png?_nc_cat=100&_nc_ht=scontent-vie1-1.xx&oh=f6ceef6f6f0b72ed6ae86ad4b70cac68&oe=5C670E46)

Itt került bállításra, a build környezet, mely egy gradle builder, ezt külön a Jenkis Kezelésén belül a Global Tool Configuration-nál kell beállítani. Post-build Actionnál pedig már itt beállításra került, hogy a git-es felületen is megjelenjenek a build eredményei.

Ahhoz, hogy a build git push-ra triggerelődjön webhook-ot kell hasznáni. Ezt a Git felületén kell beállítani:
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47213082_334545643794597_3369094972593668096_n.png?_nc_cat=107&_nc_ht=scontent-vie1-1.xx&oh=74eeb4c2faf93d86900ae153774c5e67&oe=5C64C5D5)

Ezáltal a Job beállításain belül a "GitHub hook trigger for GITScm polling" lehetőség kiválasztásával a build a webhook-ban beállított eseményekre tirgger-elődik.

Az igazi kihívást a feldat során az jelentette, hogy a Pull Requestre és külön branch-ekre is megvalósítható legyen a trigger. 
Először próbálkoztam azza, hogy a git-es webhook-nál kiválasztam a pull request eventet, de ez nem volt működő megoldás. 
Külön branch-nél pedig a Jenkis-en belül a job beállításánál lehet választani brach-t , de ez sem a legszebb megoldás erre, mert ha egy branh-ből push-olunk, az amiatt úgyis triggerelődni fog.

Első próbálkozásként a jenkins [GitHub Pull Request Plugin](https://wiki.jenkins.io/display/JENKINS/GitHub+pull+request+builder+plugin) plugin használatával próbálkoztam. Ez egy elég elvault plugin, de írták, hogy ettől függetlenül aki szeretni az használhatja, mert semmi hátránya nem származik belőle, nekem viszont ezt nem sikerült működésre bírnom. A hivatalos dokumentációjában leírtak alapján állítottam be a dolgokat, ezek:
A plugin installálása után a build trigger-eknél megjelenik  kiválasztható lehetőségként: 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47208200_384969875579339_5375967189528477696_n.png?_nc_cat=107&_nc_ht=scontent-vie1-1.xx&oh=5bab87d5e5d243a36897f4a3d6a915fc&oe=5CB1573F)

Credentials-nél is szükség van egy github-on generáltatott access token secret text-ként való felvételére, amellyel a github api és a jenkins között jön létre kapcsolat. 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47011714_2190756724577361_5372577073057497088_n.png?_nc_cat=110&_nc_ht=scontent-vie1-1.xx&oh=6993bbe75fe6b238ac20f6305484d601&oe=5C6E5275)

Ezen nem jutottam túl. Rengetek ezzel foglalkozó kérdésre adott választ böngésztem át, de mivel azok elég égiek voltak, így sok minden változott azóta mind Jenkins-es és GitHub-on belül is. Az alábbi képen a kapcsolat létrejött, viszont enne ellenére is  csak Anonymus connection-t lehetett kiválasztani a trigger-ek beállításánál.
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/46902117_270811593628172_5255843654408339456_n.png?_nc_cat=103&_nc_ht=scontent-vie1-1.xx&oh=e5cd3f020c990e55c799a83b389d3ade&oe=5CABB309)

Ez itt megrekedt, de kaptam segítségként azt , hogy inkább próbáljam meg [ezzel](https://jenkins.io/doc/book/pipeline/multibranch/#creating-a-multibranch-pipeline). Először készítettem a Job-ot, mely Multinrach Pipeline volt, de ez nem egészen az volt, ami nekem a feladatom lett volan. Az oldal alján a Pull Request támogatás alatt a GitHub Branch Source plugint javasolja az író. Ez a plugin default installálva volt a Jenkins-emhez.

Ez a plugin lehetőséget nyújt olyan projektek kézítéséhez, melyek a github-os repository struktúráján alapulnak. 
A Job létrehozásakor a Github organization-t kellett kiválasztani. Ezután meg kellett adni, hogy melyik repository-t akarjuk használni, és a Scan credentials-nál meg kellett adni az ehhez szükséges username-password párost, hogy elérhesse. Ezek mentése után rövid időn belül megtalálta a repo-t a jenkins, és az azon belüli branch-eket is. 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47175995_2188613814534117_3411193318611091456_n.png?_nc_cat=104&_nc_ht=scontent-vie1-1.xx&oh=b5368c78ff852c2d12bafe60c001b91f&oe=5CB1EDF6)

![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47349458_379072095967985_3367886368796573696_n.png?_nc_cat=105&_nc_ht=scontent-vie1-1.xx&oh=b5013eb359b0c0c4bf595adf596ec6bf&oe=5C6AA990)

A pull request neve itt azért van áthúzva, mert már close-olva lett. 

A GitHub-on is megjellenek a build-ek eredméynei: 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47367537_263546267844751_5172507669524643840_n.png?_nc_cat=107&_nc_ht=scontent-vie1-1.xx&oh=25c8680ad62b750822edc6f61e82037e&oe=5C7482D7)

A kis zöld pipa jelzi a sikerességét a build-nek, de ha arra rákattintunk a részleteket is meg tudjunk tekinteni.
