# Planningsmodule Elektromic: analyse en aanpak

Stand: 29 december 2026. Proefversie: https://claude.ai/artifact/GkTXXFV5ViBrcSDTYZE1m2

## Wat Outlook en de bonnen tonen

**Agenda's (89 opdrachten, 30 november tot 15 december 2026, tien techniekers)**
- 81 van de 89 blokken duren exact 60, 90 of 120 minuten. De agenda toont dus een plangewoonte, geen werktijd. Rijtijd zit in het blok.
- Minstens 9 bezoeken stonden vroeger gepland dan het venster dat aan de klant beloofd was.
- Vijf opdrachten waren met twee personen: een gasfornuis, wasmachine met inbouwkoelkast op een verdiep, en wasmachines of een was-droogzuil met trap of stapelen. Tweede personen waren Bart, "Matto" en een stagiair.
- Vaste vensters in gebruik: 8u30-10u, 10-13u, 11-14u, 12-15u, 13-16u, 14-17u.
- Adressen staan vaak zonder gemeente in de agenda.

**Servicerapporten (9 bonnen, 10 metingen)**
- DBFact bewaart per technieker START en EINDE met tijdstip. Dat is de echte werktijd.

| Werk | Gemeten | Agenda (middelste waarde) |
|---|---|---|
| Wasmachine plaatsen | 49 en 52 min | 90 min |
| Amerikaanse koelkast plaatsen | 47 min | geen vergelijking |
| Herstelling wasmachine of droogkast | 28, 29, 50 en 56 min | 90 min |
| Ophalen, terugbrengen of drempellevering | 16, 41 en 46 min | 90 min |

- Dit is een kleine steekproef. In de mailbox installatiewit@ zitten 1.131 mails, vooral zulke bonnen. De module kan ze inlezen (tab Cijfers).
- Sommige techniekers loggen in met een gedeelde login (HOVETEMP). De module gebruikt dan de naam onder "Technieker/uitvoerder".
- Agenda en bon verschillen soms: een bezoek in de agenda van Pieter werd door André uitgevoerd.

## Wat de ABAX-ritten tonen

Bron: ABAX Central, 820 zakelijke ritten van 7 wagens, 30 november tot 15 december 2026. De cijfers hieronder gaan over ritten die van maandag tot zaterdag tussen 7u en 18u vertrokken. Alleen totalen, geen gegevens per persoon.

- Rit van minstens 1 km (596 ritten): middelste waarde 17 min, gemiddeld 22 min; de helft duurt tussen 9 en 29 min. De module rekent met 25 min rijtijd per agendablok.
- Stilstand van 10 tot 240 min buiten de winkels (318 stops): middelste waarde 38,5 min; de helft tussen 22 en 57 min. Dit is geen zuivere werktijd: pauzes en andere stops zitten erin.
- Schatting van de module tegenover 38 trajecten die minstens 3 keer gereden zijn (251 ritten): gemiddeld 3,3 min afwijking, 31 trajecten binnen 5 min. Trajecten van 25 km of meer schat de module gemiddeld 7,6 min te kort (slechts 5 trajecten, 24 ritten).
- Postcodes 9170 en 9190 (Sint-Gillis-Waas, Stekene) ontbraken in de module en zijn toegevoegd, samen met 17 andere. Over september tot half december duurt Stekene naar of van winkel Hove meestal ongeveer 55 min (24 ritten); de 70 min van eerder kwam van 4 ritten.
- André en Pieter Heymans delen in ABAX één wagen; de Crafter staat op naam van de wagen. Die ritten zijn niet aan één persoon te koppelen. Kurt Heyns, Marc Delvaux en Mattias T'Seyen komen niet voor als bestuurder; Andres Krekels wel in de langere periode vanaf september.
- Nog niet gedaan: ritten per opdracht naast de agenda leggen.

## Rijtijden in de module

