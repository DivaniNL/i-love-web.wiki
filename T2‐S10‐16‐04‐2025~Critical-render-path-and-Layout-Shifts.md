---
Term: 2
Sprint: 10
Subject: Critical Render Path & Layout shifts
---

## Critical render path

Part of the html, render blocking css/js

## not critical render path

complete html
images
font
CSS in de head dat een media heeft wat niet bij de huidige viewport pasr

Als je de breedte van de afbeelding en hoogte in de attributen zet komt het in het critical render path met html en css goedgezet, als je de breedte en hoogte er neit inzet fixt hij het pas nadat de eerste paint is gedaan (images niet critical render path)



fonts kan je in je head zetten en preloaden als het niet van google fonts (of een andere site die je aanspreekt als je fonts laat)

Als je een font van google haalt dan kan je beter linken naar het google bestand omdat dat via de cache van google gaat. Als je al eens eerder open sans hebt gehad op een website die je hebt bezocht (als die website het font van de api haalt) dan werkt het fonbt gelijk op een compleet andere website met ook dezelfde techniek.



ENDTERM

sizes + srcset op basis van je media query bepalen welke variant van de image ingeladen wordt.