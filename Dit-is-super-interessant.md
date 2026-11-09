# Onderzoek naar MCP server van https://frontendchecklist.io/ 
MCP(Model Context Protocol) = Verbinding naar een server, de AI vraagt pas iets op wanneer jij hier specifiek om vraagt. Is dus wat anders dan een document/skill: tekst die in context van AI wordt geladen, dit kost namelijk tokens.

## Installatie - zonder betaald claude abbonement
1. Download de cline extensie in vscodium
2. Ga naar https://openrouter.ai/keys en log in met GitHub
3. Maak een nieuwe API key aan, zet limit op 50$ en klik door de onboarding heen, betaalmethode toevoegen kan je skippen. De key is maar 1 keer zichtbaar dus sla hem ergens op.
4. Open settings in cline en voeg API key toe, kies voor de nvidia/nemotron-3.5-super-vl:free in de dropdown, LET OP: deel GEEN GEVOELIGE informatie(zie screenshot(*))
5. Zet reasoning effort op low
6. Ga in cline naar MCP Servers -> tabblad Remote Servers en voeg: `https://mcp.frontendchecklist.io` toe
7. (optioneel) LET OP: Plan Mode en Act Mode hebben aparte modelinstellingen. Stel beide in, of vink "Use different models for Plan and Act modes" uit. Act Mode voert de tool-calls uit.

## Installatie — met betaald Claude-abonnement
Heb je een betaald Claude-abonnement, dan heb je geen OpenRouter en geen API-key nodig.

1. Installeer Claude Code en log in met je Claude-account
2. Open de terminal in vscodium en voeg de server toe:
   `claude mcp add --transport http frontendchecklist https://mcp.frontendchecklist.io`
3. Controleer de syntax met `claude mcp add --help`, de vlaggen verschillen per versie
4. Kies je scope: project-scope zet de server in de repo (teamgenoten krijgen hem mee), user-scope geldt alleen voor jou

Voordeel: tool-calling werkt betrouwbaar en er is geen daglimiet van een gratis model. De rate limit van de checklist-server zelf blijft wel gelden.


## Testen
Vraag in cline: "Check deze repo volgens de frontend checklist MCP op de eerste 10 kritieke regels van de checklist

Je moet de tool-call in beeld zien verschijnen. Gaat cline in plaats daarvan `dir` of je bestanden uitlezen, dan gebruikt hij de server niet — klik Reject en maak de prompt dwingender door de toolnaam te noemen.

## Rate limit
De server geeft bij te veel verzoeken: `Rate limit exceeded, try again in 30 seconds`. Elke regel die in detail wordt opgehaald is een aparte call. Laat cline dus eerst zoeken en daarna hooguit een paar regels in detail ophalen.

(*)
<img width="1573" height="161" alt="image" src="https://github.com/user-attachments/assets/dbf718de-5944-44ba-87ac-cea9a9ed5e2c" />

