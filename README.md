# Maaltafels oefenen

Een rustige oefenwebsite voor de maaltafels van 1 tot 10. Het kind kiest de tafels en de tijd, antwoordt op sommen en ziet na afloop wat al lukt en wat nog niet.

Proberen? Klik op de link.
[Open Maaltafels](https://binnej.github.io/maaltafels/maaltafels.html)

## Voor ouders en leerkrachten

### Sterke punten

- **Oefenen op maat.** Sommen die bewaard werden als moeilijk, komen vaker terug. Gekende sommen worden nog af en toe herhaald.
- **Aanmoedigend.** Een juist antwoord geeft een vrolijk toontje. Bij een fout klinkt er niets en verschijnt de oplossing.
- **Duidelijk overzicht.** Na elke ronde zie je het aantal juiste antwoorden, de gemiddelde antwoordtijd, de top 3 van moeilijke sommen en een gekleurde maaltafeltabel.
- **Vooruitgang over meerdere rondes.** Een tweede tabel toont per som het percentage juiste antwoorden uit alle bewaarde rondes: groen (90% of meer), geel (80–89%), oranje (70–79%) of rood (minder dan 70%).
- **Enkel moeilijke maaltafels.** Een aparte knop naast **Start!** vraagt alleen de sommen met minder dan 90% juist. Die kan pas na 30 bewaarde antwoorden en met minstens 3 verschillende moeilijke sommen.
- **Meerdere kinderen.** Elk kind heeft een eigen profiel met instellingen en resultaten. Wisselen gaat met één tik op de naam. Voeg kinderen toe met **+ Kind** en tik nog eens op een naam om die te wijzigen. De knop **Resultaten** toont de percentages van het gekozen kind.
- **Instelbaar.** Kies de tafels, de oefentijd, hoe vaak een som juist moet zijn en na hoeveel seconden een dingdong klinkt. De factoren kunnen ook omgedraaid worden (5 × 4 en 4 × 5).
- **Weinig afleiding.** Geen reclame, geen accounts, geen punten of spelletjes ernaast.
- **Overal bruikbaar.** De indeling past zich aan voor computer, tablet en smartphone. Typen kan met het toetsenbord of met de knoppen op het scherm.

### Privacy

- Het programma vraagt **geen account**. Per profiel kan je een voornaam of bijnaam ingeven. Die blijft op het toestel en staat ook in het exportbestand.
- Oefenresultaten en instellingen worden **niet naar de cloud gestuurd**. Ze staan lokaal in de browser van het toestel.
- Een exportbestand blijft bij jou, tenzij je het zelf deelt.
- **Wis geheugen** (bij **Instellingen**) verwijdert de resultaten van het gekozen kind. De instellingen blijven bewaard. Je kan daar ook een kindprofiel verwijderen.
- Eén kanttekening: als er internet is, haalt de pagina haar lettertype op bij Google Fonts. Google ontvangt daarbij technische gegevens zoals het IP-adres, maar geen oefenresultaten. Gebruik je de onlineversie, dan wordt de pagina zelf via claude.ai geladen.

### Exporteren en importeren

De resultaten staan alleen in de browser waarin geoefend werd. Met exporteren en importeren neem je ze mee, bijvoorbeeld van school naar huis. Het is ook handig als reservekopie, of om per kind een eigen bestand bij te houden.

**Exporteren**

1. Resultaten worden standaard automatisch bewaard. Heb je dat uitgevinkt, klik dan na een ronde op **Bewaar resultaten**.
2. Open op het startscherm **Instellingen**.
3. Klik op **Exporteer gegevens**. Je krijgt het bestand `maaltafels-naam.json` van het gekozen kind (of `maaltafels.json` als er nog geen naam is ingegeven).

**Importeren**

1. Zet het bestand op het andere toestel.
2. Open het programma, ga naar **Instellingen** en klik op **Importeer gegevens**.
3. Kies het bestand. De gegevens van het kind met dezelfde naam worden **vervangen**. Een nieuwe naam geeft een nieuw profiel. Een bestand zonder naam vervangt de gegevens van het gekozen kind.

Delen meerdere kinderen een toestel, kies dan vóór het oefenen de juiste naam.

---

## Technisch

### Snel starten

Download `maaltafels.html` en open het in een moderne browser. Installeren of bouwen is niet nodig.

### Stack

- Eén HTML-bestand met CSS en JavaScript, zonder frameworks
- Web Audio API voor de geluiden
- `localStorage` (sleutel `maaltafels-gezin`) voor de opslag
- Lettertype Lexend via Google Fonts, met een systeemlettertype als reserve

### Selectie van de sommen

| Soort som | Gewicht | Nodig (na elkaar juist) |
|---|---|---|
| Nieuw | 2 | N |
| Moeilijk (niveau 1–3) | 3 + niveau | N + 1 |
| Gekend (niveau 0) | 1 | 1 |

N is de ingestelde waarde. Een fout zet de teller van die som op nul en verhoogt het gewicht met 2. Bij het bewaren (standaard automatisch) stijgt het niveau van een som met fouten met 1 (maximaal 3). Het niveau van een foutloze som daalt met 1 (minimaal 0). Dezelfde som komt nooit twee keer na elkaar, ook niet omgedraaid.

In **Enkel moeilijke maaltafels** is het gewicht 1 + (100 − percentage) / 20 en moet elke som N keer na elkaar juist zijn.

### Gegevensformaat

Zo ziet een exportbestand eruit:

```json
{
  "naam": "An",
  "versie": 1,
  "tafels": [2, 5],
  "minuten": 5,
  "doel": 2,
  "traag": 20,
  "wissel": false,
  "auto": true,
  "sommen": {
    "7x5": { "niveau": 2, "g": 7, "f": 3 }
  }
}
```

In `"7x5"` is het tweede getal de gekozen tafel. `g` en `f` tellen de juiste en foute antwoorden uit alle bewaarde rondes.

### Bekende beperkingen

- Wie de browsergegevens wist, verliest de resultaten. Exporteer daarom af en toe.
- In een privévenster worden gegevens niet blijvend bewaard.
- Bij een lokaal geopend bestand kan de opslag per browser verschillen. Verplaats je het bestand, exporteer dan eerst.

### Versie en makers

Versie 1.1, door Binnej en Claude.
