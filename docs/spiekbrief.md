# Spiekbrief — FileMaker fundamenten (P1 MiniCRM)

Aantekeningen en regels om terug te lezen vóór een sollicitatie of een nieuw project.

---

## 1. Woordenlijst (EN / NL)

| English | Nederlands | Betekenis in één zin |
|---|---|---|
| Table | Tabel | Een lade met kaarten; één onderwerp per tabel |
| Record | Record | Eén kaart in de lade |
| Field | Veld | Eén vakje op de kaart |
| Layout | Layout | Een scherm dat de kaarten *toont* |
| Table occurrence (TO) | Tabelvoorkomen | Een venster op een tabel, met eigen context |
| Primary key | Primaire sleutel | Het paspoortnummer van de kaart (`_pk…`) |
| Foreign key | Vreemde sleutel | Verwijzing naar het nummer van een andere kaart (`_fk…`) |
| Relationship | Relatie | De regel: "deze twee kolommen moeten gelijk zijn" |
| Portal | Portaal | Een lijst met gerelateerde kaarten op een layout |
| Context | Context | Op welk tabelvoorkomen je staat |
| Value list | Waardenlijst | Een vaste keuzelijst |
| Calculation | Berekening | Een waarde die berekend wordt, niet getypt |
| Script | Script | Een opgenomen reeks stappen |
| Auto-enter | Automatisch invullen | Een veld dat zichzelf vult |
| Validation | Validatie | Een regel die foute invoer blokkeert |
| Found set | Gevonden reeks | De records die een zoekopdracht opleverde |
| Find mode | Zoekmodus | Waar je zoekcriteria typt |

---

## 2. Sleutels — de vijf wetten

1. Elke tabel krijgt precies één `_pk…`: type **Number**, **auto-enter serial**, **Prohibit modification** aan.
2. Elke `_fk…` heeft **hetzelfde gegevenstype** als de `_pk…` waar hij naar wijst.
3. De foreign key staat **alleen aan de "veel"-kant**.
4. Gebruik nooit een naam, e-mailadres of datum als sleutel.
5. Externe id's (API, Salesforce) → **Text/UUID**, nooit serial.

---

## 3. De relatie-besliskaart

```
A = ...        B = ...
1) Eén A heeft veel B?    ja / nee
2) Eén B heeft veel A?    ja / nee

ja/nee  →  _fkA op B          nee/ja  →  _fkB op A
ja/ja   →  koppeltabel        nee/nee →  geen relatie

Eén FK = één plek.  Koppeltabel = veel plekken.
Lees de grafiek hardop als zinnen. Klinkt het krom in het Nederlands? Dan is het model fout.
```

**Voorbeeld (P1):** "Eén bedrijf heeft veel klanten" ✅ · "Eén klant heeft veel bedrijven" ❌ → `_fkBedrijf` op `Klant`.

---

## 4. Tabel, veld of waardenlijst?

| Vraag | Antwoord | Bouw |
|---|---|---|
| 2 of meer eigen kenmerken? | ja | **tabel** |
| Komt het vaak voor per record? | ja | **tabel** |
| Vaste keuzes voor elk record hetzelfde? | ja | **waardenlijst** |
| Te berekenen uit andere gegevens? | ja | **berekening** |
| Eenmalig feit over één ding? | ja | **veld** |

---

## 5. Veldopties

| Optie | Pad | Waarvoor |
|---|---|---|
| Serial number | Options ▸ Auto-Enter | `_pk…` |
| Creation Timestamp | Options ▸ Auto-Enter | `_tsAangemaakt` |
| Modification Timestamp | Options ▸ Auto-Enter | `_tsGewijzigd` |
| Prohibit modification of value during data entry | Options ▸ Auto-Enter | PK's + timestamps |
| Require: Not empty | Options ▸ Validation | `_fk…` |
| Index | Options ▸ Storage | matchvelden (prestaties) |

---

## 6. Relatievormen

| Vorm | Betekenis | Voorbeeld |
|---|---|---|
| 1:N | ouder → veel kinderen | Bedrijf → Klant |
| M:N | beide richtingen veel | Order ↔ Product via Orderregel |
| 1:1 | één ↔ één | Klant ↔ Klantprofiel (beveiliging) |
| Self-join | tabel → zichzelf | Medewerker → Leidinggevende |

---

## 7. Relatie checks

- **Portaal = "veel"-kant.** Het filterveld is het veld in de verbinding aan de portaalzijde (`_fk…`).
- **Portaal gebruikt een tabelvoorkomen dat direct aan de layout-TO hangt**, anders krijg je "alle collega's" in plaats van "deze klant".
- **Leeg `_fk` = wees.** Verschijnt in geen enkel ouderportaal, maar bestaat nog wel in de tabel.
- **Een portaal toont een samenvatting** (onderwerp, datum, status). Volledige notities staan op de detail-layout.

---

## 8. Waardenlijsten — de truc met twee kolommen

1. `File ▸ Manage ▸ Value Lists ▸ New`
2. **Use values from field** → het `_pk…`-veld van de doeltabel
3. **Also display values from second field** → het naamveld
4. **Show values only from second field** aan

De gebruiker ziet de **naam**, FileMaker slaat het **nummer** op.

| Soort lijst | Wanneer |
|---|---|
| Custom values | Vaste keuzes: status, type |
| Use values from field | Lijst uit een tabel (bedrijven, klanten, producten) |
| Conditional (include only related…) | Alleen keuzes die bij dit record horen |

**Test:** "Is de lijst voor elk record hetzelfde?" Ja → waardenlijst. Nee → tabel.

---

## 9. Layouts

