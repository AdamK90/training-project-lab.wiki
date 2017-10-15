# A projekt kódlefedettség vizsgálata
## A módszer
A kódlefedettség vizsgálathoz a gcov, lcov párost használtam. Segítséget és leírást az alábbi oldalon találtam: https://asmaloney.com/2017/01/code/code-coverage-of-unit-tests-using-qt-5-on-macos/
Lényegében a fordításkor meg kellett adni kapcsolókat a gcc-nek, ami metainformációkat helyez el fordításkor. Futtatáskor pedig megjelennek külön fájlokban a lefedettségi információk, amiket az lcov feldolgoz és html generátor által értelmezhető tartalmat állít elő (amit aztán meg lehet nézni böngészőben, ennek az első oldalát - az összesítést - mutatja az Eredmény szekcióban található kép).

## Eredmény
![LCOV Summary](https://github.com/AdamK90/training-project-lab/blob/master/gcov_pillow_summary.png)
Ahogy a képen is látszik, elég jó a lefedettség (a header file-oknál nem annyira, de ott többnyire csak akkor fut le sor, ha helyben van definiálva függvény), viszont, mint ebből kiderült, egy osztályt egy az egyben kihagytak: a QtScript handler-t.

## Vélemény
A gcov nem veszi figyelembe a függvények fejléceit, a konstansokat és értelemszerűen a kommenteket sem. Az alábbi képen látható, hogy a fehér sorok azok, amik nem "futottak", a kékek, amik értelmezettek és futottak (előttük, hogy hányszor), a pirosak pedig, amik értelmezettek és nem futottak (előttük nyilván 0):
![LCOV - Pillow lines 1](https://github.com/AdamK90/training-project-lab/blob/master/gcov_pillow_lines_1.png)
A preprocesszornak szánt utasítások sem futnak futás közben (ezért preprocesszor), így a lefedettségvizsgálat ezeket az eseteket sem tudja megvizsgálni. Pedig a tesztelés szempontjából nyilván fontos, hogy egyszerre csak az egyik eset tud érvényesülni (érdemes Qt4-gyel és Qt5-tel is tesztelni).

## Saját tesztek a lefedettség javításához
### Kitérő - A szerver futtatása
Gondoltam, mielőtt saját tesztet írok, kipróbálom élesben is a projektet (miért nem ezzel kezdtem?), hogy jobban megérthessem a működését. Ez egyébként ahhoz képest, hogy utólag mennyire egyértelműnek és egyszerűnek tűnik, rengeteg időmet elvette, ezért itt dokumentálom is.
Először is, meg kellett ismerkednem a Qt signal/slot mechanizmusának alapvető működésével. Ez röviden úgy működik, hogy a signal-lal jelzett metódusokat lehet "emit"-elni és slotok segítségével reagálni rájuk, amikor feldolgozásra kerültek az event loop-ban. A feliratkozáshoz meg kell adni, hogy melyik objektum melyik signal-ját szeretnénk melyik objektum melyik slot-jára rákötni (lesz rá példa).

Tehát készítettem egy teszt szervert, aminek a forráskódja az alábbi (a kód egy része a pillow projekt README.MD-jéből származik)
```C++
#include "HttpHandler.h"
#include "HttpServer.h"
#include <QtCore>

using namespace Pillow;
class HttpConnection;

int main(int argc, char *argv[]) {
  QCoreApplication app(argc, argv);
  HttpServer* server = new HttpServer(QHostAddress(QHostAddress::LocalHost), 4567); 
  HttpHandlerFile* handler = new HttpHandlerFile("/Users/macintosh/School/Formalis/Teszteles/pillow/mytest/public");
  QObject::connect(server, SIGNAL(requestReady(Pillow::HttpConnection*)),
        handler, SLOT(handleRequest(Pillow::HttpConnection*)));
  return app.exec();
}
```


