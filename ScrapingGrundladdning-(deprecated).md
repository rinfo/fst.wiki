_NOTE! This procedure has not been updated in a while and is deprecated. In particular, the script 'importfeed.py' is not up-to-date._


För att scrapa PDF-versioner av föreskrifter från en myndighets webbplats, extrahera grundläggande metadata från PDF:erna, konstruera ett Atom-feed för PDF+RDF, samt importera detta till FST:

    cd tmp/fffs
    hg clone https://staffan.malmgren@code.google.com/p/ferenda/ 
    cd ferenda
    ./ferenda-setup.py fffs
    ./ferenda-setup.py -force fffs
    cd fffs
    ./ferenda-build.py ferenda.sources.MyndFskr.FFFS enable
    cat ferenda.ini 
    ./ferenda-build.py fffs download_everything
    ls -lR data/
    ./ferenda-build.py fffs parse_all
    more data/fffs/distilled/2011/37.rdf 
    cat data/fffs/downloaded/2011/44.snippet.html 
    more data/fffs/parsed/2011/44.xhtml 
    # Lägg till "uri=http://localhost/" i ferenda.ini innan detta steg
    ./ferenda-build.py fffs news
    more data/fffs/news/main.atom
    cp -r data/fffs /var/www/
    sudo cp -r data/fffs /var/www/
    # testfall finns i ../ferenda/sources/tests/myndfskr/
    ./ferenda-build.py fffs run_test
    git clone https://github.com/rinfo/fst.git
    cd fst/fst_web
    cp demo_settings.py local_settings.py
    python ./manage.py importfeed http://localhost/fffs/news/main.atom