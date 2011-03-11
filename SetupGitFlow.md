Fler än vi har problem med att sätta upp gitflow korrekt när flera utvecklare ska klona. 
Problemet är känt av git-flow:s utvecklare och under diskussion, se t ex: 

https://github.com/nvie/gitflow/issues#issue/95

https://github.com/nvie/gitflow/issues#issue/82


Som det nu gjorde vi så här för att komma igång med en lokal branch "develop" som trackar remote:


    $ git clone git://github.com/rinfo/fst.git # Clone repo using preferred protocol
    $ cd fst
    $ git flow init # keep hitting return for default values

Lägg till dessa rader i projektets .git/config:
    [branch "develop"]
      remote = origin
      merge = refs/heads/develop

Kör sedan detta:

    $ git pull --rebase



Vi måste hitta och dokumentera det lättaste sättet att göra detta i README. 