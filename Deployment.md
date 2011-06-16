FST är primärt byggd för att driftas av rättsinformationsprojektet på en central server. Den kan naturligtvis hämtas och köras av enskilda myndigheter på egna system, men detta är inte det primära användningsfallet.

Eftersom FST ska användas av flera olika myndigheter ska det vara lätt att sätta upp nya instanser av systemet. Vad gäller konfiguration och innehåll (exv användardatabas, nyckelord och listor av bemyndiganden) är dessa helt isolerade från varandra, och de kan ha olika versioner av FST-kodbasen. De delar dock pythonmiljö.

_Not: fst.wsgi och nödvändiga templateändringar för att servera en instans från en underkatalog är f.n. bara incheckade på develop-grenen._

## virtualenv 
Pythonmiljön hanteras med `virtualenv` och `pip`. Ett virtualenv är uppsatt i `/opt/rinfo/fst`. Samma virtualenv används för samtliga instanser.

## mod_wsgi
FST körs via mod_wsgi i driftmiljön. Följande är en minimal apachekonfiguration för att köra godtyckligt antal FST-instanser (lägg bara till nya WSGIScriptAlias-direktiv):

```
WSGIPythonHome /opt/rinfo/fst
WSGIScriptAlias /dvfs /opt/rinfo/fst/instances/dvfs/fst.wsgi
Alias /media/ /opt/rinfo/fst/lib/python2.6/site-packages/django/contrib/admin/media/
```

Notera att varje instans serveras från en underkatalog i URL-namnrymden. Domstolsverkets instans finns alltså på `http://fst.lagrummet.se/dvfs/`. Templatekod ska därför inte anta att djangoapplikationen alltid serveras från roten. Templatetaggen `[url](http://docs.djangoproject.com/en/dev/ref/templates/builtins/#url)` kan användas för detta.

`fst.wsgi` är ett minimalt wsgi-script som innehåller det nödvändigaste för att koppla ihop mod_wsgi och en djangoapp.

## Konfiguration av instans 

Varje instans av systemet körs som en separat wsgi-applikation, och körs från en egen kopia av kodbasen (disk är billigt) som är utcheckad direkt från github. Detta bör göra det enkelt att hålla alla instanser up-to-date med den senaste releasade kodbasen (på master-branchen),  samtidigt som man för enskilda instanser kan tracka develop-branchen eller t.o.m. göra lokala ändringar (som helst bör redigeras i en feature-branch och sedan mergeas in till develop-branchen).

Varje instans ligger i en underkatalog till `/opt/rinfo/fst/instances` och har namn efter myndighetens aktuella författningssamling. Exempel för Domstolsverket / DVFS

```
(fst)rinfo@rinfo-fst:/opt/rinfo/fst/instances$ git clone git://github.com/rinfo/fst.git dvfs
```

(Om du kommer vilja göra lokala ändringar och checka in dessa, se [[TrackRemoteWithGitFlow]])

## Uppsättning av instans
Vi antar att vi sätter upp en instans för den fiktiva Testmyndighetens lika fiktiva författningssamling TESTFS.

1. `cd /opt/rinfo/fst/instances`
2. `git clone git://github.com/rinfo/fst.git testfs` _(Not: fram till att vissa anpassningar är mergeade till master-grenen måste du f.n. checka ut develop-grenen. Enklast genom att köra `git flow init` och sedan följa instruktioner i  [[TrackRemoteWithGitFlow]])_
3. `cd testfs/fst_web`
4. `cp demo_settings.py local_settings.py`
5. Redigera local_settings.py
6. `python manage.py syncdb` 
7. `python manage.py loaddata fs_doc/fixtures/examples_no_docs.json` (justera den ev i förväg)
8. `chmod -R o+rw database uploads` (så att apache kan skriva till databasen och upload-katalogen)
9. Lägg till ny WSGIScriptAlias-rad i `/opt/rinfo/fst/fst.conf` 
10. `sudo apachectl restart`

## Fabric 

Längre fram ska fabric användas för att göra det enkelt att sätta upp en ny instans av FST på det centrala systemet med ett enkelt kommando. 