# Dossier Logius, Solvinity & DigiD (2023–2026) — met alle bronnen

*Versie 4 (volledig geconsolideerde eindeditie, secties 1 t/m 22 — opmaak zonder tabellen of kolommen) — voorzien van de complete managementsamenvatting met alle getoetste stellingen (1–13 en J1–J3) en de overkoepelende dossierboom als openingssecties, gevolgd door de opgeschoonde en doorgenummerde basistekst (secties 3 t/m 22) inclusief de ketenkoppelingen (Rechtspraak, OM, Nationale Politie, gemeenten en Algemene Rekenkamer 2 december 2026), uniforme uitgeversnamen (Sijthoff Media, VMN media, Dolphin Publications), gecorrigeerde tijdlijnvolgorde, aangescherpt DMARC-advies (wel `rua`, geen `ruf`) en bestuurlijke precisering (BZK vs. EZ/BTI).*

---

## 1. Managementsamenvatting — Toetsing van alle stellingen

Dit voorblad geeft de kernbevindingen van het dossier weer op basis van de geverifieerde overheidsstukken, aanbestedingen, technische standaarden (IETF/OWASP), media-analyses en juridische kaders.

### 1.1 Techniek, architectuur & leveranciersbeheer

* **Stelling 1 — Kubernetes is niet af te sluiten tussen bouw en operatie en dus ongeschikt voor kritische systemen.**
* **Status:** Niet ondersteund.
* **Feitelijke onderbouwing:** Het knelpunt zit niet in Kubernetes, maar in de inrichting van **PICARD** (maatwerk-integratielaag door Solvinity, ontbrekende geteste escrow/IaC). Op het Logius Standaard Platform (Kubernetes/OpenShift) gelden juist strikte scheidingen en afsluitbevoegdheden.


* **Stelling 2 — Het DigiD-platform (PICARD) is technisch niet volledig af te sluiten voor de beheerleverancier.**
* **Status:** Bevestigd (op hoofdlijnen).
* **Feitelijke onderbouwing:** Bevestigd als kern van de interne veiligheidsanalyse (november 2025, CPO Pieter van Oordt) en de rechtbankuitspraak (mei 2026): overdracht kost 6–12 maanden; de Staat kan het beheer niet op korte termijn zelf overnemen. Integrale tekst is vertrouwelijk.


* **Stelling 3 — Onder het "soevereine" Standaard Platform en ODC-Noord zit een derde Amerikaanse schakel (Red Hat/IBM).**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Zowel het Standaard Platform als ODC-Noord (sinds 2018) draait op het commerciële **Red Hat OpenShift Container Platform** (onder meer bewezen via Logius-documentatie, `CVE-2022-0567` / `RHSA-2022:1158` en MARRH 14 januari 2025). Red Hat is sinds 2019 eigendom van **IBM** (Raleigh, VS).


* **Stelling 4 — Het Rijk heeft de contractuele band met IBM/Red Hat ondanks het soevereiniteitsdebat juist verstevigd.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Naast de MARRH-overeenkomst (14 januari 2025) en de aanbesteding voor licentie-expertise (TenderNed 440935) trad op 1 oktober 2026 een nieuw meerjarig IBM-raamwerkakkoord met SLM Rijk in werking.



### 1.2 Datacenters & fysieke infrastructuur

* **Stelling 5 — DigiD draait niet in ODC Noord, maar in ODC RWS/DJI (Amsterdam) bij het Amerikaanse Equinix.**
* **Status:** Bevestigd (via vakmedia).
* **Feitelijke onderbouwing:** *Computable*, *IBgids* en *Ius Mentis* (maart/mei 2026) bevestigen dat DigiD/PICARD draait in **ODC RWS/DJI (ODC Amsterdam)**, dat colocatieruimte huurt in **Equinix AM2/AM3**. ODC Noord (bij NorthC in Groningen) geldt voor het Standaard Platform en KOOP (TenderNed 359143). Logius maakt het specifieke DigiD-ODC zelf niet formeel bekend.


* **Stelling 6 — Er is naast Equinix een tweede commercieel datacenter van Solvinity zelf gekoppeld aan DigiD.**
* **Status:** Niet bevestigd.
* **Feitelijke onderbouwing:** Komt niet voor in de openbare overheidsstukken of de geverifieerde vakmedia-artikelen (die specifiek twee Equinix-locaties, AM2 en AM3, noemen).



### 1.3 Governance, rechtspraak & ernst van het dossier

* **Stelling 7 — Alle richtlijnen zijn geschonden; dit is een schandaal ernstiger dan DigiNotar.**
* **Status:** Niet ondersteund.
* **Feitelijke onderbouwing:** Geen aangetoonde inbraak, certificaatfraude of verstoring van DigiD. Wel zijn er zware tekortkomingen in regie, exit/escrow, inkooprechtmatigheid (**€ 80,5 miljoen** bij Logius in *Financieel Jaarverslag 2024*, `2025Z08666`) en informatievoorziening aan de Kamer.


* **Stelling 8 — Solvinity was al vóór de Kyndryl-overname geen puur Nederlands eigendom meer.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Het economisch eigendom van Solvinity lag sinds 17 juli 2014 bij het Britse private-equityfonds **Vitruvian Partners**. De aanbesteding van 2020 bevatte geen nationaliteitseis voor de uiteindelijke eigenaar.


* **Stelling 9 — De overname van Solvinity door Kyndryl is definitief geblokkeerd door de overheid.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Verboden door EZ/BTI op 26 mei 2026 onder hoofdstuk 14a van de Telecommunicatiewet (`artikel 14a.4 lid 1 Twc`) en op 14 oktober 2026 door Kyndryl formeel aanvaard (*Telecompaper* `1585648`). Het contract met Solvinity is verlengd tot 5 augustus 2028 in afwachting van een nieuwe aanbesteding onder de ADV.



### 1.4 E-mail, DNS & ketenbeveiliging (IETF / OWASP)

* **Stelling 10 — Overheden voldoen nog onvoldoende aan verplichte open e-mail- en beveiligingsstandaarden.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Volgens de *Monitor Open Standaarden 2026* vraagt slechts **49%** van de relevante aanbestedingen alle verplichte open standaarden uit. Specifieke IETF-afwijkingen zijn STARTTLS zonder DANE/DNSSEC (`RFC 7672`), verouderd DKIM RSA-SHA1 (`RFC 8301`), DMARC `ruf`-datalekken (`RFC 7489`) en ontbrekende Null MX/SPF (`RFC 7505`/`7208`).


* **Stelling 11 — De zwaarste OWASP-afwijkingen zitten niet in de basis-tooling, maar in toegang, ontwerp en ketenbeheer.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Waar `AV-309`/`AV-310` op het Standaard Platform SAST, DAST, WAF en image-scanning normeren, liggen de kernafwijkingen bij **OWASP A01** (niet-afsluitbare beheertoegang), **A04** (maatwerk/lock-in) en **A08** (supply-chain-integriteit en ongeautoriseerde onderaannemers zoals bij NAFIN/KPN).



### 1.5 Media, sentiment & eigendomsbelangen

* **Stelling 12 — Er is een sterke asymmetrie in het mediasentiment tussen Solvinity/Kyndryl en Red Hat/IBM.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Landelijke media (*BNR, FTM, NRC, Trouw, NOS*) waren scherp en alarmerend over Kyndryl/CLOUD Act, maar lieten de IBM/Red Hat-laag vrijwel onbelicht. In B2B-vakmedia (*Techzine, BI-Platform, Dutch IT Channel*) overheerste juist een positieve toon over ODC-Noord en Red Hat als "digitale autonomie".


