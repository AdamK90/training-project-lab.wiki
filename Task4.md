# Függőség leválasztás Mock keretrendszer segítségével
## Új project - Jansson
Mivel a Klee használatához (Task5) egy C projektre volt szükségem, ezért úgy gondoltam, hogy már a Mock résznél megejtem a váltást. A választás egy [Jansson](https://github.com/akheron/jansson) nevű projektre esett, ami lényegében egy json kezelő könyvtár C nyelven. Ami az előző projekthez képest nagy előrelépés, hogy van hozzá [dokumentáció](https://jansson.readthedocs.io/en/2.10/gettingstarted.html) és [tutorial](https://jansson.readthedocs.io/en/2.10/tutorial.html) is a használatához.

## Telepítés
A telepítés a [dokumentáció](https://jansson.readthedocs.io/en/2.10/gettingstarted.html) alapján egyszerű volt, viszont, amiről nem ír, hogy beépítve támogatja a kódlefedettség ellenőrzést. Ehhez szükséges, hogy telepítve legyen a gcov / lcov páros és a gcc. A makefile-okat a következő módon kell legenerálni:
    cmake -DJANSSON_COVERAGE=ON -DJANSSON_COVERALLS=ON -DCMAKE_BUILD_TYPE=Debug
Majd ezek után a leírt módon folytatni a telepítést:
    make
és még a kódlefedettség vizsgálatot is el kell végezni:
    make coverage
Ekkor létrejön egy coverage nevű könyvtár a build mappában, amibe bele van generálva az lcov kimenetének a html változata. Ezt megnyitva az alábbi eredményt kaptam:
![GCov Jansson Summary](https://github.com/AdamK90/training-project-lab/blob/master/gcov_jansson_summary.png)
Látszik, hogy jó a lefedettség, a függvények szinte 100%-os lefedettséggel rendelkeznek.

## Unit-test framework: CMocka
A Mock-oláshoz a [CMocka](https://cmocka.org/) unit-test keretrendszert használtam, ami szintén egy viszonylag jól [dokumentált](https://api.cmocka.org/index.html) projekt.

## Teszt kiválasztása
C-ben nincsenek objektumok, ezért nem objektumokat kell mock-olni, hanem függvényeket. Mivel nem sok külső hívás történik, ezért a Jansson [tutorialjában](https://jansson.readthedocs.io/en/2.10/tutorial.html) lévő kódot mock-olom. A tutorialban egy olyan egyszerű kis program szerepel, ami a curl könyvtár és a GitHub API segítségével egy megadott repository-ról lekérdezi a commit-okat és kiírja őket a standard output-ra.

## A Mock-olás
