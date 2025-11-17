# spiegel-scraper: Eine Python-Bibliothek zum Scrapen von DER SPIEGEL

## Einleitung

In der heutigen datengetriebenen Welt gewinnt die automatisierte Datenerfassung aus Online-Quellen zunehmend an Bedeutung. Journalistische Inhalte, insbesondere von renommierten Publikationen wie DER SPIEGEL, stellen eine wertvolle Ressource für Forschung, Datenanalyse und Medienbeobachtung dar. Die Python-Bibliothek **spiegel-scraper** bietet eine elegante und effiziente Lösung für diese Aufgabe. Dieser Artikel beleuchtet die technische Architektur, Funktionsweise und praktische Anwendung dieser Open-Source-Bibliothek im Detail.

## Motivation und Hintergrund

DER SPIEGEL zählt zu den einflussreichsten deutschsprachigen Nachrichtenmagazinen. Für Forscher, Datenwissenschaftler und Medienwissenschaftler ist der systematische Zugriff auf die Artikel und Kommentare des Magazins von großem Interesse. Während manuelle Datenerfassung zeitaufwändig und fehleranfällig ist, ermöglicht **spiegel-scraper** eine automatisierte, reproduzierbare und strukturierte Extraktion von Inhalten.

Die Bibliothek wurde von Tim Pietz entwickelt und unter der MIT-Lizenz veröffentlicht, was sowohl private als auch kommerzielle Nutzung erlaubt. Mit über 1.1.1 Versionen hat sich das Projekt als stabile und zuverlässige Lösung etabliert.

## Technische Architektur

### Modularer Aufbau

Die Architektur von spiegel-scraper folgt einem klaren modularen Prinzip. Die Bibliothek besteht aus drei Hauptmodulen, die jeweils spezifische Funktionen übernehmen:

**1. Archive-Modul (archive.py)**

Das Archive-Modul ermöglicht den Zugriff auf die täglichen Nachrichtenarchive von DER SPIEGEL. Diese Archive listen alle an einem bestimmten Tag veröffentlichten Artikel auf. Die Implementierung nutzt strukturierte URLs im Format `https://www.spiegel.de/nachrichtenarchiv/artikel-DD.MM.YYYY.html`, um die Archivseiten abzurufen.

Das Modul extrahiert folgende Metadaten für jeden Artikel:
- Vollständige URL zum Artikel
- Überschrift
- Kennzeichnung als kostenpflichtiger Inhalt (SPIEGEL Plus)
- Veröffentlichungsdatum und -zeit
- Inhaltskategorie (z.B. "Politik", "Wirtschaft")

Eine besondere Herausforderung stellt die Filterung externer Inhalte dar. DER SPIEGEL bindet teilweise Artikel aus anderen Publikationen wie "Bento" oder "Manager Magazin" ein. Das Modul nutzt die Bibliothek `tldextract`, um nur Artikel mit der Domain "spiegel.de" zu erfassen und externe Quellen herauszufiltern.

**2. Article-Modul (article.py)**

Das Article-Modul ist für die Extraktion vollständiger Artikelinhalte zuständig. Es implementiert einen besonders robusten Ansatz, indem es nicht nur HTML-Elemente parst, sondern auch strukturierte Daten nutzt, die in die Webseite eingebettet sind.

Konkret werden zwei JSON-Strukturen ausgewertet:
- **JSON-LD**: Ein standardisiertes Format für strukturierte Daten im Web. SPIEGEL nutzt das Schema "NewsArticle", das Metadaten wie Erstellungs-, Änderungs- und Veröffentlichungsdatum enthält.
- **Settings-JSON**: Eine SPIEGEL-spezifische JSON-Struktur mit redaktionellen Informationen wie Artikel-ID, Kanal, Unterkanal, verschiedenen Überschriftenvarianten, Einleitung, Themen-Tags und Autoreninformationen.

Für den Volltext des Artikels verwendet das Modul CSS-Selektoren, um spezifische HTML-Elemente zu identifizieren: Absätze, Überschriften und Listenpunkte innerhalb des Hauptinhaltsbereichs. Die extrahierten Textknoten werden zu einem zusammenhängenden Text zusammengeführt, wobei Leerzeichen normalisiert werden.

**3. Comments-Modul (comments.py)**

Das Comments-Modul hebt sich von den anderen beiden ab, da es nicht HTML-Scraping, sondern eine offizielle GraphQL-API nutzt. DER SPIEGEL verwendet das Kommentarsystem "Coral Talk", das über einen GraphQL-Endpunkt verfügbar ist.

