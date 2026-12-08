# User Story 12: bijlagen toevoegen aan declaratie

Bron: [User Story 12 in Azure DevOps](https://dev.azure.com/skills4-it-training/Declaratiedesk/_workitems/edit/12), revisie 3, opgehaald op 8 december 2026.

De aanvullende besluiten hieronder zijn door de gebruiker in deze chat gegeven en staan nog niet in revisie 3 van de Azure DevOps-story.

## Samenvatting

Een medewerker kan bonnetjes toevoegen aan een declaratie, zodat deze gecontroleerd kan worden.

## Functionele requirements

- **FR-1:** De web-API biedt een uploadmogelijkheid bij een specifieke declaratie en koppelt geldige bestanden duurzaam aan die declaratie. De frontend laat bestanden selecteren.
- **FR-2:** PDF, JPG en PNG worden ondersteund. De API controleert bestandstype, inhoud en grootte; de frontend controleert type en grootte vooraf.
- **FR-3:** Een bestand is maximaal 5.242.880 bytes groot, inclusief de grens. Ongeldige, lege, beschadigde en met een wachtwoord beveiligde bestanden worden geweigerd.
- **FR-4:** Bestanden worden op malware gecontroleerd.
- **FR-5:** De API geeft duidelijke, machineleesbare fouten terug. De frontend toont uploadstatus en een duidelijke foutmelding bij ongeldige bestanden.
- **FR-6:** Iedereen die de declaratie mag zien, mag bijlagen bekijken, downloaden, vervangen en verwijderen.
- **FR-7:** Bij bestanden met gelijke grootte wordt de inhoud vergeleken. Is die gelijk, dan wordt alleen de nieuwe, dubbele upload verwijderd; de bestaande bijlage blijft behouden.
- **FR-8:** Onderbroken uploads worden verwijderd.
- **FR-9:** Bijlagen worden vijf maanden bewaard vanaf de upload.
- **FR-10 — aanvullend besluit:** Een declaratie heeft maximaal vijf bijlagen.
- **FR-11 — aanvullend besluit:** Alleen de eigenaar van de declaratie mag bijlagen toevoegen. De rechten uit FR-6 gelden ook na indiening.
- **FR-12 — aanvullend besluit:** De duplicaatcontrole vergelijkt ook bestanden buiten de betreffende declaratie.
- **FR-13 — aanvullend besluit:** Na afloop van de bewaartermijn wordt de bijlage verwijderd.
- **FR-14 — aanvullend besluit:** Bestandsnaam en bestandsgrootte worden bewaard.
- **FR-15 — aanvullend besluit:** Bij een verlopen sessie, een uploadfout of een fout bij de malwarecontrole worden een foutmelding en status getoond.

## Niet-functionele requirements

- **NFR-1 — beveiliging:** Sla bijlagen veilig op en controleer autorisatie in de API.
- **NFR-2 — betrouwbaarheid:** Clientvalidatie vervangt de servervalidatie niet.
- **Prestaties en toegankelijkheid:** De gebruiker heeft aangegeven geen aanvullende meetbare eisen te wensen.

## Acceptatiecriteria

### AC-1: ondersteunde bestanden

**Gegeven** een declaratie met minder dan vijf bijlagen en een bevoegd persoon  
**Wanneer** deze een geldig PDF-, JPG- of PNG-bestand van maximaal 5.242.880 bytes uploadt  
**Dan** wordt het bestand aan de declaratie gekoppeld en toont de frontend de uploadstatus.

### AC-2: bestandsgrootte

**Gegeven** een verder geldig bestand  
**Wanneer** het bestand precies 5.242.880 bytes groot is en wordt geüpload  
**Dan** wordt het niet vanwege de grootte geweigerd.

**Gegeven** een bestand van 5.242.881 bytes  
**Wanneer** het wordt geüpload  
**Dan** wordt het geweigerd en krijgt de gebruiker een duidelijke foutmelding.

### AC-3: ongeldige bestanden

**Gegeven** een ongeldig, leeg, beschadigd, met een wachtwoord beveiligd of niet-ondersteund bestand  
**Wanneer** het wordt geüpload  
**Dan** wordt het geweigerd en krijgt de gebruiker een duidelijke foutmelding.

### AC-4: malwarecontrole

**Gegeven** een bestand dat wordt geüpload  
**Wanneer** de upload wordt verwerkt  
**Dan** wordt het bestand op malware gecontroleerd.

### AC-5: maximumaantal

**Gegeven** een declaratie met vijf bijlagen  
**Wanneer** de eigenaar een zesde bijlage probeert toe te voegen  
**Dan** wordt die niet toegevoegd.

### AC-6: toevoegen en beheren

**Gegeven** een gebruiker die niet de eigenaar van de declaratie is  
**Wanneer** deze een bijlage probeert toe te voegen  
**Dan** wordt toevoegen geweigerd.

**Gegeven** een gebruiker die een declaratie mag zien, ook na indiening  
**Wanneer** deze een bijlage bekijkt, downloadt, vervangt of verwijdert  
**Dan** is die handeling toegestaan.

### AC-7: duplicaat

**Gegeven** een bestaand bestand, ook buiten de betreffende declaratie, en een nieuwe upload met dezelfde grootte en inhoud  
**Wanneer** de inhoud is vergeleken  
**Dan** wordt alleen de nieuwe upload verwijderd en blijft de bestaande bijlage behouden.

**Gegeven** een bestaand bestand en een verder geldige nieuwe upload met dezelfde grootte maar andere inhoud  
**Wanneer** de inhoud is vergeleken  
**Dan** wordt de nieuwe upload niet wegens duplicatie verwijderd.

### AC-8: onderbreking en fouten

**Gegeven** een upload die nog niet is voltooid  
**Wanneer** deze wordt onderbroken  
**Dan** wordt de onderbroken upload verwijderd.

**Gegeven** een verlopen sessie, een uploadfout of een fout bij de malwarecontrole  
**Wanneer** deze fout optreedt  
**Dan** toont de frontend een foutmelding en status.

### AC-9: bewaartermijn en metadata

**Gegeven** een geüploade bijlage  
**Wanneer** vijf maanden sinds de upload zijn verstreken  
**Dan** wordt de bijlage verwijderd.

**Gegeven** een opgeslagen bijlage  
**Wanneer** de bestandsgegevens worden bewaard  
**Dan** omvatten deze de bestandsnaam en bestandsgrootte.

## Traceerbaarheid

| Criterium uit Azure DevOps, revisie 3 | Requirements |
|---|---|
| PDF, JPG en PNG worden ondersteund | FR-1, FR-2 |
| Meerdere bijlagen; maximaal 5.242.880 bytes per bestand | FR-1, FR-3 |
| Ongeldige, lege, beschadigde en beveiligde bestanden worden geweigerd | FR-2, FR-3, NFR-2 |
| Bestanden worden op malware gecontroleerd | FR-4 |
| Duidelijke foutmelding voor ongeldige bestanden | FR-5 |
| Wie de declaratie mag zien, mag bijlagen beheren | FR-6, NFR-1 |
| Bij gelijke grootte inhoud vergelijken; nieuwe duplicaat verwijderen | FR-7 |
| Onderbroken uploads verwijderen | FR-8 |
| Vijf maanden bewaren vanaf upload | FR-9 |

Aanvullingen uit de chat zijn afzonderlijk gemarkeerd bij FR-10 tot en met FR-15.

## Open vragen

- Begint bij vervanging een nieuwe bewaartermijn? Wanneer geldt een upload precies als voltooid?
- Wat gebeurt er met een bestand bij malwaredetectie of als de malwarecontrole mislukt? Welke foutmeldingen en statuswaarden zijn vereist?
- Hoe wordt de vergelijking buiten de declaratie afgebakend, met inachtneming van privacy en autorisatie, en welke informatie mag een duplicaatmelding prijsgeven?
- Geldt naast het maximum van vijf bijlagen ook een maximum voor hun totale grootte?
- Hoe worden naam en grootte bewaard na verwijdering van de bijlage, en hoe lang?
- Mag de eigenaar ook na indiening een bijlage toevoegen? Welke regels gelden bij vervanging, bijvoorbeeld voor validatie en het maximumaantal?
