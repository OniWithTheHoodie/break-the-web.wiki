# Desktop 

Ik heb een performance- en snelheidstest uitgevoerd op de website 'Zuidoostbeweegt.nl'. De score voor desktop zag er niet goed uit; de prestatie zat op een score van 50%.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/deafbff2-0e0c-42da-8374-6d6b9e5537f0)

Hoe Lighthouse score bepaalt:

## FCP(First Contentful Paint)

**FCP-tijd (in seconden) | Kleur codering**

* 0–1,8 sec | Groen (snel)

* 1,8–3 sec | Oranje (matig)

* Meer dan 3 sec | Rood (langzaam)

FCP (First Contentful Paint) heeft een goede laadsnelheid. Binnen 0,7 seconde worden de eerste inhoudselementen van de pagina geladen en weergegeven, die kunnen bestaan uit foto's en tekst.


## LCP(Largest Contentful Paint)

**LCP-tijd (in seconden) | Kleur codering**

* 0-2,5 sec | Groen (snel)

* 2,5-4 sec | Oranje (matig)

* Meer dan 4 sec | Rood (langzaam)


LCP (Largest Contentful Paint) is slecht. Het duurt 6,6 seconden om de belangrijkste content op het scherm weer te geven.

Er wordt aangegeven dat de afbeeldingen mogelijk een meer moderne indeling moeten krijgen. De meeste foto's hebben een bestandstype van png en jpeg, en WebP en AVIF zijn handige oplossingen die zorgen voor snellere downloads en minder dataverbruik. De website is gemaakt via WordPress, en er wordt aangegeven dat een handige plugin die gebruikt kan worden Prestatielab is, die jpeg- of png-afbeeldingen kan converteren naar WebP als die wordt ondersteund.

**Oplossingen ?**

Afbeeldingen het juiste formaat geven, zodat het de laadtijd bespaart voor mobiel, is essentieel. Een oplossing is om ze direct vanuit de mediabibliotheek in te laden.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/3a2bfa11-160d-4b8d-8514-9f8a79ae5ded)


## (TTB) Total Blocking Time

**TTB-tijd (in milliseconden) | Kleur codering**

* 0–200 sec | Groen (snel)

* 200-600 sec | Oranje (matig)

* Meer dan 600 sec | Rood (langzaam)

Het heeft een goede score van 0 ms, wat betekent dat er geen vertraging is in de laadsnelheid als het gaat om interacties met klikbare elementen zoals knoppen of tekstvelden.


## (CLS) Cumulative Layout Shift 

Is slecht wordt rood aangegeven met een score van 0,564 .

Uit deze foutmelding word aangegeven dat er verschuivingen in de pagina plaatsvinden binnen de layout.

* In de main content zijn er een aantal foto's waarbij er waarschijnlijk geen dimensie is meegegeven.
* List met custom font
* Heading heeft een custom font

oorzaken hier van kunnen zijn dat er geen dimensie is meegegeven en fonts worden niet goed ingeladen.

**Oplossingen ?**

Dit kan worden opgelost door de foto's afmetingen te geven in de HTML of CSS, door ze een width en height toe te kennen. Het geven van deze afmetingen vertelt de browser de exacte grootte van de afbeelding, waardoor de juiste ruimte of geheugen kan worden gereserveerd voordat de pagina volledig is geladen of weergegeven.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/99a869a0-7d55-4411-9788-9aec8efa7f47)

Bij het gebruik van een aangepast lettertype is het handig om dit lettertype lokaal beschikbaar te hebben en dit in de header mee te geven. Dit wordt preloading van aangepaste lettertypen genoemd, waarbij je de browser vertelt dat de lettertypebestanden moeten worden gedownload voordat de pagina wordt geladen of weergegeven. Hierdoor is het aangepaste lettertype lokaal beschikbaar wanneer de browser tekst tegenkomt die dit lettertype gebruikt, waardoor vertragingen bij het laden van het aangepaste lettertype worden voorkomen.

# Mobiel

De score voor desktop zag er niet goed uit; de prestatie zat op een score van 55%.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/d3bbb823-6ecf-4928-bfdf-fb3195301dc5)

## FCP(First Contentful Paint)

**FCP-tijd (in seconden) | Kleur codering**

* 0–1,8 sec | Groen (snel)

* 1,8–3 sec | Oranje (matig)

* Meer dan 3 sec | Rood (langzaam)

FCP (First Contentful Paint) heeft een goede laadsnelheid. Binnen 4,0 seconde worden de eerste inhoudselementen van de pagina geladen en weergegeven, die kunnen bestaan uit foto's en tekst.

Er worden links naar bronnen gebruikt, zoals Bootstrap, die de weergave blokkeren en de laadsnelheid vertragen. 

**Oplossingen ?**

Een handige oplossing zou kunnen zijn om een slider te maken aan de hand van een unordered list (ongeordende lijst) en deze vervolgens te stylen.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/cdcc2e7c-02eb-41fc-b689-beb3766ce056)

Het is handig om de code te refactoren en onnodige code uit de CSS- en JavaScript-bestanden te verwijderen. Dit bespaart bytes en optimaliseert de prestaties van de website.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/43e892a6-f3d7-449c-b0cc-fcc844161117)


## LCP(Largest Contentful Paint)

**LCP-tijd (in seconden) | Kleur codering**

* 0-2,5 sec | Groen (snel)

* 2,5-4 sec | Oranje (matig)

* Meer dan 4 sec | Rood (langzaam)


LCP (Largest Contentful Paint) is slecht. Het duurt 32,5 seconden om de belangrijkste content op het scherm weer te geven.

Er wordt een diavoorstelling gebruikt waarin afbeeldingen zitten die niet het juiste formaat hebben, en er is ook een link verbonden aan JavaScript-code die niet wordt gebruikt, waardoor het JavaScript-document te groot is. Het is raadzaam om de afbeeldingen naar het juiste formaat te wijzigen en de ongebruikte JavaScript-code te verwijderen om de bestandsgrootte te optimaliseren.

![image](https://github.com/OniWithTheHoodie/break-the-web/assets/144009897/59c3090b-0945-4874-96c0-83d7382ae1b0)

**Oplossingen ?**

Het is hier ook handig om onnodige code eruit te halen, zodat het JavaScript-bestand kleiner wordt. Daarnaast is het belangrijk om de juiste afbeeldingsindeling en afmetingen mee te geven.

## (TTB) Total Blocking Time

**TTB-tijd (in milliseconden) | Kleur codering**

* 0–200 sec | Groen (snel)

* 200-600 sec | Oranje (matig)

* Meer dan 600 sec | Rood (langzaam)

Het heeft een goede score van 190ms, wat betekent dat er geen vertraging is in de laadsnelheid als het gaat om interacties met klikbare elementen zoals knoppen of tekstvelden.

## (CLS) Cumulative Layout Shift 

Op mobiel heeft het een score van 0,026 wat goed is. De indeling van de elementen verschuiving goed goed binnen de viewport het presteert beter op mobiel dan desktop.

# speed Index 

Voor desktop is er een laadtijd van 1,9 seconden en voor mobiel is dit 11,5 seconden. Als de bovenstaande problemen worden verholpen, zal alle inhoud op de pagina veel sneller laden.