Bron: 5.000 ABAX-ritten van 1 september tot 14 december 2026. De vergelijking hierboven met 38 trajecten gaat over de oude schatting.

- Basis: gemeten tijd buiten de spits voor 140 trajecten tussen gemeenten en winkels. Voor de rest een formule die op die metingen is afgesteld.
- Files op weekdagen, voor ritten van minstens 14 min: tot +20% tussen 7u45 en 8u15 (richting Antwerpen en Hove +22%, daar loopt het uit tot 10u), +6 tot +13% tussen 15u30 en 17u15, en tot +20% weg van Antwerpen rond 16u45. Zaterdag: geen toeslag.
- Reserve van 10% bovenop, aanpasbaar onder Instellingen.
- Test op ritten vanaf 16 november, met trajecttijden van daarvoor: gemiddelde afwijking 3,0 min (330 ritten), in de spits 4,2 min (93 ritten) tegenover 7,8 min zonder files. 93% van de ritten duurt hoogstens 5 min langer dan gepland, in de spits 86%. De filetoeslagen zelf zijn uit de hele periode afgeleid, dus de echte score kan iets lager liggen.

## Wie doet wat (volgens de steekproef)

| Naam | Vooral | Gezien op |
|---|---|---|
| Steven Nuyts | Wit, inbouw, Quooker, voorbezoeken | ma, di, vr, za |
| Bart Marivoet | Herstellingen | di, wo, do, vr |
| Kurt Verdonck | Herstellingen, inbouw, gas | di, wo, do |
| André Heymans | Installatie, dampkappen, afzetten | ma |
| Kurt Heyns | Installatie | wo |
| Pieter Heymans | Installatie | wo, niet elke week |
| Michiel Aerts | Installatie; werkt ook in de winkel | ma, za |
| Andres Krekels | TV, audio, wit; andere dagen voor HearSee | ma, do |
| Frederik Janssens | Audio, netwerk, Control4 | ma, di gelezen |
| Marc Delvaux | Audio- en Control4-projecten | di, do |
| Mattias T'Seyen | Geen eigen agenda gevonden | |

## Hoe de module een slot kiest

1. Duur = norm per type, plus toeslagen voor extra toestellen, verdiep, ladderlift of maatwerk.
2. Alleen techniekers met alle nodige skills, die werken en nog plaats hebben. Bij twee personen moeten beide agenda's kloppen.
3. De opdracht wordt op elke plaats in de dagroute geprobeerd, met laden, extra ophaalpunten, middagpauze en alle vensters die al beloofd zijn.
4. Standaard alleen sloten met hoogstens 35 min extra rijtijd op een bestaande route, of 100 min voor een nieuwe route. Vroege data krijgen voorrang.

Startnormen: de middelste waarde in de agenda min 25 minuten rijtijd (een aanname), behalve waar bonnen een echte tijd gaven. Alles is aanpasbaar onder Instellingen.

## Beperkingen van de proefversie

- Outlook blijft voorlopig de hoofdplanning. De module laadt de afspraken van de volgende 60 dagen in als vaste blokken, zonder dubbels. Sinds 29 december gebeurt dat vanzelf als de module openstaat en de laatste keer meer dan een uur geleden is; de knop op het Planbord blijft ook werken. Staat ze nergens open, dan wordt er niets bijgewerkt. Na een fout probeert ze pas opnieuw na herladen of een klik op de knop. Wijzigingen gaan niet terug naar Outlook.
- Laadruimte telt niet mee: de module weet niet wat er in elke wagen past. Nodig per wagen: merk, model, maat (bv. L2H2), vaste bestuurder, rekken of laadklep.
- Bij afspraken zonder gemeente zoekt de module het SR-nummer op in planning@. Vindt ze niets, dan rekent ze met 30 min rijtijd.
- "Werkt niet", "Feestdag" en afwezigheden sluiten de dag af voor nieuwe sloten.
- Rijtijd komt sinds 29 december uit gemeten ABAX-ritten, met de gewone files per vertrekuur (zie "Rijtijden in de module"). Ongevallen en wegenwerken van de dag zelf zitten er niet in; daarvoor is in de definitieve versie een routedienst met live verkeer nodig.
- Iedereen met schrijftoegang kan alles aanpassen. Aparte rechten per rol ontbreken.
- Gebruikers hebben een Claude-account in de organisatie nodig. Niet iedereen heeft dat (bevestigd door Koen op 29 december), dus de definitieve versie moet buiten Claude draaien.