Die Implementierung ist besonders sophisticated:
- Cursor-basierte Paginierung für den Abruf großer Kommentarmengen
- Rekursiver Aufbau einer verschachtelten Antwort-Struktur aus einer flachen Kommentarliste
- Extraktion umfangreicher Metadaten: Kommentar-ID, Nutzerinformationen, Moderations-Tags, Bearbeitungsstatus, Zeitstempel

Die GraphQL-Abfrage fordert Kommentare in chronologischer Reihenfolge an und durchläuft iterativ alle Seiten, bis alle Kommentare erfasst sind. Die Standard-Seitengröße beträgt 1000 Kommentare, kann aber bei Bedarf angepasst werden.

### Design-Prinzip: Drei-Funktionen-Muster

Alle Module folgen einem konsistenten Design-Muster, das drei Funktionen pro Modul vorsieht:

1. **High-Level-Funktion** (`by_date`, `by_url`, `by_article_id`): Diese Funktion bietet die einfachste Schnittstelle für Endanwender. Sie kombiniert Datenabruf und Parsing in einem einzigen Aufruf.

2. **HTML-Abruf-Funktion** (`html_by_date`, `html_by_url`): Diese Funktion ruft nur das rohe HTML ab und gibt es als String zurück. Dies ermöglicht Caching und spätere Verarbeitung.

3. **Parsing-Funktion** (`scrape_html`): Diese Funktion verarbeitet rohes HTML und extrahiert strukturierte Daten. Sie kann unabhängig vom Netzwerkzugriff getestet werden.

Dieses Muster bietet mehrere Vorteile:
- **Caching**: Nutzer können HTML speichern und mehrfach verarbeiten
- **Reproduzierbarkeit**: Gespeicherte HTML-Dateien können zu einem späteren Zeitpunkt mit aktualisierter Parsing-Logik verarbeitet werden
- **Testbarkeit**: Parsing-Logik kann ohne Netzwerkzugriff getestet werden
- **Flexibilität**: Nutzer können zwischen einfacher und fortgeschrittener Nutzung wählen

## Technologiestack und Abhängigkeiten

Die Bibliothek baut auf bewährten Python-Paketen auf:

**requests (HTTP-Client)**
Die Standard-Bibliothek für HTTP-Anfragen in Python. Wird für alle Netzwerkanfragen verwendet, sowohl für HTML-Abruf als auch für GraphQL-Anfragen.

**lxml (HTML/XML-Parser)**
Ein hochperformanter Parser mit umfassender Unterstützung für XPath und CSS-Selektoren. lxml ist deutlich schneller als alternative Parser wie BeautifulSoup und bietet mächtigere Abfragemöglichkeiten. Die Bibliothek nutzt intensiv XPath-Ausdrücke wie `string(//link[@rel="canonical"]/@href)` für präzise Datenextraktion.

**cssselect (CSS-Selektor-Unterstützung)**
Ermöglicht die Verwendung von CSS-Selektoren mit lxml. Dies macht die Artikeltext-Extraktion intuitiver: `doc.cssselect('main .word-wrap > p')`.

**dateparser (Datums-Parsing)**
Eine intelligente Bibliothek für das Parsen von Datumsangaben in verschiedenen Formaten und Sprachen. Besonders wichtig für deutsche Datumsformate und relative Zeitangaben wie "vor 2 Stunden".

**tldextract (Domain-Extraktion)**
Extrahiert die registrierte Domain aus URLs, um externe Inhalte zu filtern. Unterscheidet zuverlässig zwischen `spiegel.de` und Subdomains oder anderen Domains.

Diese Abhängigkeiten wurden sorgfältig ausgewählt, um eine Balance zwischen Funktionalität und Einfachheit zu erreichen. Die Bibliothek vermeidet schwere Frameworks und setzt auf spezialisierte Tools.

## Praktische Anwendung

### Installation und Grundlegende Nutzung

Die Installation erfolgt über den Python Package Index (PyPI):

```python
pip install spiegel-scraper
```

Ein typischer Arbeitsablauf sieht folgendermaßen aus:

```python
from datetime import date
import spiegel_scraper as spon

# Schritt 1: Artikel eines bestimmten Tages abrufen
artikelliste = spon.archive.by_date(date(2020, 1, 31))
print(f"Gefunden: {len(artikelliste)} Artikel")

# Schritt 2: Ersten Artikel im Detail abrufen
artikel_url = artikelliste[0]['url']
artikel = spon.article.by_url(artikel_url)

# Schritt 3: Kommentare abrufen (falls aktiviert)
if artikel['comments_enabled']:
    kommentare = spon.comments.by_article_id(artikel['id'])
    print(f"Kommentare: {len(kommentare)}")
```

