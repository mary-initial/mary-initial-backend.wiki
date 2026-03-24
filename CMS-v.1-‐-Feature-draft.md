## CMS i Umbraco

Brugeradgange: Interne i Region H., dvs. vha. AD når muligt, ellers i første omgang mere håndholdt. 
Roller v.1: 
* Admin
* Redaktør

CMS skal i første omgang understøtte den information vi manuelt skal kunne inputte i app'en, dvs. typisk artiklerne mm. om faste aktiviteter og kunst, events i kalenderformat og diverse praktiske info.

Roadmap har en vis usikkerhed, da vi pt. ikke har de fremtidige redaktører og ejere definerede, og da vi gerne på sigt vil koble vores CMS her bedre til Region Østs fremtidige CMS (forhåbentlig bliver det også Umbraco), og sikre bedst mulige integration fra MARYs CMS til kanaler som infoskærmene, som vi ikke endnu har adgang til. CMS skal understøtte omnichannel-strategi, hvor indhold bruges på tværs af app, web, infoskærme, Android-TV boks.

Ift. frontenden skal de ifm. med refinement se på, hvordan de vil tilrettelægge implementeringen af designsystemet - om alle components bygges samtidigt, eller om de fokusere på at understøtte udvalgte moduler først. 

## Events/Begivenheder:
* Titel
* Undertitel/introtekst
* Brødtekst - flere blokke
* Tid - start->slut (skal senere kunne eksporteres til egen kalender så tænker på formater)
* Lokation - tekstbeskrivelse (skal integreres med wayfinding senere. Forslag at redaktørerne vælger mellem prædefinerede lokationer for begivenheder, som er oprettede som POIs med koordinater, fordi begivenhederne foregår på kendte, gentagende lokationer - eller må beskrives i tekst)
* Billede - primært billede (med fokuspunkt, skal kunne virke i flere formater). Også galleri man kan swipe igennem. 
* Kort video (V2)
* V1 af segmentering på målgrupper (fx. "for alle" eller "for patienter i isolation" - disse labels skal også kunne konfigureres)

Til senere versioner af event-featuren forventer vi følgende ønsker:
- Gentagne begivenheder (i dag opretter de fx et event til det samme hver uge)
- Målgruppe
- Tilmelding
- Senere skal vi have mulighed for at understøtte templates som er låst af admins og kan anvendes af redaktører.

https://www.figma.com/proto/ZUVuN9ES63Tyfi8q7n26ju/Aktivitet?node-id=34-4228&t=ZPXlHtbCeeHkc1Si-1 



## Funktionelle krav :
* Preview fremfor WYSIWYG - omnichannel preview
* Ikke rich text og html - der må ikke komme alle mulige skrifttyper og farver ind.
* Tænk brugervenlighed i backend og genbrug evt. ikoner og wording fra app-designet
* Enkle muligheder for at customize layout - især farvevælg - efter fastlagte designmuligheder
* Metadata-struktur - Skal afklares nærmere 



## Artikler med info til alle
Typisk artikler Helle, Jakob og Martin m.fl. opretter nu vha. copy paste fra Rigshospitalets og Marys hjemmesider for at vi kan komme i gang.
Artikelmoduler om praktisk info, om afdelinger og hvad der kommer på MARYS.

<img width="1099" height="592" alt="image" src="https://github.com/user-attachments/assets/51a3d806-06d3-4c30-bed0-d93a225e28d6" />

Skal understøtte designsystemets artikelmodul.
V2

## Præsentation af muligheder + kunst
Denne artikeltype skal understøtte activity pages, som både bruges til at beskrive statiske (dvs. ikke kalenderevents) muligheder som kommer på Marys, og muligheder som findes på Rigshospitalet i dag.
<img width="385" height="838" alt="image" src="https://github.com/user-attachments/assets/5219f689-3683-4bdb-97ea-ba28e8da88be" />

Version 1:
- Titel
- Underrubrik
- Beskrivelse
- Foto
- Kunstner
- Medium
- Sponsor/kreditering
- Beskrivelse af lokation (men skal integreres med GPS og wayfindingen senere - overvej at udskyd denne)

OBS ift. videre udvikling:
- Vi kommer snart til at ønske os version, hvor man kan scanne en QR-kode monteret på en statue, og få loaded beskrivelsen af kunstværket i web, UDEN at man har downloadet vores app. 
- Integration med wayfinding
- Især i artikler om kunst forventer vi flere ønsker til video, audio, særlige layouts og fx indtastning af info om materialer og kunstner.
- Åbningstider
- Tilgængelighed
- Sprogversionering