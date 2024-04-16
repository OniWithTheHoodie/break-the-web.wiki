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

Afbeeldingen het juiste formaat geven, zodat het de laadtijd bespaart voor mobiel, is essentieel. Een oplossing is om ze direct vanuit de mediabibliotheek in te laden.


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

Bij het gebruik van een aangepast lettertype is het handig om dit lettertype lokaal beschikbaar te hebben en dit in de header mee te geven. Dit wordt preloading van aangepaste lettertypen genoemd, waarbij je de browser vertelt dat de lettertypebestanden moeten worden gedownload voordat de pagina wordt geladen of weergegeven. Hierdoor is het aangepaste lettertype lokaal beschikbaar wanneer de browser tekst tegenkomt die dit lettertype gebruikt, waardoor vertragingen bij het laden van het aangepaste lettertype worden voorkomen.

# Mobiel