### Erweiterte Szenarien

**Caching-Strategie für große Datenmengen**

Bei der Verarbeitung vieler Artikel empfiehlt sich eine Caching-Strategie:

```python
import os
import hashlib

def get_cached_or_fetch(url, cache_dir='cache'):
    os.makedirs(cache_dir, exist_ok=True)
    url_hash = hashlib.md5(url.encode()).hexdigest()
    cache_file = os.path.join(cache_dir, f'{url_hash}.html')

    if os.path.exists(cache_file):
        with open(cache_file, 'r', encoding='utf-8') as f:
            return f.read()
    else:
        html = spon.article.html_by_url(url)
        with open(cache_file, 'w', encoding='utf-8') as f:
            f.write(html)
        return html

# Nutzung
html = get_cached_or_fetch(artikel_url)
artikel = spon.article.scrape_html(html)
```

**Parallele Verarbeitung für Performance**

Für die Verarbeitung großer Artikelmengen kann parallele Verarbeitung die Laufzeit erheblich reduzieren:

```python
from concurrent.futures import ThreadPoolExecutor

def scrape_artikel_sicher(url):
    try:
        return spon.article.by_url(url)
    except Exception as e:
        print(f"Fehler bei {url}: {e}")
        return None

# Parallel scrapen (max. 5 gleichzeitige Anfragen)
urls = [a['url'] for a in artikelliste]
with ThreadPoolExecutor(max_workers=5) as executor:
    artikel = list(executor.map(scrape_artikel_sicher, urls))
```

### Datenanalyse und Forschungsanwendungen

Die strukturierten Daten eignen sich hervorragend für verschiedene Analysen:

**Themenverlauf über Zeit**

```python
from collections import Counter
from datetime import date, timedelta

# Artikel eines Monats sammeln
start_datum = date(2024, 1, 1)
alle_themen = []

for tag_offset in range(31):
    datum = start_datum + timedelta(days=tag_offset)
    artikel = spon.archive.by_date(datum)

    for a in artikel:
        artikel_detail = spon.article.by_url(a['url'])
        alle_themen.extend(artikel_detail['topics'])

# Häufigste Themen
themen_häufigkeit = Counter(alle_themen)
print(themen_häufigkeit.most_common(10))
```

**Kommentar-Aktivitätsanalyse**

```python
def zähle_kommentare_rekursiv(kommentare):
    total = len(kommentare)
    for kommentar in kommentare:
        total += zähle_kommentare_rekursiv(kommentar['replies'])
    return total

# Artikel mit aktivsten Diskussionen finden
artikel_aktivität = []
for artikel_meta in artikelliste:
    artikel = spon.article.by_url(artikel_meta['url'])
    if artikel['comments_enabled']:
        kommentare = spon.comments.by_article_id(artikel['id'])
        anzahl = zähle_kommentare_rekursiv(kommentare)
        artikel_aktivität.append({
            'titel': artikel['headline']['main'],
            'kommentare': anzahl
        })

# Sortieren nach Aktivität
artikel_aktivität.sort(key=lambda x: x['kommentare'], reverse=True)
```

## Technische Herausforderungen und Lösungsansätze

### Umgang mit Website-Änderungen

Web-Scraping steht stets vor der Herausforderung, dass Websites ihre Struktur ändern können. spiegel-scraper begegnet dem durch mehrere Strategien:

1. **Nutzung strukturierter Daten**: JSON-LD ist ein etablierter Standard, der seltener geändert wird als HTML-Struktur
2. **Fail-Fast-Philosophie**: Die Bibliothek wirft explizite Fehler bei Parsing-Problemen, statt stille Datenfehler zu produzieren
3. **Klare Trennung**: Das Drei-Funktionen-Muster ermöglicht einfaches Update der Parsing-Logik

### Fehlerbehandlung und Robustheit

Die aktuelle Version (1.1.1) verfolgt einen minimalistischen Ansatz bei der Fehlerbehandlung. Netzwerkfehler und Parsing-Fehler werden direkt an den Aufrufer weitergereicht. Dies ist eine bewusste Design-Entscheidung:

**Vorteile**:
- Klarer, lesbarer Code ohne extensive Try-Catch-Blöcke
- Fehler signalisieren Website-Änderungen, die Code-Updates erfordern
- Nutzer können selbst entscheiden, wie mit Fehlern umgegangen wird

**Nachteile**:
- Keine automatische Wiederholung bei temporären Netzwerkfehlern
- Keine differenzierten Fehlermeldungen

