## Introductie
De website van Cosmetique Totale is het digitale visitekaartje van het merk én een belangrijk conversiekanaal voor klanten in Nederland, België, Duitsland en Frankrijk. Met tientallen vestigingen, uitgebreide informatie over behandelingen, een blog, een webshop én sterke SEO-doelstellingen, is het belangrijk dat de website:
<li>Razendsnel laadt 
<li>Goed te beheren is 
<li>Schaalbaar is naar meerdere landen en talen
<li>Flexibel blijft voor campagnes, landingspagina’s

Daarom is de keuze voor het juiste framework cruciaal. In deze analyse kijk ik welk modern frontend framework het beste past bij de wensen, schaal en ambities van Cosmetique Totale.

## Waarom ik voor SvelteKit heb gekozen
Hoewel ik zelf meer ervaring heb met SvelteKit, is dat niet de reden waarom ik dit framework aanbeveel voor Cosmetique Totale. Ik heb gekozen voor SvelteKit omdat dit het beste past bij wat Cosmetique Totale nodig heeft, namelijk snelheid, SEO-vriendelijkheid en schaalbaarheid. Daarnaast maakt SvelteKit het eenvoudig om een duidelijke en goed gestructureerde website op te zetten, en is het flexibel genoeg om goed samen te werken met andere systemen zoals Umbraco of een headless CMS. SvelteKit sluit goed aan bij de behoeften van Cosmetique Totale omdat het:
<li>Zeer goede performance biedt met minimale JavaScript bundles
<li>SEO-vriendelijk is door standaard ondersteuning voor server-side rendering en statische generatie
<li>Schaalbaar en flexibel is voor een meertalige contentstructuur (zoals NL, BE, DE, FR)
<li>En een moderne developer experience biedt die efficiëntie en onderhoudbaarheid ten goede komt

## Beperkingen
Hoewel Webflow een krachtige visuele builder is, brengt het ook een aantal beperkingen met zich mee. 
Denk aan beperkte controle over de code, geen volledige toegang tot routing of SEO-instellingen, en beperkingen bij het bouwen van interactieve of dynamische componenten. 

Met SvelteKit heb je volledige vrijheid in het opzetten van je front-end, inclusief performance-optimalisatie, routing, API-koppelingen en meertalige ondersteuning. Hierdoor is Webflow als front-end tool in deze context eigenlijk overbodig geworden.

Wat wel interessant blijft, is het CMS-gedeelte van Webflow. Dit kan gebruikt worden als contentbron voor SvelteKit, via de headless Webflow CMS API. Zo profiteer je van het gebruiksvriendelijke beheer voor content editors, terwijl je de volledige controle over de front-end behoudt. Ik zal hier een demonstratie van geven.

## WEBFLOW API
https://developers.webflow.com/data/reference/cms/collections/list
https://developers.webflow.com/v2.0.0-beta/data/docs/custom-code

```
import { WEBFLOW_TOKEN } from '$env/static/private';

export async function GET() {
  const siteId = '67a4cf8232a339cfcb788e7f'; // ← oude site ID
const collectionId = '67bf02f91ea1c640b5425abd'; // ← oude collectie ID

  const url = `https://api.webflow.com/v2/collections/${collectionId}/items`;

  const res = await fetch(url, {
    headers: {
      Authorization: `Bearer ${WEBFLOW_TOKEN}`,
      Accept: 'application/json',
    }
  });

  if (!res.ok) {
    const errorText = await res.text();
    return new Response(`Fout bij ophalen items: ${res.status} – ${errorText}`, {
      status: res.status
    });
  }

  const data = await res.json();
  return new Response(JSON.stringify(data), {
    headers: { 'Content-Type': 'application/json' }
  });
}
```

![image](https://github.com/user-attachments/assets/81d9338f-b6c2-46ae-b2a8-099eac9b672d)



