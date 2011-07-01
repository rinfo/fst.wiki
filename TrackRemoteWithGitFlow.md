Fler än vi har problem med att sätta upp gitflow korrekt när flera utvecklare ska klona. 
Problemet är känt av git-flow:s utvecklare och under diskussion, se t ex: 

https://github.com/nvie/gitflow/issues#issue/95

https://github.com/nvie/gitflow/issues#issue/82


Som det nu gjorde vi så här för att komma igång med en lokal branch "develop" som trackar remote:


    $ git clone git://github.com/rinfo/fst.git # Clone repo using preferred protocol
    $ cd fst
    $ git flow init # keep hitting return for default values

Se till att dessa rader finns i projektets .git/config (om de inte redan finns):

    [branch "develop"]
      remote = origin
      merge = refs/heads/develop

Kör sedan detta:

    $ git pull --rebase



Vi bör fundera över och sedan dokumentera det lättaste sättet att göra detta. 