## Koppelingen

- **ABAX:** heeft een open API. Doel: aankomst en vertrek automatisch registreren, rijtijden ijken. Antwoord van Robby Govaerts (ABAX) op 29 december:
  - Beschikbaar: actuele of laatst bekende locatie, ritten met start- en eindtijd en kilometers, gekoppelde bestuurder.
  - Locatie: elke 60 seconden tijdens het rijden; bij stilstand om de 25 uur, of zodra de wagen weer start.
  - Testen: sandbox via developers.abax.cloud, met gesimuleerde gegevens en eigen sandbox-scopes (bv. `open_api.sandbox`). Dat levert dus geen echte rijtijden op.
  - Productie: Elektromic maakt de API-toegang zelf aan in ABAX Central; die werkt meteen.
  - Contact voortaan: Eddy Meert (eddy.meert@abax.com). Robby veranderde van departement.
  - Stand: op 29 december las Claude de ritten van 30 november tot 15 december uit ABAX Central (zie "Wat de ABAX-ritten tonen"). De rijtijden in de module zijn daarna aangepast. Er is nog geen automatische koppeling.
- **Odoo:** de externe API vraagt het Custom-abonnement. Bouw op JSON-2: de oude XML-RPC en JSON-RPC verdwijnen in Odoo 22, gepland voor najaar 2028 (bron: odoo.com/documentation).
- **DBFact:** halfautomatisch. Een script in DBFact maakt een csv, de planner laadt die in op het Planbord. De module leest ook nog de pdf van de bon of een foto.
  - Schermafdruk van Wim Goos (HearSee, 29 december): DBFACTw 2.74rbx heeft een venster "Extern script" met de knoppen Nieuw, Wijzigen, Import en Uitvoeren. In het dossier HEARSEE staan "Stocklijst" (ID 22) en "Nieuw script" (ID 23). Het dossier ELEKTROMIC heeft dezelfde functie, met scripts tot ID 33. Aan de namen te zien gaat geen enkel over service of planning.
  - Script "Export artikels status historiek" (ID 22, Elektromic) is gewone Visual FoxPro-code: `opendbf("artikel")`, dan `Select ... from artikel where ... into cursor crs_temp readwrite`, dan `copy all to [c:\temp\elektromic_artikels] type csv`. Een script kan dus tabellen lezen en een csv schrijven. In het scriptvenster is Ctrl+W opslaan en ESC annuleren.
  - Idee: een script dat open servicebonnen en START/EINDE naar een bestand schrijft, dat de module inleest. Voorlopig alleen lezen, niets terugschrijven.
  - Eigen scripts werken: op 29 december leverden twee testscripts (alleen lezen, uitgevoerd door Koen) de tabellenlijst en de kolomnamen als csv in `c:\temp` op de server SGEPDBF01.
  - Tabellen: `service` (40.449 bonnen, sleutel S_NUMMER), `srvintv` (35.767 interventies met datum en van/tot-uur, via S_SRVNUM), `srvsta` (statushistoriek), `srvart` (regels, ook met van/tot-uur), `srtsrv` (7 servicesoorten), `unit` en `unit2` (toestellen), `relatie` (klanten), `ladres` (leveradressen), `employees`. DBFact's eigen tabel PLANNING is zo goed als leeg.
  - Verbanden, afgeleid uit de namen en nog te testen: S_RELNUM = relatie.R_NUMMER, S_LADRES = ladres.L_RECNO, S_MACHINE = unit.M_NUMMER, S_SOORT1 = srtsrv.S_CODE. S_STATUS lijkt F_CODE plus een cijfer uit `fassrv`; daar staat per status ook of de bon gesloten is.
  - Statuscodes bevestigd (S_STATUS = code + cijfer). In te plannen, buiten: I0 onderdeel Geel, I1 onderdeel Hove, I3 diagnose, I5 installatie/herstelling CE en DA, I6 project, I7 drempellevering, I8 installatie/herstelling IT en telecom, I9 DOA/hersteld terugbrengen. In te plannen, binnen: I2 en I4. Ingepland: W3 buiten, W4 binnen, W1 project. Wacht op onderdeel of toestel: W2 besteld, W5 te bestellen. Afgehandeld: A-codes; gefactureerd: T9. De C-codes zijn oud (laatste bon 2019).
  - Servicesoorten: 1 Herstelling DA, 2 Herstelling IT, 3 Levering & installatie, 4 KlankProfs, 5 Voorbezoek bruin/witgoed, 6 Herstelling CE, 7 Herstelling Telecom.
  - Stand 29 december: 223 bonnen "in te plannen buiten", waarvan 180 van voor 30 november; 212 bonnen op W3 "Ingepland buiten", waarvan 96 van voor 30 november. Regel van Koen (29 december): een bon die niet op afgewerkt staat, moet nog afgehandeld worden, ook als hij oud is. De module laadt dus alle 223 in. Voorstel: W3-bonnen zonder toekomstige afspraak in Outlook apart tonen ter controle. De 120 bonnen met een C-code ("In te plannen", laatste bon uit 2019) worden niet ingeladen (bevestigd door Koen op 29 december).
  - DBFact bevat de geplande afspraak niet: alle 426 interventies sinds 30 november staan op 00:00, op één na op de aanmaakdatum, en geen enkele is naar Outlook geëxporteerd. De planning staat dus enkel in Outlook. De van/tot-uren in `srvart` zijn leeg voor die bonnen.
  - `srvintv` heeft velden voor een export naar Outlook, maar die zijn niet in gebruik. `relatie` en `ladres` hebben velden voor breedte- en lengtegraad; of ze ingevuld zijn, is niet nagekeken.
  - Privacy: `relatie` en `employees` bevatten velden voor onder meer rijksregisternummer, bankrekening en wachtwoord. Exporteer altijd benoemde kolommen, nooit de hele tabel.
  - Testexport van 29 december: 441 open buitenbonnen (I0, I1, I3, I5 tot I8, W1, W3), elk één keer, de oudste van augustus 2025. Postcode ontbreekt bij 7, waarvan 5 wel een gemeente hebben. Een toestel is ingevuld bij 244 van de 441. Slechts 10 bonnen hebben een apart leveradres, en bij die 10 werkt het verband met `ladres`.
  - START staat waarschijnlijk in het tekstveld S_ANALYSE van `service`: het woord komt daar voor bij 118 van de 203 afgewerkte bonnen sinds 30 november. Het exacte formaat moet nog bekeken worden. S_OMSCHP lijkt de klachtomschrijving.
  - 23 van de 116 recente W3-bonnen hebben al START in S_ANALYSE. Daar is dus vermoedelijk al iemand geweest: bon niet bijgewerkt of tweede bezoek nodig.
  - Voor de import: DBFact schrijft Windows-1252 en verdubbelt aanhalingstekens niet (bv. 42"). Vervang die tekens en regeleinden in het exportscript.
  - Proef met tien volledige bonnen (29 december) geslaagd: naam, straat, gemeente, telefoon en klacht komen goed door. S_OMSCHP is bevestigd als klachtomschrijving. Aandachtspunten voor de import:
    - Het werkadres kan in de klachttekst staan en verschillen van het klantadres (gezien bij bon 26003950). De module moet een postcode in de tekst herkennen en laten bevestigen.
    - Klachtteksten zijn soms langer dan 250 tekens; exporteer ze in meerdere kolommen.
    - Telefoonnummers staan in verschillende schrijfwijzen en niet altijd in hetzelfde veld.
  - **Beveiliging:** in het veld S_ANALYSE van IT-bonnen staan wachtwoorden, pincodes en e-mailadressen van klanten leesbaar opgeslagen. Exporteer dit veld nooit als tekst. Af te spreken met het IT-team: waar zulke gegevens wel veilig bewaard worden.
  - Notatie van werktijd in S_ANALYSE is niet uniform: een deel typt "start 9:30 stop 10:40", een ander deel gebruikt de tijdstempel van DBFact voor START en STOP of EINDE. In een proef gaven 24 bonnen getypte uren, bijna allemaal leveringen en installaties: middelste waarde 60 min, van 30 tot 130 min. Automatisch inlezen is nog niet gebouwd.
  - **Knop "DBFact inladen"** staat sinds 29 december op het Planbord. Ze leest `planning_bonnen.csv` (script "Planning - open bonnen"):
    - I-codes voor buiten, W2 en W5 komen op de wachtlijst, de oudste bovenaan. W2 en W5 staan op "wacht op goederen".
    - W1 en W3 worden vergeleken met Outlook. Wat geen toekomstige afspraak met dat SR-nummer heeft, staat onder "Ingepland zonder afspraak".
    - Opnieuw inladen geeft geen dubbels. Bonnen die in DBFact niet meer in te plannen zijn, gaan van de wachtlijst. Er wordt niets naar DBFact geschreven.
    - Regels met een wachtwoord of pincode worden niet bewaard. Een ander adres in de tekst wordt voorgesteld, niet automatisch overgenomen.
    - Volledige export van 29 december: 487 bonnen, waarvan 267 voor de wachtlijst en 220 op W1 of W3. De module kiest het werk bij 435 bonnen; dat blijft een voorstel op basis van trefwoorden. Bij 52 kiest ze niets, vooral kleine toestellen (koffie, stofzuiger, strijk) of een te korte omschrijving.
    - Bij 25 bonnen vermeldt de tekst mogelijk een ander adres of een huurder. Bij 3 bonnen herkent de module geen gemeente. Bij 87 bonnen haalt ze uit de tekst waar de goederen staan.
    - 10 bonnen staan op naam van Elektromic zelf, meestal kleine toestellen. 48 bonnen hebben al een START en een einde in de notities: 32 op W1 of W3 en 16 voor de wachtlijst.
    - Koen besliste op 29 december: voorlopig alles inladen, ook kleine toestellen en bonnen op naam van Elektromic. De 487 bonnen staan sindsdien in de module.
  - Automatisch inladen is nog niet gebouwd. Voorstel: Windows Taakplanner op de server leest de tabellen elk uur alleen-lezen uit en zet het bestand in een afgeschermde SharePoint-map; de module haalt het daar op bij het openen. Te bevestigen door IT: mag dat, waar staan de tabellen, en zijn het gewone .dbf-bestanden. Te testen: of de module het bestand via Microsoft 365 kan lezen.
  - Sage stopte de ondersteuning van DBFACT op 31 december 2020 (bron: evato.be). Houd de koppeling dus klein en vervangbaar.

## Nog te beslissen

- Werkdagen, skills, startplaats en contract per technieker bevestigen (Staf).
- Definitief platform. Voorstel: een eigen webapp met aanmelding via Microsoft, want de techniekers hebben een elektromic.be-account (niet gevonden voor Mattias T'Seyen). Nodig: hosting en iemand die de app in Microsoft 365 registreert. Later te koppelen met Odoo.
- Metingen per persoon en gps-gegevens: vooraf met het sociaal secretariaat bekijken hoe jullie medewerkers informeren.
