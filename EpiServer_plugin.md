


# EpiServer plugin 


Anv?ndaren m?ste g?ra en medveten aktiv handling f?r att aktivera hitta relaterade artiklar/dokument. Detta g?rs genom att klicka p? en flik.


![](https://github.com/Vastra-Gotalandsregionen/oppna-program-semlink/wiki/images/epi_plugin_nav.jpg )
 

EpiServer anropar web servicen som skickar tillbaka en lista p? f?rslag. D? anv?ndaren valt att finna relaterade l?nkar kommer dessa grafiskt separeras genom huvudk?llan.
Denna separering g?rs redan vid harvesting, d? anv?ndaren specificerar vilka informationsk?llor som skall anv?ndas.

D? anv?ndaren v?ljer ett godtyckligt antal relaterade l?nkar och klickar p? spara k?rs ett web service anrop som i sin tur l?gger till l?nkarna i en databas (MySQL databas). Denna information kommer sedan anv?ndas f?r att visa relaterade l?nkar p? sidan.

![](https://github.com/Vastra-Gotalandsregionen/oppna-program-semlink/wiki/images/epi_plug.jpg)

D? anv?ndaren vill se huruvida det tillkommit fler relaterade l?nkar klickar denne p?  samma flik och ett web service anrop fr?gar huruvida det finns nya tillg?ngliga l?nkar. Anv?ndaren f?r ?terigen g?ra ett val.