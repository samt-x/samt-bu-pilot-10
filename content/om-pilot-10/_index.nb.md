---
id: 668e1b85-b480-4849-b29c-4824952f42e6
title: Om pilot 10
weight: 10
lastmod: 2026-12-01T23:20:04+01:00
last_editor: Erik Hagen

---
## Bakgrunn

Piloten skal prøve ut en minimumsløsning (MVP) av data space-konseptet, her kalt *dataområde*, og lære hvordan konseptet fungerer under norske forhold i forvaltningen og i sektorene. Det er viktig å prøve ut et dataområde i liten og kontrollert skala før man bygger tung eller omfattende infrastruktur.

Felleseuropeiske rammer som kommer, som EHDS (European Health Data Space), og samhandling rundt barn, unge og velferd gjør det viktig å styre hva dataene brukes til. Tilgangen skal være avgrenset til et bestemt formål, styres gjennom maskinlesbare vilkår og kunne trekkes tilbake når grunnlaget endres.

Se også [Simpl](/innsikt/eu-relatert/data-spaces/loesninger/simpl/) under Innsikt.

## Mål

Målet er å få praktisk erfaring med oppsett av et dataområde, både med tanke på tekniske løsninger og annet.\
\
Det er ikke foreløpig avklart hvilke use cases som tas inn i scope, men det er foreslått å starte med å gjøre elevdata fra to kommuner tilgjengelig for en fylkeskommune uten å sende over kopier, og å kunne trekke tilbake tilgang og data der det er mulig. Elevopplysningene forvaltes og lagres da fortsatt hos kommunene, mens fylkeskommunen får tilgang til de opplysningene den trenger. Tilgangen reguleres av en digital, maskinlesbar avtale som sier hvem som får tilgang til hvilke opplysninger, til hvilket formål og på hvilke vilkår. Det er regler som systemene kan forstå og håndheve, ikke bare en tradisjonell signert avtale eller et PDF-dokument. Tilgangen skal kunne endres eller trekkes tilbake ved behov.

Piloten skal vise at de fem grunnpilarene som skiller et dataområde fra en vanlig integrasjon, fungerer i praksis under norske forhold:

| Pilar | Hva det betyr i piloten |
| --- | --- |
| 1\. Datasuverenitet | Kommunene beholder eierskap og kontroll over elevdata lokalt (federated custody). De mister ikke kontrollen gjennom kopier som ikke kan styres etter at de er sendt. |
| 2\. Desentralisert samhandling | Fylkeskommunen bruker data fra to kommunale kilder gjennom standardiserte grensesnitt, uten å bygge punkt-til-punkt-integrasjoner. |
| 3\. Kontrollert datautveksling | Tilgangen styres av en maskinlesbar bruksavtale som setter rammer for hvordan dataene kan brukes (usage control). |
| 4\. Tilbaketrekking av tilgang og innsyn | Kommunene kan når som helst stenge tilgangen og innsynet, med umiddelbar virkning. |
| 5\. Felles regler og tillit | Partene samhandler innenfor avtalte rammer, med en enkel regelbok (rulebook), verifiserte identiteter og sporbar logging. |

Gjennomføringen skal også gi grunnlag for å oppdatere prosjektets dreiebok for denne typen piloter.

## Arkitektur

Arkitekturskissen for MVP-en, «dataområde Oppvekst», har tre aktører:

- **Kommune A og kommune B** er datatilbydere. De forvalter elevdataene lokalt i egne fagsystemer, og dataene blir hos dem.
- **Fylkeskommunen** er databruker, med kontrollert innsyn og uten å lagre kopier lokalt.
- **Fellestjenester** forvaltes sammen av deltakerne: identitet og tilgang, å finne data, tillit og verifisering, felles begreper, logging og felles spilleregler.

