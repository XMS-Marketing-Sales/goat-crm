# Bouwplan: GOAT nabouwen in GHL (Private Integration)

Doel: GHL wordt het hoofdsysteem en de database. Het team werkt rechtstreeks in GHL met dezelfde werkwijze als in GOAT (zie `01-goat-analyse.md`).

## 0. Toegang
- **GHL-subaccount**: Gold Estates (bestaand, met al 31 pipelines). Nieuwe onderdelen krijgen het voorvoegsel `GE |`, zodat ze los staan van de oude.
- **Private Integration-token**: aan te maken in GHL → Instellingen → Private Integrations, met de scopes contacts, opportunities, custom fields/values, tags, calendars, users, conversations, workflows (lezen) en locations (lezen).
- Het token komt in `.env` (`GHL_TOKEN=…`, `GHL_LOCATION_ID=…`). Dat bestand staat in `.gitignore` en gaat nooit naar GitHub.
- Scripts staan in `scripts/`. Ze zijn idempotent: wat al bestaat, wordt overgeslagen. Elk script heeft eerst een "dry run".

## 1. Wat via de API kan en wat met de hand moet

| Onderdeel | Via API (script) | Handmatig in GHL |
|---|---|---|
| Custom fields en waarden, tags | ✅ | |
| Kalenders (intake, infotrip) | ✅ | team en beschikbaarheid nakijken |
| Contacten en opportunities (migratie) | ✅ | |
| Gebruikers | ✅ (agency-scope nodig) of handmatig | |
| Pipelines en fases | ⚠️ endpoint nog te bevestigen met het token | anders 5 minuten in de UI |
| Workflows (automatisaties) | ❌ GHL heeft geen API om workflows te maken | bouwen in de Workflow Builder (ik kan dat via de browser doen) |
| WhatsApp-templates | via de WhatsApp-koppeling van GHL | goedkeuring door Meta |
| Dashboards | ❌ | widgets in GHL Reporting |

## 2. Pipeline

**Beslist (8 december 2026): drie pipelines, zoals in GOAT.**

| Pipeline | Fases |
|---|---|
| `GE \| Call` | New Leads → Returning Client → Call Attempts → Follow Up → Hot Leads |
| `GE \| Intake` | Intake Booked → Follow Up |
| `GE \| Infotrip` | Trip Booked → Follow Up → Sold *(status Won, waarde = verkoopprijs)* |

Een lead heeft altijd één open opportunity. Bij de overgang (afspraak geboekt, infotrip geboekt) verplaatst een workflow de opportunity naar de volgende pipeline.
"Lost" is geen fase maar de opportunity-status **Lost**, met een verplichte verliesreden.
Funnelrapportage over de drie pipelines heen: via de velden "Intake geboekt op", "Infotrip geboekt op" en "Sold op" (datum), zodat elke stap meetelt, ook als de opportunity al verder is.

## 3. Custom fields

| Veld | Type | Doel |
|---|---|---|
| Lead Source (GE) | dropdown: Best Leads, Dashboard, GHL Extra Leads, GHL Import, GOAT, ICONIC, MediaELX, XMS Facebook, www.gold-estates.com | bron |
| Team | dropdown: ICONIC Tenerife, Team ES_1, Team ES_2, Team UAE_1 | toewijzing en rapportage |
| Dienst | dropdown (in te vullen) | filter "Diensten" |
| Taal | dropdown: NL, FR, EN | juiste template |
| Call Outcome | dropdown: Not answered, Follow up, Book appointment, Assign to someone, Lost | **de outcome-knop**: een wijziging start de workflow |
| Follow-up datum | datum en tijd | bij Follow up |
| Belpogingen | nummer | teller |
| Reminders verzonden | nummer | teller |
| AI Followup | checkbox | AI-opvolging aan/uit |
| AI Response | checkbox | AI-antwoorden aan/uit |
| Verliesreden | dropdown (in te vullen) | rapport "Redenen voor niet doorgaan" |
| Infotrip van / tot | datum | infotrip |
| Status | Active / DND | ⚡ / 🚫 |
| GOAT ID | tekst | migratie, ontdubbelen |

