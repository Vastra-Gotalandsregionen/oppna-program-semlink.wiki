


# Web service 

L?nkgeneratorn kommer att implementeras som en web service. Web servicen har f?ljande t?nkta ?ndam?l: 

## GetRelatedLinks 
GetRelatedLinks ?r huvudoperationen d?r inputparametrar skickas fr?n publiceringsverktyget och returnerar en lista p? l?nkar och varf?r dessa l?nkar rekommenderas (ex. relationer och relevans)

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| *keyword* || String || En String med keywords ||

*Returv?rde*
En Array av Linkobjekt - Link[]

## AddPageLink 
AddPageLink anropas av EpiServer d? anv?ndaren valt x antal l?nkalternativ. Alternativen sparas i en MySQL databas. F?reg?ende instanser av URL:en raderas.

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| *referrer* || String || En String som ?r "|" och "," separerad. "|" ?r separering mellan objekt och "," mellan variabler ||

*Returv?rde*
Boolean (huruvida allt g?tt bra med databas hanteringen)


## GetPageLink 
F?r att f? ut relaterade l?nkar i sidan anropas GetPageLink som h?mtar alla l?nkar tillh?rande url X

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| *url* || String || URL till sidan som refererar till l?nken, ex. http://www.vgregion.se ||

*Returv?rde*
En Array av PageLinkobjekt - PageLink[]

## GetPageRDF 

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| *url* || String || URL till sidan som refererar till l?nken, ex. http://www.vgregion.se ||

*Returv?rde*
RDF


## AddJob 
D? en sida redigeras eller skapas kan dokumenthanterarverktyget anropa AddJob f?r att meddela harvestern att en sida beh?vs harvestas. 

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| *job* || HarvesterJob || Skickar in ett HarvesterJob Objekt och l?gger till dess attribut i databasen, ex. Site URL, Site Namn, Djup ||

*Returv?rde*
Inget


## CheckUrl 
G?r in i realtid och kollar s? adresserna finns. L?gger till statuskod och statusmeddelande.

*Inparametrar*
|| *Namn* || *Typ* || *F?rklaring* ||
|| *url* || String || Skickar in en url f?r att kontrollera status f?r de sparade l?nkarna ||

*Returv?rde*
Boolean