


# Arkitektur 

Publiceringsverktyget anropar den semantiska applikationen och skickar in aktuella nyckelord. Dessa nyckelord kommer att s?kas mot Lucene indexet. F?r mer exakta resultat b?r MeSH id s?ndas.

Harvestern tar hand om RDF extraheringen medan s?kningen sker mha Jena och Lucene. Efter en s?kning skickas sedan l?nkarna tillbaks som en lista med en motivering till varf?r dessa l?nkar valts.

[[ *bild* ]]