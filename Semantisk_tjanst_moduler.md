


# Semantisk tj?nst

Den semantiska tj?nsten ?r uppbyggd av 4 moduler, se figur 2. Harvester Service extraherar inneh?llet fr?n websidor, kategoriserar dem enligt en modell och sparar informationen i en RDF databas. Selection Service extraherar en viss typ av information och ?r indata f?r Indexing Service. Index Service indexterar informationen och lagrar detta i ett Lucene index. Query Service f?r nyckelord som inparametrar och anv?nder sig av Taxonomy Service (DTS) f?r att h?mta ut olika relationer. Resultaten fr?n Taxonomy Service s?ks i indexet.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-semlink/wiki/images/modules1.jpg)

## 1. Harvester Service 

Harvester servicen hanterar extraktionen och RDF konverteringen av html-sidor. Denna modul f?rbereder f?r ett gemensamt RDF storage d?r intern och extern data aggregeras. Harvester servicen har byggts med hj?lp av Apertures harvester framework. 

Aperture ?r ett open source harvester framework som fokuserar mot semantik och RDF. Framework:et st?djer bl a aggregering av data fr?n:
 
  * Bibsonomy konton och extrahera bokm?rken och taggar
  * Delicious konton och extrahera bokm?rken och taggar
  * Filsystem och extrahera mappstrukturer 
  * Flickr konton och extrahera taggar och fotometadata
  * Kalendrar i iCalendar format
  * Externa e-postl?dor
  * Lokala e-postl?dor
  * Webbsidor

Harvestern ?r konfigurerad att endast extrahera HTML-filer f?r att underl?tta behovet av att l?gga till RDF p? sidorna. Harvestern kan extrahera meta data fr?n html, PDF, word-dokument, bildfiler och ljudfiler.

Det b?r n?mnas att meta data b?r i framtiden presenteras som RDF och anpassas efter de rekommendationer f?r att uttrycka Dublin Core som RDF (se bilaga). Eftersom detta till?ter ytterligare struktur p? datan. Alternativt kan extra metadata hj?lpa till.


### Harvest job 
Den semantiska applikationen har en databas f?r olika k?llor som skall crawlas. Denna lista kommer att k?ras enligt en konfigurationsfil. K?rningen kan konfigueras att exekveras exempelvis varje l?rdag klockan 06.00, varje dag klockan 17.00 eller f?rsta dagen i tredje m?naden under en begr?nsad tid.
Listan p? k?llor administreras via den en kontrollpanel i den semantiska applikationen. 

### Harvest single job 
Den semantiska applikationen ?r f?rberedd f?r att ?ven externt hantera crawlerjobb f?r enskilda sidor. Exempelvis, d? siterna ?r f?r m?nga f?r att harvestern skall hinna crawla alla dokument inom ett visst tidsspann kan harvestern crawla alla k?llor under helger medan sidor som uppdateras under dagen k?rs dagligen. Denna funktion finns tillg?nglig som en web service. I den redaktionella milj?n g?ller d? att ett web service anrop l?gger till en nyskapad eller redigerad sida i en arbetslista. Denna funktion existerar f?r att underl?tta f?r harvestern och f?r att optimera harvesterk?rningar.

### ?versikt 

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-semlink/wiki/images/modules2.jpg)

#### *1. Request Jobs* 
Harvestern h?mtar site- och jobblistor f?r harvest.

#### *2. Extract content* 
Harvestern extraherar och konverterar information. Under extraheringen kommer vissa sidor m?rkas som nya/modifierade/borttagna. I detta skede kommer de modifierade och borttagna sidorna sparas f?r att sedan kollas mot databasen med relaterade l?nkar och flagga l?nkar som inte l?ngre existerar.

#### *3. Query Taxonomy* 
Harvestern sl?r upp varje nyckelord i Taxonomin. Innan nyckelorden anv?nds k?rs de mot en stoppordlista. De ord som f?r 0 tr?ffar i taxonomin kommer att sparas undan i en blacklist f?r att effektivisera fr?gorna mot taxonomin.

