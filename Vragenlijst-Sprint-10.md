---
Term: 2
Sprint: 10
Subject: Vragenlijst Sprint 10
---

## Reflectie vragenlijst sprint 9


Allereerst een korte evaluatie van mijn invulling van de vragenlijst van vorige sprint:

Ik merkte dat ik de vorige sprint de basisprincipes van het server-side renderen onder de knie had en al verschillende dingen had geprobeerd. Ook begreep ik wat Express,Liquid en  Node inhouden en waar je het voor gebruikt en wat de functie ervan is binnen het project.


## Vragenlijst Sprint 10


Hieronder de vragenlijst van Sprint 10 met mijn antwoorden:


### 1. Ik begrijp het verschil tussen client-side JavaScript en server-side JavaScript en wanneer ik welke het handigst in kan zetten

Ik begrijp dit. Server Side Javascript code wordt gebruikt om data op te halen, een server op te starten, routes aan te maken en data door te geven aan views. Client-side JS is code die op een pagina getriggerd wordt binnen een view.

Voorbeeld van server-side scripting:

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L1-L27

Voorbeeld van client-side scripting:

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/views/deejays.liquid#L210-L222

Punten: 3

### 2. Ik heb een strategie voor server-side JavaScript debuggen, voor client-side JavaScript debuggen, en voor Liquid code debuggen 

Zeker, voor server-side en client-side debugging kan je content loggen in de console, of naar een testbestand schrijven.

Hier voorbeelden:

Loggen (server):

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L288-L295

Loggen (client):

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/views/deejays.liquid#L128

Schrijven naar testbestand:
https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L280-L286

Liquid code debuggen:

In liquid kan je code debuggen op de volgende manier {{ variabele | json }}

Punten: 3

### Ik kan GET en POST routes aanmaken en request parameters gebruiken

Ik kan dit. Ik heb in server.js GET en POST routes gemaakt met app.get en app.post

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L308-L317

Ook kan ik request parameters gebruiken om de post te specificeren:

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L320-L343

Punten: 3

### Ik kan server-side JSON data fetchen uit een REST API

Ik kan dit doen met een await fetch. Dit heb ik onderhand al meerdere keren gedaan:
Hier is een voorbeeld waarin te zien is dat ik alle likes van een DJ ophaal
https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L258


### Ik kan data uit een REST API filteren of sorteren

Ik kan met de ?sort en ?filter filteren en sorteren.
Met filteren laat je alleen de data zien die voldoet aan een bepaalde eis. Met sorteren kan je de volgorde van de opgehaalde data aanpassen op basis van een voorwaarde.

Sort:
https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L23

Filter:
https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/server.js#L258

Punten: 3
 
### Ik snap wat het async keyword doet in JavaScript code

Ik snap het verschil nog niet tussen async en await functions, heb het wel beide gebruikt.

Punten: 1
### Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON

Dit heb ik nog niet gedaan

Punten: 0

### Ik kan met een client-side fetch een werkend formulier verrijken

Dit heb ik gedaan. Hiermee kan je een bijvoorbeeld een POST-Request uitvoeren zonder dat de pagina rtefreshed.

https://github.com/DivaniNL/user-experience-enhanced-website/blob/6a018e2db493594a1b6f0bba1f489603a455d55e/views/deejays.liquid#L123-L239
Ik zou alleen de domparser code nog niet zelf kunnen bedenken

Punten: 2

### Ik kan multi-page en single-page view transitions inzetten en aanpassen

Beide heb ik gedaan.

Multipage

### Ik kan verschillende manieren van responsive images uitleggen en toepassen
 
### Ik weet hoe ik de resultaten van een performance audit moet interpreteren en hoe ik performance problemen kan oplossen
### Ik weet hoe ik met client-side JS de UX kan verbeteren, rekening houdend met progressive enhancement
### Ik weet hoe ik binnen HTML, CSS en client-side JS nieuwe technieken toe kan passen, rekening houdend met oudere browsers
### Ik weet wat objecten, arrays, strings, loops, variabelen, functies en parameters zijn, en kan die in JavaScript inzetten
### Ik weet wat geavanceerdere concepten in JavaScript zijn, zoals closures, promises, callbacks, scope en de event loop
 
### Ik kan via GitHub met feature branches werken, pull requests aanmaken, reviewen en mergen
### Ik weet hoe ik formulieren pro-actief kan valideren met client-side code
### Ik weet de eerste regel van ARIA, en wat dat betekent voor hoe ik HTML schrijf
### Ik weet wat layout shifts zijn, door wat ze veroorzaakt worden, hoe ik ze kan meten en hoe ik ze kan oplossen
### Ik weet wat de Core Web Vitals zijn, hoe ik die kan meten, en hoe ik de cijfers moet interpreteren
 
### Ik weet hoe perceived performance invloed heeft op de beleving van een gebruiker, en ik heb de ontwerp- en code vaardigheden om die toe te passen
### Ik kan UI states in meerdere lagen van progressive enhancement inzetten om de UX te verbeteren
### Ik kan een UI leuker en prettiger maken, zonder de core functionaliteit uit het oog te verliezen
### Ik kan scroll-driven animations inzetten om de UI beter te maken
### Ik weet hoe ik verschillende vormen van feature detection in kan zetten in HTML, in CSS en in client-side JS