## 4. Kalenders
- `GE | Intake`: round robin over de verkopers (per team), met bevestiging en herinneringen.
- `GE | Infotrip`: meerdaagse afspraak (of een datumveld, plus een taak).
- Werktijden en verlof uit GOAT → beschikbaarheid per gebruiker in GHL.

## 5. Workflows (de logica van GOAT)

| # | Workflow | Trigger | Acties |
|---|---|---|---|
| W1 | Nieuwe lead | contact aangemaakt / formulier / Facebook | velden zetten, opportunity in *New Leads*, round robin, taak "ZSM bellen", WhatsApp-eerste bericht als AI Followup aan staat, melding aan de verkoper |
| W2 | Not answered | Call Outcome = Not answered | Belpogingen +1, naar *Call Attempts*, WhatsApp `one_missed_call_attempt`, nieuwe beltaak (+2 u / volgende dagdeel); na X pogingen naar *Follow Up* |
| W3 | Follow up | Call Outcome = Follow up | taak op de follow-up-datum, naar *Follow Up* of *Hot Leads* |
| W4 | Book appointment | afspraak geboekt in `GE \| Intake` | naar *Intake Booked*, bevestiging, herinneringen 24 u en 2 u |
| W5 | No-show / geannuleerd | afspraakstatus | naar *Intake Follow Up*, reeksen van 2, 7 en 21 dagen |
| W6 | Assign | Call Outcome = Assign to someone | eigenaar wijzigen, taak doorgeven |
| W7 | Lost | Call Outcome = Lost | opportunity Lost met reden, AI uit, eventueel een herkansing na 21 dagen |
| W8 | Geen antwoord op WhatsApp | geen antwoord | 24 u → 72 u / 3 d → 10 d → 2 w, met NL/FR/EN op basis van Taal; stopt bij een antwoord |
| W9 | AI-agent | inkomend WhatsApp-bericht met AI Response aan | Conversation AI van GHL of de bestaande n8n-agent via een webhook |
| W10 | Infotrip | fase Infotrip Booked | herinneringen, na de trip een taak "Uitkomst infotrip", naar Sold of Follow Up |
| W11 | Speed to lead | nieuwe lead zonder actie na 15 min | escalatie naar een manager |

Na elke workflow zet "Call Outcome" zichzelf weer leeg, zodat de knop opnieuw te gebruiken is.

## 6. Gebruikers en rollen
- GHL-gebruikers: Admin (Superbeheerder), User met beperkte rechten ("alleen toegewezen" voor Medewerker).
- Type medewerker en team: als gebruikersgroep / custom field, en als team in de kalender.

## 7. Rapportage
GHL-dashboard `GE | Prestaties`: leads per bron, funnel per fase, afspraken per gebruiker en bron, won-omzet, oproepen en opnamepercentage (bij GHL-telefonie), taken (achterstallig / voltooid).
Snelheid naar lead en de bel-heatmap: via de standaardrapporten van GHL (Call Reporting), of later een eigen dashboard op de API.

## 8. Migratie uit GOAT
1. `get-all-leads` exporteren (±3.150 contacten).
2. Ontdubbelen tegen GHL op e-mail en telefoon: veel leads komen oorspronkelijk uit GHL ("GHL Import").
3. Upsert van de contacten met velden, plus één opportunity in de juiste fase, met eigenaar en waarde.
4. Taken en notities: alleen open taken meenemen (als de API van GOAT ze geeft).
5. Eerst 10 testcontacten, dan alles. GOAT blijft tijdens de overgang alleen-lezen.

## 9. Volgorde
1. Token en beslissingen (pipeline, verliesredenen, diensten, regels voor belpogingen)
2. Script: velden, tags, pipeline, kalenders
3. Workflows W1–W11 in GHL
4. Test met testcontacten
5. Migratie
6. Team overzetten en GOAT afbouwen