#### *4. Add Taxonomy terms*  
D? Taxonomin f?r tr?ff adderas information om dess MeSH id, f?redragen term och synonymer.

Nedan visas ett exempel p? sidan http://vard.vgregion.se/sv/Sjukdomar-och-besvar/Patientberattelser/ d? harvestern extraherat, fr?gat taxonomin och lagt till information.

|| Subjekt || Predikat || Objekt ||
|| <http:> || rdf:type || skos:Concept ||
|| <http:> || rdf:type || mesh:D000855 () ||
|| <http:> || rdf:type || mesh:D009369 () ||
|| <http:> || skos:altLabel || Anorexi ||
|| <http:> || skos:altLabel || Svulster ||
|| <http:> || skos:altLabel || Neoplasmer ||
|| <http:> || skos:altLabel || Cancer||
|| <http:> || skos:prefLabel || Tum?rer||
|| <http:> || skos:prefLabel || Aptitl?shet||
|| <http:> || nie:keyword || barnl?shet||
|| <http:> || nie:keyword || patientber?ttelser||

Tabell 1. Pseudo RDF efter harvesting


## 2. Selection Service 
F?r att undvika att r?ka "missa" sidor i s?kresultatet p g a avsaknaden av nyckelord eller bristf?lliga nyckelord (till en b?rjan) kommer Selection Service modulen att sortera ut nyckelord, dc.titel och dc.description ur RDF repository. Dessa kommer sedan anv?ndas f?r Indexing Service f?r att indexera textstr?ngar i nyckelord, dc.titel och dc.description. 
Genom att ta ut en st?rre datam?ngd b?r resultatet spegla verkligheten mer ?n att endast ta ut nyckelord. Det finns dock inget som s?ger att vi till en b?rjan ?nd? f?r en viss diskrepans mellan det f?rv?ntade resultatet och det som vi kommer att f?.

## 3. Indexing Service 
RDF databaser och SPARQL ?r ?nnu inte fullt optimerade s?som SQL och SQL databaser n?r det g?ller snabbhet. F?r att kunna g?ra en fulltext s?kning och f?r att effektivisera resultatet indexerar Indexing Service valda textstr?ngar i ett Lucene index. 
Indexeringen g?rs p? bl a skos:prefLabel, skos:altLabel, skos:hiddenLabel.

## 4. Query Service 
F?r att mer effektivt s?ka i RDF har Lucenes s?kmotor integrerats med ARQ (SPARQL motorn). F?rutom en mer effektiv s?kning kan Lucenes motor fulltext s?ka, m?ta resultaten och filtrera ut p? olika resultattr?ffar (ex. under 0.5).

## Harvest kontrollpanel 
F?r att l?gga till en sitelista ?ver vilka siter som skall ing? i den semantiska tj?nsten loggar man in p? admin panelen.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-semlink/wiki/images/harvestermanager.jpg)


  1. *"Site URL"* kommer anges som k?lla f?r dokumentet som harvestas. Detta anv?nds sedan f?r att gruppera de olika k?llorna. Urlen kommer sedan visas utan _"http://"_ och _"www"_.

  2. *"StartURL"* anger vart harvestern skall b?rja extrahera information.

  3. *"Harvestdjup"* anger hur djupt ner i l?nkarna harvestern skall ta sig. 0 indikerar att harvestern endast extraherar sidan som angetts utan att g? vidare. Exempelvis s? tar sig harvestern, vid siffran 3, vidare p? ett l?nkdjup av 3. Om man vill att harvestern skall g? vidare genom alla l?nkar anges -1. 

  4. *"Inkludera RegExp m?nster"* betyder att man kan inkludera vissa sidor. Detta m?ste anv?ndas tillsammans med "Exkludera RegExp m?nster".

  5. *"Exkludera RegExp m?nster"* betyder att man kan exkludera vissa sidor. Detta m?ste anv?ndas tillsammans med "Inkludera RegExp m?nster".

  6. ?ndra eller ta bort k?llor fr?n sitelistan.