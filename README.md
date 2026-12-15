# 🇦🇹 Awesome Austria APIs

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

Eine kuratierte Übersicht kostenloser APIs und Open-Data-Quellen für Österreich. Die meisten Dienste sind ohne API-Key nutzbar, maschinenlesbar und unter freien Lizenzen (überwiegend **CC BY 4.0**) auch kommerziell einsetzbar.

*A curated list of free APIs and open data sources for Austria (mostly key-free and commercially usable under CC BY 4.0).*

> **Hinweis:** Prüfe vor dem produktiven Einsatz stets die jeweiligen Nutzungsbedingungen, Rate-Limits und Lizenzhinweise (z. B. Namensnennung bei CC BY 4.0) direkt beim Betreiber.

---

## Inhaltsverzeichnis

- [📍 Orte & Geodaten](#-orte--geodaten)
- [🚆 Mobilität](#-mobilität)
- [⛅ Wetter & Natur](#-wetter--natur)
- [⚡ Energie](#-energie)
- [📜 Staat & Politik](#-staat--politik)
- [💼 Wirtschaft](#-wirtschaft)
- [🏥 Gesundheit & Soziales](#-gesundheit--soziales)
- [📚 Kultur, Wissen & Medien](#-kultur-wissen--medien)
- [🏠 Alltag](#-alltag)
- [📊 Datenportale](#-datenportale)
- [🔗 Verwandte GitHub-Projekte](#-verwandte-github-projekte)
- [🤝 Mitmachen (Contributing)](#-mitmachen-contributing)
- [🙏 Quellen & Lizenz](#-quellen--lizenz)

---

## 📍 Orte & Geodaten

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **OpenPLZ API** | PLZ, Orte, Straßen & Bezirke | [openplzapi.org](https://www.openplzapi.org/) | Keine | REST / JSON (Endpunkte unter `/at/...`) |
| **basemap.at** | Amtliche Basiskarte & Vector-Tiles | [basemap.at](https://basemap.at/) | Keine | WMTS / Vector Tiles |
| **Photon (Komoot / OSM)** | Adresssuche & Geocoding auf Basis von OpenStreetMap | [photon.komoot.io](https://photon.komoot.io/) | Keine | REST / GeoJSON |
| **Geofabrik OSM Österreich** | Tägliche OpenStreetMap-Extrakte für Österreich | [download.geofabrik.de](https://download.geofabrik.de/europe/austria.html) | Keine | PBF / Shapefile |
| **BEV Kataster & Adressregister** | Kataster, Grundstücke & amtliches Adressregister | [kataster.bev.gv.at](https://kataster.bev.gv.at/) | Gratis API-Key | OGC / REST |
| **BEV Geländemodell DGM 10m** | Digitales Geländemodell & Höhendaten (10m Auflösung) | [bev.gv.at](https://www.bev.gv.at/) / [data.gv.at](https://www.data.gv.at/) | Keine | GeoTIFF / Download |
| **BEV Geodaten-Katalog & OGD-Dienste** | Digitale Orthofotos (20 cm), ALS-Höhenmodelle (DGM/DOM) & amtliche Geodatendienste | [data.bev.gv.at](https://data.bev.gv.at/) | Keine | WMS / WFS / WCS / CSW / COG |
| **ViennaGIS (Stadt Wien OGD-Geodaten)** | Geodaten des Magistrats Wien (MA 14 / MA 41): Flächenwidmung, Bebauungspläne, Mehrzweckkarte, Orthofotos, Kurzparkzonen u. v. m. | [wien.gv.at/viennagis](https://www.wien.gv.at/viennagis/) / [WFS Capabilities](https://data.wien.gv.at/daten/geo?version=1.1.0&service=WFS&request=GetCapabilities) / [WMTS](https://mapsneu.wien.gv.at/wmts/1.0.0/WMTSCapabilities.xml) | Keine | WFS / WMS / WMTS / GeoJSON (`data.wien.gv.at/daten/geo`) |
| **Stadt Wien Adressservice (OGD Geocoder)** | Amtliche Adresssuche (`GetAddressInfo`) & Reverse Geocoding (`ReverseGeocode`) für Wien | [Adressservice (data.gv.at)](https://www.data.gv.at/datasets/c223b93a-2634-4f06-ac73-8709b9e16888) | Keine | REST / GeoJSON (`data.wien.gv.at/daten/OGDAddressService.svc`) |
| **Stadt Wien 3D-Stadtmodell (MA 41)** | Baukörpermodell (LOD1.4), Dachmodell (LOD2.1) & 1m-Geländemodell der Stadtvermessung Wien | [Baukörpermodell](https://www.wien.gv.at/stadtplanung/baukoerpermodell) / [Geodatenviewer](https://www.wien.gv.at/stadtplanung/geodatenviewer) | Keine | DXF / Shapefile / OGD |
| **AMA INVEKOS** | Agrarflächen & Feldstücke | [gis.lfrz.gv.at](https://gis.lfrz.gv.at/) | Keine | WFS / WMS |
| **INSPIRE Österreich** | Zentraler Geodatenkatalog & Metadaten-Suchdienst aller österreichischen Behörden | [geoportal.inspire.gv.at](https://geoportal.inspire.gv.at/) / [CSW Capabilities](https://discovery.inspire.gv.at/at.lfrz.discoveryservices/srv/ger/csw?service=CSW&version=2.0.2&request=GetCapabilities) | Keine | OGC CSW 2.0.2 / WMS / WFS |
| **Geoland.at & Landes-GIS-Dienste** | Gemeinsamer Geodatenverbund & GIS-Systeme der 9 Bundesländer (Flächenwidmung, Orthofotos, Höhenmodelle, Gefahrenzonen) | [geoland.at](https://www.geoland.at/), [ViennaGIS](https://www.wien.gv.at/viennagis/), [NÖ Atlas](https://atlas.noe.gv.at/), [DORIS](https://www.doris.at/), [GIS-Steiermark](https://gis.stmk.gv.at/), [SAGIS](https://www.salzburg.gv.at/sagis), [KAGIS](https://kagis.ktn.gv.at/), [tiris](https://www.tirol.gv.at/tiris), [VoGIS](https://vogis.cnv.at/), [GeoDaten Burgenland](https://geodaten.bgld.gv.at/) | Keine | WMS / WFS / WMTS / OGD |

---

## 🚆 Mobilität

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **Wiener Linien OGD Realtime** | Echtzeit-Abfahrten, Störungen & Aufzüge in Wien | [wienerlinien.at/ogd_realtime](https://www.wienerlinien.at/ogd_realtime/) | Keine | REST / JSON |
| **ÖBB Open Data** | Fahrplandaten, Streckennetz, Bahnhöfe & Infrastruktur | [data.oebb.at](https://data.oebb.at/) | Keine | GTFS / CSV / JSON |
| **WienMobil Rad (nextbike GBFS)** | Echtzeit-Verfügbarkeit von Leihrädern & Stationen in Wien | [GBFS Feed](https://gbfs.nextbike.net/maps/gbfs/v2/nextbike_wr/gbfs.json) | Keine | GBFS / JSON |
| **Mobilitätsdaten Österreich** | Öffi-Sollfahrpläne für ganz Österreich | [mobilitydata.gv.at](https://www.mobilitydata.gv.at/) | Keine | GTFS |
| **GIP Österreich** | Amtliches Straßen-, Rad- & Routingnetz (Graphenintegrations-Plattform) | [gip.gv.at](https://www.gip.gv.at/) | Keine | OGD / Geodaten |
| **E-Control Spritpreisrechner** | Echtzeit-Spritpreise aller Tankstellen in Österreich | [api.e-control.at/sprit/1.0](https://api.e-control.at/sprit/1.0/doc/index.html) | Keine | REST / JSON |
| **E-Control Ladestellenverzeichnis** | E-Ladestationen & Live-Status | [e-control.at/ladestellenverzeichnis](https://www.e-control.at/ladestellenverzeichnis) / [API-Key Registrierung](https://admin.ladestellen.at/) | Gratis API-Key | REST / JSON (`api.e-control.at/charge/1.0`) |
| **ASFINAG Content Portal** | Autobahn-Störungen & Verkehrsdaten | [contentportal.asfinag.at](https://contentportal.asfinag.at/) | Keine (RSS) / Gratis Login (DATEX II) | RSS / DATEX II |
| **Freie Parkhäuser live** | Live-Belegung von Parkhäusern (Salzburg, Linz, Graz u. a.) | [data.gv.at](https://www.data.gv.at/) | Keine | JSON / XML (via data.gv.at) |

---

## ⛅ Wetter & Natur

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **GeoSphere Austria Data Hub** | Messstationen (10-Min-Takt) & 1km-INCA-Modell | [dataset.api.hub.geosphere.at](https://dataset.api.hub.geosphere.at/v1/docs/index.html) | Keine | REST / JSON, GeoJSON |
| **Open-Meteo** | Alpen-Wetterprognose (GeoSphere / ICON) | [open-meteo.com](https://open-meteo.com/) | Keine | REST / JSON (`api.open-meteo.com`) |
| **GeoSphere / ZAMG Warn-API** | Amtliche Unwetterwarnungen nach GPS-Koordinaten | [Swagger UI (OpenAPI 3)](https://openapi.hub.geosphere.at/warnapi/v1/) | Keine | REST / JSON (Basis `warnungen.zamg.at/wsapp/api`) |
| **eHYD** | Flusspegel, Grundwasser & Hochwasserdaten | [ehyd.gv.at](https://ehyd.gv.at/) / [gis.lfrz.gv.at](https://gis.lfrz.gv.at/) | Keine | CSV / OGC |
| **INSPIRE / LFRZ Hochwasserrisikogebiete** | Amtliche Überflutungsflächen & Hochwasserrisikokarten für Österreich (HQ30, HQ100, HQ300) | [WMS Capabilities](https://inspire.lfrz.gv.at/000801/wms?version=1.3.0&request=GetCapabilities) / [inspire.gv.at](https://www.inspire.gv.at/) | Keine | OGC WMS / INSPIRE |
| **Lawinen.report** | Lawinenlageberichte für die Alpenregion | [static.avalanche.report](https://static.avalanche.report/) / [avalanche.report](https://avalanche.report/) | Keine | CAAMLv6 JSON |
| **EMSC SeismicPortal** | Erdbeben in Österreich & Europa live | [seismicportal.eu/fdsn-wsevent.html](https://www.seismicportal.eu/fdsn-wsevent.html) | Keine | FDSNWS / JSON |
| **AGES Badegewässer** | Badegewässer-Qualität & Wassertemperatur | [ages.at](https://www.ages.at/) / [data.gv.at](https://www.data.gv.at/) | Keine | OGD / CSV / JSON |
| **Umweltbundesamt Luftgüte** | Luftgüte, Feinstaub & Ozonwerte | [luft.umweltbundesamt.at](https://luft.umweltbundesamt.at/) | Keine | JSON / OGD |
| **Strahlenfrühwarnsystem Österreich** | Automatische Gammastrahlung-Messwerte (Ortsdosisleistung) aus über 300 Stationen | [strahlenschutz.gv.at](https://www.strahlenschutz.gv.at/) | Keine | Web / OGD |
| **Polleninformation Österreich** | Aktuelle Pollenbelastung & Prognosen für Österreich | [polleninformation.at](https://www.polleninformation.at/) | Keine | Web / Daten |
| **GBIF** | Tier- & Pflanzenfunde in Österreich | [api.gbif.org/v1](https://api.gbif.org/v1/) | Keine | REST / JSON |
| **Baumkataster (Wien, Linz, Innsbruck u. a.)** | Über 220.000 einzelne Stadtbäume mit Gattung, Pflanzjahr, Stammumfang, Höhe & Kronendurchmesser | [Wien (data.gv.at)](https://www.data.gv.at/datasets/c91a4635-8b7d-43fe-9b27-d95dec8392a7) / [Linz](https://www.data.gv.at/datasets/f660cf3f-afa9-4816-aafb-0098a36ca57d) / [Innsbruck](https://www.data.gv.at/datasets/920056c2-fd27-4616-8758-d55d658d2c04) | Keine | WFS / GeoJSON / CSV (`ogdwien:BAUMKATOGD`) |

---

## ⚡ Energie

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **Energy-Charts** | Strommix, Kraftwerke & Netzlast für Österreich | [api.energy-charts.info](https://api.energy-charts.info/) | Keine | REST / JSON |
| **aWATTar** | Stündliche Börsenstrompreise (EPEX Spot AT) | [api.awattar.at/v1/marketdata](https://api.awattar.at/v1/marketdata) | Keine | REST / JSON |
| **APG Powermonitor** | Übertragungsnetz, Import & Export | [apg.at/powermonitor](https://www.apg.at/powermonitor) / [transparency.apg.at](https://transparency.apg.at/) | Keine | Web / CSV / JSON |
| **SMARD (inkl. Gebotszone AT)** | Stromerzeugung, Verbrauch & Großhandelspreise inkl. Österreich | [smard.de](https://www.smard.de/) / [API-Doku](https://smard.api.bund.dev/) | Keine | REST / JSON |
| **ENTSO-E Transparency Platform** | Europäische Strommarkt-, Erzeugungs-, Last- & Grenzflussdaten inkl. AT | [transparency.entsoe.eu](https://transparency.entsoe.eu/) | Gratis API-Key | REST / XML |
| **EU JRC PVGIS** | Solarertrag & PV-Berechnung pro Adresse/Koordinate | [re.jrc.ec.europa.eu/pvg_tools/en](https://re.jrc.ec.europa.eu/pvg_tools/en/) | Keine | REST / JSON (API v5.3 `re.jrc.ec.europa.eu/api/v5_3/`) |
| **Regionale Solardachkataster** | Solarpotenzial der österreichischen Bundesländer | [data.gv.at](https://www.data.gv.at/) | Keine | WMS / WFS / OGD |

---

## 📜 Staat & Politik

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **RIS API** | Bundesrecht, Landesrecht & Höchstgerichte (Rechtsinformationssystem) | [data.bka.gv.at/ris/api/v2.6](https://data.bka.gv.at/ris/api/v2.6/) | Keine | REST / JSON |
| **Österreichisches Parlament** | Nationalrat, Gesetzesanträge & Personen | [parlament.gv.at](https://www.parlament.gv.at/) | Keine | JSON (`?json=TRUE` an URLs) |
| **Informationsfreiheits-Register (IFG)** | Verträge & Gutachten (auf `data.gv.at` nach `IFG` filtern) | [data.gv.at](https://www.data.gv.at/) | Keine | OGD / CKAN API |
| **EVI** | Digitale Amtstafel & amtliche Verlautbarungen | [evi.gv.at](https://www.evi.gv.at/) | Keine | Web / Daten |
| **Offener Haushalt** | Budgets & Schulden aller österreichischen Gemeinden | [offenerhaushalt.at](https://www.offenerhaushalt.at/) | Keine | CSV / JSON / OGD |
| **RTR Medientransparenz** | Werbeausgaben der öffentlichen Hand & Medienförderungen (MedKF-TG) | [rtr.at/medientransparenz](https://www.rtr.at/medien/was_wir_tun/medientransparenz/startseite.de.html) | Keine | CSV / XML / JSON (OGD) |
| **Transparenzportal Österreich** | Öffentliche Förderungen & Transparenzdatenbank | [transparenzportal.gv.at](https://www.transparenzportal.gv.at/) | Keine | Web / OGD |
| **meineabgeordneten.at** | Profile, Nebeneinkünfte & Abstimmungen österreichischer Politiker:innen | [meineabgeordneten.at](https://www.meineabgeordneten.at/) | Keine | Web / Offene Daten |
| **Gerichtssachverständige & Dolmetscher** | Amtliche Liste der Sachverständigen & Dolmetscher | [sdgliste.justiz.gv.at](https://sdgliste.justiz.gv.at/) / [JustizOnline Suche](https://justizonline.gv.at/jop/web/exl-suche/sv) | Keine | OpenAPI / Web *(Hinweis: Umstellung Richtung JustizOnline)* |

---

## 💼 Wirtschaft

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **EU VIES UID-Prüfung** | UID-Nummern-Prüfung (`ATU`) | [ec.europa.eu/taxation_customs/vies](https://ec.europa.eu/taxation_customs/vies/) | Keine | REST / SOAP |
| **Öffentliche Ausschreibungen (AT & EU)** | Ausschreibungen & Gewinner (Kerndaten AT & EU TED) | [data.gv.at](https://www.data.gv.at/) / [api.ted.europa.eu](https://api.ted.europa.eu/) | Keine | REST / JSON / OGD |
| **Firmenbuch & Bilanzen (BMJ HVD)** | Firmenbuchdaten & Jahresabschlüsse | [justizonline.gv.at](https://justizonline.gv.at/) / [firmenbuch.app](https://firmenbuch.app/) | Gratis IWG-Key (BMJ) / Keine | REST / SOAP |
| **GISA Gewerbeberechtigungen** | Alle aufrechten Gewerbeberechtigungen in Österreich | [data.gv.at](https://www.data.gv.at/) | Keine | OGD / CSV / XML |
| **GLEIF LEI Records** | Konzernmütter & Firmen-LEIs (Legal Entity Identifiers) | [api.gleif.org/api/v1/lei-records](https://api.gleif.org/api/v1/lei-records) | Keine | REST / JSON:API |
| **OeNB & Frankfurter** | Leitzinsen, Sparzinsen & Wechselkurse | [oenb.at](https://www.oenb.at/) / [api.frankfurter.dev](https://api.frankfurter.dev/) | Keine | XML / REST / JSON |
| **Ediktsdatei Justiz** | Insolvenzen & gerichtliche Versteigerungen | [edikte.justiz.gv.at](https://edikte.justiz.gv.at/) | Keine | Web / XML |

---

## 🏥 Gesundheit & Soziales

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **BASG Arzneispezialitätenregister** | Zugelassene Medikamente in Österreich | [medikamente.basg.gv.at](https://medikamente.basg.gv.at/de/) | Keine | XML / CSV / OGD |
| **ELGA TerminoloGit** | Offizielle österreichische e-Health-Terminologien, CodeSystems & ValueSets | [termgit.elga.gv.at](https://termgit.elga.gv.at/) | Keine | FHIR / JSON / XML / Git |
| **Abwassermonitoring Österreich** | Nationales Abwassermonitoring (Virenlasten nach Kläranlagen & Bundesländern) | [abwassermonitoring.at](https://abwassermonitoring.at/) | Keine | CSV / JSON / OGD |

---

## 📚 Kultur, Wissen & Medien

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **Kulturpool Österreich** | Zentrales Portal für digitales Kulturerbe aus Museen, Archiven & Bibliotheken | [kulturpool.at](https://kulturpool.at/) / [API-Doku](https://api.kulturpool.at/docs) | Keine | REST / JSON-LD / OAI-PMH (OpenAPI) |
| **ÖNB Labs (Nationalbibliothek)** | Historische Zeitungen (ANNO), Ansichtskarten (AKON), Buchbestände & OCR-Korpora | [labs.onb.ac.at](https://labs.onb.ac.at/) | Keine | IIIF / REST / SPARQL |
| **Wien Geschichte Wiki** | Historisches Wissensportal der Stadt Wien (Semantic MediaWiki) | [geschichtewiki.wien.gv.at](https://www.geschichtewiki.wien.gv.at/) | Keine | MediaWiki API (`api.php`) / Linked Data |
| **Wien Museum Online Sammlung** | Über 1 Mio. Objekte zu Kunst, Alltagskultur & Geschichte Wiens (großteils CC0) | [sammlung.wienmuseum.at](https://sammlung.wienmuseum.at/) | Keine | Web / Open Content |
| **Belvedere Sammlung Online** | Digitalisierte Kunstwerke & Metadaten des Belvedere Wien | [sammlung.belvedere.at](https://sammlung.belvedere.at/) | Keine | Web / OGD (via `data.gv.at`) |

---

## 🏠 Alltag

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **OpenHolidays API** | Feiertage & Schulferien nach Bundesland | [openholidaysapi.org](https://www.openholidaysapi.org/) | Keine | REST / JSON |
| **Netzradar.at** | Aktuelle Strom-, Mobilfunk- & Provider-Störungen | [netzradar.at/api](https://netzradar.at/api/) | Keine | REST / JSON (OpenAPI 3.1) |
| **Breitbandatlas & RTR Open Data** | Breitbandatlas (100×100m Raster) & Telekom-Daten | [breitbandatlas.gv.at](https://breitbandatlas.gv.at/) / [data.rtr.at/api/v1/tables](https://data.rtr.at/api/v1/tables) | Keine | REST / JSON / GeoJSON |
| **Open Food Facts Österreich** | Produkt-Barcodes & Nährwerte | [at.openfoodfacts.org](https://at.openfoodfacts.org/) | Keine | REST / JSON |
| **BDA Denkmalliste** | Geschützte Denkmäler (Bundesdenkmalamt) | [bda.gv.at](https://www.bda.gv.at/) / [data.gv.at](https://www.data.gv.at/) | Keine | OGD / CSV / GeoJSON |

---

## 📊 Datenportale

| Name | Beschreibung | Endpunkt / Doku | Auth | Format / Hinweis |
| :--- | :--- | :--- | :--- | :--- |
| **Statistik Austria Open Data** | Amtliche Statistiken & Tabellen | [data.statistik.gv.at](https://data.statistik.gv.at/) | Keine | CSV / JSON |
| **Statistik Austria STATcube** | Statistische Datenbank inkl. API-Zugang (z. B. via `STATcubeR`) | [statistik.at/statcube](https://www.statistik.at/datenbanken/statcube-statistische-datenbank) | Gratis API-Key (Basis) | REST / JSON |
| **data.gv.at Meta-API** | 77.000+ Behördendaten & zentrale Meta-Suche | [data.gv.at/api/hub/repo](https://data.gv.at/api/hub/repo/) | Keine | REST / JSON / DCAT-AP (Suche unter `data.gv.at/api/hub/search/search`) |
| **Open Data Portal Österreich** | Open Data aus Wirtschaft, Forschung & NGOs | [opendataportal.at](https://www.opendataportal.at/) | Keine | CKAN API |
| **Landesportale** | Regionale OGD-Portale der Bundesländer | [Wien](https://data.wien.gv.at/), [Niederösterreich](https://www.noe.gv.at/noe/Open-Government-Data/Open-Government-Data.html), [Oberösterreich](https://www.data.gv.at/auftritte/land-oberoesterreich), [Salzburg](https://www.salzburg.gv.at/ogd), [Steiermark](https://data.steiermark.at/), [Kärnten](https://www.data.gv.at/auftritte/land-kaernten), [Tirol](https://www.tirol.gv.at/data), [Vorarlberg](https://data.vorarlberg.gv.at/) | Keine | OGD |

---

## 🔗 Verwandte GitHub-Projekte

- [bundesAPI](https://github.com/bundesAPI) – OpenAPI-Spezifikationen & generierte Clients für deutsche Behörden-APIs (einzelne APIs wie `smard-api` decken auch Österreich ab).
- [rnckp/awesome-ogd-switzerland](https://github.com/rnckp/awesome-ogd-switzerland) – Kuratierte Awesome-List für Schweizer Open-Government-Data-APIs.
- [tursics/open-data-atlas](https://github.com/tursics/open-data-atlas) – Übersicht und Kartierung von Open-Data-Portalen in Deutschland, Österreich und der Schweiz.
- [Geosphere-Austria/dataset-api-docs](https://github.com/Geosphere-Austria/dataset-api-docs) – Offizielle Dokumentation der GeoSphere Austria Dataset-API.
- [public-apis/public-apis](https://github.com/public-apis/public-apis) – Weltweite Sammlung kostenloser APIs für Entwickler.

---

## 🤝 Mitmachen (Contributing)

Pull Requests und Issues sind herzlich willkommen! Details zum Format und den Aufnahmekriterien findest du in [CONTRIBUTING.md](CONTRIBUTING.md).

- **Neue API vorschlagen:** [Issue Template öffnen](https://github.com/fscorrupt/awesome-austria-apis/issues/new?template=new-api.yml) oder direkt einen Pull Request erstellen.
- **Defekten Link oder Änderung melden:** [Issue Template öffnen](https://github.com/fscorrupt/awesome-austria-apis/issues/new?template=broken-link.yml).

---

## 🙏 Quellen & Lizenz

- **Ursprüngliche Zusammenstellung:** Basierend auf dem X-Thread von [Andreas Ostheimer (@AndiOstheimer)](https://x.com/AndiOstheimer/status/2130714625465344013), ergänzt um weitere österreichische Open-Data- und API-Quellen.
- **Lizenz dieser Liste:** Soweit nicht anders angegeben, steht diese Sammlung unter [CC BY 4.0](LICENSE). Die verlinkten APIs und Datensätze unterliegen den jeweiligen Lizenz- und Nutzungsbedingungen der anbietenden Institutionen (überwiegend CC BY 4.0).