| Type | Toont | Gebruik |
|---|---|---|
| Form | één record | gegevens invoeren/wijzigen |
| List | veel records | scannen, zoeken |
| Table | veel records, spreadsheetsgewijs | snel datawerk |
| Report | gegroepeerd + afdrukbaar | totalen, PDF |

**Onderdelen:** Header (één keer, boven) · Body (per record) · Footer (één keer, onder) · Sub-summary (per groep, vereist sortering) · Grand summary.

**Nuttige opties**

| Optie | Pad | Waarvoor |
|---|---|---|
| Conditional Formatting | Format ▸ Conditional Formatting | Kleur op basis van voorwaarde (bijv. status) |
| Hide object when | Inspector ▸ Data | Object verbergen (bijv. leeg portaal) |
| Portal rijhoogte | Inspector ▸ Data / Portal ▸ Number of rows | Minder lege rijen |
| Allow creation via relationship | dubbelklik op de relatieverbinding | Kindrecord toevoegen in portaal; FK wordt automatisch gevuld |

**Naamgeving:** `Tabel_Doel` → `Klant_Detail`, `Klant_Lijst`, `Bedrijf_Detail`.

---

## 10. Tien fouten die je nooit meer maakt

1. Naam of e-mail als relationsleutel
2. FK aan de verkeerde kant (de "één"-kant)
3. PK en FK met verschillend gegevenstype
4. Lege FK's (wezen)
5. Komma-gescheiden lijsten in één veld in plaats van een koppeltabel
6. Opslaan wat je kunt berekenen
7. Basis-TO's hergebruiken in plaats van doelgerichte TO's
8. `_pk…` / `_ts…` tonen op layouts
9. Body-onderdelen van 200 px hoog in lijstweergaven
10. Twee naamgevingssystemen in één bestand

---

## 11. Paden die je gebruikt

`Ctrl+Shift+D` Manage Database · File ▸ Manage ▸ Value Lists · File ▸ Manage ▸ Layouts · Layout ▸ New Layout/Report · Insert ▸ Field / Portal / Button · Format ▸ Conditional Formatting · Records ▸ Sort / New Record · View ▸ Find Mode · Scripts ▸ Script Workspace · Tools ▸ Database Design Report

---

## 12. Scripts — de patronen die je al kent

| Patroon | Stap |
|---|---|
| Navigatie met parameter | `Go to Layout [ Get ( ScriptParameter ) ]` |
| Knop → script met parameter | Button Setup ▸ Optional script parameter: `"Klant_Lijst"` |
| Eén script, veel knoppen | Eén `Navigatie`-script voor alle knoppen |

---

## 13. Interviews — zinnen om uit je hoofd te kennen

1. *"Een relatie koppelt twee tabellen via een sleutel: de primary key van de ene en de foreign key van de andere."*
2. *"De foreign key staat altijd aan de kant van de 'veel'."*
3. *"Bij veel-op-veel maak ik een koppeltabel met twee foreign keys, plus de velden die bij de combinatie horen, zoals aantal en prijs."*
4. *"Ik sla elk gegeven maar één keer op."*
5. *"Een portaal toont de records aan de 'veel'-kant, vanuit de context van de 'één'-kant."*
6. *"Een tabelvoorkomen is een extra venster op dezelfde tabel, met een eigen context."*

*"Hoe bepaal je de relaties?"*

> *"Ik haal eerst de zelfstandige naamwoorden uit het proces. Daarna test ik elk paar met twee zinnen: 'één A heeft veel B' en 'één B heeft veel A'. Is maar één van de twee waar, dan is het één-op-veel en zet ik de foreign key aan de veel-kant. Zijn beide waar, dan maak ik een koppeltabel. Daarna lees ik het hele model hardop terug als zinnen — wat krom klinkt, is fout."*

---

## 14. Zelftest (antwoorden onderaan)

1. Waarom staat `_fkBedrijf` in `Klant` en niet in `Bedrijf`?
2. Wat is het verschil tussen de tabel `Klant` en het tabelvoorkomen `Klant_Bedrijf`?
3. Een portaal op `Bedrijf_Detail` toont contactpersonen. Op welk veld filtert het portaal?
4. Eén contact kan drie telefoonnummers hebben. Tabel, veld of waardenlijst?
5. Eén order heeft veel producten; één product staat op veel orders. Wat bouw je?
6. Waar staat `aantal` (3 stuks) in dat model — en waarom?
7. Een nieuwe klant heeft een lege `_fkBedrijf`. Waar is hij zichtbaar?
8. Wat doet "Prohibit modification of value during data entry" op `_pkKlant`?
9. Waarom heeft een layout een Header- én een Body-onderdeel?
10. Wat is het verschil tussen een portaal en een lijst-layout?

**Antwoorden**

1. De FK staat aan de "veel"-kant; één klant hoort bij één bedrijf.
2. Zelfde tabel, ander venster met een eigen context/relatie.
3. Op `_fkBedrijf` (het veld in de relatie aan de portaalzijde).
4. Tabel (`Telefoon` met `_fkKlant`).
5. Een koppeltabel `Orderregel` met `_fkOrder` en `_fkProduct`.
6. In `Orderregel`: het is een eigenschap van déze combinatie van order en product.
7. In geen enkel bedrijfsportaal (wees), maar wel in de `Klant`-tabel/`Klant_Detail`.
8. Het voorkomt dat gebruikers of scripts het sleutelveld kunnen aanpassen.
9. Header toont kolomkoppen/één keer; Body herhaalt per record.
10. Portaal = gerelateerde records binnen één record; lijst-layout = veel records van dezelfde tabel.
