# GOAT CRM: analyse van het huidige systeem

Bron: alle schermen van GOAT doorlopen op 8 december 2026 (alleen gelezen, niets gewijzigd), plus de GOAT API-notities.
Geen persoonsgegevens in dit document: de repo is openbaar.

## 1. Opbouw van de app

| Menu | Scherm | Wat het doet |
|---|---|---|
| Inzichten | Prestaties Leaderboard | KPI's, funnel, taakgezondheid, bijdrage per lid en bron, werkschema, bel-heatmap |
| Pijplijnen | Inbelpijplijn (Call) | Kanban voor de belfase |
| | Intake Pijplijn | Kanban voor de intakegesprekken |
| | Infotrip Pijplijn | Kanban voor de infotrips tot de verkoop |
| Contact | Contacten | Lijst van alle leads, met filters en paginering |
| | Gesprekken | WhatsApp-inbox (filters: Vereist aandacht, Ongelezen, per toegewezene) |
| Ondersteuning | Team Management | Leden, teams, rollen, leadformulier beheren, uitnodigen |
| Systeem | Instellingen | Profiel, openbare beschikbaarheid, werktijden, verlof |

Achter de app draait n8n, voor de API, de WhatsApp-gesprekken en de AI-agent.

## 2. Datamodel

### Contact (lead)
- naam, e-mail, telefoon (E.164), korte ID
- **pipeline**: Call, Intake of Infotrip
- **stage** (fase binnen de pipeline)
- **lead_source**: Best Leads, Dashboard, GHL Extra Leads, GHL Import, GOAT, ICONIC, MediaELX, XMS Facebook, www.gold-estates.com
- **toegewezen aan** (één gebruiker) en **team**
- **status**: Active ⚡ of gestopt/DND 🚫
- **dienst** (filter "Alle Diensten", nu nog leeg)
- aangemaakt op
- teller **reminders verzonden**
- teller **belpogingen** (het 📞-getal op de kaart)
- **verkoopwaarde** in € (zichtbaar bij Sold, tabblad "Sales")
- vlaggen per contact: **AI Followup** en **AI Response** (aan/uit)

### Pipelines en fases
| Pipeline | Fases |
|---|---|
| Call | New Leads → Returning Client → Call Attempts → Follow Up → Hot Leads |
| Intake | Intake booked → Follow up |
| Infotrip | Trip booked → Follow up → Sold |

De rapportage-funnel volgt: New Leads → Call Attempts → Intake Booked → Infotrip Booked → Sold.

### Taak
- titel, contact (bestaand of nieuw), **type**: Bellen, Bericht, E-mail, Taak, Offerte versturen
- datum, tijd, toegewezen aan, notities
- AI Followup en AI Response aan/uit
- status: in behandeling, achterstallig, op tijd voltooid, te laat voltooid, gemist
- Een kaart toont de eerstvolgende taak met een kleurknop: "ZSM bellen", "Lead bellen", "Stuur bericht – Hele dag", "Klaar – 17:00"

### Afspraak
- intake (met tijdstip) en infotrip (begin- en einddatum)
- telt mee in de KPI's: geboekt, doorgegaan, door AI geboekt

### Gebruiker en team
- rol: Superbeheerder, Manager, Medewerker
- type medewerker (meerdere mogelijk): Appointment Setter, Inside Sales Agent, Property Agent
- teams: ICONIC Tenerife, Team ES_1, Team ES_2, Team UAE_1
- actief of inactief, werktijden per weekdag, uitzonderingen en verlof

## 3. Werkwijze (logica)

### Instroom
1. Een lead komt binnen via een formulier, Facebook, import of de API (`add-contact`, een upsert op telefoon/e-mail).
2. Hij komt in **Call → New Leads**, wordt **toegewezen** (round robin of vast per bron/team) en krijgt een taak "ZSM bellen".
3. Met `send_message` gaat er meteen een WhatsApp-template naar de lead (`first_message_*`, `new_initial_ai`). Daarna neemt de **AI-agent** het gesprek over als AI Response aan staat.

### Belronde: knop "Log Call/Pipeline Outcome"
Na elk gesprek kiest de medewerker één van vijf uitkomsten:

| Uitkomst | Gevolg in GOAT (afgeleid) |
|---|---|
| **Not answered** | belpoging +1, lead naar *Call Attempts*, nieuwe beltaak, WhatsApp "one_missed_call_attempt", na verloop van tijd naar *Follow Up* |
| **Follow up** | datum en tijd kiezen, taak aanmaken, fase *Follow Up* (of *Hot Leads*) |
| **Book appointment** | intake inplannen in de agenda van een verkoper, naar **Intake → Intake booked**, bevestiging en herinneringen |
| **Assign to someone** | eigenaar wijzigen, taak naar de nieuwe eigenaar |
| **Lost** | reden kiezen, uit de actieve pipeline, telt mee in "Redenen voor niet doorgaan" |

### Intake en infotrip
- *Intake booked*: herinneringen 24 uur en 2 uur vooraf. Na het gesprek volgt de uitkomst: infotrip boeken, follow-up of lost. Bij een no-show volgt een opvolgreeks.
- *Infotrip*: *Trip booked* → *Follow up* → **Sold** (met verkoopwaarde).

### Automatische WhatsApp-opvolging (uit de templatelijst)
Talen NL, FR en EN, vaak in meerdere varianten (v1 tot v7) voor A/B-tests.
- eerste bericht: `first_message_01/02`, `new_first_msg`, `new_initial_ai`, `initial_followup`
- geen antwoord: na 24 uur, 72 uur, 3 dagen (`smart_followup_3_days_*`), 10 dagen, 2 weken
- gemiste oproep: `one_missed_call_attempt`
- afspraak: bevestiging (`appointment_booked_by_employee_confirmation`, e-mailbevestiging), 24 uur en 2 uur vooraf
- no-show: na 7 dagen
- afspraak geannuleerd: na 2 en na 21 dagen
- "ik denk erover na" / "ik kom erop terug": na 21 dagen
- later opnieuw contact op een afgesproken moment, ook na een vakantie
- buiten het WhatsApp-venster van 24 uur mag alleen een goedgekeurde template

### Rapportage (Leaderboard)
- totaal leads, oproepen, beantwoorde oproepen, **snelheid naar een nieuwe lead**
- afspraken (waarvan door AI), intakes doorgegaan, infotrips (geboekt en doorgegaan), verkopen en omzet, AI-kosten
- funnel met conversie en **grootste uitvalfase**
- leads, oproepen en omzet per verkoop, intake en infotrip
- taakgezondheid: op tijd, te laat, achterstallig, gemist
- afspraken per lid en per bron, redenen van verlies
- werkschema van het team (Gantt), bel-heatmap per tijdslot (opnamepercentage, belaantal, afspraken)

### API (n8n-webhooks)
`get-all-leads`, `find-contact`, `add-contact` (upsert), `update-contact`, `add-callback`, `teams`, `get-all-users`, `create-user`, `update-user`. Er is geen delete-endpoint.

## 4. Nog onbekend (niet aangeklikt, omdat het op echte leads zou opslaan)
- de vervolgstappen na "Lost" (lijst met redenen?) en na "Not answered" (na hoeveel pogingen wordt het Follow Up?)
- de velden van het tabblad "Sales" en de exacte regels van de autodialer
- de inhoud van "Leads Formulier Beheren" en de toewijzingsregels per team en bron
- de prompt en de regels van de AI-agent in n8n