* **Stelling 13 — De gebruikte B2B-vakmedia en platforms zijn financieel verweven met IT-vendors, vastgoed- of private-equitybelangen.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Uit eigendomsonderzoek blijkt dat de mediabronnen leunen op B2B-vendorpartnerships en leadgeneratie (*Dolphin Publications/Techzine*, *Sijthoff Media/iBestuur*, *Jaarbeurs/Computable*, *IBgids/JumpScale*), Amerikaans/Nederlands private equity (*[CIO.com/Regent](https://www.google.com/search?q=https%3A%2F%2FCIO.com%2FRegent) LP*, *CRN/EagleTree*, *VMN media/Bencis*, *Enreach/Waterland*) of betaalde opdrachten (*Privacy Company*).



### 1.6 Jurisdictie & extraterritoriale zeggenschap

* **Stelling J1 — Hosting op Nederlands grondgebied sluit Amerikaanse jurisdictie niet uit.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Onder de US CLOUD Act (2018) is niet de serverlocatie bepalend, maar de zeggenschap (*possession, custody, or control*) van de moedermaatschappij. Zowel **Equinix** (AM2/AM3) als **Red Hat/IBM** vallen onder Amerikaanse moederzeggenschap, ondanks Nederlandse vestigingen.


* **Stelling J2 — Een overnameverbod onder de Telecommunicatiewet (hfst. 14a) beschermt alleen de beheerlaag, niet de onderliggende infrastructuur- en softwarelagen.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Het BTI-verbod hield Kyndryl tegen bij Solvinity, maar raakte niet de bestaande Amerikaanse jurisdictie over de fysieke housing (**Equinix**) en het commerciële containerplatform (**Red Hat/IBM**).


* **Stelling J3 — Zonder strikte cryptografische scheiding (sleutelbeheer volledig bij de Staat) en exit-escrow blijft een juridisch wetsconflict tussen AVG art. 48 en de CLOUD Act bestaan.**
* **Status:** Bevestigd.
* **Feitelijke onderbouwing:** Juist omdat PICARD technisch niet volledig door Logius is af te sluiten voor de beheerleverancier, is juridische contractbescherming alleen onvoldoende zonder technische onafhankelijkheid.



---

## 2. Overkoepelend structuuroverzicht (Dossierboom)

```text
DOSSIER LOGIUS, SOLVINITY & DIGID (2023–2026) — VERSIE 4
│
├── 1. SYSTEEM- & INFRASTRUCTUURLAGEN (DE VIJF LAGEN + DRIE AMERIKAANSE SCHAKELS)
│   │
│   ├── Laag 1: Applicatie & Data (Publiekrechtelijk eigendom)
│   │   ├── Eigenaar IP & data: Staat der Nederlanden / BZK / Logius [Bron 8, 18, 48]
│   │   ├── Kerndiensten: DigiD, MijnOverheid, Digipoort, Digikoppeling
│   │   ├── Status: Technisch stabiel; geen aangetoonde inbraak (geen DigiNotar-parallel) [Stelling 7]
│   │   └── Knelpunt: Verwerkingsverantwoordelijke, maar technisch afhankelijk voor afsluiting [Stelling J1]
│   │
│   ├── Laag 2: Technisch Infrastructuurbeheer (PICARD-platform)
│   │   ├── Uitvoerder: Solvinity (Amersfoort; contract nov. 2020, verlengd t/m 5 aug. 2028) [Bron 8, 9, 44]
│   │   ├── Eigendomsketen Solvinity:
│   │   │   ├── Economisch eigenaar (sinds 17-07-2014): Vitruvian Partners (Brits PE) [Stelling 8 | Bron 49, 52]
│   │   │   └── Beoogde overnemer (VS): Kyndryl, Inc. (IBM spin-off 2021)
│   │   │       ├── Verboden door EZ/BTI op 26-05-2026 (Twc hfst. 14a / art. 14a.4 lid 1) [Stelling 9 | Bron 9]
│   │   │       └── Verbod formeel aanvaard door Kyndryl op 14-10-2026 (Telecompaper 1585648) [Bron 54]
│   │   ├── Architectuurknelpunt PICARD:
│   │   │   ├── Zelfgebouwde maatwerk-integratielaag (AcICT-waarschuwing 24-04-2023) [Bron 1, 43]
│   │   │   ├── Technisch niet volledig af te sluiten voor beheerleverancier (analyse nov. 2025) [Stelling 2]
│   │   │   └── Ontbrekende geteste escrow/IaC -> overdracht kost 6–12 maanden [Stelling 1 | Bron 46]
│   │   └── Vervolgroute: Nieuwe aanbesteding onder Defensiewet (ADV) [Bron 9, 47]
│   │
│   ├── Laag 3: Fysieke Datacenters & Rijksnetwerken (RON-backbone)
│   │   ├── Vier formele ODC's gekoppeld op RON-backbone (01-07-2025) [Bron 11]:
│   │   │   ├── ODC-DJI/RWS ("ODC Amsterdam") -> DigiD / PICARD [Stelling 5 | Bron 44, 45]
│   │   │   │   └── Housing (colocatie): Equinix AM2 & AM3, Amsterdam (VS-moederbedrijf) [1e VS-schakel]
│   │   │   ├── ODC-Noord (Groningen) -> Standaard Platform & KOOP [Bron 3, 5]
│   │   │   │   └── Bouw KPN (2012); fysieke exploitatie bij NorthC (NL) [Bron 15, 45]
│   │   │   ├── ODC Belastingdienst
│   │   │   └── ODC-SSC-ICT
│   │   ├── Koppelnet Publieke Sector (KPS / Diginetwerk):
│   │   │   └── Beheer sinds dec. 2019: Equinix Managed Services (2 Amsterdamse IBX-datacenters)
│   │   └── Onbevestigd punt: Tweede commercieel datacenter van Solvinity zelf voor DigiD [Stelling 6]
│   │
│   ├── Laag 4: Container- & Platformlaag (Logius Standaard Platform & ODC-Noord)
│   │   ├── Technologie: Kubernetes + OpenShift Container Platform (commercieel, geen OKD) [Bron 6, 22, 23]
│   │   │   └── Bewijs: Logius meldde CVE-2022-0567 -> fix in OCP 4.9 (RHSA-2022:1158) [Bron 22, 23]
│   │   ├── Isolatie: Strikte namespace-scheiding, Velero-backups, deny-by-default [Stelling 1 | Bron 7]
│   │   └── Eigendom & Contracten (Red Hat / IBM — Raleigh, NC, VS) [3e VS-schakel | Stelling 3, 4]:
│   │       ├── Overname Red Hat door IBM voor $34 mld (09-07-2019) [Bron 36]
│   │       ├── ODC-Noord containerplatform op Red Hat OpenShift (sinds 2018) [Bron 24]
│   │       ├── SLM Rijk (CTO Office Belastingdienst) -> MARRH master agreement (14-01-2025) [Bron 12, 13]
│   │       ├── DPIA Red Hat OpenShift (Privacy Company, mei 2025): "alle lichten op groen" [Bron 29]
│   │       ├── TenderNed 440935: Licentie-expertise IBM, Red Hat & SAP [Bron 14]
│   │       └── Framework agreement IBM–SLM Rijk on-prem (in werking 01-10-2026) [Bron 34, 35]
│   │
│   └── Laag 5: Keten-, E-mail- & Standaardenlaag (IETF & OWASP)
│       ├── Monitor Open Standaarden 2026: Slechts 49% aanbestedingen vraagt alle standaarden uit [Stelling 10]
│       ├── IETF- & BIO-normen (AV-106 / AV-301 / BIO 5.14.01 per 01-04-2026):
│       │   ├── STARTTLS zonder DANE/DNSSEC (RFC 3207 / 7672 / 4033) -> STRIPTLS-risico
│       │   ├── DKIM: RSA-SHA1 uitfaseren -> RSA-SHA256 (2048-bit) of ED25519-SHA256 (RFC 8301 / 8463)
│       │   ├── DMARC: Wel RUA (rua), geen Failure Reports (ruf) wegens datalekrisico (RFC 7489)
│       │   └── Geparkeerde domeinen: Null MX (MX 0 ., RFC 7505) + SPF -all (RFC 7208)
│       └── OWASP & Supply Chain (AV-009 / AV-107 / AV-309 / AV-310 / AV-404 / AV-407):
│           ├── Technisch: SAST, DAST, WAF, image-proxy/CVE-scan, verbod op debug-logging
│           └── Ketenafwijkingen: OWASP A01 (toegang), A04 (maatwerk), A08 (NAFIN/KPN-onderaannemer) [Stelling 11]
│
├── 2. JURIDISCH KADER & JURISDICTIECONFLICT (CONFLICT OF LAWS)
│   ├── Nederlands / EU-recht:
│   │   ├── AVG art. 48 (verbod gegevensverstrekking zonder MLAT-verdrag) [Stelling J3]
│   │   ├── Telecommunicatiewet hfst. 14a / art. 14a.4 lid 1 (overnameverbod EZ/BTI) [Stelling J2]
│   │   ├── Cyberbeveiligingswet (Cbw / NIS2, vanaf aug. 2026) & BIO2 v1.3 (05-03-2026) [Bron 32]
│   │   └── EU Data Act (cloud switching) & ADV (Defensie-aanbestedingswet)
│   └── Extraterritoriaal VS-recht (volgt moedermaatschappij, niet serverlocatie) [Stelling J1]:
│       ├── US CLOUD Act (2018): bevel tot overlegging data/metadata onder "possession, custody, or control"
│       ├── Executive Order 12333 & FISA Section 702 (machtigingen tot maart 2027)
│       └── Export- en sanctiewetgeving (EAR / OFAC) -> risico opschorting updates/licenties
│
├── 3. PUBLIEKE KETENPARTNERS & AFNEMERS (SECTIE 21)
│   ├── Nationale Politie: Directe Solvinity-klant (infra + containerplatform) + Diginetwerk
│   ├── Openbaar Ministerie (OM) & JenV: Directe Solvinity-klant + ODC-DJI/RWS (Equinix AM2/AM3)
│   ├── De Rechtspraak: Geen directe Solvinity-hosting; gebruikt Diginetwerk, PKIoverheid & DigiD
│   │   └── Rechtsprekende toetsing: Rb. Den Haag (mei 2026) & Rb. Rotterdam (juli 2026)
│   └── Gemeenten:
│       ├── Alle gemeenten: GDI-afnemers (DigiD, MijnOverheid, Digipoort, Digikoppeling, Gemnet/Suwinet)
│       └── Directe Solvinity-klant (o.a. gemeente Amsterdam) + ketenzorgplicht Cbw/NIS2
│
├── 4. BESTUURLIJK TOEZICHT, VERANTWOORDING & MEDIA-ANALYSE
│   ├── Toezichthouders & Parlement:
│   │   ├── AcICT (24-04-2023): Maatwerk-integratielaag PICARD "te risicovol" [Bron 1]
│   │   ├── Financieel Jaarverslag Rijk 2024 (2025Z08666): € 80,5 mln inkooponrechtmatigheden Logius [Bron 17]
│   │   ├── Tweede Kamer: Kamervragen 764 (19-12-2025), debat & besloten briefing (jan. 2026), debat (dec. 2026) [Bron 18]
│   │   ├── Digitale Overheid & PGDI: Op Weg naar Weerbare Virtualisatie (29-06-2026) & ADR v0.9 (01-09-2026) [Bron 19, 20]
│   │   └── Algemene Rekenkamer (02-12-2026): Een schat aan gegevens (2026D62756/57) — 23 registers & Solvinity [Bron 21]
│   └── Media-asymmetrie & Eigendomsbelangen [Stelling 12, 13]:
│       ├── Landelijke media (BNR, FTM, NRC, Trouw, NOS): Focus op Kyndryl/CLOUD Act; IBM/Red Hat-laag onbelicht
│       ├── B2B-vakmedia & PE-belangen: Sijthoff Media (iBestuur), Jaarbeurs (Computable), Dolphin (Techzine),
│       │   VMN/Bencis (Telecompaper), EagleTree (CRN), Regent LP (CIO.com), Waterland (Enreach), JumpScale (IBgids)
│       └── Advies- en leverancierskanalen: Red Hat/IBM-blogs, Privacy Company (DPIA), ICTRecht / Ius Mentis
│
└── 5. BRONNENREGISTER (56 GEVERIFIEERDE STUKKEN + OPENSTAANDE PUNTEN)
    ├── Overheidsstukken (Sectie 4, #1–#21): AcICT, Rijksfinanciën, TenderNed (359143, 440935), Logius, SLM Rijk,
    │   Financieel Jaarverslag 2024, Kamervragen 764, Weerbare Virtualisatie, PGDI ADR v0.9, Rekenkamer
    ├── Red Hat / OpenShift (Sectie 5, #22–#35): CVE-2022-0567, RHSA-2022:1158, ODC-Noord, MARRH, DPIA, BIO2, IBM-akkoord
    ├── Conglomeraatlijn IBM / Red Hat / Kyndryl (Sectie 6, #36–#41): SEC-filings, Reuters/CNBC, CRN, Dutch IT Channel
    ├── Vakmedia DigiD / Solvinity (Sectie 7, #42–#56): Computable, iBestuur, Tweakers, BESTGRANT, Constable, Hackedemia, Telecompaper
    └── Openstaand / Vertrouwelijk (Sectie 8): Integrale veiligheidsanalyse nov. 2025, CISO-scan eind 2025,
        AV-102/AV-403-tekst, BIO2-toets 82/95, ICTU #12093

```

---

## 3. Samenvatting & Kernlijnen

Dit dossier bundelt de bronnenanalyses over DigiD/PICARD (Logius–Solvinity) met het aanvullende spoor naar **Red Hat OpenShift/IBM onder het Logius Standaard Platform** en de ketenkoppelingen richting **Rechtspraak, Openbaar Ministerie, Nationale Politie en gemeenten**.

* **Inrichting en beheerbaarheid als kernprobleem:** De problemen rond DigiD/PICARD zitten in inrichting en beheerbaarheid (maatwerk-integratielaag, ontbrekende geteste escrow/IaC, beheerleverancier met buitenlandse zeggenschap), niet in Kubernetes als technologie.
* **Geen DigiNotar-hack:** Er is geen aanleiding voor een technische DigiNotar-vergelijking: er is geen aangetoonde inbraak en DigiD functioneert technisch stabiel.
* **De derde Amerikaanse schakel:** Naast Solvinity (PICARD) en Equinix (housing ODC RWS/DJI en beheer van het Koppelnet Publieke Sector) is er een **derde Amerikaanse schakel**: het Standaard Platform draait commercieel **Red Hat OpenShift** (IBM, Raleigh VS), rijksbreed gecontracteerd via **SLM Rijk** — wat op gespannen voet staat met de formele beleidstaal rond "open source" en "voorkomen van vendor lock-in".

---

## 4. Bronnen — Geverifieerde openbare overheidsstukken

1. **AcICT-advies, 24 april 2023:** Zelfgebouwde maatwerk-integratielaag; PICARD/LPC; start Solvinity november 2020; aanpak "te risicovol". Link: `[https://www.eerstekamer.nl/overig/20230424/definitief_advies_logius_ict/document](https://www.eerstekamer.nl/overig/20230424/definitief_advies_logius_ict/document)`
2. **Rijksfinancien — Aanbiedingsbrief 2024 Logius:** AcICT-rapport 24-4-2023; heroriëntatie GDI-sturing. Link: `[https://www.rijksfinancien.nl/sites/default/files/extrainfo/beleidsdoorlichtingen_periodieke%20rapportages/2024%20Logius%20aanbiedingsbrief.pdf](https://www.rijksfinancien.nl/sites/default/files/extrainfo/beleidsdoorlichtingen_periodieke%20rapportages/2024%20Logius%20aanbiedingsbrief.pdf)`
3. **TenderNed nr. 359143 — Wijzigingsovereenkomst KOOP (november 2024):** "ODC Noord/Standaard Platform"; "connectiviteit tussen ODCN en Solvinity". Link: `[https://www.tenderned.nl/aankondigingen/overzicht/359143](https://www.tenderned.nl/aankondigingen/overzicht/359143)`
4. **Logius — Wat is het Standaard Platform?:** Beleidspositionering als Kubernetes/open source en cloud-agnostisch om vendor lock-in te voorkomen (contrasteert met de commerciële OpenShift-onderlaag in #22–#23). Link: `[https://logius.nl/onze-dienstverlening/infrastructuur/standaard-platform/wat-is-het-standaard-platform](https://logius.nl/onze-dienstverlening/infrastructuur/standaard-platform/wat-is-het-standaard-platform)`
5. **Logius — Wie doet wat voor het SP:** Draait in Private Cloud van ODC Noord (gesloten Rijkscloud). Link: `[https://www.logius.nl/onze-dienstverlening/infrastructuur/standaard-platform/wie-doet-wat](https://www.logius.nl/onze-dienstverlening/infrastructuur/standaard-platform/wie-doet-wat)`
6. **Logius — Diensten op het SP:** OTAP-laag draait letterlijk op Kubernetes, **OpenShift** ("dashboard dagelijks beheer") en kubectl; catalogus: Harbor, Nexus, Velero, Prometheus, Thanos, Grafana, Kibana. Link: `[https://www.logius.nl/domeinen/infrastructuur/standaard-platform/documentatie/diensten-op-het-standaard-platform](https://www.logius.nl/domeinen/infrastructuur/standaard-platform/documentatie/diensten-op-het-standaard-platform)`
7. **Logius — Aansluitvoorwaarden SP (AV-stukken):** Namespace-isolatie, backup naar ander datacenter (Velero), versleuteling, ingress. Link: `[https://www.logius.nl/onze-dienstverlening/infrastructuur/standaard-platform/aansluitvoorwaarden-standaard-platform](https://www.logius.nl/onze-dienstverlening/infrastructuur/standaard-platform/aansluitvoorwaarden-standaard-platform)`
8. **Logius — IT-fundament / Nieuwe infrastructuur Picard:** Picard in 2020 gegund na Europese aanbesteding; leverancier niet verantwoordelijk voor applicatiebeheer. Link: `[https://logius.nl/over-ons/onze-organisatie/over-logius/it-fundament](https://logius.nl/over-ons/onze-organisatie/over-logius/it-fundament)`
9. **Logius — Aanbesteding DigiD-platformbeheer via ADV:** Nieuwe aanbesteding onder Aanbestedingswet Defensie- en Veiligheid; contract verlengd t/m 5 augustus 2028; overname Kyndryl–Solvinity op 26 mei verboden. Link: `[https://www.logius.nl/actueel/logius-gaat-voor-aanbesteding-van-digid-platformbeheer-defensiewet-adv](https://www.logius.nl/actueel/logius-gaat-voor-aanbesteding-van-digid-platformbeheer-defensiewet-adv)`
10. **Logius — Aanbesteding Logius Infra/SIEM-SOC (8 juli 2019):** Start tender "Uitbesteden Infrastructuurdiensten en SIEM/SOC" via Haagse Inkoop Samenwerking. Link: `[https://www.logius.nl/actueel/aanbesteding-logius-infra-siemsoc-gepubliceerd-op-tenderned](https://www.logius.nl/actueel/aanbesteding-logius-infra-siemsoc-gepubliceerd-op-tenderned)`
11. **Logius — ODC's aangesloten op RON-backbone:** Bestaan/exploitatie ODC-DJI/RWS; aansluiting vier ODC's op RON-backbone. Link: `[https://www.logius.nl/actueel/overheidsdatacenters-met-succes-aangesloten-op-nieuwe-ron-backbone](https://www.logius.nl/actueel/overheidsdatacenters-met-succes-aangesloten-op-nieuwe-ron-backbone)`
12. **Rijksoverheid.nl — MARRH master agreement (14 januari 2025):** SLM Rijk IBM & Red Hat en Red Hat zetten handtekening onder meerjarige **Master Agreement Red Hat (MARRH)**. Link: `[https://www.rijksoverheid.nl/documenten/2025/01/14/strategisch-leveranciersmanagement-rijk-ibm-en-red-hat-en-leverancier-red-hat-zetten-handtekening-onder-een-meerjarige-master-agreement](https://www.rijksoverheid.nl/documenten/2025/01/14/strategisch-leveranciersmanagement-rijk-ibm-en-red-hat-en-leverancier-red-hat-zetten-handtekening-onder-een-meerjarige-master-agreement)`
13. **Rijksoverheid.nl — SLM Rijk voor IBM en Red Hat (31 augustus 2023):** SLM Rijk IBM & Red Hat toegewezen aan Belastingdienst (CTO Office); rijksbrede inkoop. Link: `[https://www.rijksoverheid.nl/documenten/2023/08/31/strategisch-leveranciersmanagement-rijk-voor-ibm-en-red-hat](https://www.rijksoverheid.nl/documenten/2023/08/31/strategisch-leveranciersmanagement-rijk-voor-ibm-en-red-hat)`
14. **TenderNed nr. 440935 — "IBM, Red Hat & SAP licentie expertise":** Openbare aanbesteding voor licentie-expertise bij SLM Rijk (CPV 72000000-5). Link: `[https://www.tenderned.nl/aankondigingen/overzicht/440935](https://www.tenderned.nl/aankondigingen/overzicht/440935)`
15. **BI-Platform / Computable (2012) — ODC Noord aan KPN:** KPN won tender bouw ODC Noord; Compacte Rijksdienst (60+ naar 4 ODC's); parallelle tender RWS+DJI. Link: `[https://biplatform.nl/overheid-gunt-bouw-odc-noord-aan-kpn](https://biplatform.nl/overheid-gunt-bouw-odc-noord-aan-kpn)`
16. **GitLab Logius — Cloud Native Overheid:** Rollenmodel: ODC-N en ODC-A als Cloud Provider (IaaS/managed Kubernetes); SP en LPC als Cloud Broker (PaaS). Link: `[https://gitlab.com/logius/cloud-native-overheid/docs/-/tree/master](https://gitlab.com/logius/cloud-native-overheid/docs/-/tree/master)`
17. **Financieel Jaarverslag van het Rijk 2024 (mei 2025):** Verantwoording BZK/Logius; bevat de post van **€ 80,5 miljoen** aan inkooponrechtmatigheden. Kenmerk: Tweede Kamerstuk `2025Z08666`
18. **Kamervragen (Aanhangsel) 2025–2026, nr. 764 (19 december 2025):** Beantwoording vragen over DigiD, MijnOverheid, Logius en de positie van Solvinity. Kenmerk: Officielebekendmakingen.nl (`ah-tk-20252026-764`)
19. **Adviesrapport *Op Weg naar Weerbare Virtualisatie* (29 juni 2026):** Keuzes voor continuïteit, digitale autonomie en vermindering van leveranciersafhankelijkheid bij platformvirtualisatie (94 p.). Bron: Digitale Overheid (29 juni 2026)
20. **PGDI — *ADR-bundel v0.9* (1 september 2026):** Architectuurbesluiten werkgroep Infrastructuur van de Programmeringsraad GDI. Kenmerk: `pgdi.nl` (`ADR-bundel-v0.9-momentopname-2026-09-01.pdf`)
21. **Algemene Rekenkamer — *Een schat aan gegevens* (2 december 2026):** Onderzoek naar weerbaarheid van 23 overheidsregisters; wijst expliciet op de cruciale infrastructuurrol van **Solvinity** als achtergrond bij het overnameverbod tegen Kyndryl. Kenmerk: Tweede Kamerstuk `2026D62756` / `2026D62757`

---

## 5. Bronnen — Red Hat/OpenShift: technisch en contractueel bewijs

22. **Red Hat CVE-2022-0567 (Customer Portal):** *"Red Hat would like to thank Logius Standaard Platform for reporting this issue"* — het Logius-team ontdekte zelf een lek (ovn-kubernetes netwerkpolicy-omzeiling) en meldde dat upstream bij het commerciële product. Link: `[https://access.redhat.com/security/cve/CVE-2022-0567](https://access.redhat.com/security/cve/CVE-2022-0567)`
23. **Red Hat RHSA-2022:1158 (security advisory):** Fix voor CVE-2022-0567 in **OpenShift Container Platform 4.9** — het commerciële product, niet de open-source OKD-variant. Link: `[https://access.redhat.com/errata/RHSA-2022:1158](https://access.redhat.com/errata/RHSA-2022:1158)`
24. **Red Hat blog — ODC-Noord (duointerview Jansma/Timmer):** ODC-Noord: IaaS-community cloud 2016; **containerplatform op Red Hat OpenShift sinds 2018**; 48 organisaties/11 ministeries; claim "soevereine cloud op open-sourcefundament". Link: `[https://www.redhat.com/en/blog/odc-noord-building-blocks-existing-government-cloud](https://www.redhat.com/en/blog/odc-noord-building-blocks-existing-government-cloud)`
25. **Techzine.nl — zelfde duointerview (ingezonden Red Hat):** Nederlandstalige versie; keerpunt: "Even zonder Red Hat kun je de software blijven gebruiken" (Timmer over open source). Link: `[https://www.techzine.nl/experts/infrastructure/580400/odc-noord-bouwstenen-voor-een-overheidscloud-die-al-draait](https://www.techzine.nl/experts/infrastructure/580400/odc-noord-bouwstenen-voor-een-overheidscloud-die-al-draait)`
26. **Computable (21 januari 2025) — Strategische afspraken Rijk–Red Hat aangescherpt:** Nieuwe master agreement SLM Rijk ↔ Red Hat, na eerdere afspraken augustus 2023; Red Hat als "dochteronderneming van IBM". Link: `[https://www.computable.nl/2025/01/21/strategische-afspraken-rijk-en-red-hat-aangescherpt](https://www.computable.nl/2025/01/21/strategische-afspraken-rijk-en-red-hat-aangescherpt)`
27. **Red Hat blog (Marcel Timmer) — Master Agreement SLM Rijk:** Officiële Red Hat-aankondiging MARRH; "digitale autonomie binnen de overheid". Link: `[https://www.redhat.com/en/blog/red-hat-closes-master-agreement-with-slm-rijk-to-strengthen-digital-autonomy-within-dutch-government-nl](https://www.redhat.com/en/blog/red-hat-closes-master-agreement-with-slm-rijk-to-strengthen-digital-autonomy-within-dutch-government-nl)`
28. **Vacature Belastingdienst (Opdracht Overheid/GreenPepper):** Rijksbrede master agreements SAP, IBM, Red Hat; SLM Rijk bij CTO Office Belastingdienst; uitnuttingscyclus januari–oktober. Link: `[https://www.opdrachtoverheid.nl/inhuuropdracht/Belastingdienst-ICT/Senior-software-licentiespecialist/893F03EC-52C3-4ECA-B120-28737BCE3AD5](https://www.opdrachtoverheid.nl/inhuuropdracht/Belastingdienst-ICT/Senior-software-licentiespecialist/893F03EC-52C3-4ECA-B120-28737BCE3AD5)`
29. **Privacy Company — DPIA Red Hat OpenShift (mei 2025):** DPIA in opdracht van SLM Rijk, in samenwerking met ODC-Noord; uitkomst "alle lichten op groen"; risico's laag/verwaarloosbaar. Link: `[https://www.privacycompany.eu/nl/blog/dpia-on-red-hat-openshift](https://www.privacycompany.eu/nl/blog/dpia-on-red-hat-openshift)`
30. **BI-Platform (16 mei 2025) — OpenShift scoort in databeveiliging:** Bevestigt DPIA-nieuws en timing na de master agreement. Link: `[https://biplatform.nl/red-hat-openshift-scoort-in-onderzoeksresultaten-databeveiliging](https://biplatform.nl/red-hat-openshift-scoort-in-onderzoeksresultaten-databeveiliging)`
31. **Red Hat Customer Portal — Addendum Dutch Digital Sovereignty & Defence:** Red Hat claimt BIO-alignment, lokale hosting (GCP europe-west4), kennisoverdracht; verwijst naar SLM Rijk Master Agreement. Link: `[https://access.redhat.com/security/supporting-netherlands-digital-sovereignty](https://access.redhat.com/security/supporting-netherlands-digital-sovereignty)`
32. **bio-overheid.nl — BIO2:** BIO2 v1.3 gepubliceerd 5 maart 2026 in de Staatscourant (context voor BIO 2-toetsen). Link: `[https://www.bio-overheid.nl/bio2](https://www.bio-overheid.nl/bio2)`
33. **ICT Magazine — IBM-raamovereenkomst Rijk:** SLM Rijk bundelt onderhandelingskracht; teams per leverancier onder meer IBM/Red Hat; Rijk besteedde in 2024 € 230 miljoen aan 8 grote IT-leveranciers. Link: `[https://www.ictmagazine.nl/nieuws/ibm-en-rijksoverheid-sluiten-raamovereenkomst-voor-software](https://www.ictmagazine.nl/nieuws/ibm-en-rijksoverheid-sluiten-raamovereenkomst-voor-software)`
34. **IBM persruimte (13 oktober 2026) — Framework agreement SLM Rijk:** Meerjarige IBM-framework agreement voor on-premise software en IBM Technology Expert Labs. Link: `[https://ncee.newsroom.ibm.com/framework-agreement](https://ncee.newsroom.ibm.com/framework-agreement)`
35. **Techzine (oktober 2026) — IBM en Rijksoverheid akkoord on-prem:** Raamwerk ging 1 oktober in; geen SaaS/hardware; externe technologieaanbieders via IBM meegeleverd. Link: `[https://www.techzine.nl/nieuws/applications/582729/ibm-en-rijksoverheid-sluiten-meerjarig-akkoord-voor-on-prem-software](https://www.techzine.nl/nieuws/applications/582729/ibm-en-rijksoverheid-sluiten-meerjarig-akkoord-voor-on-prem-software)`

---

## 6. Bronnen — IBM/Red Hat/Kyndryl-conglomeraatlijn

36. **Reuters/CNBC (juli 2019):** IBM sluit $ 34 miljard-overname Red Hat; hoofdkantoor blijft Raleigh, NC (VS). Link: `[https://www.cnbc.com/2019/07/09/ibm-closes-its-34-billion-acquisition-of-red-hat.html](https://www.cnbc.com/2019/07/09/ibm-closes-its-34-billion-acquisition-of-red-hat.html)`
37. **SEC — IBM Investor Briefing 2021:** Kyndryl koopt ~$ 2 miljard/jaar aan IBM-goederen; Red Hat/Cloud Paks in IBMs hybridcloudmodel. Link: `[https://www.sec.gov/Archives/edgar/data/51143/000155837021012961/ibm-20211004xex99d1.htm](https://www.sec.gov/Archives/edgar/data/51143/000155837021012961/ibm-20211004xex99d1.htm)`
38. **CRN — Kyndryl-CEO Schroeter:** Kyndryl blijft lange tijd IBMs grootste klant; richt zich post-spin-off op Azure/AWS/GCP. Link: `[https://www.crn.com/news/managed-services/kyndryl-ceo-martin-schroeter-we-are-exiting-the-influence-of-ibm/6](https://www.crn.com/news/managed-services/kyndryl-ceo-martin-schroeter-we-are-exiting-the-influence-of-ibm/6)`
39. **CRN — Red Hat-exec over Kyndryl-spin-off:** Red Hat-neutraliteit tussen IBM en Kyndryl; geen voorkeursbehandeling. Link: `[https://www.crn.com/news/cloud/ibm-red-hat-execs-kyndryl-spin-off-brings-partner-opportunities](https://www.crn.com/news/cloud/ibm-red-hat-execs-kyndryl-spin-off-brings-partner-opportunities)`
40. **Dutch IT Channel (21 januari 2025) — SLM Rijk kiest voor Red Hat:** Quote Timmer: oplossingen "met een duidelijke exit-strategie" en "versterkte digitale autonomie". Link: `[https://www.dutchitchannel.nl/news/589894/slm-rijk-kiest-voor-red-hat](https://www.dutchitchannel.nl/news/589894/slm-rijk-kiest-voor-red-hat)`
41. **LinkedIn-discussie onder Red Hat/ODC-Noord-artikel:** Publiek commentaar: "Red Hat's global headquarters are in… Raleigh, North Carolina, USA" — het Amerikaanse eigendom leeft. Link: `[https://nl.linkedin.com/posts/jaco-monshouwer_odc-noord-building-blocks-for-an-existing-activity-7495013543663140864-Af1h](https://nl.linkedin.com/posts/jaco-monshouwer_odc-noord-building-blocks-for-an-existing-activity-7495013543663140864-Af1h)`

---

## 7. Bronnen — Vakmedia DigiD/Solvinity-dossier

42. **Computable (28 april 2023) — Ferme ingreep Van Huffelen:** Politieke reactie op AcICT-advies. Link: `[https://www.computable.nl/2023/04/28/van-huffelen-zint-op-ferme-ingreep-bij-logius-om-gdi](https://www.computable.nl/2023/04/28/van-huffelen-zint-op-ferme-ingreep-bij-logius-om-gdi)`
43. **iBestuur (mei 2023):** Integratielaag als "bron van problemen en onzekerheden". Link: `[https://ibestuur.nl/overheid-in-transitie/eu-wetgeving/van-huffelen-moet-ingrijpen-bij-ontwikkeling-logius](https://ibestuur.nl/overheid-in-transitie/eu-wetgeving/van-huffelen-moet-ingrijpen-bij-ontwikkeling-logius)`
44. **Computable (19 januari 2026) — Contract Logius–Solvinity loopt af:** Gunning 7 augustus 2020 (perceel 1); voorgangers Equinix en EBPI (t/m 10 november 2020); bestek 48+2×24 maanden; housing bij **ODC RWS/DJI** conform I-Strategie Rijk. Link: `[https://www.computable.nl/2026/01/19/contract-logius-met-solvinity-loopt-dit-jaar-af](https://www.computable.nl/2026/01/19/contract-logius-met-solvinity-loopt-dit-jaar-af)`
45. **Computable — Ook Equinix kan dienstverlening DigiD verstoren:** DigiD draait op **Equinix-datacenter Amsterdam**; ODC RWS/DJI huurt **AM2/AM3**; ODC Noord draait bij **NorthC**; Logius erkent risico Amerikaanse exploitant. Link: `[https://www.computable.nl?p=427801](https://www.computable.nl?p=427801)`
46. **Tweakers — Logius heeft onvoldoende kennis/capaciteit DigiD-beheer:** Staatssecretaris: overdracht kost **6–12 maanden**; Logius kan beheer niet zelf overnemen. Link: `[https://tweakers.net/nieuws/247520/logius-heeft-onvoldoende-kennis-en-capaciteit-om-digid-zelf-te-beheren.html](https://tweakers.net/nieuws/247520/logius-heeft-onvoldoende-kennis-en-capaciteit-om-digid-zelf-te-beheren.html)`
47. **BESTGRANT — Nieuwe aanbesteding DigiD, Kamer bezorgd:** Verslag besloten technische briefing (januari 2026); publicatie nieuwe aanbesteding circa maart; IP-rechten bij Staat; streven eigen technisch beheer op overheidscloud. Link: `[https://www.bestgrant.nl/nieuwe-aanbesteding-digid-in-de-maak-tweede-kamer-blijft-bezorgd](https://www.bestgrant.nl/nieuwe-aanbesteding-digid-in-de-maak-tweede-kamer-blijft-bezorgd)`
48. **Constable.blog — Feitelijke Analyse DigiD/Solvinity/Kyndryl (april 2026):** Rollenmatrix: applicatie/data eigendom Staat; Solvinity uitsluitend infrastructuurlaag; welk specifiek ODC is nooit openbaar gemaakt; raming € 28 miljoen, kostenoverschrijding. Link: `[https://constable.blog/wp-content/uploads/DigiD--Solvinity--Kyndryl-%E2%80%94-Feitelijke-Analyse-april-2026.pdf](https://constable.blog/wp-content/uploads/DigiD--Solvinity--Kyndryl-%E2%80%94-Feitelijke-Analyse-april-2026.pdf)`
49. **Hackedemia — De sleutelhouder:** Geen nationaliteitseis uiteindelijke eigenaar (Europees recht); economisch eigendom Solvinity sinds 2014 Brits (Vitruvian Partners); UBO-controle 2020 niet publiek bekend. Link: `[https://hackedemia.nl/brief/de-sleutelhouder](https://hackedemia.nl/brief/de-sleutelhouder)`
50. **LinkedIn Scherpenisse — Wanneer is een Nederlands bedrijf Nederlands?:** Eigendomsgeschiedenis Solvinity 2014–2020 ("polderbedrijf → private equity asset"). Link: `[https://nl.linkedin.com/pulse/wanneer-een-nederlands-bedrijf-ronald-scherpenisse-y11ue](https://nl.linkedin.com/pulse/wanneer-een-nederlands-bedrijf-ronald-scherpenisse-y11ue)`
51. **iBestuur — Solvinity en de illusie van Nederlands eigenaarschap:** Eisen aanbesteding 2020: data in NL/ODC's, Nederlands recht — geen eigendomseis. Link: `[https://ibestuur.nl/markt-en-overheid/inkoop-en-aanbesteding/solvinity-en-de-illusie-van-nederlands-eigenaarschap](https://ibestuur.nl/markt-en-overheid/inkoop-en-aanbesteding/solvinity-en-de-illusie-van-nederlands-eigenaarschap)`
52. **Solvinity-bedrijfsprofiel (Crunchbase/Tavily):** Amersfoort; investeerder Vitruvian Partners (PE-ronde 17-7-2014); overname door Kyndryl; Securify B.V. overgenomen 2021. Link: `[https://tavily.com/knowledge/company/UjajOJMnOv3X](https://tavily.com/knowledge/company/UjajOJMnOv3X)`
53. **Vertex Legal (LinkedIn):** Juridische duiding overnameverbod onder Telecommunicatiewet hoofdstuk 14a. Link: `[https://nl.linkedin.com/posts/vertex-legal-b-v_transacties-investeringstoetsing-ondernemingsrecht-activity-7534295792891613185-XBrb](https://nl.linkedin.com/posts/vertex-legal-b-v_transacties-investeringstoetsing-ondernemingsrecht-activity-7534295792891613185-XBrb)`
54. **Telecompaper (14 oktober 2026) — Kyndryl aanvaardt verbod op overname Solvinity:** Formele bevestiging dat Kyndryl berust in het overnameverbod onder artikel 14a.4 lid 1 Telecommunicatiewet. Kenmerk: Artikel-ID `1585648` (`telecompaper.com`)
55. **Logius — Stand van de uitvoering 2023:** Impact AcICT-advies; bestuurlijke driehoek BZK–Logius. Link: `[https://www.logius.nl/over-ons/onze-organisatie/logius-rapporteert/stand-van-de-uitvoering-2023](https://www.logius.nl/over-ons/onze-organisatie/logius-rapporteert/stand-van-de-uitvoering-2023)`
56. **Vacature KOOP-migratie (freep.nl):** Onafhankelijke bevestiging: SP = "Docker/Kubernetes-platform op basis van OpenShift". Link: `[https://www.freep.nl/opdracht/senior-net-devops-engineer](https://www.freep.nl/opdracht/senior-net-devops-engineer)`

---

## 8. Niet-geverifieerd / openstaand

* **Interne veiligheidsanalyse november 2025 (Logius-CPO Pieter van Oordt):** "technisch niet volledig af te sluiten voor de beheerleverancier" — bestaan op hoofdlijnen bevestigd via Kamerbrieven en vakmedia; integrale tekst is vertrouwelijk.
* **CISO-kwetsbaarhedenscan eind 2025:** Vier geprioriteerde maatregelen; DigiD had er drie uitgevoerd — integrale tekst niet openbaar.
* **AV-102/AV-403-details:** Test/productie-scheiding, deny-by-default en "uitbraak naar kernel"-afsluiting — inhoudelijk plausibel via de aansluitvoorwaarden; specifieke AV-nummering is niet openbaar beschikbaar (besloten afnemersdocumentatie).
* **Datumdiscrepantie overnameverbod:** Eerdere werknotitie: 25 mei; Logius/Dutch IT Channel/Telecompaper: **26 mei 2026** → overheidsdatum leidend.
* **BIO 2-toets Red Hat OpenShift ("82 van 95 maatregelen"):** Het bestaan van BIO2 (v1.3, Staatscourant 5-3-2026) en Red Hats BIO-claims zijn geverifieerd; de specifieke toets met de 82/95-uitslag is niet publiek teruggevonden.
* **Datering MARRH:** Rijksoverheid.nl: ondertekend **14 januari 2025**; eerdere boom noemde 20 januari; Computable berichtte 21 januari. Overheidsdocument leidend: 14 januari 2025.
* **ICTU Quality Time-verwijzing (`GitHub #12093`):** Niet gecontroleerd.

---

## 9. Betrokkenen, bedrijven en tenders (compact)

### 9.1 Overheidskant

* **BZK & Logius:** Opdrachtgever en eigenaar van Logius en DigiD (applicatiebeheer, eigenaar IP-rechten).
* **Economische Zaken (EZ) / Staatssecretaris voor Digitale Economie en Soevereiniteit & Bureau Toetsing Investeringen (BTI):** Bevoegd voor de investeringstoetsing en het overnameverbod op grond van hoofdstuk 14a van de Telecommunicatiewet (Wet ongewenste zeggenschap telecommunicatie).
* **Overige publieke actoren:** Algemene Rekenkamer (rapport *Een schat aan gegevens*, 2 december 2026) · AcICT (2023; 2025 niet geverifieerd) · Tweede Kamer (Kamervragen 764, debat, besloten briefing januari 2026, plenair debat december 2026) · Belastingdienst/CTO Office — **SLM Rijk IBM & Red Hat** (MARRH master agreement, 14-1-2025; raamovereenkomst IBM oktober 2026) · DJI + RWS (ODC RWS/DJI) · **Nationale Politie**, **Openbaar Ministerie (OM) & JenV**, **De Rechtspraak** en **gemeenten** (onder meer **gemeente Amsterdam**) · OCW/DUO, CJIB e.a. (afnemers ODC Noord) · Privacy Company (DPIA).

### 9.2 Marktpartijen

* **Solvinity:** PICARD: bouw + technisch beheer sinds november 2020; ook directe dienstverlener voor Politie, OM/JenV en onder meer gemeente Amsterdam.
* **Vitruvian Partners:** Brits private-equityfonds, economisch eigenaar van Solvinity sinds 17 juli 2014.
* **Kyndryl, Inc.:** Voorgenomen overnemer (VS), spin-off van IBM (2021); overname verboden door EZ/BTI op 26 mei 2026 en door Kyndryl aanvaard op 14 oktober 2026.
* **Equinix:** AM2/AM3 Amsterdam = fysieke housing van ODC RWS/DJI; tevens beheerder Koppelnet Publieke Sector (KPS) binnen Diginetwerk sinds december 2019; vroeger DigiD-dienstverlener.
* **EBPI:** Voorganger voor infrastructuurbeheer tot november 2020.
* **KPN & NorthC:** KPN bouwde ODC Noord (tender 2012); NorthC is fysieke host van ODC Noord in Groningen.
* **Red Hat / IBM:** Commercieel OpenShift Container Platform onder het Standaard Platform en ODC-Noord sinds 2018; overname Red Hat door IBM voor $ 34 miljard op 9 juli 2019.
* **Securify B.V.:** Overgenomen door Solvinity in 2021.

### 9.3 Tenders en contracten

1. **Uitbesteden Infrastructuurdiensten en SIEM/SOC (gepubliceerd 8 juli 2019):** Perceel 1 gegund aan Solvinity; getekend 7 augustus 2020; looptijd 48 maanden + 2×24 maanden; verlengd tot en met 5 augustus 2028.
2. **Bouw ODC Noord (2012):** Gegund aan KPN; looptijd 10 jaar + 2×5 jaar.
3. **Datacentertender RWS + DJI (circa 2012):** Colocatie bij Equinix AM2/AM3 in Amsterdam.
4. **Wijzigingsovereenkomst KOOP-hosting (november 2024, TenderNed 359143):** Migratie naar ODC Noord / Standaard Platform.
5. **MARRH — Red Hat Master Agreement SLM Rijk (14 januari 2025; voorloper augustus 2023):** Meerjarige rijksbrede overeenkomst via CTO Office Belastingdienst.
6. **IBM, Red Hat & SAP licentie-expertise (TenderNed 440935):** Openbaar raamwerk voor licentie-expertise bij SLM Rijk.
7. **Framework agreement IBM–SLM Rijk (ingegaan 1 oktober 2026):** Meerjarig akkoord voor on-premise IBM-software en IBM Technology Expert Labs.
8. **Nieuwe aanbesteding DigiD-platformbeheer onder ADV:** Vervolgaanbesteding onder de Aanbestedingswet op het gebied van defensie en veiligheid (publicatie aangekondigd na kamerbriefing januari 2026).

---

## 10. Timeline (geverifieerde feiten)

* **2012:** KPN wint tender ODC Noord; parallelle tender RWS+DJI leidt tot huisvesting bij Equinix AM2/AM3.
* **17 juli 2014:** Vitruvian Partners wordt private-equity-eigenaar van Solvinity (economisch eigendom Brits).
* **2016:** ODC-Noord community cloud live (IaaS).
* **2018:** ODC-Noord containerplatform gaat draaien op Red Hat OpenShift.
* **8 juli 2019:** Publicatie Europese tender Infrastructuur & SIEM/SOC door Logius.
* **9 juli 2019:** IBM sluit de $ 34 miljard-overname van Red Hat (hoofdkantoor Raleigh, VS).
* **December 2019:** Equinix Managed Services neemt het beheer van het Koppelnet Publieke Sector (KPS) binnen Diginetwerk over (twee Amsterdamse IBX-datacenters).
* **7 augustus 2020:** Gunning perceel 1 aan Solvinity; operationele start circa 1 november 2020.
* **2021:** Solvinity neemt Securify B.V. over; Kyndryl wordt afgesplitst van IBM.
* **Februari 2022:** Logius Standaard Platform meldt `CVE-2022-0567` bij Red Hat (ovn-kubernetes); opgelost in OpenShift 4.9 via `RHSA-2022:1158`.
* **24 april 2023:** AcICT-advies: zelfgebouwde maatwerk-integratielaag rond PICARD/LPC is "te risicovol".
* **Augustus 2023:** Eerste afspraken SLM Rijk ↔ IBM/Red Hat; SLM-pagina gepubliceerd.
* **29 november 2024:** Wijzigingsovereenkomst KOOP (ODC Noord/SP, connectiviteit ODCN ↔ Solvinity).
* **14 januari 2025:** MARRH master agreement getekend tussen SLM Rijk en Red Hat.
* **Mei 2025:** DPIA Red Hat OpenShift (Privacy Company): "alle lichten op groen"; publicatie *Financieel Jaarverslag van het Rijk 2024* (`2025Z08666`, € 80,5 miljoen inkooponrechtmatigheden bij Logius).
* **1 juli 2025:** Logius meldt aansluiting van alle vier formele ODC's (ODC-Noord, ODC Belastingdienst, ODC-SSC-ICT, ODC-DJI/RWS) op de RON-backbone.
* **19 december 2025:** Beantwoording Kamervragen nr. 764 (`ah-tk-20252026-764`).
* **5 maart 2026:** Publicatie BIO2 v1.3 in de Staatscourant.
* **26 mei 2026:** Overname van Solvinity door Kyndryl verboden door EZ/BTI op grond van Telecommunicatiewet hoofdstuk 14a (`artikel 14a.4 lid 1 Twc`).
* **29 juni 2026:** Publicatie adviesrapport *Op Weg naar Weerbare Virtualisatie* (Digitale Overheid).
* **1 september 2026:** Publicatie PGDI *ADR-bundel v0.9*.
* **1 / 13 oktober 2026:** IBM-framework agreement met SLM Rijk treedt in werking (1 oktober) en wordt gepubliceerd (13 oktober).
* **14 oktober 2026:** Kyndryl berust formeel in het overnameverbod (*Telecompaper* `1585648`, `artikel 14a.4 lid 1 Twc`).
* **2 december 2026:** Algemene Rekenkamer publiceert rapport *Een schat aan gegevens; Weerbaarheid van overheidsregisters onderzocht* (`2026D62756` / `2026D62757`).
* **5 augustus 2028:** Einde verlengd contract Solvinity–Logius.

---

## 11. Nuancering van de drie stellingen

1. **"Kubernetes ongeschikt voor kritische systemen" — Niet ondersteund.** Het probleem zit in de inrichting: maatwerk-integratielaag plus ontbrekende geteste escrow (configuraties, runbooks, IaC), waardoor een overstap 6–12 maanden kost. Het Standaard Platform (Kubernetes/OpenShift op ODC Noord) heeft juist strikte scheidingen en afsluitbevoegdheden.
2. **"Niet ODC Noord maar ODC DJI/Equinix Amsterdam" — Bevestigd voor DigiD/PICARD.** Het Logius-platform zit in ODC RWS/DJI ("ODC Amsterdam"), gehuurd bij Equinix (AM2/AM3). Equinix vervult tevens een centrale rol als hostinglocatie van het Koppelnet Publieke Sector (KPS) binnen Diginetwerk. ODC Noord geldt voor het Standaard Platform en KOOP. Kanttekening: Logius heeft het specifieke ODC zelf nooit formeel openbaar gemaakt.
3. **"Schandaal ernstiger dan DigiNotar" — Niet gestaafd qua inbraak.** Geen aangetoonde inbraak, DigiD functioneert stabiel. Wel werd de parallel met DigiNotar expliciet getrokken door Evelyn Austin (Bits of Freedom) tijdens het rondetafelgesprek in de Tweede Kamer op 27 januari 2026, waarbij de focus lag op de kwetsbaarheid van het publieke vertrouwen en de ketenafhankelijkheden. Wél zijn er ernstige tekortkomingen in regie, escrow/exit, inkooprechtmatigheid en het (aanvankelijk) niet delen van de veiligheidsanalyse met de Kamer.

---

## 12. Slotobservatie: de derde Amerikaanse schakel

### 12.1 Kerninzichten infrastructuur en context

* **Datacenterlocaties & Netwerk-backbone:** DigiD/PICARD is fysiek gehuisvest in ODC RWS/DJI op de Equinix-datacenters (AM2/AM3) in Amsterdam. De overheidsdatacenters (ODC's) zijn onderling en met rijksdiensten verbonden via de RON-backbone, waarbij Equinix ook dient als centraal knooppunt voor het Koppelnet Publieke Sector (KPS) binnen Diginetwerk.
* **Kubernetes & OTAP-scheiding (beleid vs. commerciële laag):** Het Logius Standaard Platform (op ODC Noord) maakt gebruik van een Kubernetes/OpenShift-architectuur waarin strikte OTAP-scheiding (Ontwikkel, Test, Acceptatie, Productie), namespace-isolatie en geautomatiseerde deployment-controles zijn ingeregeld. Tegelijk bestaat een duidelijke spanning tussen de formele beleidstaal ("open source", "vendor lock-in voorkomen") en het feitelijke gebruik van het commerciële *Red Hat OpenShift Container Platform* (aangetoond via `CVE-2022-0567` / `RHSA-2022:1158` en de MARRH-overeenkomst).
* **Context DigiNotar-vergelijking:** De in de Tweede Kamer gemaakte vergelijking met DigiNotar is gericht op de kwetsbaarheid van het maatschappelijk vertrouwen en ketenafhankelijkheden bij de uitbesteding van kritiek beheer. Technisch is de situatie onvergelijkbaar: bij DigiD is geen sprake van een inbraak of het valideren van valse certificaten, en de dienst blijft technisch stabiel functioneren.

### 12.2 Het volledige Amerikaanse spoor onder de Nederlandse digitale overheid

1. **Equinix (VS):** Fysieke housing van ODC RWS/DJI (DigiD/PICARD) en beheer van het Koppelnet Publieke Sector (KPS).
2. **Kyndryl (VS):** Voorgenomen eigenaar van beheerder Solvinity (verboden door EZ/BTI op 26 mei 2026; aanvaard door Kyndryl op 14 oktober 2026); economisch eigendom sinds 2014 bij Brits PE (Vitruvian).
3. **Red Hat / IBM (VS):** Commerciële OpenShift-onderlaag van het Standaard Platform en ODC-Noord, sinds 2025 via de MARRH master agreement; ondanks de kritiek verlengde het Rijk de IBM-relatie in oktober 2026 juist met een nieuw framework agreement.

De overheid toetst dit spoor actief (DPIA "alle lichten op groen", BIO2, soevereiniteitsclaims Red Hat, Rekenkamer-onderzoek naar overheidsregisters), maar de paradox blijft: elke "soevereine" oplossing (Standaard Platform, toekomstige overheidscloud) rust zelf op Amerikaans eigendom — een laag die in het Solvinity-debat nauwelijks is getoetst.

---

## 13. De mythe van het gesloten systeem: schijnbare isolatie versus feitelijke uitwisselingen

De claim dat de Nederlandse digitale overheid (inclusief DigiD/PICARD en het Logius Standaard Platform binnen ODC Noord) op operationeel, netwerk- en softwareniveau een volledig "gesloten" of "geïsoleerd" systeem vormt, houdt geen stand wanneer deze getoetst wordt aan de feitelijke architectuur en internationale standaarden. Hoewel de fysieke hosting plaatsvindt in aangewezen datacenters (zoals ODC Noord en ODC RWS/DJI bij Equinix), is de operationele realiteit een doorlopende keten van afhankelijkheden en uitwisselingen met externe, commerciële en buitenlandse entiteiten.

### 13.1 Feitelijke uitwisselingen per domein

1. **Operationele & Beheersmatige Uitwisseling:** Het technische beheer van de infrastructuur is uitbesteed aan externe partijen (zoals Solvinity voor PICARD). Door het ontbreken van geteste Infrastructure as Code (IaC) en volledige technische afsluitbevoegdheid kunnen beheerleveranciers niet effectief worden geïsoleerd.
2. **Netwerk- & Telecommunicatie-uitwisseling:** Koppelvlakken en netwerk-backbones (zoals KPS binnen Diginetwerk en de RON-backbone) lopen via commerciële knooppunten (Equinix AM2/AM3), waarmee het dataverkeer fysiek en logisch gekoppeld is aan bredere netwerkinfrastructuren.
3. **Software- & Upstream-uitwisseling:** Het Standaard Platform rust op commerciële enterprise-software (Red Hat OpenShift / IBM). Upstream-ontwikkeling, beveiligingspatches (zoals de afhandeling van `CVE-2022-0567`) en telemetry vereisen een continue interactie met externe ecosystemen.
4. **Juridische & Zeggenschapsuitwisseling:** Zeggenschapsstructuren van leveranciers (zoals de overnamepoging door Kyndryl en het economisch eigendom bij Vitruvian Partners) brengen de infrastructuur binnen het bereik van buitenlandse wetgeving (zoals de U.S. CLOUD Act), ongeacht de fysieke opslaglocatie.

### 13.2 Vijf toetsingsstellingen van de geslotenheidsclaim (G1 t/m G5)

* **G1 — Fysieke scheiding garandeert logische isolatie:**
* **Status:** Weerlegd. Hosting in een ODC voorkomt geen uitbraken of misconfiguraties op netwerk- en autorisatieniveau. Feitelijke netwerkkoppelingen via Equinix en KPS doorbreken de fysieke perimeter.
* **Normering:** OWASP Top 10 `A05:2021` (*Security Misconfiguration*) & OWASP API Security `API1:2023` (*BOLA*).


* **G2 — OpenShift/Kubernetes op ODC Noord draait als autonoom "open source" eiland:**
* **Status:** Weerlegd. De commerciële onderlaag vereist updates, licentievalidatie en upstream CVE-afhandeling via Red Hat/IBM (Raleigh, VS), gecontracteerd via SLM Rijk (MARRH).
* **Normering:** OWASP Top 10 `A06:2021` (*Vulnerable and Outdated Components*) & OWASP SAMM (*Software Supply Chain Integrity*).


* **G3 — Beheerleveranciers hebben geen technische toegang tot de data of applicatie-kernel:**
* **Status:** Weerlegd. Zoals vastgesteld door Logius-CPO Van Oordt is het platform technisch niet volledig af te sluiten voor de beheerleverancier, wat leidt tot potentiële data-exfiltratie en beheerdersovername.
* **Normering:** OWASP API Security `API3:2023` (*Broken Object Property Level Authorization*) & IETF `RFC 7519` (*JSON Web Token Security*).


* **G4 — E-mail- en authenticatiekoppelvlakken van de overheid zijn afgeschermd van internet-spoofing:**
* **Status:** Weerlegd / Kwetsbaar. Zonder strikte geautomatiseerde DMARC-reject policy, DANE/DNSSEC en Null MX op alle koppelvlakken blijft de keten kwetsbaar voor spoofing en downgrade-aanvallen (STRIPTLS).
* **Normering:** IETF `RFC 7489` (DMARC), `RFC 7208` (SPF), `RFC 6376` (DKIM), `RFC 7505` (Null MX), `RFC 7672` (DANE) & `RFC 4033–4035` (DNSSEC).


* **G5 — Contractuele en juridische afspraken waarborgen dat data buiten bereik van buitenlandse jurisdictie blijven:**
* **Status:** Weerlegd. Buitenlandse moedermaatschappijen (bijvoorbeeld via CLOUD Act) kunnen juridisch worden gedwongen toegang te verlenen, ongeacht de locatie van de ODC's in Nederland of contractuele boetebepalingen.
* **Normering:** BIO2 Governance & Digital Sovereignty Frameworks.



---

## 14. E-mailconfiguraties en mailbeveiliging

Binnen het overheidsdomein en het beheer van kritieke infrastructuren spelen e-mailconfiguraties (zoals SPF, DKIM, DMARC, DANE en DNSSEC) een cruciale rol in het voorkomen van spoofing en phishing. Foutieve of onvolledige configuraties in e-mailvoorzieningen kunnen leiden tot misleiding van burgers en kwetsbaarheden in het vertrouwensnetwerk.

Voor kritieke voorzieningen en overheidsplatforms geldt dat strikte naleving van de BIO- (waaronder BIO-maatregel 5.14.01 per 1 april 2026) en NCSC-richtlijnen voor mailbeveiliging vereist is, waaronder het afdwingen van een DMARC-policy op `p=reject` (met geaggregeerde `rua`-rapportage en zonder `ruf`-rapportage), het inrichten van DNSSEC/DANE op alle relevante domeinen en het afschermen van geparkeerde domeinen met Null MX (`MX 0 .`) en SPF (`v=spf1 -all`).

---

## 15. Kwetsbare of kwaadwillige integraties

Naast infrastructuur- en hostingrisico's vormen derden-integraties, externe koppelvlakken en custom integratielagen een belangrijk aanvalsoppervlak. Kwetsbare of slecht beheerde integraties kunnen kwaadwillenden toegang bieden tot achterliggende systemen of de integriteit van de dienstverlening aantasten.

Het risico van third-party componenten en integraties vereist continue kwetsbaarhedenscans (SAST/DAST), strikte ketenverantwoordelijkheid (zoals vastgelegd in Logius-aansluitvoorwaarden `AV-009`, `AV-107`, `AV-309`, `AV-310`, `AV-404` en `AV-407`) en transparante audit-trajecten om te voorkomen dat externe afhankelijkheden en ongecontroleerde onderaannemers (zoals het NAFIN/KPN-incident) het niveau van digitale soevereiniteit en veiligheid ondermijnen.

---

## 16. Analyse IETF-standaarden en OWASP-raamwerken

In deze sectie worden de geconstateerde technische afwijkingen en de bestuurlijk-technische kernkloof geanalyseerd aan de hand van internationale IETF-standaarden (RFC's) en OWASP-veiligheidsraamwerken.

### 16.1 Technische afwijkingen per standaard en Logius AV-bepaling

* **E-mailbeveiliging en DNS-standaarden (IETF):**
* **DNSSEC (`RFC 4033–4035` | `AV-301`, `BIO 5.14.01`):** Ontbrekende of onvolledige DNSSEC-ondertekening op e-maildomein- en TLSA-zones stelt de infrastructuur bloot aan DNS cache poisoning en ongeldige DANE-validatie.
* **STARTTLS & DANE/MTA-STS (`RFC 3207`, `RFC 7672`, `RFC 8461` | `AV-301`, `BIO 5.14.01`):** Opportunistische STARTTLS zonder DANE (`TLSA`-records) en/of MTA-STS is vatbaar voor actieve STRIPTLS-downgrade-aanvallen en firewall-stripping.
* **DKIM (`RFC 6376`, `RFC 8301`, `RFC 8463` | `AV-301`, `BIO 5.14.01`, NCSC):** Het nog gebruiken van verouderd `rsa-sha1` (afgeschaft in `RFC 8301`; vereist `rsa-sha256` 2048-bit of `ed25519-sha256`) of onvolledige header-alignment ondermijnt de authenticiteit van mailverkeer.
* **DMARC (`RFC 7489` §12.1–12.2 | `AV-106`, `AV-301`, `BIO 5.14.01`):** Het niet afdwingen van `p=reject` maakt spoofing via gedeelde mail-relays mogelijk. Forensische Failure Reports (`ruf`) worden door het NCSC en Forum Standaardisatie afgeraden wegens datalekrisico van legitieme e-mailinhoud naar derden (wel geaggregeerde `rua` activeren, geen `ruf`).
* **Null MX & SPF (`RFC 7505`, `RFC 7208` | `AV-106`, `AV-301`, `BIO 5.14.01`):** Het ontbreken van Null MX (`MX 0 .`) en strikte SPF (`-all`) op geparkeerde domeinen leidt tot onnodige bezorgpogingen op `A`/`AAAA`-records en domeinspoofing.
* **Dangling CNAME's (`RFC 1034` | `AV-106`, `AV-301`):** Ontbrekende periodieke `internet.nl`-audits en dangling CNAME-records creëren risico op subdomein-overname (*subdomain takeover*).


* **Applicatie-, container- en API-beveiliging (OWASP):**
* **Container-images (`OWASP A06:2021`, `K02`, `CICD-SEC-3` | `AV-009`, `AV-309`):** Publieke container-images zonder lokale proxy/cache en CVE-scanning leiden tot bekende kwetsbaarheden (zoals `CVE-2022-0567`) en ongecontroleerde upstream-afhankelijkheid.
* **Derde-partij operators (`OWASP K02`, `CICD-SEC-8`, `SAMM` | `AV-107`, `AV-404`):** Operator-images en custom integraties zonder eigen validatie brengen het risico van ongecontroleerde code-uitvoering in clusters met zich mee.
* **SAST/DAST, WAF & upload-scanning (`OWASP A05:2021`, `A08:2021`, `ASVS V12` | `AV-309`, `AV-310`):** Het ontbreken van geautomatiseerde poortcontrole en antivirusscanning op uploads verhoogt het aanvalsoppervlak.
* **Toegangs- en functiescheiding (`OWASP A01:2021`, `API1:2023`, `API3:2023`, `K03` | `AV-102`/`AV-403`, `BIO2`):** Niet-afsluitbare beheertoegang op maatwerk-integratielagen (PICARD) vormt een direct beheerders- en datarisico.
* **IaC-escrow en vendor lock-in (`OWASP A04:2021`, `A08:2021`, `SAMM` | `AV-407`, `EU Data Act`):** Het ontbreken van geteste IaC-scripts en runbooks veroorzaakt een overstaptermijn van 6–12 maanden.
* **Logging en ketenautorisatie (`OWASP A05:2021`, `A09:2021`, `CICD-SEC-2/8` | `AV-407`, `Cbw / NIS2`):** Debug-logging in productie en ongecontroleerde onderaannemers (zoals het NAFIN/KPN-incident) ondermijnen auditability en ketenintegriteit.



### 16.2 De Kernkloof: Bestuurlijke regie vs. Technische uitvoering

* **Bestuurlijke perceptie vs. Technische afhankelijkheid:** Waar beleid uitgaat van digitale soevereiniteit en controle via geschreven richtlijnen (zoals de BIO/BIO2 en open-source-ambities), rust de feitelijke uitvoering op commerciële, uitbestede platformlagen en buitenlandse technologie-stacken (Red Hat OpenShift / IBM en externe housing bij Equinix).
* **Escrow en Infrastructure as Code (IaC):** Het ontbreken van volledig geautomatiseerde, overdraagbare en onafhankelijk geteste IaC-scripts en runbooks creëert een feitelijke vendor lock-in, waardoor een beheeroverdracht 6 tot 12 maanden duurt ondanks contractuele overnamemogelijkheden.
* **Ketenverantwoording:** Formele audits en compliance-checklists schieten tekort als er geen sprake is van continue, technische verificatie volgens geautomatiseerde OWASP- en IETF-normen op het niveau van de maatwerk-integratielaag.

---

## 17. Systematische toetsing van de stellingen tegen openbare bronnen

### 17.1 Stelling 1: Kubernetes en PICARD

* **Stelling:** Het gebruik van Kubernetes als containertechnologie is fundamenteel ongeschikt voor kritische overheidsinfrastructuur zoals DigiD/PICARD.
* **Overeenkomsten met bronnen:** De bronnen (onder meer AcICT-advies 2023) bevestigen dat de inrichting rondom PICARD ernstige risico's en beheerproblemen kent, waaronder een hoge mate van complexiteit en een afhankelijkheid van externe beheerpartijen.
* **Afwijkingen van bronnen:** De bronnen wijzen de Kubernetes-technologie zelf niet aan als de oorzaak van de problemen. De kwetsbaarheden zitten in de specifieke maatwerk-integratielaag, het ontbreken van geteste Infrastructure as Code (IaC) en het beheer door leveranciers met buitenlandse zeggenschap. Bovendien gebruikt de overheid Kubernetes (commercieel Red Hat OpenShift op het Standaard Platform) rijksbreed als standaard-onderlaag.

### 17.2 Stelling 2: Datacenterlocaties

* **Stelling:** DigiD en PICARD draaien volledig binnen ODC Noord in Groningen.
* **Overeenkomsten met bronnen:** De overheidsinfrastructuur maakt inderdaad intensief gebruik van ODC Noord voor diverse rijksbrede platforms en diensten, waaronder het Logius Standaard Platform en KOOP-hosting.
* **Afwijkingen van bronnen:** Uit vakmedia en feitelijke analyses blijkt dat DigiD/PICARD niet in ODC Noord is gehuisvest, maar in ODC RWS/DJI, gehuurd bij Equinix in Amsterdam (AM2/AM3). Equinix speelt hierbij ook een sleutelrol als fysieke knoop bij de distributie van het Koppelnet Publieke Sector (KPS) op Diginetwerk. ODC Noord wordt gebruikt voor het Standaard Platform, maar niet als de directe fysieke locatie van de primaire DigiD-omgeving.

### 17.3 Stelling 3: Geschonden richtlijnen en de DigiNotar-vergelijking

* **Stelling:** De situatie rondom DigiD/Solvinity is vergelijkbaar met of ernstiger dan het DigiNotar-schandaal uit 2011.
* **Overeenkomsten met bronnen:** Er is sprake van duidelijke bestuurlijke en contractuele tekortkomingen, zoals inkooponrechtmatigheden, overschrijdingen in governance, gebrekkige exit-strategieën en spanningen rondom buitenlandse zeggenschap en digitale autonomie.
* **Afwijkingen van bronnen:** De DigiNotar-vergelijking gaat inhoudelijk niet op wat betreft een hack: bij DigiNotar was sprake van een daadwerkelijke inbraak en het uitgeven van valse certificaten, wat leidde tot een totale vertrouwensbreuk. Bij DigiD/PICARD is geen sprake geweest van een aangetoonde inbraak of het falen van de authenticatiedienst zelf; DigiD functioneert technisch stabiel. De vergelijking met DigiNotar werd tijdens het rondetafelgesprek in de Tweede Kamer op 27 januari 2026 wel ingebracht door Evelyn Austin (Bits of Freedom) om de potentiële impact op het maatschappelijk en digitaal vertrouwen en de systeemrisico's bij beheerpartijen te onderstrepen.

---

## 18. Media-bronnen, uitgevers en transparantieprofielen

* **Computable:** Onafhankelijk ICT-vakmedium in Nederland, uitgegeven door **Cross / Koninklijke Jaarbeurs B.V.**. Richt zich op nieuws, achtergronden en analyses rondom IT-projecten bij overheid en bedrijfsleven. Combineert een traditionele journalistieke redactiestructuur met commerciële partnercontent, whitepaper-campagnes en de Computable Awards.
* **iBestuur:** Platform voor de digitale overheid, uitgegeven door **Sijthoff Media Groep B.V.** (opgericht door en in eigendom bij Willem Sijthoff). Belicht beleidsmatige, bestuurlijke en maatschappelijke aspecten van i-overheidsprojecten. Werkt met een publieke lijst van kennis-, markt- en mediapartners uit het publieke en private domein, waarbij partnerbijdragen apart worden gelabeld.
* **Techzine & ICT Magazine:** Zakelijke IT-nieuwsplatforms gericht op IT-professionals, beslissers en enterprise-technologie, uitgegeven door **Dolphin Publications B.V.** (Vught, onder leiding van oprichters Coen van Eenbergen en Sander Almekinders, dat in juni 2024 ook ICTMagazine.nl/.be overnam). Publiceren naast redactioneel nieuws ook door leveranciers gefinancierde content-partnerships en duo-interviews (zoals het ingezonden Red Hat-interview over ODC Noord).
* **Platform O:** Kennisplatform voor de publieke sector en maatschappelijke vraagstukken, gedragen door de verenigingen **VOM, VGS en VB** (redactioneel ondersteund door vakblad *Publiek Denken*). Uitdrukkelijk niet-commercieel initiatief zonder commerciële sponsoren.
* **CIO.com (CIO Magazine):** Internationaal vakmedium gericht op IT-directeuren en CIO's, uitgegeven door **FoundryCo, Inc.** (voorheen IDG, overgenomen door Blackstone en in maart 2025 doorverkocht aan private-equityfonds Regent LP). Combineert enterprise-analyses met gelabelde BrandPosts en gesponsord onderzoek.
* **Enreach (Enreach Group):** Europese leverancier van telecom- en cloudoplossingen (eigendom van Waterland Private Equity). Publiceert blogs en whitepapers vanuit commercieel marktperspectief om eigen diensten aan te prijzen.
* **ICTRecht & Ius Mentis:** **ICTRecht** is een commercieel juridisch adviesbureau gespecialiseerd in IT-, privacy- en internetrecht; **Ius Mentis** is het persoonlijke juridische vakblog van ICTRecht-partner mr. ir. Arnoud Engelfriet.
* **Bits of Freedom:** Onafhankelijke Nederlandse non-profit burgerrechtenorganisatie die opkomt voor privacy en digitale vrijheid, gefinancierd door burgerdonaties en transparante bedrijfsdonateurs.
* **Telecom- en Datacenter-vakmedia (Telecompaper, TBM, DataCenterWorks):** **Telecompaper** (opgericht in 2000 door Ed Achterberg; op 12 maart 2026 overgenomen door **VMN media** / Bencis Capital Partners) richt zich op marktdata en juridisch-regelgevende besluiten in de telecomsector. **TBM** (*Telecom Business Magazine*) wordt uitgegeven door **Magenta Communicatie** (Joost Heessels), terwijl **DataCenterWorks** een zelfstandige Nederlandse B2B-vakuitgever is (verbonden met *Business & IT*) gericht op de datacentersector.

---

## 19. Sentimentanalyse van media in verhouding tot hun verdien- en sponsoringsmodellen

### 19.1 Koppeling tussen sponsorrelaties en toon

* **Red Hat / IBM-duo-interviews (Techzine, ICT Magazine, Red Hat Blog):** Artikeleigenaar en inhoud worden sterk gevormd door de partnerrelatie bij Dolphin Publications. De berichtgeving rondom ODC Noord, het Standaard Platform en de MARRH-overeenkomst is overwegend positief tot evangeliserend. Termen als "digitale autonomie", "cloud-agnostisch" en "exit-strategie" worden overgenomen uit de PR-narratieven van de leveranciers, waarbij de juridische afhankelijkheid van de U.S. CLOUD Act en de hoofdkantoorlocatie in Raleigh (VS) niet of nauwelijks kritisch worden geadresseerd.
* **Overheidsgerichte platforms (iBestuur, Computable):** Deze platforms hanteren een scherpe, onderzoekende toon op bestuurlijke en juridische kwetsbaarheden (zoals het overnameverbod op Solvinity, de Equinix AM2/AM3-koppeling, de inkooponrechtmatigheden van € 80,5 miljoen en de AcICT-rapporten), al opereren zij binnen een B2B-ecosysteem waarin IT-vendors en ministeries als partner of adverteerder optreden.
* **Onafhankelijke burgerrechten- en juridische platforms (Bits of Freedom, Hackedemia, Constable.blog, ICTRecht/Ius Mentis):** Tonen een kritische tot waarschuwende toon. Zonder commerciële afhankelijkheid van infrastructuurleveranciers richten zij zich op de principiële spanningen rondom digitaal vertrouwen, de soevereiniteitsillusie en het ontbreken van transparantie bij uitbestedingen.

### 19.2 Drie structurele waarnemingen

1. **Asymmetrie in U.S.-jurisdictiekritiek:** Landelijke en commerciële media belichtten de overname van Solvinity door Kyndryl (VS) als een acuut risico vanwege de BTI-blokkade, maar lieten de structurele afhankelijkheid van Red Hat/IBM (eveneens VS) op het Standaard Platform grotendeels onbelicht.
2. **Doorwerking van B2B-contentpartnerships:** Leveranciersinjecties via casestudies en ingezonden duo-interviews (bijvoorbeeld Red Hat met ODC Noord-functionarissen op *Techzine*) framen Amerikaanse enterprise-software als de 'enabler' van overheidssoevereiniteit. Termen zoals "open source" worden ingezet om commerciële afhankelijkheden af te dekken.
3. **Onafhankelijke nuance in de middenlaag:** Media met een gemengd model (abonnementen, congressen en advertenties, zoals *iBestuur*, *Computable* en *Tweakers*) fungeren als een belangrijke spiegel voor het overheidsdebat, mits redactionele stukken scherp worden onderscheiden van gelabelde partnerbijdragen.

### 19.3 Methodologische kanttekening

Deze sentimentanalyse is gebaseerd op de openbaar beschikbare artikelen, persberichten en sponsoruitschrijvingen uit de periode 2023–2026. Het samenvallen van een partnerrelatie met een positieve toon is geen bewijs van directe redactionele sturing, maar wijst op een structureel ecosysteem-effect.

### 19.4 Telecom- en datacenter-vakmedia: Persberichtreplicatie vs. Onafhankelijke verificatie

* **Persberichtreplicatie in kanaalmedia (Magenta Communicatie / TBM & DataCenterWorks):** Uitgeverijen als **Magenta Communicatie** (*TBM*, dat naast vakbladen ook relatiemagazines en B2B-marketing voor telecom- en ICT-bedrijven maakt) en B2B-datacenterplatforms zoals **DataCenterWorks** (zelfstandig uitgever in nauwe wisselwerking met de datacenterbranche) leunen op B2B-marketing en leveranciersrelaties. Bij *TBM* leidde dit bij de overnameaankondiging van Solvinity tot het ongefilterd overnemen van de leveranciersclaim dat Solvinity al "soevereine cloudoplossingen" bood.
* **Juridisch-regulatoire verificatie (Telecompaper / VMN media):** **Telecompaper** (in maart 2026 overgenomen door **VMN media**, onderdeel van private-equityfonds Bencis Capital Partners) werkt met een abonnementen- en marktonderzoeksmodel dat historisch geworteld is in telecomregulering. Daardoor fungeert het platform als een betrouwbare bron voor het verifiëren van juridische en regelgevende feiten — zoals de formele berusting van Kyndryl in het overnameverbod op 14 oktober 2026 onder artikel 14a.4 lid 1 van de Telecommunicatiewet.

---

## 20. Media-exploitanten, eigendomsstructuren en financiële belangen

* **Sijthoff Media Groep B.V. / Willem Sijthoff (*iBestuur, Binnenlands Bestuur, AG Connect*):** Opgericht door en in eigendom bij media- en vastgoedondernemer Willem Sijthoff (~€ 30 miljoen omzet, ~200 medewerkers). Het verdienmodel steunt op abonnementen, opleidingen, evenementen en publiek-private partnernetwerken.
* **Koninklijke Jaarbeurs B.V. / Cross (*Computable*):** *Computable* valt onder Cross (Koninklijke Jaarbeurs), waarvan Stichting Koninklijke Nederlandse Jaarbeurs enig aandeelhouder is (€ 120,1 miljoen omzet in 2025). Het verdienmodel leunt op vakbeurzen, vastgoedontwikkeling, gesponsorde awards, partnercontent en leadgeneratie.
* **Dolphin Publications B.V. (*Techzine & ICT Magazine*):** Zelfstandige B.V. in Vught onder leiding van oprichters Coen van Eenbergen en Sander Almekinders (nam in juni 2024 *ICTMagazine.nl/.be* over van DNU Media). Haalt omzet uit jaarcontracten en B2B-leadgeneratie (*ContentReveal*) voor ruim 80 IT-leveranciers.
* **VMN media / Bencis Capital Partners (*Telecompaper*):** **Telecompaper** werd op 12 maart 2026 overgenomen door uitgeverij **VMN media** (Zeist), die sinds 2022 in handen is van het Nederlands-Belgische private-equityfonds **Bencis Capital Partners**. Verdienmodel: zakelijke abonnementen, marktonderzoek en events.
* **Magenta Communicatie (*TBM*) & DataCenterWorks:** Zelfstandige Nederlandse B2B-uitgevers voor respectievelijk het telecom-/ICT-kanaal (gecombineerd met B2B-relatiemarketing) en de datacentersector.
* **FoundryCo, Inc. / Blackstone / Regent LP (*CIO.com*):** Het Amerikaanse *CIO.com* (voorheen IDG) werd in 2021 voor $ 1,3 miljard overgenomen door Blackstone en in maart 2025 doorverkocht aan private-equityfonds **Regent LP**; de omzet komt overwegend (55%) uit data en B2B-leadsoftware.
* **Enreach / Waterland Private Equity (*Enreach Group*):** Europese telecom- en UCaaS-aanbieder in handen van **Waterland Private Equity** (~€ 250 miljoen omzet). Blogs en whitepapers dienen als commerciële acquisitie en marketing voor eigen diensten.
* **1848 B.V. & Platform O:** **1848 B.V.** (Lucas Benschop en Guy Hendricks) exploiteert commerciële SaaS-abonnementen (€ 100/maand) voor politieke monitoring, terwijl **Platform O** een non-profitinitiatief is van de verenigingen VOM, VGS en VB (ondersteund door *Publiek Denken*).

---

## 21. Koppelingen Rechtspraak, Openbaar Ministerie, Nationale Politie en gemeenten

De **Rechtspraak**, het **Openbaar Ministerie (OM)**, de **Nationale Politie** en **gemeenten** zijn op drie verschillende niveaus verbonden met de infrastructuur uit dit dossier: via **directe hosting- en beheercontracten bij Solvinity**, via **besloten netwerkkoppelingen** (**Diginetwerk / Koppelnet Publieke Sector (KPS)** en de **RON-backbone**) en via de **Generieke Digitale Infrastructuur (GDI)** van Logius (**DigiD**, **MijnOverheid**, **Digipoort** en **Digikoppeling**).

### 21.1 Overzicht en verbindingsprofiel per organisatie

* **Nationale Politie:**
* **Directe relatie met Solvinity:** Ja — neemt rechtstreeks IT-infrastructuur en een containerplatform af bij Solvinity, waardoor Solvinity een directe beheerrol vervult bij politiesystemen naast de dienstverlening aan Logius.
* **Netwerk- en koppellaag:** Aangesloten op het besloten overheidsnetwerk (**Diginetwerk**); ketensamenwerking met onder meer OM, FIOD en Douane, en onderhevig aan de bredere rijksbrede risico-afweging rond Solvinity.


* **Openbaar Ministerie (OM) & Ministerie van Justitie en Veiligheid (JenV):**
* **Directe relatie met Solvinity:** Ja — directe afnemers van IT-beheer en applicatiehosting bij Solvinity. In maart 2025 polste Vitruvian Partners (eigenaar van Solvinity) zowel Logius als het ministerie van Justitie en Veiligheid voor een mogelijke overname door de Staat, waar de overheid geen gebruik van maakte.
* **Netwerk- en datacenterlaag:** Aangesloten op **Diginetwerk / KPS** en ondergebracht binnen **ODC-DJI/RWS** (colocatie bij **Equinix AM2/AM3**), dat is aangesloten op de **RON-backbone**.

* ## Modelclausule: Ketenbeheersing, Onderaannemers en Directe Intrekbaarheid van Toegangsrechten (Cbw / NIS2 & Logius AV-407)

*Bestemd voor opname in inkoopvoorwaarden, verwerkersovereenkomsten en bestekken voor kritieke overheids-ICT (ter aanvulling op ARBIT en de Logius Aansluitvoorwaarden).*

---

### Artikel X.1 — Voorafgaande schriftelijke toestemming en ketentransparantie

1. **Verbod op ongeautoriseerde onderaanneming:** Het is Opdrachtnemer niet toegestaan zonder voorafgaande, specifieke en schriftelijke toestemming van Opdrachtgever derden — waaronder begrepen onderaannemers, subverwerkers, gelieerde groepsmaatschappijen, externe beheerders en leveranciers van beheerde softwarecomponenten of operator-images — in te schakelen bij de uitvoering van de Overeenkomst of toegang te verlenen tot de infrastructuur, netwerken, broncode of gegevens van Opdrachtgever.
2. **Verplichte informatieverstrekking vooraf:** Een verzoek om toestemming wordt ten minste twintig (20) werkdagen vóór de beoogde inzet schriftelijk ingediend en gaat vergezeld van:
* de volledige statutaire naam, vestigingsplaats, registratienummer en de volledige juridische en economische eigendomsstructuur tot en met de uiteindelijke belanghebbenden (UBO's);
* een opgave van alle toepasselijke rechtsstelsels en eventuele zeggenschap of instructiebevoegdheid vanuit landen buiten de Europese Economische Ruimte (EER), inclusief een beoordeling van mogelijke extraterritoriale gegevensvorderingen of exportbeperkingen in verhouding tot artikel 48 van de Algemene verordening gegevensbescherming (AVG);
* een nauwkeurige afbakening van de werkzaamheden, de fysieke verwerkings- en opslaglocaties en de benodigde technische toegangsrechten;
* bewijsstukken waaruit blijkt dat de beoogde onderaannemer voldoet aan de Baseline Informatiebeveiliging Overheid (BIO2) en de zorgplicht uit de **Cyberbeveiligingswet (Cbw / NIS2)**.


3. **Ketenbeding (*flow-down*):** Opdrachtnemer legt alle verplichtingen uit de Overeenkomst — waaronder deze clausule, de geheimhoudingsplicht, de informatiebeveiligingseisen en de Logius Aansluitvoorwaarden (in het bijzonder `AV-407`) — integraal en schriftelijk op aan iedere goedgekeurde onderaannemer. Opdrachtnemer blijft jegens Opdrachtgever te allen tijde volledig aansprakelijk voor het handelen en nalaten van door hem ingeschakelde derden als betrof het zijn eigen handelen.
4. **Wijzigingen in eigendom of zeggenschap:** Elke voorgenomen wijziging in de eigendoms- of zeggenschapsstructuur van Opdrachtnemer of een goedgekeurde onderaannemer geldt als een nieuwe inschakeling waarvoor voorafgaande schriftelijke toestemming van Opdrachtgever vereist is.

---

### Artikel X.2 — Verplicht en actueel Ketenregister

1. **Inrichting van het Ketenregister:** Opdrachtnemer houdt gedurende de gehele looptijd van de Overeenkomst een centraal, digitaal en machineleesbaar **Ketenregister** bij waarin alle goedgekeurde onderaannemers en ketenschakels volledig en actueel zijn vastgelegd.
2. **Verplichte vastlegging per ketenschakel:** Het Ketenregister bevat per onderaannemer en per individuele medewerker of systeemkoppeling van die onderaannemer ten minste de volgende gegevens:
* naam van de rechtspersoon, vestigingsland, UBO-status en datum van schriftelijke goedkeuring door Opdrachtgever;
* het specifieke systeemonderdeel, cluster, netwerksegment of koppelvlak waarvoor de onderaannemer is geautoriseerd;
* het toegekende autorisatieprofiel op basis van *Role-Based* of *Attribute-Based Access Control* (RBAC/ABAC), inclusief de gebruikte authenticatiemethode, jump-host, API-sleutel of service-account en de omgeving (ontwikkel, test, acceptatie of productie);
* de ingangsdatum en maximale geldigheidsduur van de autorisatie, alsmede de datum en uitkomst van de meest recente periodieke herbeoordeling.


3. **Continue inzage en mutatiemelding:** Opdrachtgever heeft te allen tijde rechtstreekse, actuele inzage in het Ketenregister. Opdrachtnemer verwerkt iedere wijziging in personele inzet, toegangsrechten of ketenrelaties onverwijld in het Ketenregister en meldt wijzigingen in ketenstructuur vooraf aan Opdrachtgever.

---

### Artikel X.3 — Technische isolatie en directe intrekbaarheid van toegangsrechten

1. **Strikt *least privilege* en *Just-in-Time*-toegang:** Toegangsrechten van onderaannemers worden ingericht volgens de principes van *zero trust*, *least privilege* en functiescheiding. Onderaannemers verkrijgen uitsluitend tijdelijke, taakgebonden en vooraf goedgekeurde toegang (*Just-in-Time*) via centraal beheerde identiteits- en toegangsbeheersystemen (IAM/PAM) met hardwarematige multi-factorauthenticatie (MFA).
2. **Uitsluiting van sleutelbeheer en productiedata:** Onderaannemers krijgen onder geen beding beheer- of leestoegang tot cryptografisch sleutelmateriaal (HSM/KMS), PKI-ondertekeningssleutels of niet-versleutelde persoons- en authenticatiegegevens van Opdrachtgever.
3. **Directe technische intrekbaarheid (*Kill-Switch*):** Opdrachtnemer richt de technische infrastructuur, netwerksegmentatie, API-gateways, identiteitsproviders en CI/CD-pijplijnen zodanig in dat zowel Opdrachtgever als Opdrachtnemer ieder toegangsrecht, sessietoken, certificaat of netwerkpad van een onderaannemer zelfstandig, met onmiddellijke ingang — en in ieder geval **binnen vijftien (15) minuten** na een daartoe strekkend besluit — volledig technisch kan blokkeren en intrekken, zonder dat daarvoor medewerking of tussenkomst van de desbetreffende onderaannemer nodig is.
4. **Verbod op schaduwtoegang en debug-logging (`AV-407`):** Conform Logius Aansluitvoorwaarde `AV-407` is het gebruik van gedeelde beheeraccounts, hard-gecodeerde inloggegevens, ongedocumenteerde netwerk- of beheerverbindingen, niet-gevalideerde derde-partij operator-images en debug-logging met gevoelige gegevens in productieomgevingen uitdrukkelijk verboden.

---

### Artikel X.4 — Audit-logging, toezicht en gevolgen van niet-naleving

1. **Onwijzigbare audit-logging:** Alle toegangspogingen, autorisatiewijzigingen en beheerhandelingen van onderaannemers worden automatisch vastgelegd in gecentraliseerde, onwijzigbare (*append-only*) audit-logs die buiten het beheer- en schrijfbereik van de betrokken onderaannemer worden opgeslagen en gedurende de wettelijke bewaartermijn beschikbaar blijven voor forensisch onderzoek en toezicht onder de Cyberbeveiligingswet.
2. **Auditrecht:** Opdrachtgever en door hem aangewezen onafhankelijke auditors of toezichthouders zijn gerechtigd zowel aangekondigd als onaangekondigd de naleving van dit artikel, de juistheid van het Ketenregister en de feitelijke werking van de directe intrekbaarheidsmechaniek (*Kill-Switch*) te toetsen.
3. **Onmiddellijke afsluiting en boete:** Indien blijkt dat een niet-goedgekeurde of niet in het Ketenregister opgenomen onderaannemer toegang heeft gehad tot systemen of gegevens van Opdrachtgever, is Opdrachtnemer zonder nadere ingebrekestelling in verzuim. Opdrachtgever is in dat geval gerechtigd de desbetreffende verbindingen en toegangsrechten onmiddellijk op kosten van Opdrachtnemer te blokkeren. Daarnaast verbeurt Opdrachtnemer een direct opeisbare boete van `[bedrag, bijv. € 50.000]` per overtreding en `[bedrag, bijv. € 5.000]` voor iedere dag dat de overtreding voortduurt, onverminderd het recht van Opdrachtgever op volledige schadevergoeding en ontbinding van de Overeenkomst.

---

### Toelichting bij toepassing in aanbesteding en contractbeheer

* **Aansluiting op Cyberbeveiligingswet (NIS2):** Deze clausule operationaliseert de wettelijke zorgplicht voor beveiliging van de toeleveringsketen (*supply chain security*) door te voorkomen dat leveranciers ongemerkt sub-onderaannemers inschakelen of buitenlandse zeggenschap introduceren zonder voorafgaande risicobeoordeling.
* **Borging van Logius `AV-407` en OWASP `CICD-SEC-2`:** Door het Ketenregister rechtstreeks te koppelen aan centraal IAM/PAM en een geteste *Kill-Switch* binnen 15 minuten, wordt voorkomen dat onderaannemers na afloop van werkzaamheden onopgemerkt toegang behouden (zoals geconstateerd in het NAFIN-incident).
* **Samenhang met exit-escrow:** Combineer deze modelclausule in het contract met een verplichte halfjaarlijkse test waarin Opdrachtgever controleert of intrekking van alle onderaannemersaccounts de continuïteit van het platform ongemoeid laat.


* **De Rechtspraak:**
* **Directe relatie met Solvinity:** Nee (geen directe Solvinity-hosting aangetroffen in openbare stukken).
* **Netwerk-, toegangs- en rechtsprekende rol:** Maakt gebruik van **Diginetwerk** en **PKIoverheid** voor besloten gegevensuitwisseling binnen de overheid en is afhankelijk van **DigiD** (en eHerkenning) voor toegang tot digitale portalen zoals *Mijn Rechtspraak* en *Mijn CBM*. Daarnaast toetsten de rechtbanken Den Haag (`ECLI:NL:RBDHA:2026:12862`) en Rotterdam (`ECLI:NL:RBROT:2026:8586`) in mei en juli 2026 respectievelijk de contractverlenging met Solvinity en het schorsingsverzoek tegen het overnameverbod.


* **Gemeenten:**
* **Directe en indirecte ketenrelatie:** Enkele grote gemeenten — waaronder expliciet de **gemeente Amsterdam** — nemen rechtstreeks hosting- of applicatiediensten af bij Solvinity; alle overige gemeenten zijn indirect verbonden via **Diginetwerk** (voorheen **KPS**, beheerd door Equinix Managed Services), **Gemnet**, **Suwinet** en **Digikoppeling**, en gebruiken **DigiD**, **MijnOverheid** (Berichtenbox, WOZ-inzage) en **Digipoort** (onder de zorgplicht van de **Cyberbeveiligingswet / NIS2** sinds augustus 2026).



### 21.2 Actuele stand in Kamer en Rekenkamer (december 2026)

* **Algemene Rekenkamer — *Een schat aan gegevens* (2 december 2026):** In het rapport *Een schat aan gegevens; Weerbaarheid van overheidsregisters onderzocht* (Tweede Kamerstuk `2026D62756` / `2026D62757`) wijst de Rekenkamer expliciet op de cruciale rol van **Solvinity** in de overheidsinfrastructuur als achtergrond bij het overnameverbod tegen Kyndryl, terwijl netwerkvoorzieningen als **Diginetwerk**, **Digilevering** en **Digimelding** buiten de directe onderzoeksscope van die 23 registers bleven.
* **Afloop beroepstermijn & Kamerdebat (december 2026):** Na de bevestiging van het overnameverbod en de afloop van de beroepstermijn rond de investeringstoets (`2026D63232`) staat het plenaire debat over DigiD en Solvinity op de Tweede Kamer-agenda van december 2026, waarbij de afhankelijkheid van niet alleen Logius, maar ook **Politie, OM, JenV en gemeenten** de totale verwevenheid (met een geraamde contractwaarde van ruim € 100 miljoen) verklaart.

---

## 22. Geconsolideerd overzicht geconstateerde afwijkingen en toetsingsresultaten

* **1. Technologie & Inrichting:**
* *Geconstateerde stelling:* Kubernetes is fundamenteel ongeschikt voor kritische overheidssystemen.
* *Toetsingsresultaat:* **Weerlegd.** Het probleem zit in de maatwerk-integratielaag en ontbrekende geteste IaC/escrow, niet in Kubernetes zelf. Beleidstaal ("open source") wijkt wel af van het feitelijke gebruik van commercieel Red Hat OpenShift (`OWASP SAMM` / Vendor Lock-in; overstaptermijn 6–12 maanden).


* **2. Datacenterlocaties:**
* *Geconstateerde stelling:* DigiD/PICARD draait volledig binnen ODC Noord in Groningen.
* *Toetsingsresultaat:* **Weerlegd.** DigiD staat in ODC RWS/DJI bij Equinix (`AM2`/`AM3`) te Amsterdam; ODC Noord draait KOOP en het Standaard Platform (fysieke perimeter vs. logische isolatie en afhankelijkheid van commerciële netwerkknooppunten zoals KPS).


* **3. Beveiliging & Beheer:**
* *Geconstateerde stelling:* De beheerleverancier kan volledig technisch worden afgesloten van platform en data.
* *Toetsingsresultaat:* **Weerlegd.** Volgens de interne veiligheidsanalyse van Logius-CPO Pieter van Oordt (november 2025) is het platform technisch niet volledig af te sluiten voor beheerleverancier Solvinity (`OWASP A01`, `API3:2023` en `ISO/IEC 27001`).


* **4. Juridisch & Zeggenschap:**
* *Geconstateerde stelling:* Contractuele eisen en serverlocatie in Nederland garanderen dat data buiten buitenlandse jurisdictie blijven.
* *Toetsingsresultaat:* **Weerlegd.** Buitenlandse entiteiten (Kyndryl, Equinix, Red Hat/IBM) vallen onder extraterritoriale Amerikaanse wetgeving (US CLOUD Act, FISA/EO 12333, EAR/OFAC) ongeacht de fysieke hostinglocatie (`AVG art. 48` vs. `US CLOUD Act`; `BIO2` en `Telecommunicatiewet art. 14a.4 lid 1 Twc`).


* **5. Ketenverwevenheid (Justitie, Politie & Gemeenten):**
* *Geconstateerde stelling:* Het Solvinity-risico beperkt zich uitsluitend tot DigiD en MijnOverheid bij Logius.
* *Toetsingsresultaat:* **Weerlegd.** Ook Nationale Politie, OM/JenV en gemeenten (onder meer gemeente Amsterdam) hebben directe hostingrelaties of netwerkkoppelingen (`Diginetwerk/KPS`, `RON-backbone`), zoals mede geduid door de Algemene Rekenkamer op 2 december 2026 (`Cyberbeveiligingswet / NIS2` en ketenafhankelijkheid overheidsregisters `2026D62756`).


* **6. E-mail & Koppelvlakken:**
* *Geconstateerde stelling:* Overheids-e-mailkoppelvlakken zijn volledig afgeschermd tegen spoofing en downgrade.
* *Toetsingsresultaat:* **Weerlegd / Kwetsbaar.** Zonder DMARC `p=reject` (wel `rua`, geen `ruf`), DANE/DNSSEC, actuele DKIM-sleutels en Null MX blijven spoofing en STRIPTLS-downgrades mogelijk (`IETF RFC 7489`, `RFC 7208`, `RFC 8301`, `RFC 7505`, `RFC 7672`, `RFC 4033–4035` en `BIO 5.14.01`).


* **7. Media & Sentiment:**
* *Geconstateerde stelling:* Vakmedia bieden een onafhankelijke en kritische blik op platformleveranciers.
* *Toetsingsresultaat:* **Genuanceerd.** B2B-partnerships, private-equitybelangen en gesponsorde duo-interviews leiden tot ongefilterde PR-framing bij commerciële tech-titels en een scherpe asymmetrie in kritiek op Amerikaanse zeggenschap (Solvinity/Kyndryl vs. Red Hat/IBM).
* De hardening-checklist is bijgewerkt met vier nieuwe controlepunten onder de categorie **Cryptografie, Jurisdictie & Exit-Escrow**, gericht op exclusief sleutelbeheer door de Staat (ter mitigatie van het wetsconflict tussen AVG artikel 48 en de US CLOUD Act), onafhankelijke herbouwtesten vanuit IaC-escrow en strikte voorafgaande autorisatie en intrekbaarheid voor onderaannemers.

## Aanbestedings- en Contractpakket ADV: DigiD-Platformbeheer (post-5 augustus 2028)

Dit pakket vertaalt alle architectuur-, jurisdictie-, IETF-, OWASP- en ketenafwijkingen uit Versie 4 van het *Dossier Logius, Solvinity & DigiD (2023–2026)* naar juridisch en technisch afdwingbare **knock-out-eisen** (Deel I), **kwalitatieve gunningscriteria** (Deel II) en **exit- en escrowclausules** (Deel III) voor de nieuwe aanbesteding onder de **Aanbestedingswet op het gebied van defensie en veiligheid (ADV)** ter vervanging van het per 5 augustus 2028 aflopende contract.

---

## Deel I — Harde Knock-out-eisen (Minimumeisen / Uitsluitingsgronden)

Inschrijvers dienen aantoonbaar en onvoorwaardelijk aan alle onderstaande zestien minimumeisen te voldoen. Het niet voldoen aan één of meer van deze eisen leidt tot directe uitsluiting van de aanbestedingsprocedure.

### 1.1 Jurisdictie, Zeggenschap & Fysieke Housing

* **KO-1 — Volledige EER-zeggenschap en uitsluiting van extraterritoriale wetgeving:**
De opdrachtnemer, haar statutair bestuurders, haar uiteindelijke belanghebbenden (UBO's), haar onderaannemers, de ingeschakelde datacenterexploitanten en de leveranciers van de onderliggende platform- en virtualisatiesoftware zijn uitsluitend gevestigd binnen de Europese Economische Ruimte (EER) en staan niet onder directe of indirecte zeggenschap, eigendom of instructiebevoegdheid van een entiteit buiten de EER. Entiteiten die zijn onderworpen aan extraterritoriale wetgeving die verplicht tot gegevensoverlegging, toegang of opschorting van licenties en beveiligingsupdates in strijd met artikel 48 van de Algemene verordening gegevensbescherming (AVG) — waaronder de *US CLOUD Act*, *FISA Section 702*, *Executive Order 12333* of Amerikaanse export- en sanctieregels (*EAR / OFAC*) — zijn in alle ketenlagen uitgesloten (opheffing van het wetsconflict uit stellingen J1–J3 en eliminatie van de drie Amerikaanse ketenschakels).
* **KO-2 — Fysieke huisvesting binnen overheidsdatacenters (ODC's) onder EER-jurisdictie:**
Alle primaire productieomgevingen, back-upvoorzieningen, uitwijklocaties en netwerkknooppunten bevinden zich fysiek in Nederland binnen aangewezen overheidsdatacenters (ODC's) of colocatiefaciliteiten waarvan zowel de Nederlandse exploitant als de uiteindelijke moedermaatschappij volledig onder EER-jurisdictie valt. Colocatie bij of netwerkroutering via datacenters met een niet-EER-moedermaatschappij (zoals voorheen bij Equinix AM2/AM3 en het Koppelnet Publieke Sector) is uitgesloten.
* **KO-3 — Voorafgaande goedkeuring bij wijziging van eigendom of zeggenschap:**
Elke voorgenomen wijziging in de juridische of economische eigendomsstructuur van de opdrachtnemer of een goedgekeurde ketenpartner (inclusief participaties door private-equityfondsen, zoals voorheen bij Vitruvian Partners) vereist voorafgaande schriftelijke toestemming van de Staat (Ministerie van BZK / Logius) en een voorafgaande veiligheidstoetsing op grond van hoofdstuk 14a van de Telecommunicatiewet en de ADV.
* **KO-4 — Exclusief cryptografisch sleutelbeheer bij de Staat (HYOK / HSM):**
Alle cryptografische sleutels (*Hold Your Own Key* / HYOK via FIPS 140-3 Level 3 of gelijkwaardige EER-gecertificeerde Hardware Security Modules) en alle PKIoverheid-ondertekeningssleutels voor SAML-tokens, OIDC-assertions en versleuteling (*in-transit* en *at-rest*) berusten fysiek en logisch exclusief bij Logius. De beheerleverancier en eventuele onderaannemers hebben technisch noch organisatorisch toegang tot sleutelmateriaal of niet-versleutelde persoons- en authenticatiegegevens.

### 1.2 Architectuur, Standaardisatie & Afsluitbaarheid

* **KO-5 — Verbod op gesloten maatwerk-integratielagen en commerciële platform-lock-in:**
De platformarchitectuur wordt opgebouwd uit open, gestandaardiseerde en cloud-agnostische componenten zonder gesloten maatwerk-integratielagen (herstel van het AcICT-advies van 24 april 2023 rond PICARD) en zonder verplichte commerciële enterprise-distributies met niet-EER-afhankelijkheid (herstel van de commerciële Red Hat OpenShift / IBM-onderlaag). Alle gebruikte platformcomponenten voldoen aan het *pas-toe-of-leg-uit*-beleid van het Forum Standaardisatie.
* **KO-6 — Directe technische afsluitbaarheid (*Kill-Switch* binnen 15 minuten):**
De infrastructuur, identiteitsproviders en toegangsbeheersystemen (IAM/PAM met hardwarematige multi-factorauthenticatie en tijdelijke *Just-in-Time*-autorisaties zonder permanente beheeraccounts) zijn zodanig ingericht dat Logius zelfstandig — en zonder medewerking van de opdrachtnemer — binnen **vijftien (15) minuten** alle technische toegangen, sessietokens, certificaten en netwerkverbindingen van de beheerleverancier kan afsluiten zonder verstoring van de eindgebruikersdienstverlening (herstel van OWASP `A01:2021`, `API3:2023` en de interne veiligheidsanalyse van november 2025).
* **KO-7 — Volledig declaratieve *Infrastructure as Code* (100% IaC):**
De volledige infrastructuur-, netwerk-, cluster- en beveiligingsconfiguratie is vastgelegd in versiebeheerde, reproduceerbare en leveranciersonafhankelijke *Infrastructure as Code* (IaC) en geautomatiseerde runbooks. Handmatige configuratiewijzigingen buiten geautomatiseerde CI/CD-pijplijnen zijn op acceptatie- en productieomgevingen technisch geblokkeerd (herstel van OWASP `A04:2021` en `SAMM`).
* **KO-8 — Strikte OTAP-, namespace- en kernscheiding (`AV-102`, `AV-403` & `AV-407`):**
Tussen Ontwikkel-, Test-, Acceptatie- en Productieomgevingen (OTAP) en tussen afzonderlijke afnemers en diensten geldt een strikte logische en netwerkscheiding op basis van *deny-by-default* en harde isolatie tegen container- of kerneluitbraak (conform Logius Aansluitvoorwaarden `AV-102` en `AV-403`). Alle beheerhandelingen worden real-time vastgelegd in gecentraliseerde, onwijzigbare (*append-only*) audit-logs buiten schrijfbereik van de beheerleverancier (`AV-407`).

### 1.3 Verplichte IETF- & E-mailbeveiligingsstandaarden (BIO 5.14.01 & AV-301)

* **KO-9 — Volledige DNSSEC-ondertekening en DANE/TLSA-afdwinging:**
Alle betrokken e-maildomein- en TLSA-zones zijn volledig ondertekend met DNSSEC (`IETF RFC 4033–4035`) en dwingen versleuteld transport af via STARTTLS met DANE (`RFC 3207`, `RFC 7672`) en/of MTA-STS (`RFC 8461`), zodat actieve STRIPTLS-downgrade-aanvallen en DNS cache poisoning technisch zijn uitgesloten (`AV-301`, `BIO 5.14.01`).
* **KO-10 — Moderne DKIM-cryptografie zonder `rsa-sha1`:**
Alle uitgaande systeem- en notificatieberichten worden voorzien van strikte header-alignment en ondertekend met DKIM op basis van `rsa-sha256` (2048-bit) of `ed25519-sha256` (`IETF RFC 6376`, `RFC 8301`, `RFC 8463` en NCSC-richtlijnen). Het gebruik van verouderd `rsa-sha1` is uitgesloten.
* **KO-11 — DMARC `p=reject` met `rua` en technisch verbod op `ruf`:**
Alle domeinen voeren een strikte DMARC-policy `p=reject` (`IETF RFC 7489`) met geaggregeerde rapportage (`rua`), waarbij forensische Failure Reports (`ruf`) uitdrukkelijk zijn uitgeschakeld om datalekken van legitieme e-mailinhoud en persoonsgegevens naar derden te voorkomen (`RFC 7489` §12.1–12.2, `AV-106`, `AV-301`).
* **KO-12 — Afscherming van geparkeerde domeinen en geautomatiseerde DNS-hygiëne:**
Alle geparkeerde en niet-mailende domeinen zijn ingericht met Null MX (`MX 0 .`, `IETF RFC 7505`) en strikte SPF (`v=spf1 -all`, `RFC 7208`) om fallback op `A`/`AAAA`-records en domeinspoofing uit te sluiten. De opdrachtnemer voert geautomatiseerde controles uit op *dangling CNAME-records* (`RFC 1034`) en behaalt aantoonbaar 100% op de relevante `internet.nl`-standaarden (`AV-106`, `AV-301`).

### 1.4 OWASP-, Container- & Ketenbeveiliging (Cbw / NIS2 & AV-009 t/m AV-407)

* **KO-13 — Lokale container-image-registry met geautomatiseerde CVE-poortcontrole:**
Publieke container-images worden nimmer rechtstreeks vanaf internet in clusters geladen, maar uitsluitend betrokken via een door de Staat gecontroleerde lokale proxy en registry met geautomatiseerde kwetsbaarhedenscanning en een strikt *comply-or-explain*-regime (`OWASP A06:2021`, `K02`, `CICD-SEC-3`, `AV-009`, `AV-309`).
* **KO-14 — Cryptografische validatie van derde-partij operators en ketencomponenten:**
Derde-partij operator-images en externe softwarecomponenten worden uitsluitend uitgerold na verificatie van een volledige *Software Bill of Materials* (SBOM), cryptografische ondertekening en voorafgaande goedkeuring door Logius (`OWASP CICD-SEC-8`, `SAMM`, `AV-107`, `AV-404`).
* **KO-15 — Verplichte SAST, DAST, WAF, upload-scanning en verbod op debug-logging:**
De CI/CD-pijplijn bevat verplichte statische (SAST) en dynamische (DAST) beveiligingsanalyses vóór uitrol naar productie, bescherming via een OWASP-conforme Web Application Firewall (WAF), geautomatiseerde malware- en antivirusscanning op bestandsuploads (`OWASP ASVS V12`, `AV-309`, `AV-310`) en een technisch verbod op debug-logging in productieomgevingen (`OWASP A09:2021`, `AV-407`).
* **KO-16 — Voorafgaande schriftelijke toestemming en Ketenregister voor onderaannemers:**
Het inschakelen van onderaannemers of ketenpartners is uitsluitend toegestaan na voorafgaande specifieke schriftelijke toestemming van Logius, opname in een actueel, digitaal en rechtstreeks voor Logius inzagerechtelijk **Ketenregister** (conform de Cyberbeveiligingswet / NIS2 en `AV-407`) en met technische intrekbaarheid van toegangsrechten binnen 15 minuten (ter voorkoming van ongeautoriseerde ketentoegang zoals in het NAFIN-incident, `OWASP CICD-SEC-2`).

---

## Deel II — Kwalitatieve Gunningscriteria (Beste Prijs-Kwaliteitverhouding / EMVI)

Inschrijvingen die aan alle zestien knock-out-eisen voldoen, worden op kwaliteit beoordeeld aan de hand van vier gunningscriteria:

* **GC-1 — Aantoonbare snelheid en autonomie van herbouw en overdracht (*Proof of Portability*, weging 30%):**
Inschrijvers overleggen een uitgewerkt en getest draaiboek waarmee een onafhankelijk team zonder operationele bijstand van de inschrijver de volledige platformarchitectuur vanuit de live IaC-escrow kan herbouwen en opstarten op een schone overheidscloudomgeving. Hoe korter de aantoonbare herbouw- en overstaptijd (streefnorm: maximaal **vijf (5) werkdagen**, ten opzichte van de historische 6 tot 12 maanden bij PICARD), hoe hoger de kwaliteitsscore.
* **GC-2 — Architectonische openheid, open-source-volwassenheid en kennisoverdracht aan de Staat (weging 25%):**
Beoordeling van de mate waarin de voorgestelde oplossing berust op zuivere, licentievrije open-source technologie zonder afhankelijkheid van commerciële enterprise-distributies, gecombineerd met een concreet opleidings- en kennisborgingsplan waarmee eigen architecten en engineers van Logius gedurende de contractperiode volledig worden opgeleid om het technisch beheer desgewenst zelfstandig in eigen beheer te nemen.
* **GC-3 — Geautomatiseerde ketenweerbaarheid en *Continuous Compliance Monitoring* (weging 25%):**
Beoordeling van de geautomatiseerde beveiligings- en compliance-controles in de ontwikkel- en beheerketen, waaronder *policy-as-code*-afdwinging van BIO2 v1.3, OWASP ASVS/SAMM en IETF-standaarden, de fijnmazigheid van *Just-in-Time* toegangsbeheer en de snelheid waarmee kritieke kwetsbaarheden (CVE's) geautomatiseerd en zonder dienstonderbreking worden gepatched.
* **GC-4 — Migratie- en ketenafstemmingsplan vóór 5 augustus 2028 (weging 20%):**
Beoordeling van de kwaliteit, risicobeheersing en ketenafstemming van het transitieplan van de huidige PICARD-omgeving (Solvinity / Equinix AM2/AM3) naar de nieuwe omgeving ruim vóór het verstrijken van de verlengde contracttermijn op 5 augustus 2028, met aantoonbare borging van ononderbroken dienstverlening voor burgers en ketenpartners (Nationale Politie, Openbaar Ministerie, Rechtspraak, gemeenten, Belastingdienst, UWV en zorginstellingen).

---

## Deel III — Contractuele Exit-, Escrow- & Sanctieclausules

Onderstaande bepalingen worden als onvervreemdbare kernbedingen opgenomen in de uitvoeringsovereenkomst onder de ADV:

### Artikel E.1 — Onvoorwaardelijke eigendomsoverdracht van configuraties en IaC

Alle door of namens de opdrachtnemer ten behoeve van de opdracht ontwikkelde, geconfigureerde of aangepaste *Infrastructure as Code*-templates, automatiseringsscripts, netwerk- en firewalldefinities, Helm-charts, runbooks, architectuurbeschrijvingen en CI/CD-pijplijnen worden bij totstandkoming onvoorwaardelijk en om niet in eigendom en intellectueel eigendom overgedragen aan de Staat der Nederlanden (Ministerie van BZK / Logius). De opdrachtnemer doet uitdrukkelijk afstand van ieder retentie- of opschortingsrecht.

### Artikel E.2 — Doorlopende Live-Escrow via staatsbeheerde GitOps-spiegeling

In plaats van periodieke statische escrow-depots worden alle broncode, IaC-repositories, container-images, SBOM's (*Software Bills of Materials*), systeemconfiguraties en actuele beheerrunbooks real-time en geautomatiseerd gespiegeld naar een exclusief door Logius beheerde GitOps- en artifact-omgeving binnen de Rijkscloud. Wijzigingen in productie zijn technisch onmogelijk zonder voorafgaande vastlegging in deze staatsbeheerde repository.

### Artikel E.3 — Verplichte halfjaarlijkse onafhankelijke herbouw- en exit-test

Logius voert ten minste tweemaal per kalenderjaar — met een eigen of door Logius aangewezen onafhankelijk testteam en **zonder operationele bijstand van de opdrachtnemer** — een volledige herbouw- en overnametest uit op basis van de live-escrow uit Artikel E.2. De opdrachtnemer faciliteert deze test kosteloos. Indien de herbouw en inbedrijfstelling op een schone testomgeving niet binnen de contractueel gegarandeerde hersteltijd (maximaal tien werkdagen) slagen, is de opdrachtnemer zonder ingebrekestelling in verzuim en verplicht de geconstateerde tekortkomingen binnen vijftien werkdagen op eigen kosten te verhelpen.

### Artikel E.4 — Exit-begeleiding en overdracht aan Staat of opvolgend leverancier

Bij het eindigen van de overeenkomst — ongeacht de grond van beëindiging — verleent de opdrachtnemer onvoorwaardelijke medewerking aan een volledige en ongestoorde overdracht van het technisch beheer aan Logius zelf of aan een door Logius aangewezen opvolgend leverancier, tegen vooraf in het contract vastgelegde en gemaximeerde transitietarieven. Het achterhouden van documentatie, configuraties, kennis of toegangen is contractueel uitgesloten.

### Artikel E.5 — Direct opeisbare boetes en buitengerechtelijke ontbinding

Bij iedere overtreding van de knock-out-eisen inzake EER-zeggenschap (KO-1 tot en met KO-3), exclusief sleutelbeheer (KO-4), afsluitbaarheid binnen 15 minuten (KO-6), voorafgaande toestemming en het Ketenregister voor onderaannemers (KO-16) of het actueel houden van de live-escrow (Artikel E.2) verkeert de opdrachtnemer van rechtswege en zonder ingebrekestelling in verzuim. De opdrachtnemer verbeurt alsdan een direct opeisbare boete van **€ 100.000** per overtreding, vermeerderd met **€ 10.000** voor iedere dag dat de overtreding voortduurt, onverminderd het recht van de Staat op volledige schadevergoeding en onmiddellijke buitengerechtelijke ontbinding van de overeenkomst.
* 
## Controle- en Testprotocol: Halfjaarlijkse Onafhankelijke Herbouw- en Exit-test (ADV Artikel E.3)

*Bestemd als bindende bijlage bij de uitvoeringsovereenkomst onder de Aanbestedingswet op het gebied van defensie en veiligheid (ADV) voor het DigiD-platformbeheer (ter operationalisering van Artikel E.2, Artikel E.3, Knock-out-eisen KO-4 t/m KO-16 en BIO2 v1.3).*

---

### 1. Doel, Reikwijdte en het Zero-Assistance Principe

1. **Doelstelling:** Dit protocol borgt dat de Staat der Nederlanden (Ministerie van BZK / Logius) ten minste tweemaal per kalenderjaar feitelijk aantoont dat de volledige DigiD-platforminfrastructuur zelfstandig, reproduceerbaar en zonder operationele hulp van de zittende beheerleverancier kan worden herbouwd en in bedrijf genomen vanuit de staatsbeheerde live-escrow (Artikel E.2). Hiermee wordt voorkomen dat een beheeroverdracht 6 tot 12 maanden vergt (zoals vastgesteld bij het historische PICARD-platform).
2. **Zero-Assistance Principe:** Gedurende de gehele testuitvoering is iedere vorm van technische bijstand, mondelinge toelichting, ad-hoc scripting of handmatige interventie door medewerkers van de zittende opdrachtnemer of haar onderaannemers uitdrukkelijk verboden. Het onafhankelijke testteam van Logius (eventueel aangevuld met een vooraf gecontracteerde, EER-gevestigde opvolgend beheerpartij) werkt uitsluitend met de documentatie, runbooks, configuraties en *Infrastructure as Code* (IaC) die op het moment van de teststart in de staatsbeheerde GitOps- en artifact-omgeving aanwezig zijn.
3. **Doorlooptijd en contractuele norm:** De volledige herbouw, beveiligingsvalidatie en functionele ketentest op een schone overheidscloudomgeving wordt afgerond binnen de kwalitatieve streefnorm van **vijf (5) werkdagen** (Gunningscriterium GC-1) en uiterlijk binnen de harde contractuele bovengrens van **tien (10) werkdagen** (Artikel E.3).

---

### 2. Testorganisatie en Rolverdeling

* **Testleider Logius (Opdrachtgever):** Eindverantwoordelijk voor het onaangekondigd of gepland bevriezen van de escrow-snapshot, de aansturing van het onafhankelijke herbouwteam en de formele goed- of afkeuring van het testresultaat.
* **Onafhankelijk Herbouwteam (Blue / Rebuild Team):** Engineers en architecten van Logius (of een onafhankelijke derde) die geen betrokkenheid hebben bij de dagelijkse operatie van de zittende opdrachtnemer. Zij beschikken uitsluitend over leesrechten op de escrow-repository en beheerrechten op de schone doelomgeving.
* **Audit- en Security-waarnemer (Logius CISO / RE-auditor):** Controleert tijdens en na de herbouw de naleving van BIO2 v1.3, de Logius Aansluitvoorwaarden (`AV-009` t/m `AV-407`), de IETF- en OWASP-eisen en de cryptografische scheiding.
* **Zittende Opdrachtnemer (Passieve Facilitatie):** Levert voorafgaand aan de test geen aanvullende instructies, maar faciliteert uitsluitend de fysieke of virtuele beschikbaarstelling van een geïsoleerd testcompartiment binnen de Rijkscloud indien dit contractueel bij de opdrachtnemer is belegd.

---

### 3. Stapsgewijs Testprotocol (Zes Fasen)

#### Fase 1: Bevriezing en Cryptografische Integriteitscontrole van de Live-Escrow (Dag 1 — Ochtend)

* **Stap 1.1 — Snapshot-isolatie:** De Testleider Logius maakt een onwijzigbare (*read-only*) afsplitsing (tag/snapshot) van alle staatsbeheerde GitOps-repositories, IaC-modules, Helm-charts, netwerkdefinities, runbooks en de lokale container-image-registry (Artikel E.2).
* **Stap 1.2 — Hash- en signatuurverificatie:** Het testteam controleert de SHA-256-controlesommen, cryptografische commit-handtekeningen en de *Software Bills of Materials* (SBOM's) van alle container-images en operator-packages om vast te stellen dat de escrow-set volledig, consistent en vrij van ongeautoriseerde externe afhankelijkheden is (`KO-13`, `KO-14`, `AV-009`, `AV-107`).
* **Stap 1.3 — Volledigheidstoets documentatie en runbooks:** Verificatie of alle architectuurdiagrammen, netwerkpoortmatrices, disaster-recovery-draaiboeken en herstelprocedures zonder externe verwijzingen naar afgeschermde leveranciersportalen bruikbaar zijn. Ontbrekende bestanden of dode verwijzingen worden direct geregistreerd als tekortkoming.

#### Fase 2: Geautomatiseerde Provisioning van de Schone Doelomgeving (Dag 1 — Middag t/m Dag 2)

* **Stap 2.1 — Uitrol van fundament en netwerksegmentatie:** Vanuit een volledig lege, geïsoleerde omgeving binnen een EER-soeverein overheidsdatacenter (zoals ODC-Noord) voert het testteam de declaratieve IaC-scripts (bijvoorbeeld OpenTofu/Terraform en Ansible) uit om compute-, opslag-, loadbalancing- en netwerkcomponenten op te bouwen (`KO-2`, `KO-7`).
* **Stap 2.2 — Afdwinging van *deny-by-default* en OTAP-isolatie:** Controle of de netwerkpolicies, firewalls en Kubernetes-namespaces automatisch worden ingericht volgens het *deny-by-default*-principe met harde scheiding tussen omgevingen en bescherming tegen container- of kerneluitbraak (`KO-8`, `AV-102`, `AV-403`).
* **Stap 2.3 — Verbod op handmatige herstelstappen:** Iedere handmatige aanpassing in configuratiebestanden of CLI-commando's die nodig blijkt om een script foutloos te laten draaien, wordt vastgelegd als een afwijking op Knock-out-eis `KO-7` (100% reproduceerbare IaC).

#### Fase 3: Koppeling van Staats-HSM (HYOK), PKIoverheid en Identiteitsbeheer (Dag 2 — Middag t/m Dag 3)

* **Stap 3.1 — Exclusieve sleutelkoppeling (HYOK):** Het testteam koppelt de nieuw opgebouwde platformomgeving aan de exclusief door Logius beheerde FIPS 140-3 Level 3 Hardware Security Modules (HSM/KMS) en laadt de test-PKIoverheid-certificaten voor SAML- en OIDC-ondertekening (`KO-4`).
* **Stap 3.2 — Verificatie van gegevensontsleuteling:** Validatie dat versleutelde database-snapshots en configuratiegeheimen (*secrets*) uitsluitend met de staatsbeheerde sleutels worden ontsleuteld en dat geen enkele sleutel of *master secret* in de code of bij de beheerleverancier is opgeslagen (opheffing van het wetsconflict tussen artikel 48 AVG en de US CLOUD Act).
* **Stap 3.3 — Inrichting Zero-Trust IAM/PAM en Kill-Switch-test:** Configuratie van tijdelijke *Just-in-Time* beheertoegang met hardwarematige MFA. Vervolgens voert Logius een live test uit van de **15-minuten Kill-Switch** (`KO-6` en `Artikel X.3`): alle beheeraccounts, API-tokens en netwerkpaden van simulatie-beheerders en onderaannemers worden ingetrokken, waarbij wordt gemeten of volledige afsluiting binnen 15 minuten plaatsvindt zonder impact op het authenticatieverkeer.

#### Fase 4: Geautomatiseerde Security-, IETF- & OWASP-Validatie (Dag 3 — Middag t/m Dag 4)

* **Stap 4.1 — E-mail- en DNS-protocoltoets (IETF / BIO 5.14.01 / AV-301):** Geautomatiseerde verificatie van de opgebouwde mail- en DNS-koppelvlakken op:
* volledige DNSSEC-ondertekening op domein- en TLSA-zones (`RFC 4033–4035`);
* afgedwongen STARTTLS met DANE (`TLSA`-records, `RFC 7672`) en/of MTA-STS (`RFC 8461`);
* DKIM-ondertekening met `rsa-sha256` (2048-bit) of `ed25519-sha256` zonder `rsa-sha1` (`RFC 8301`, `RFC 8463`);
* DMARC-policy `p=reject` met geaggregeerde `rua`-rapportage en uitgeschakelde `ruf`-rapportage (`RFC 7489` §12.1–12.2);
* Null MX (`MX 0 .`, `RFC 7505`) en SPF `-all` (`RFC 7208`) op geparkeerde domeinen, vrij van *dangling CNAME's* (`RFC 1034`).


* **Stap 4.2 — CI/CD-, WAF- en containerhardening (OWASP / AV-309 / AV-310):** Controle of de CI/CD-pijplijn in de herbouwde omgeving automatisch SAST- en DAST-scans uitvoert, de Web Application Firewall (WAF) actief is en antivirusscanning op uploads functioneert.
* **Stap 4.3 — Logging- en Ketenregistercontrole (`AV-407` & Cbw/NIS2):** Verificatie dat debug-logging in productie technisch is uitgeschakeld, audit-logs onwijzigbaar (*append-only*) worden weggeschreven buiten bereik van beheerders en het Ketenregister (`Artikel X.2`) exact overeenkomt met de actieve systeemkoppelingen.

#### Fase 5: Functionele End-to-End Ketentest en Prestatievalidatie (Dag 4 — Middag t/m Dag 5)

* **Stap 5.1 — Synthetische DigiD-authenticatiestromen:** Uitvoering van geautomatiseerde end-to-end tests voor DigiD Basis, Midden, Substantieel en Hoog (inclusief DigiD App, SAML- en OIDC-koppelingen).
* **Stap 5.2 — Ketenpartner-simulaties:** Validatie van de koppelingen op de test- en acceptatie-koppelvlakken met ketenpartners, waaronder RvIG (BSN- en documentvalidatie), MijnOverheid (notificaties), Digikoppeling / Diginetwerk en de aansluitingen voor Nationale Politie, Openbaar Ministerie, De Rechtspraak, gemeenten, Belastingdienst en UWV.
* **Stap 5.3 — Belasting- en uitwijktest (RTO/RPO):** Uitvoering van een piekbelastingstest en een gecontroleerde datacenter-failover om aan te tonen dat de herbouwde omgeving voldoet aan de gestelde beschikbaarheids-, hersteltijd- (RTO) en gegevensbehoudnormen (RPO = 0 seconden voor authenticatietransacties).

#### Fase 6: Beoordeling, Rapportage en Contractuele Opvolging (Dag 5 — uiterlijk Dag 10)

* **Stap 6.1 — Toetsing aan harde acceptatiecriteria:** De Testleider en de Audit-waarnemer stellen binnen twee werkdagen na afronding van Fase 5 het formele **Test- en Validatierapport** op. De test is uitsluitend geslaagd indien cumulatief is voldaan aan alle volgende voorwaarden:
* nul uren operationele hulp of toelichting van de zittende opdrachtnemer;
* volledige herbouw en geslaagde ketentest binnen 5 werkdagen (streefnorm) en uiterlijk binnen 10 werkdagen (harde contractgrens);
* nul kritieke of hoge bevindingen op IETF-, OWASP-, BIO2- en Logius AV-controles;
* aantoonbare werking van exclusief staats-sleutelbeheer (HYOK) en de 15-minuten Kill-Switch.


* **Stap 6.2 — Herstelplicht en boetemechanisme bij falen:** Indien de test niet binnen tien werkdagen slaagt of tekortkomingen in de IaC-escrow aan het licht brengt, verkeert de opdrachtnemer conform Artikel E.3 zonder ingebrekestelling in verzuim. De opdrachtnemer herstelt alle geconstateerde gebreken binnen **vijftien (15) werkdagen** volledig op eigen kosten, waarna een verplichte hertest plaatsvindt. Bij uitblijven van tijdig herstel treden de direct opeisbare boetes en ontbindingsrechten uit Artikel E.5 in werking.

Modelclausule: Exclusief Cryptografisch Sleutelbeheer (HYOK/HSM) en PKI-Signing door de Staat (AVG art. 48 & BIO2)

Bestemd voor opname in uitvoeringsovereenkomsten, verwerkersovereenkomsten en bestekken onder de Aanbestedingswet op het gebied van defensie en veiligheid (ADV) voor het DigiD-platformbeheer en de Generieke Digitale Infrastructuur (ter operationalisering van Knock-out-eis KO-4, BIO2 v1.3 en artikel 48 AVG).
Artikel C.1 — Exclusief eigendom en zeggenschap over cryptografisch sleutelmateriaal (Hold Your Own Key)

    Principe van exclusief staatsbeheer (HYOK): Alle cryptografische sleutels die worden gebruikt voor de versleuteling, ontsleuteling, integriteitsborging en authenticatie binnen de DigiD-infrastructuur en aanverwante voorzieningen — waaronder begrepen Master Keys, Key Encryption Keys (KEK's), Data Encryption Keys (DEK's), Root Secrets en geheime sleutels voor digitale handtekeningen — worden uitsluitend door de Staat der Nederlanden (Ministerie van BZK / Logius) gegenereerd, opgeslagen, beheerd, geroteerd en ingetrokken volgens het principe van Hold Your Own Key (HYOK).

    Verbod op sleutelbeheer of sleutelexport bij derden: Het gebruik van modellen waarbij cryptografisch sleutelmateriaal wordt gegenereerd, opgeslagen, geëxporteerd of in escrow gehouden binnen een Key Management Service (KMS) of Hardware Security Module (HSM) onder beheer of zeggenschap van Opdrachtnemer, een onderaannemer, een datacenterexploitant of een leverancier van virtualisatie- of containerplatformen (waaronder Bring Your Own Key-constructies waarbij een kopie van de sleutel buiten de staats-HSM wordt geladen), is uitdrukkelijk verboden.

    Juridische afscherming tegen extraterritoriale vorderingen (AVG art. 48): De cryptografische architectuur wordt zodanig ingericht dat noch Opdrachtnemer, noch enige onderaannemer, datacenterexploitant of platformleverancier (ongeacht of deze direct of indirect is onderworpen aan wetgeving van buiten de Europese Economische Ruimte, zoals de US CLOUD Act, FISA Section 702, Executive Order 12333 of Amerikaanse export- en sanctieregels EAR/OFAC) feitelijke of juridische zeggenschap (possession, custody, or control) heeft over ontsleutelingssleutels of niet-versleutelde persoons- en authenticatiegegevens. Hiermee wordt technisch gewaarborgd dat een bevel van een autoriteit buiten de EER niet kan leiden tot ongeoorloofde gegevensverstrekking in strijd met artikel 48 van de Algemene verordening gegevensbescherming (AVG).

Artikel C.2 — Technische inrichting van HSM/KMS-architectuur en omgevingscheiding

    Hardwarematige beveiliging en fysieke locatie: Het sleutelbeheer vindt uitsluitend plaats binnen FIPS 140-3 Level 3 (of gelijkwaardig EER-gecertificeerd) Hardware Security Modules (HSM's) die fysiek zijn geplaatst in door de Staat aangewezen en beheerde overheidsdatacenters (ODC's) in Nederland onder volledige EER-jurisdictie.

    Algehele versleuteling (at-rest en in-transit): Alle persoonsgegevens, authenticatielogs, sessiegegevens, databases, opslagvolumes, container-secrets, back-ups (waaronder Velero-back-ups) en systeem-snapshots worden doorlopend versleuteld (encryption at-rest met minimaal AES-256-GCM) op basis van sleutels die zijn verankerd in de staats-HSM. Alle interne en externe netwerkverbindingen tussen componenten en koppelvlakken worden beveiligd met wederzijdse cryptografische authenticatie (mutual TLS / TLS 1.3) op basis van niet-exporteerbare sleutels.

    Harde scheiding tussen infrastructuurbeheer en sleutelbeheer: Opdrachtnemer richt de besturingssystemen, hypervisors en containerclusters zodanig in dat systeem- en clusterbeheerders van Opdrachtnemer (inclusief root- en cluster-admin-accounts) geen toegang hebben tot de beheerinterfaces of partities van de staats-HSM, geen geheugendumps (core dumps of swap-ruimte) kunnen uitlezen waarin actieve sessiesleutels staan, en geen bevoegdheid hebben om eigen encryptiesleutels of certificaten aan de vertrouwensketen toe te voegen.

Artikel C.3 — Exclusief beheer van PKIoverheid en token-ondertekening (PKI-signing)

    Niet-exporteerbare ondertekeningssleutels: Alle private sleutels behorend bij PKIoverheid-certificaten, alsmede alle ondertekeningssleutels voor SAML 2.0-assertions, OpenID Connect (OIDC) / JSON Web Tokens (IETF RFC 7519), domein- en e-mailauthenticatie (DKIM RFC 8301/8463 en DNSSEC RFC 4033–4035) en container-image-signing, worden uitsluitend gegenereerd en bewaard binnen de staats-HSM met de hardwarematige markering dat export van de private sleutel onmogelijk is (CKA_EXTRACTABLE = FALSE).

    Strikt begrensde ondertekenings-API's: Applicatie- en platformcomponenten die door Opdrachtnemer technisch worden beheerd, verkrijgen geen directe toegang tot sleutelmateriaal, maar roepen uitsluitend via een door Logius beheerde, geauthenticeerde cryptografische interface (zoals PKCS#11 of KMIP over mTLS) specifieke ondertekenings- of ontsleutelingsoperaties aan voor vooraf geautoriseerde en gecontroleerde service-identiteiten.

Artikel C.4 — Cryptografische Kill-Switch, Sleutelrotatie en Noodprocedures

    Onafhankelijke cryptografische afsluiting binnen 15 minuten: Logius beschikt te allen tijde over de zelfstandige technische mogelijkheid om — zonder medewerking of voorafgaande kennisgeving aan Opdrachtnemer — binnen vijftien (15) minuten de cryptografische API-koppelingen vanuit de beheeromgeving naar de staats-HSM te onderbreken dan wel specifieke DEK's, KEK's of ondertekeningssleutels in te trekken (conform Knock-out-eis KO-6 en Artikel X.3). Na intrekking zijn alle opgeslagen gegevens en tokens onmiddellijk en onomkeerbaar onleesbaar respectievelijk ongeldig (crypto-shredding).

    Periodieke en noodrotatie van sleutels: Opdrachtnemer ondersteunt geautomatiseerde, dienstonderbrekingsvrije sleutelrotatie (zero-downtime key rotation) conform de door Logius vastgestelde rotatiecycli in het informatiebeveiligingsplan (BIO2 v1.3), alsmede onmiddellijke noodrotatie binnen één (1) uur na een beveiligingsincident of vermoeden van compromittering.

Artikel C.5 — Audit-logging, toezicht en sancties bij schending

    Onwijzigbare cryptografische audit-logging (AV-407): Elke aanroep van de staats-HSM/KMS, iedere sleutelrotatie, iedere wijziging in cryptografische beleidsregels en elke geweigerde toegangspoging wordt real-time vastgelegd in gecentraliseerde, onwijzigbare (append-only) audit-logs die uitsluitend onder beheer en schrijfbereik van Logius staan.

    Audit- en inspectierecht: Logius, de Chief Information Security Officer (CISO) van Logius en door hen aangewezen onafhankelijke RE-auditors zijn te allen tijde gerechtigd de naleving van dit artikel en de fysieke en logische scheiding rondom het sleutelbeheer onaangekondigd te verifiëren.

    Verzuim, boete en ontbinding: Elke poging tot het exporteren, kopiëren, omzeilen of onbevoegd benaderen van cryptografisch sleutelmateriaal, alsmede het inrichten van schaduw-sleutelbeheer buiten de staats-HSM, levert zonder nadere ingebrekestelling een toerekenbare tekortkoming op. Opdrachtnemer verbeurt in dat geval een direct opeisbare boete van € 100.000 per overtreding, vermeerderd met € 10.000 voor iedere dag dat de overtreding voortduurt (conform Artikel E.5), onverminderd het recht van de Staat op volledige schadevergoeding, onmiddellijke cryptografische afsluiting en buitengerechtelijke ontbinding van de Overeenkomst.

Toelichting bij juridische en technische werking (AVG art. 48 vs. US CLOUD Act)

    Doorbreking van het *possession, custody
* 
