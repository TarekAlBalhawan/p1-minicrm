# P1 – MiniCRM (Claris FileMaker)

Een eenvoudige maatwerkapplicatie in Claris FileMaker voor het beheren van **bedrijven, contactpersonen en activiteiten**. Gebouwd als oefenproject tijdens mijn leerproces richting FileMaker-ontwikkelaar.

![Bedrijf_Detail](docs/screenshots/bedrijf-detail.png)

## Wat kan de app?

- **Bedrijven** vastleggen: naam, plaats, branche
- **Contactpersonen** per bedrijf: voornaam, achternaam, e-mail, telefoon, functie
- **Activiteiten** per contactpersoon: onderwerp, datum, type, status, notities
- **Portalen** op het bedrijfsscherm:
  - contactpersonen van dit bedrijf
  - alle activiteiten van die contactpersonen (twee stappen via de relatiegrafiek)
- **Status visueel**: groen = afgerond, oranje = open (conditionele opmaak)
- **Navigatie met knoppen** via één script (`Navigatie`) met een scriptparameter
- **Waardenlijsten** voor type, status, bedrijven en klanten

## Screenshots

| Bedrijf_Detail | Klant_Lijst |
|---|---|
| ![Bedrijf_Detail](docs/screenshots/bedrijf-detail.png) | ![Klant_Lijst](docs/screenshots/klant-lijst.png) |

## Gegevensmodel

| Tabel | Velden |
|---|---|
| **Bedrijf** | `_pkBedrijf`, `naam`, `plaats`, `branche`, `_tsAangemaakt`, `_tsGewijzigd` |
| **Klant** | `_pkKlant`, `_fkBedrijf`, `voornaam`, `achternaam`, `email`, `telefoon`, `functie`, `_tsAangemaakt`, `_tsGewijzigd` |
| **Activiteit** | `_pkActiviteit`, `_fkKlant`, `onderwerp`, `datum`, `type`, `status`, `notities`, `_tsAangemaakt`, `_tsGewijzigd` |

**Relaties**

- Bedrijf **1 → N** Klant &nbsp;·&nbsp; `Bedrijf::_pkBedrijf = Klant::_fkBedrijf`
- Klant **1 → N** Activiteit &nbsp;·&nbsp; `Klant::_pkKlant = Activiteit::_fkKlant`

**Tabelvoorkomens**

- `Klant_Bedrijf` en `Activiteit_Bedrijf` vormen de keten `Bedrijf → Klant_Bedrijf → Activiteit_Bedrijf` voor de portalen op `Bedrijf_Detail`.
- Elke tabel occurrence is een venster op dezelfde tabel met een eigen context.

## Layouts

| Layout | Doel |
|---|---|
| `Bedrijf_Detail` | Formulier voor één bedrijf, met portalen voor contactpersonen en activiteiten |
| `Klant_Lijst` | Lijstweergave van alle contactpersonen (gesorteerd op achternaam) |
| `Klant_Detail` | Formulier voor één contactpersoon |
| `Activiteit_Detail` | Formulier voor één activiteit |

## Projectstructuur

```
p1-minicrm/
├─ README.md
├─ app/
│  └─ P1_MiniCRM.fmp12          ← het FileMaker-bestand
└─ docs/
   ├─ ddr/                      ← Database Design Report (XML)
   │  ├─ P1_MiniCRM.xml
   │  └─ P1_MiniCRM_fmp12.xml
   ├─ screenshots/
   │  ├─ bedrijf-detail.png
   │  └─ klant-lijst.png
   └─ spiekbrief.md             ← mijn aantekeningen en regels
```

## Hoe open ik het?

1. Installeer **Claris FileMaker Pro** (versie 20 of nieuwer).
2. Open `app/P1_MiniCRM.fmp12`.
3. Navigeer met de knoppen **Klanten** en **Bedrijven**.

## Wat ik heb geleerd

- **Relaties en context**: een foreign key staat aan de "veel"-kant; een tabel occurrence is een extra venster op dezelfde tabel met een eigen context.
- **Portalen**: records aan de "veel"-kant tonen vanuit de context van de "één"-kant, ook over twee stappen.
- **Conditionele opmaak** en **objecten verbergen** om een scherm leesbaar en "af" te laten voelen.
- **Scripts met een parameter**: één navigatiescript voor alle knoppen (`Go to Layout [ Get ( ScriptParameter ) ]`).

## Volgende stappen

- **P2 – Werkorder**: orders, orderregels en producten (veel-op-veel met een koppeltabel), berekeningen en rapportage.
