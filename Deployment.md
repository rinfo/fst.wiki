FST är primärt byggd för att driftas av rättsinformationsprojektet på en central server. Den kan naturligtvis hämtas och köras av enskilda myndigheter på egna system, men detta är inte det primära användningsfallet.

Eftersom FST ska användas av flera olika myndigheter ska det vara lätt att sätta upp nya instanser av systemet. Vad gäller konfiguration och innehåll (exv användardatabas, nyckelord och listor av bemyndiganden) är dessa helt isolerade från varandra, och de kan ha olika versioner av FST-kodbasen. De delar dock pythonmiljö.

## virtualenv 
Pythonmiljön hanteras med `virtualenv` (http://www.virtualenv.org) och `pip` (http://www.pip-installer.org/). Samma Python-version används för samtliga instanser (Python 2.7). En gemensam virtualenv är uppsatt i `/opt/rinfo/fst` och används för samtliga instanser som ej anger något annat.

Myndigheter med speciella behov (t ex en annorlunda version av Django eller speciella tredjepartsbibliotek) kan lösa detta genom att installera och köra i en egen virtualenv. Rättsinformationsprojektet har dock för närvarande begränsade möjligheter att ge support för sådana lösningar.

## mod_wsgi
FST körs via mod_wsgi i driftmiljön. Följande är ett exempel på minimal konfigurationsfil för att köra godtyckligt antal FST-instanser (lägg till ett WSGIScriptAlias-direktiv för varje ny instans):

```
WSGIScriptAlias /exfs      /opt/rinfo/fst/instances/exfs/wsgi.py

# Path to admin static files. This lias only works for Django 1.4. 
Alias /static/admin/ /opt/rinfo/fst/venv-default/lib/python2.7/site-packages/django/contrib/admin/static/admin/

```
Notera att varje instans serveras från en underkatalog i URL-namnrymden. Domstolsverkets instans finns t ex på `http://fst.lagrummet.se/dvfs/`. Template-kod kan INTE anta att djangoapplikationen alltid serveras från roten. Använd istället template-taggen `[url](http://docs.djangoproject.com/en/dev/ref/templates/builtins/#url)`.

`wsgi.py` är ett minimalt wsgi-script som innehåller det nödvändigaste för att koppla ihop mod_wsgi och en djangoapp. Varje instans har ett eget sådant script, normalt behöver default-värdena inte ändras.

## Konfiguration av instans 

Varje instans av FST ligger i en underkatalog till `/opt/rinfo/fst/instances` och har namn efter myndighetens aktuella författningssamling. Exempel för Domstolsverket / DVFS

Verktyget [[Fabric Installation]] användas för att enkelt att sätta upp en ny instans av FST på det centrala systemet med ett enkelt kommando. 

Varje instans är en separat wsgi-applikation och innehåller en egen kopia av kodbasen. Koden checkas intialt ut från github via ett Fabric-script. Detta gör det enkelt att hålla sig up-to-date med den senaste officiella releasen (på Github:s master-branch). Samtidigt kan enskilda instanser vid behov tracka develop-branchen eller t.o.m. göra lokala ändringar (som då bör redigeras i egna feature-branches).

De som har behov av att att arbeta med lokala ändringar på GitHub, bör först läsa [[TrackRemoteWithGitFlow]]).
