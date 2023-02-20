# Onderzoek naar Rijksmuseum API

De Rijksmuseum API is een public API die wordt aangeboden door het Rijksmuseum. De API biedt toegang tot de collectie van het museum van meer dan 1 miljoen kunstwerken en historische objecten, waaronder schilderijen, tekeningen, foto's en beelden, etc.

Om de API te gebruiken, kunt je HTTP-verzoeken doen naar de endpoints met een programmeertaal naar keuze. De API ondersteunt zowel HTTP GET- als POST-requests. Dit zijn een aantal bruikbare endpoints:

* `/collection` - Returns een lijst van kunstwerken in de collectie van het museum. De resultaten kunnen gefilterd worden door parameters mee te geven zoals "q" (zoekopdracht), "type" (type object) en "maker" (kunstenaar van het object). 
* `/collection/{objectNumber}` - Returns details over een specifiek kunstwerk of object. De respons bevat metadata zoals de titel van het object, beschrijving, kunstenaar, creatiedatum en gebruikte materialen.
* `/image/{objectNumber}` - Returns een afbeelding van een specifiek kunstwerk of object. De API ondersteunt verschillende afmetingen en formaten voor afbeeldingen, en met behulp van URL-parameters kan je het gewenste formaat ophalen.
* `/search` - Met deze endpoint kan je een zoekopdracht uitvoeren in de collectie van het museum. U kunt parameters specificeren zoals "q" (zoekopdracht), "type" (type object) en "maker" (kunstenaar van het object). De respons bevat een lijst van kunstwerken en objecten die overeenkomen met de zoekopdracht.


## Interessant voor mijn app
Op mijn webapp wil ik de volgende dingen tonen:
* Afbeelding
* Titel
* Kunstenaar
* Tags met materiaal
* Korte omschrijving van het werk
* Linkje naar Rijksmuseum website met meer informatie

Om deze dingen te tonen, kan ik dus door middel van `/collection` een aantal kunstwerken ophalen. Vervolgens kan ik op basis van de objectnummers die daaruit komen meer gedetailleerde informatie ophalen met `/collection/{objectNumber}`.

Eén van de functionaliteiten van de webapp is het zoeken naar een bepaald schilderij of kunstwerk. Dit kan ik gaan doen door gebruik te maken van `/search`.
