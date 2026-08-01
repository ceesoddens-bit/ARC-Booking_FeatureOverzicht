# ARC Booking — Releasechecklist

Deze checklist bevat de controles die vroeger als losse features in de roadmap stonden. Een productonderdeel mag pas van **Gebouwd, nog verifiëren** naar **Klaar** wanneer de relevante controles aantoonbaar slagen.

Noteer bij een mislukte controle een afzonderlijke bug met stappen om het probleem te reproduceren. Zet mislukte tests niet terug als nieuwe feature in de roadmap.

## 1. Authenticatie en toegang

- [ ] Een nieuwe eigenaar kan registreren, ontvangt de bevestigingsmail en bereikt het juiste dashboard.
- [ ] Registreren met een bestaand e-mailadres geeft een veilige en duidelijke melding.
- [ ] Inloggen met correcte gegevens werkt en opent het bedoelde scherm.
- [ ] Een verkeerd wachtwoord geeft geen informatie prijs over welk onderdeel fout was.
- [ ] De wachtwoord-resetflow werkt; gebruikte en verlopen links worden geweigerd.
- [ ] Uitloggen beëindigt de sessie en beschermde pagina’s blijven daarna afgeschermd.
- [ ] Een directe URL zonder geldige sessie stuurt naar de login en kan daarna veilig terugkeren.
- [ ] Gebruikers kunnen nooit gegevens van een ander restaurant lezen of wijzigen.

## 2. Restaurantprofiel en instellingen

- [ ] Een restaurantprofiel kan volledig worden aangemaakt en blijft na herladen behouden.
- [ ] Verplichte velden geven gerichte validatiemeldingen en ongeldige gegevens worden niet opgeslagen.
- [ ] Openingstijden worden correct toegepast op de boekingsmogelijkheden.
- [ ] Gesloten dagen en bijzondere sluitingsperiodes blokkeren reserveringen.
- [ ] Capaciteitsinstellingen worden bij iedere boekingsroute toegepast.
- [ ] Gewijzigde contactgegevens blijven behouden en verschijnen waar nodig.

## 3. Reserveringen

- [ ] Een medewerker kan een reservering aanmaken en direct terugvinden in het overzicht.
- [ ] Een gast kan via de widget reserveren en ontvangt dezelfde bevestigde gegevens als in het dashboard.
- [ ] Een vol tijdslot kan niet opnieuw worden geboekt.
- [ ] Twee gelijktijdige aanvragen kunnen nooit samen de beschikbare capaciteit overschrijden.
- [ ] Datum en tijd wijzigen geeft het oude slot vrij en reserveert het nieuwe slot atomair.
- [ ] Annuleren door het restaurant werkt en geeft capaciteit vrij.
- [ ] Annuleren via de gastlink werkt eenmalig en geeft capaciteit vrij.
- [ ] Een directe API-aanroep kan openingstijden en capaciteitsregels niet omzeilen.
- [ ] Speciale wensen worden veilig opgeslagen en duidelijk getoond.
- [ ] Een grote groep wordt alleen geaccepteerd wanneer passende capaciteit beschikbaar is.
- [ ] Zoeken en filteren op datum, naam en status geeft correcte resultaten.
- [ ] Een no-show wordt op het gastprofiel en in rapportages geregistreerd; beschikbaarheid wordt niet met terugwerkende kracht aangepast.

## 4. Beschikbaarheid en agenda

- [ ] De widget toont uitsluitend werkelijk boekbare tijdsloten.
- [ ] Een boeking of annulering werkt de beschikbaarheid bij zonder dat dubbele capaciteit kan ontstaan.
- [ ] Eventuele buffers worden aan beide kanten van een reservering correct toegepast.
- [ ] De maximale boekingstermijn wordt in de interface en de serverlogica afgedwongen.
- [ ] Agenda, tijdlijn en plattegrond gebruiken dezelfde statussen en kleurbetekenissen.

## 5. E-mail

- [ ] De gast ontvangt tijdig een bevestiging met correcte datum, tijd, naam en veilige actielink.
- [ ] Het restaurant ontvangt een bruikbare notificatie zonder onnodige persoonsgegevens.
- [ ] De 24-uursherinnering wordt eenmaal en op het juiste moment verstuurd.
- [ ] Annuleringsmails bevatten de definitieve geannuleerde gegevens.
- [ ] Wijzigingsmails maken oud en nieuw duidelijk van elkaar onderscheidbaar.
- [ ] Ongeldige e-mailadressen worden vóór verzending afgewezen zonder gedeeltelijke reservering.
- [ ] SPF, DKIM en DMARC slagen voor het verzenddomein; bounces en klachten zijn inzichtelijk.
- [ ] Gastlinks zijn eenmalig, verlopen automatisch en geven na gebruik een duidelijke statusmelding.

## 6. Abonnementen en betalingen

