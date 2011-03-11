##Drift, administration, installation
### 1: Installera ny instans [Niklas]
När en myndighet kommer och vill använda FST ska det finnas ett enkelt sätt att installera en ny instans av systemet. Bland annat måste följande variabler i setup.py sättas

* RINFO_ORG_URI (ska vara en URI under http://rinfo.lagrummet.se/org/, tillhandahålls av projektet)
* RINFO_BASE_URI (ska vara prefixet av en identifierare för dokument, exv http://rinfo.lagrummet.se/publ/dvfs/ -- behövs verkligen denna?)
* RINFO_FEED_URI (föreslås vara en TAG-uri)
* RINFO_FEED_TITLE
* RINFO_FEED_CONTACT_NAME
* RINFO_FEED_CONTACT_URL
* RINFO_FEED_CONTACT_EMAIL (alla RINFO_FEED_*-inställningar kanske ska vara redigerbart i admin istället om detta kan göras enkelt i django – kontaktuppgifter kommer myndigheten själv ofta vilja ändra)
* RINFO_SITE_URL
* SITE_ID (relaterat till Djangos sites framework – kan det vara ngt att ha?)
* SECRET_KEY

###2: Ny VPS för drift [Staffan]
Vi behöver ett separat system för att köra dessa FST-instanser på. Vi bör kunna få ett nytt från GleSYS. Hårdvarukraven är modesta.
### 3: Säkerhetskrav på systemet [Staffan]
Räcker det med HTTPS + lösenord eller måste vi använda elegitimationer, två-faktorautentisiering eller liknande? Vi anser att HTTPS + lösenord räcker. Dock behöver vi ett cert.

### 23: Töm Google Code-projektet och hänvisa till GitHub istället

##Funktionalitet
### 4: Draftstöd
En föreskrift bör per default vara markerad som draft och därmed inte finnas med i atom-feed eller vara åtkomlig utifrån över huvudtaget. Det bör även finnas möjlighet att sortera på draft status eller  i vart fall få fram alla föreskrifter som fortfarande är draft. Vid grundladdning (se nedan) bör importerade poster markeras som draft.
### 5: Hämtning av data från rinfo-main
Ska FST hämta någon data från rinfo-main (rinfo.lagrummet.se) eller rinfo-service? Saker som kan vara intressanta är listor av organisationer, författnings-samlingar, en global lista på bemyndiganden…
### 6: Dokumenttyper
FST bör stöja typerna Myndighetsföreskrift, Allmänna Råd och Konsoliderad-Grundförfattning
### 7: Förarbeten till myndighetsföreskrifter
Flera myndigheter har olika typer av förarbetsliknande dokument som legat till grund för föreskriftens utformning (remisssammanställningar, konsekvensutred-ningar, författningskommentarer). 
* Ska dessa hanteras av FST och publiceras till rättsdatalagret? Det är ett starkt önskemål (krav) från FI.
* Hur ska dessa modelleras (RDF-data och URI:er)
* Hur ska hänvisningar från Myndighetsföreskriften till dessa dokument ske (dct:references eller rdfs:seeAlso)?
### 8: Bilagekluster
Ett bilagekluster är en serie av namngivna/numrerade bilagor till en föreskrift som lagras i en enda fil (och som är skild från själva föreskriften, vilken lagras i en annan fil). Vi har inte något enkelt sätt att representera detta scenario i Atom-flödet idag.
### 9: Multipla bilagor (separata filer)
I dag går det bara att koppla en enda bilagefil till en föreskrift. Det är vanligt med föreskrifter som har två eller flera bilagor i separata filer.
### 10: Stöd för kapitel i bemyndiganden 
Det måste gå att ange såväl kapitel som paragrafer när man skapar ett bemyndi-gande (och datatypen borde döpas om från Bemyndigandeparagraf till Bemyndigande)
### 11: Grundladdning av dokument 
Det bör vara möjligt att på ett enkelt sätt ladda in en stor mängd data i systemet. Det finns redan nu stöd för att importera en fixture i JSON-format.
### 12: Complete feeds
Atom-flödet bör stödja complete feeds. Ev kanske det bara ska stödja complete feeds, dvs att systemet inte behöver hålla reda på borttagna poster alls.
### 24: Checksummor
Anpassa Atom.flödets checksummeangivelser till senaste ID:n för link-extensions (`hash="md5:..."`).
### 13: Upphävanden
Gränssnittet stödjer inte upphävning av tidigare föreskrifter (det måste vara möjligt att upphäva flera föreskrifter i grupp)
## Gränssnitt
### 14: Hårdkodade templates [Niklas]
templates/index.html har ”Exempelmyndighetens författningssamling EXFS” hårdkodat. Kan finnas andra hårdkodningar också.
### 15: Formgivning
Kan vi (ska vi?) härma lagrummets css (åtminstone för den publika delen)?
### 16: Förenkling av admin-vyn
Behövs ”atom entrys” som egen grupp? Behöver appen Auth visas?
### 17: Vissa ledtexter är på engelska 
”items must be selected in order to perform actions on them” ”Action”, ”Are you sure you want to delete these selected…”
### 18: Automatisk generering av beteckning
Idag behöver användaren fylla i beteckning (exv ”DVFS 2010:1” manuellt. Den bör kunna autogenereras utifrån:forfattningssamling, :arsutgava och :lopnummer. Dock bör den kanske vara synlig för användaren i redigeringsläge.
### 19: Hantering av sammanfattning
Idag är sammanfattning en egenskap på Atom Entry-objektet. Det vore bättre om det var en del av Myndighetsforeskrift-objektet (kunde visas i rdf som dct:abstract) och automatiskt inkluderads i motsvarande Atom-entrys summary-element
### 20: Markera obligatoriska uppgifter
Det framgår inte vad i inmatningsformuläret som är obligatoriskt. Markera (i djangomodellens admin-klass) vad som är obligatoriskt.
### 21: Flervalsfält
Djangos flervalsfält är ointuitiva för den datamängd vi har. kan vi byta till kon-troll m två boxar + fram-och-tillbaka-pilar?
### 22: Enklare arbetsflöde
Enklare flöde för att skapa ny författning: På första sidan ska finnas en stor”Skapa ny författtning”-knapp. Det ska även gå att komma åt /admin/, men mer som en ”bakdörr”.

