# Debriefing 

## 1. Communicatie
De communicatie met de opdrachtgever verloopt via Microsoft Teams. Via Teams kunnen gedurende het project vragen worden gesteld en afspraken worden afgestemd. De sprint reviews en overige contactmomenten zijn vooraf met de opdrachtgever en het team ingepland.

## 2. Achtergrondinformatie
SnappThis is een mobiele webapplicatie voor het verzamelen en delen van foto's rond een thema of opdracht. De huidige versie richt zich op het onderwijs. Docenten kunnen foto-opdrachten aanbieden, waarna studenten beelden uit hun eigen omgeving verzamelen die bij het onderwerp passen.
De verschillende foto's en interpretaties kunnen dienen als inspiratie en aanleiding voor gesprekken.
Er bestaan al ontwerpen en eerdere versies van SnappThis. De applicatie wordt opnieuw gerealiseerd in SvelteKit, waarbij de bestaande ontwerpen en interacties grotendeels als basis dienen.

## 3. Opdrachtomschrijving
De opdracht is om SnappThis opnieuw te realiseren als webapplicatie in SvelteKit. De bestaande visuele stijl en belangrijke interacties blijven hierbij zoveel mogelijk behouden.
Een belangrijk verbeterpunt is het aanmaken en beheren van groepen. Docenten moeten eenvoudig meerdere studenten aan een groep kunnen toevoegen. Het huidige proces, waarbij studenten individueel via e-mail worden uitgenodigd, is hiervoor niet efficiënt genoeg.
Design challenge
Hoe kunnen we het aanmaken van een groep en het toevoegen van meerdere studenten voor docenten eenvoudiger en efficiënter maken?
Tijdens het ontwerpproces wordt onderzocht hoe meerdere studenten gemakkelijker kunnen worden toegevoegd en beheerd. Ook moet deze functionaliteit goed werken op grotere schermen.

## 4. Doelstelling
Het doel van SnappThis is om binnen het onderwijs een omgeving te bieden waarin studenten gezamenlijk foto's verzamelen rond een thema of opdracht.
Binnen deze opdracht ligt de nadruk daarnaast op het gebruiksvriendelijker maken van het groepsbeheer, zodat docenten zonder onnodig veel handelingen meerdere studenten kunnen toevoegen.

## 5. Oplevering
De applicatie wordt gerealiseerd in SvelteKit en is mobile-first. De bestaande ontwerpen en styleguide vormen hiervoor de basis.
Bestaande functionaliteit
Een groot deel van de bestaande functionaliteit wordt opnieuw gebouwd, waaronder:
overzicht van groepen en Snappmaps;
overzicht van Snaps;
grid- en lijstweergave;
sorteren op tijd en favorieten;
detailweergave en navigatie;
foto's liken, disliken en als favoriet markeren;
bestaande animaties en long-pressinteracties.
Een Snap is een foto die een gebruiker binnen een foto-opdracht toevoegt. Een Snappmap is een onderwerp of foto-opdracht binnen een groep en kan een start- en eindtijd hebben.
Snaps toevoegen
Het maken en toevoegen van Snaps is alleen beschikbaar op mobiel. Studenten kunnen een nieuwe foto maken of, wanneer toegestaan, een bestaande foto uit hun camerarol toevoegen. Studenten kunnen hun eigen Snaps ook verwijderen.
Groepen en leden
Docenten moeten groepen kunnen aanmaken en meerdere studenten efficiënt kunnen toevoegen en beheren. Hiervoor wordt tijdens het ontwerpproces een verbeterde oplossing uitgewerkt.
Responsive weergave
De meeste bestaande mobiele pagina's worden responsive gemaakt voor grotere schermen. Het maken en toevoegen van Snaps blijft alleen beschikbaar op mobiel.
Nieuwe weergave voor grotere schermen
Voor grotere schermen komt een aparte pagina om grote hoeveelheden Snaps te bekijken en te onderzoeken. Mogelijke functionaliteiten zijn:
zoeken op keywords;
filteren en sorteren;
ordenen op thema en kleur;
gebruikmaken van locatiegegevens;
grote hoeveelheden Snaps overzichtelijk bekijken.
Daarnaast moet rekening worden gehouden met privacy, waaronder het automatisch blurren van personen op foto's.

## 6. Randvoorwaarden
De bestaande visuele stijl en styleguide blijven zoveel mogelijk behouden.
De applicatie wordt gebouwd in SvelteKit.
De applicatie is mobile-first.
Het maken en toevoegen van Snaps gebeurt alleen op mobiel.
De meeste bestaande pagina's worden responsive gemaakt.
De uitgebreide zoek- en filterpagina krijgt op grotere schermen een eigen uitwerking.

## 7. Gebruikers van het eindresultaat
Docenten
Docenten kunnen groepen en Snappmaps aanmaken en beheren. Het toevoegen en beheren van grotere groepen studenten moet zo efficiënt mogelijk verlopen.
Studenten
Studenten nemen deel aan groepen en kunnen tijdens actieve foto-opdrachten Snaps toevoegen. Ze kunnen hun eigen Snaps verwijderen en reageren op foto's binnen de applicatie.

## 8. Openstaande punten ter bevestiging
Kunnen alleen docenten Snappmaps aanmaken?
Mogen studenten andere studenten uitnodigen of toevoegen?
Hoe werkt het account- en loginproces?
Welke gegevens van studenten zijn beschikbaar bij het toevoegen van leden?
Welke acties blijven mogelijk nadat een Snappmap is afgelopen?
Zijn Snap Topic en Snappmap hetzelfde begrip?
Welke onderdelen van de zoek- en filterpagina zijn harde requirements?