Az önálló feladatom részeként lehetővé kell tennem, hogy a Jenkins build triggerelődjön github-os pull request-re. 
Ehhez Jenkins-ben létezik, egy plugin , mely install-álása után a job beállításainál ki lehet választani már a pull regiest-re való triggerelődést. Nálam ez így néz ki: 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47208200_384969875579339_5375967189528477696_n.png?_nc_cat=107&_nc_ht=scontent-vie1-1.xx&oh=5bab87d5e5d243a36897f4a3d6a915fc&oe=5CB1573F)

Itt nem tudok az anonymus connection-on kívül választani, pedig elvileg ehhez is minden be van már állítva.
Generáltam egy githubos tokent, amit a credentials-nél secret text-ként el is mentettem. 
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/47011714_2190756724577361_5372577073057497088_n.png?_nc_cat=110&_nc_ht=scontent-vie1-1.xx&oh=6993bbe75fe6b238ac20f6305484d601&oe=5C6E5275)

Majd ennek használatával kapcsolódik a Jenkin-s githubhoz
![](https://scontent-vie1-1.xx.fbcdn.net/v/t1.15752-9/46902117_270811593628172_5255843654408339456_n.png?_nc_cat=103&_nc_ht=scontent-vie1-1.xx&oh=e5cd3f020c990e55c799a83b389d3ade&oe=5CABB309)

És a Build Triggel beállítási lehetőségnél ezek ellenére is az van, ami az első képen látható. 

[GitHub Pull Request Plugin](https://wiki.jenkins.io/display/JENKINS/GitHub+pull+request+builder+plugin)
A linkelt oldalon található utasításokat mind megcsináltam Jenkinsben, a pull reguest mégsem triggereli a bulild folyamatot, akár command line-ból akár a git webes felületéről próbálom triggerelni . 

Nem vagyok benne biztos, hogy a hiba valóban az anonymus connection-nál van, de más ötletem nincs. 