Det er ikke bestemt hvordan tekniske løsninger skal realiseres. For å holde terskelen lav og egenutviklingen liten vurderes foreløpig X-Road og [Simpl-Open](/innsikt/eu-relatert/data-spaces/loesninger/simpl/simpl-open/), eventuelt i kombinasjon. Integrasjon med norske fellesløsninger som Maskinporten, [data.norge.no](http://data.norge.no) mv. kan vurderes - hva som er hensiktsmessig for å komme raskt i gang. 

Piloten bruker et avgrenset datasett om kompetanse og ferdigheter (skills) i en kontrollert sandkasse.

## Evner som skal prøves ut

Piloten skal etablere og prøve ut ti evner (kapabiliteter), i tråd med beskrivelsen fra IDSA:

| \# | Evne | Hva den gir | Simpl-komponent | Nasjonal løsning eller alternativ |
| --- | --- | --- | --- | --- |
| 1 | Felles styring og regelverk (governance) | Felles regler for deltakelse, ansvar, datadeling og bruk for alle aktørene | Simpl Governance | Regelbok utarbeides for MVP-en, basert på malen fra Sitra/1001 Lakes og byggeklossene fra DSSC |
| 2 | Påkobling av nye deltakere (onboarding) | En ny kommune kan kobles til uten en ny bilateral integrasjon | Simpl Onboarding | Manuell godkjenning mellom partene, X-Road onboarding |
| 3 | Identitet og tillit | Deltakerne kan identifisere og verifisere hverandre og relevante roller | Simpl Identity & Access Management | Maskinporten og virksomhetssertifikater, X-Road |
| 4 | Oppdagelse og datakatalog | Fylkeskommunen kan finne og forstå dataprodukter fra flere kommuner | Simpl Data Catalogue | data.norge.no (DCAT-AP-NO), X-Road Catalog |
| 5 | Felles semantikk | Elevinformasjonen betyr det samme og kan brukes på tvers av aktørene | Simpl Schema / Vocabulary Support | Begrepskatalogen, ESCO (skills), X-Road Catalog |
| 6 | Tilgangs- og bruksregler (policy og usage control) | Regler styrer hvem som får tilgang til hvilke data, til hvilket formål og hvordan de kan brukes | Simpl Policy / Usage Control | Egen regelmotor eller ODRL-policyer, tilgangsgrupper i X-Road |
| 7 | Avtaleforhandling | Deltakerne kan etablere vilkår for tilgang og bruk maskinelt, med én avtale i stedet for én databehandleravtale per kommune | Simpl Contract Negotiation (Dataspace Protocol) | Manuell avtale signert på forhånd, X-Road 8 |
| 8 | Styrt datatilgang | Fylkeskommunen får kontrollert tilgang til elevinformasjon som forvaltes hos kommunen | Simpl Data Transfer / Connector | X-Road-noder eller egne API-gatewayer |
| 9 | Tilbaketrekking av tilgang | Tilgang kan endres eller trekkes tilbake når ansvar, rolle eller formål endres | Simpl Access Revocation | Manuell sperring i API-gateway eller Maskinporten, X-Road-noder |
| 10 | Sporbarhet og etterprøvbarhet | Det kan dokumenteres hvem som fikk tilgang til hvilke data, når, hvorfor og på hvilke vilkår | Simpl Monitoring & Logging | Logging og overvåking i X-Road |

Med disse evnene på plass skal piloten vise at tre selvstendige aktører kan samhandle gjennom felles mekanismer, i stedet for nye punkt-til-punkt-integrasjoner for hvert par av aktører.

## Avgrensning

Piloten bruker utvalgte deler av Simpl som en ferdig verktøykasse, og vil også se nærmere på X-Road, som allerede er i bruk mot kommunal sektor i Norge. Det gjør det mulig å prøve ut identitet, datakatalog, avtaleforhandling, bruksstyring og tilbaketrekking raskt og med lite teknisk tilpasning hos kommunene.

Dette er utenfor piloten:

- full produksjonssetting av hele Simpl-plattformen og integrasjon mot fagsystemer i drift hos kommunene (piloten bruker syntetiske eller avgrensede testdata)
- markedsplasser, oppgjør og fakturering
- avanserte løsninger for prosessering, data trustee og escrow (confidential compute)
- KI-agenter og automatisert samhandling mellom agenter
- sammenkobling av mange dataområder og datadeling over landegrenser
- implementering av EHDS eller et helhetlig dataområde for helse- og velferdsdata

## Deltakere

| Navn | Rolle | Virksomhet |
| --- | --- | --- |
| Andreas A. Grønbekk | Pilotleder og virksomhetsarkitekt: leder MVP-arbeidet, koordinerer partene og har helhetsansvar for arkitektur, regelbok og avgrensning | KS |
| Torbjørn Moen | Prosjektleder SAMT-BU: kobling til hovedprosjektet, rammer og felles demoer | KS Digital |
| Hans Morten Smines | Teknisk arkitekt | KS Digital |
| Rune Smistad |  | KS Digital |
| Anders Alstad | Fylkeskommunal kontekst, databrukerperspektiv og vurdering av løsningsflyt | Novari |
| Martin Zeiffert | Fag- og datakontakt for fylkeskommunen: databrukerbehov, innsyn og kontrollert tilgang uten lokal kopilagring | Novari |
| Erik Hagen | Kunnskap og teknisk støtte for Simpl-Open-komponenter i sandkasse | Digdir |

Prosjekteier er Digdir. Fag- og datakontakter i de to kommunene, med kunnskap om elevdata og syntetiske testdata, er ikke avklart.

## Ikke avklart ennå

Planutkastet mangler foreløpig gevinsteiere, varighet, arbeidspakker, avhengigheter, milepæler, mål (OKR/KPI), budsjett, usikkerhetsanalyse og kommunikasjonsplan.
