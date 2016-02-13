#Economie

##Introductie
Het project bestaat uit een mainWindow, en een beamerscherm. Het form van de mainWindow laat alle instellingen zien, en alle belangrijke code staat ook in dit bestand.
Van het beamerscherm zijn twee varianten:
*  IconBeamerWindow
*  ScrollerBeamerWindow

Het verschil tussen deze twee zit hem in de visualisatie van de puntenstand. Hoewel de eerste een nettere representatie geeft, is het wel vereist dat alle deelnemers van te voren toegevoegd worden, met plaatje.
Bij de andere variant kan iedereen meedoen, simpelweg door te turven.

##Items
Het programma kan dynamisch uit een .csv file uitlezen welke items en bonussen er zijn, met hun bijbehorende score.
###timeslots.csv
Iedere regel is 1 tijdslot van 20 minuten. Zorg dat er genoeg zijn voor de duur van de avond.

Het formaat is points;unit;points;unit etc... De unit is een MySQL "LIKE" query.
Let dus op dat hetzelfde geturfde product als meerdere items gezien kan worden.

* 5;%safari%
* 5;%peach tree%
* 5;%bacardi%

###pointsources.csv

Zelfde formaat als hierboven maar maximaal 1 unit.

* 1;fris
* 2;bier
* 10; %pitcher%