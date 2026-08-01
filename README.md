# ARC Booking — Productroadmap

Dit project publiceert een eenvoudige, actuele roadmap voor ARC Booking. De roadmap bevat alleen productonderdelen, bekende bugs en echte ontwikkeltaken. Gedetailleerde acceptatie-, beveiligings- en prestatietests staan apart in [TESTPLAN.md](TESTPLAN.md).

## Statussen

- **Klaar**: gebouwd en volgens de oude projectadministratie gereed.
- **Gebouwd, nog verifiëren**: waarschijnlijk geïmplementeerd, maar nog niet vrijgegeven op basis van de releasechecklist.
- **Bekende bug**: bestaand gedrag dat hersteld moet worden.
- **In ontwikkeling**: actief bouwwerk.
- **Nog te bouwen**: echte toekomstige productontwikkeling.

De oude statussen `Moet getest` en `Test fail` zijn verwijderd uit de roadmap. Ook de ongebruikte ureninschattingen zijn verwijderd. Prioriteiten zijn vereenvoudigd naar **Voor lancering**, **Hierna** en **Later**.

## Gebruik

Start de pagina lokaal met:

```bash
npm install
npm run dev
```

Het dashboard opent vervolgens op [http://localhost:8080](http://localhost:8080).

De gepubliceerde lijst in `index.html` is de bron. Wijzigingen die iemand rechtstreeks in het dashboard maakt, worden alleen in diens eigen browser opgeslagen. Daardoor werkt de publieke pagina zonder een onbeveiligde of defecte databasekoppeling.

## Inhoud bijwerken

Pas voor blijvende wijzigingen de `SEED_DATA` in `index.html` aan en publiceer die wijziging via GitHub. Gebruik `TESTPLAN.md` voor concrete controles en houd de roadmap beperkt tot productbeslissingen en ontwikkelwerk.
