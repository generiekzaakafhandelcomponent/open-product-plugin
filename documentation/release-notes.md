# Release notes

Overzicht van wijzigingen per versie van de Open Product-plugin.

## 2.0.0

Vereist Valtimo 13.58.0 of hoger. De plugin is bijgewerkt naar Spring Boot 4 en Jackson 3 en werkt daardoor niet
meer met eerdere Valtimo-versies.

## 1.4.1

Actie 'Product aanmaken': de aanvraagzaak-URN en -URL zijn niet meer allebei verplicht; één van de twee is genoeg, want Open Producten vult de andere aan via zijn URN-mapping. Prijs en frequentie zijn verplicht en worden gecontroleerd voordat Open Producten wordt aangeroepen. 'Gepubliceerd' en 'Zaakdocumenten koppelen' kies je nu met een ja/nee-keuzelijst. Actie 'Product bijwerken': nieuwe velden om zaakdocumenten te koppelen en om een procesvariabele met documenten op te geven. Een product zonder prijs of frequentie (Open Producten geeft dan een lege waarde terug) wordt nu correct ingelezen.

## 1.4.0

Nieuwe actie 'Product aanmaken of bijwerken': maakt het product van de eigenaar aan als die er nog geen van dat producttype heeft en werkt het anders bij, met per veld (ook de velden uit het dataobject-schema van het producttype) de keuze tussen een vaste waarde of een procesvariabele. Mislukt een aanroep naar Open Producten, dan staat in de foutmelding van het proces welke handeling mislukte en wat Open Producten terugmeldde.

## 1.3.1

Ondersteuning voor Valtimo 13.48.0.

## 1.2.1

Valtimo bijgewerkt naar versie 13.41.0.

## 1.1.0
Mogelijkheid toegevoegd om een data-object mee te geven, en de aanvraagzaak-url en -urn zijn nu verplicht.

## 1.0.0
Eerste publieke release: producten beheren via de Open Product API, geschikt voor Valtimo 13.
