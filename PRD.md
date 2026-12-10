# NousDaz · PRD

- **Status** · Conceptspecificatie v1
- **Datum** · 10 december 2026
- **Doelomgeving** · Daz Studio 6 op macOS

## Doel

Vanuit Daz Studio een 3D-scène met AI herwerken via je eigen OpenRouter-account. Een lokale scènecheck helpt je bij de modelkeuze voor bijvoorbeeld een suggestieve pose of zichtbare naaktheid. Je beslist zelf of je de oorspronkelijke compositie gebruikt, van model wisselt of eerst de scène aanpast.

De eerste gebruiker is iemand die op de Mac al personages, poses en camera's in Daz Studio opzet en resultaten lokaal wil bewaren.

## Scope van v1

| Onderdeel | Vereiste |
| --- | --- |
| Bronbeeld | Leg de actieve viewport vast of open een opgeslagen render. Toon de exacte afbeelding die voor generatie wordt gebruikt. |
| Lokale scènecheck | Beoordeel die afbeelding op signalen zoals een mogelijk suggestieve pose of zichtbare naaktheid. Toon **Onzeker** bij een onduidelijke uitslag of als de analyse niet beschikbaar is. |
| Modeladvies | Stel een beschikbaar OpenRouter-model voor dat een bronbeeld accepteert. Gebruik de Nousspace-index voor aanbevelingen op basis van inhoudstests. Toon de aanbieder, het model, het label, de herkomst en de testdatum waar die bekend zijn. |
| Modelkeuze | De gebruiker kan het voorstel overnemen of zelf een geschikt model kiezen. Een model zonder passende testgegevens krijgt de aanduiding **Onbekend**. |
| Pose of camera | De gebruiker kan de scène handmatig in Daz aanpassen en daarna het nieuwe beeld vastleggen en laten beoordelen. Een vastgelegde afbeelding en de bijbehorende uitslag blijven bij elkaar. |
| Prompt | Schrijf een eigen prompt of gebruik een eerder opgeslagen prompt. |
| BYOK | Sla de eigen OpenRouter-sleutel op in de macOS-sleutelhanger. Verstuur het gekozen bronbeeld en de prompt na **Genereren**. OpenRouter factureert het gebruik aan het account van de gebruiker. |
| Resultaat | Toon bron en resultaat naast elkaar in Daz en laat de gebruiker het resultaat lokaal opslaan. Toon bij een mislukte aanvraag een melding en houd bron, prompt en modelkeuze beschikbaar. |

## Modeladvies en testgegevens

NousDaz koppelt testgegevens aan de aanbieder, het uitvoertype en de exacte model-ID. Bij een label uit een rechtstreeks uitgevoerde test toont de plug-in de testdatum. Een label dat van een verwante variant is afgeleid, blijft als afgeleid herkenbaar.

De **scènecheck** geeft een indicatie bij het bronbeeld. Het **Nousspace-label** geeft weer wat in een eerdere test met die modelroute is waargenomen. Voor beeldadvies geeft NousDaz voorrang aan rechtstreekse beeldtests met referentie-invoer. Bij een vermoeden van suggestieve inhoud of naaktheid kiest de gebruiker zelf het model en start de generatie.

De plug-in gebruikt de OpenRouter Image API en haalt de API-sleutel uit zijn eigen sleutelhangervermelding. De vorm waarin NousDaz de testgegevens inleest en vernieuwt, bepalen we bij het technische ontwerp. [OpenRouter Image API](https://openrouter.ai/docs/guides/overview/multimodal/image-generation)

## Acceptatiecriteria

1. Vanuit Daz Studio 6 kan de gebruiker zowel een viewportbeeld als een opgeslagen render selecteren, het bronbeeld controleren en na bevestiging een bewerkt beeld genereren en lokaal opslaan.
2. De scènecheck werkt zonder het bronbeeld te uploaden. Voor **Genereren** heeft de gebruiker zicht op het bronbeeld, de prompt en de gekozen aanbieder en het model.
3. Bij een relevante Nousspace-test toont NousDaz het label en de herkomst bij de juiste OpenRouter-model-ID. Ook bij **Onzeker** of **Onbekend** kan de gebruiker handmatig een geschikt model kiezen.
4. Na een handmatige aanpassing van pose of camera kan de gebruiker een nieuw viewportbeeld vastleggen. De scènecheck en de daaropvolgende generatie gebruiken dat nieuwe beeld.
5. Bij een teruggegeven beeld kan de gebruiker het resultaat naast de bron bekijken. Bij een ongeldige sleutel, geweigerde aanvraag of verbindingsfout krijgt de gebruiker een begrijpelijke melding en blijven de ingevulde keuzes beschikbaar.

## Technische validatie vóór de bouw

- Controleer in de beoogde Daz Studio 6-build op de Mac hoe een plug-in laadt en het actieve viewportbeeld vastlegt.
- Test de lokale scanner met representatieve Daz-beelden. Gebruik zowel ruwe viewportbeelden als afgewerkte renders en vergelijk gewone scènes, suggestieve poses, zichtbare naaktheid en twijfelgevallen. Let op verwarring tussen huidkleurige kleding en naaktheid. Leg op basis daarvan vast wanneer we **Onzeker** tonen.
- Bepaal hoe NousDaz de Nousspace-index inleest en hoe de modelkiezer controleert of een beschikbare OpenRouter-route referentiebeelden ondersteunt.

## Uitbreidingen na v1

- **Atlas Cloud** met een eigen API-sleutel en modelspecifieke referentie-invoer.
- **Korte video’s** op basis van een render of viewportbeeld, met voortgang, voorvertoning en aparte testgegevens voor videomodellen.
- **Automatische kadrering of poseaanpassing** met voorvertoning en de mogelijkheid om de wijziging ongedaan te maken. Een voorstel voor een andere kadrering is de eerste kandidaat.