- [ ] Een proefperiode activeert de bedoelde functies en toont een correcte einddatum.
- [ ] Een geslaagde betaling activeert precies één abonnement.
- [ ] Stripe-webhooks worden alleen verwerkt na geldige handtekeningcontrole.
- [ ] Dubbele of opnieuw verstuurde webhooks veroorzaken geen dubbele mutaties.
- [ ] Een mislukte betaling activeert waarschuwingen en een afgesproken overgangsperiode.
- [ ] Opzeggen beëindigt het abonnement op de afgesproken datum en wordt bevestigd.
- [ ] Een geweigerde kaart laat geen half actief abonnement achter.
- [ ] Facturen zijn correct terug te vinden en veilig te downloaden.
- [ ] Een verlopen abonnement vernietigt of verbergt geen bestaande restaurantgegevens.
- [ ] De publieke boekingswidget wordt niet onverwacht uitgeschakeld zonder waarschuwing en vastgelegde bedrijfsregel.

## 7. Boekingswidget

- [ ] De widget werkt op ondersteunde versies van Chrome, Safari en Firefox.
- [ ] De widget blijft bruikbaar op iOS en Android, inclusief geopend toetsenbord.
- [ ] Branding, logo en contrast voldoen aan de ingestelde huisstijl en toegankelijkheidseisen.
- [ ] Geen beschikbaarheid levert een behulpzame melding en alternatieve datumkeuze op.
- [ ] Een verlopen of beperkt abonnement geeft gecontroleerd gedrag zonder crash.
- [ ] De widget is via de gepubliceerde insluitmethode op een externe website te gebruiken.
- [ ] Meet een vaste prestatiedrempel op een afgesproken mobiel testprofiel; leg apparaat, netwerkprofiel en meetwaarde vast.

## 8. Gastenbeheer

- [ ] Een eerste reservering maakt precies één gastprofiel aan.
- [ ] Een terugkerende gast wordt betrouwbaar herkend zonder verkeerde profielen samen te voegen.
- [ ] Medewerkers kunnen een notitie toevoegen en terugvinden bij een volgende reservering.
- [ ] De reserveringshistorie is volledig, chronologisch en correct aan de gast gekoppeld.
- [ ] Zoeken en filteren op gasten blijft correct bij grotere aantallen.

## 9. Beveiliging

- [ ] Database- en API-regels blokkeren lezen van gegevens van een ander restaurant.
- [ ] Database- en API-regels blokkeren schrijven naar gegevens van een ander restaurant.
- [ ] Webhooks zonder geldige handtekening worden geweigerd en niet verwerkt.
- [ ] Rate limiting gebruikt een vastgelegde limiet en geeft een bruikbare reactie zonder legitieme gasten langdurig te blokkeren.
- [ ] HTML en scriptinhoud in invoervelden wordt niet uitgevoerd.
- [ ] Gastacties gebruiken een willekeurig token met minimaal 128 bits entropie, een vervaldatum en eenmalig gebruik; sla tokens waar mogelijk gehasht op.
- [ ] Alle productiepagina’s en API’s dwingen HTTPS af.
- [ ] Een wachtwoordwijziging kan bestaande sessies volgens het beveiligingsbeleid ongeldig maken.

## 10. Prestaties en foutafhandeling

- [ ] Leg voor dashboard en widget concrete prestatiedoelen vast en meet minimaal de p75-waarde.
- [ ] Het dashboard blijft bruikbaar met minstens 500 reserveringen en gebruikt paginering of virtualisatie.
- [ ] Een tijdelijke databasefout geeft een duidelijke melding en herstel zonder gegevensverlies.
- [ ] Een tijdelijke betaalproviderfout laat geen inconsistente abonnementsstatus achter.
- [ ] Vernieuwen of sluiten tijdens een boeking maakt geen gedeeltelijke reservering aan.
- [ ] Herhaalde aanvragen zijn idempotent waar dubbele verwerking financiële of capaciteitsproblemen kan geven.

## 11. Onboarding

- [ ] Een volledig nieuwe klant kan zonder interne handmatige databasewijzigingen een bedrijf en locatie instellen.
- [ ] De klant kan openingstijden, capaciteit en de widget controleren voordat deze live gaat.
- [ ] Het eindscherm toont concrete vervolgstappen en een werkende installatiegids.
- [ ] Meet de tijd tot de eerste succesvolle testreservering als productresultaat; behandel “binnen één uur” niet als binaire feature.

## Vrijgavebesluit

- [ ] Alle controles met prioriteit **Voor lancering** zijn geslaagd.
- [ ] Open bugs hebben een eigenaar, ernst en besluit voor oplossen of accepteren.
- [ ] Er zijn geen bekende tenant-isolatie-, gegevensverlies-, betalings- of capaciteitsproblemen.
- [ ] De productieconfiguratie voor domein, e-mail, webhooks en monitoring is gecontroleerd.