Eine detaillierte Bug-Analyse identifiziert mehrere Verbesserungsmöglichkeiten:
- Validierung von Regex-Matches vor Zugriff
- Überprüfung von JSON-Strukturen vor Zugriff auf verschachtelte Keys
- HTTP-Fehlerbehandlung mit informativen Meldungen
- Request-Timeouts zur Vermeidung hängender Anfragen
- User-Agent-Header für höfliches Scraping

Für produktive Umgebungen sind Patches verfügbar, die diese Aspekte adressieren.

## Ethische und Rechtliche Überlegungen

### Rechtliche Rahmenbedingungen

Web-Scraping bewegt sich in einem rechtlichen Graubereich. Folgende Aspekte sind zu beachten:

**Urheberrecht**: Die gescrapten Inhalte unterliegen dem Urheberrecht von DER SPIEGEL. Die Nutzung für private Forschung und Analyse ist in der Regel zulässig, kommerzielle Nutzung kann problematisch sein.

**Nutzungsbedingungen**: Die Terms of Service von SPIEGEL sollten beachtet werden. Automatisiertes Scraping in großem Umfang kann gegen diese verstoßen.

**robots.txt**: DER SPIEGEL erlaubt grundsätzlich Crawling, allerdings mit Einschränkungen. Ein respektvoller Umgang ist essentiell.

### Best Practices für verantwortungsvolles Scraping

1. **Rate Limiting**: Anfragen sollten zeitlich gestaffelt werden, um Server nicht zu überlasten:
```python
import time
for artikel in artikelliste:
    daten = spon.article.by_url(artikel['url'])
    time.sleep(1)  # 1 Sekunde Pause
```

2. **User-Agent**: Identifikation des Scrapers ermöglicht es SPIEGEL, bei Problemen Kontakt aufzunehmen

3. **Caching**: Wiederholte Anfragen für dieselben Daten sollten vermieden werden

4. **Zweckbindung**: Daten sollten nur für legitime Zwecke (Forschung, Analyse) verwendet werden

## Ausblick und Weiterentwicklung

### Potenzielle Erweiterungen

Die modulare Architektur ermöglicht verschiedene Erweiterungen:

**Unterstützung weiterer Inhaltstypen**:
- Video-Metadaten
- Bildergalerien
- Podcasts
- Live-Ticker

**Technische Verbesserungen**:
- Asynchrone Anfragen mit `asyncio` für bessere Performance
- Streaming-API für Kommentare bei sehr großen Diskussionen
- Integrierte Caching-Layer
- Automatische Retry-Logik bei Netzwerkfehlern

**Datenvalidierung**:
- Pydantic-Modelle für strukturierte Rückgabewerte
- Schema-Validierung für gescrapte Daten

### Community und Beiträge

Als Open-Source-Projekt lebt spiegel-scraper von Community-Beiträgen. Das Projekt ist auf GitHub gehostet und akzeptiert Pull Requests. Die klare Codestruktur und umfassende Dokumentation erleichtern Beiträge.

## Fazit

spiegel-scraper demonstriert, wie modernes Web-Scraping mit Python elegantly und effizient umgesetzt werden kann. Die Bibliothek überzeugt durch:

- **Klare Architektur**: Modularer Aufbau mit konsistentem Drei-Funktionen-Muster
- **Technische Robustheit**: Nutzung strukturierter Daten (JSON-LD) wo möglich
- **Praktikabilität**: Einfache API für schnellen Einstieg, flexible Optionen für fortgeschrittene Nutzung
- **Reproduzierbarkeit**: Trennung von Datenabruf und Parsing ermöglicht wissenschaftliche Reproduzierbarkeit

Für Forscher, Datenwissenschaftler und Entwickler, die mit deutschen Nachrichteninhalten arbeiten, bietet die Bibliothek eine wertvolle Grundlage. Die MIT-Lizenz erlaubt flexible Nutzung und Anpassung an spezifische Anforderungen.

Mit über 2000 Zeilen Code und umfassender Dokumentation stellt spiegel-scraper ein ausgereiftes Werkzeug dar, das Best Practices aus Web-Scraping, Python-Entwicklung und Open-Source-Software vereint. Die kontinuierliche Weiterentwicklung und die aktive Wartung sichern die Zukunftsfähigkeit des Projekts.

Ob für akademische Forschung, Medienanalyse oder journalistische Recherche – spiegel-scraper bietet die technische Grundlage für datengetriebene Analysen deutscher Nachrichtenlandschaft. Die Kombination aus Einfachheit, Leistungsfähigkeit und Erweiterbarkeit macht die Bibliothek zu einem wertvollen Werkzeug im Python-Ökosystem.
