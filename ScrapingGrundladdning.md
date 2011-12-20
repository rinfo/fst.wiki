För att scrapa PDF-versioner av föreskrifter från en myndighets webbplats, extrahera grundläggande metadata från PDF:erna, konstruera ett Atom-feed för PDF+RDF, samt importera detta till FST:

    cd tmp/fffs
    hg clone https://staffan.malmgren@code.google.com/p/ferenda/ 
    cd ferenda
    ./ferenda-setup.py fffs
    ./ferenda-setup.py -force fffs
    cd fffs
    ./ferenda-build.py enable ferenda.sources.MyndFskr.FFFS
    cat ferenda.ini 
    ./ferenda-build.py download_everything fffs
    ls -lR data/
    ./ferenda-build.py parse_all fffs
    more data/fffs/distilled/2011/37.rdf 
    cat data/fffs/downloaded/2011/44.snippet.html 
    more data/fffs/parsed/2011/44.xhtml 
    # Lägg till "uri=http://localhost/" i ferenda.ini innan detta steg
    ./ferenda-build.py news fffs
    more data/fffs/news/main.atom
    cp -r data/fffs /var/www/
    sudo cp -r data/fffs /var/www/
    # testfall finns i ../ferenda/sources/tests/myndfskr/
    ./ferenda-build.py run_test fffs
    git clone https://github.com/rinfo/fst.git
    cd fst/fst_web
    cp demo_settings.py local_settings.py
    python ./manage.py importfeed http://localhost/fffs/news/main.atom
