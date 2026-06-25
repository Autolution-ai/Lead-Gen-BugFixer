# GW-LeadGen — Vollständige Projektdokumentation

> Erstellt am 25.06.2026 · Für frischen Kontext in einem neuen Chat

---

## 1. Was ist das hier?

**GW-LeadGen** ist ein Elite-Leadgenerierungssystem für eine deutsche Webdesign-Agentur. Das System findet automatisch kleine Handwerksbetriebe (Sanitär, Elektriker, Dachdecker usw.) mit schlechten Websites, bewertet sie per KI, und bereitet sie für einen Kaltanruf vor.

**Kernprinzip:** Je schlechter die Website des Betriebs → desto besserer Lead (niedrigerer Score = besser).

---

## 2. Architektur: Three-Tier-App

```
┌──────────────────────────────────────────────────────────────────┐
│  FRONTEND  (React + Vite + TypeScript)                           │
│  Port: 5173 (lokal) · Vercel (Produktion)                        │
│  Tinder-Style Swipe-UI für manuelle Lead-Überprüfung             │
└────────────────────────┬─────────────────────────────────────────┘
                         │ HTTP (REST API)
┌────────────────────────▼─────────────────────────────────────────┐
│  BACKEND  (Python FastAPI + SQLAlchemy async)                    │
│  Port: 8000 (lokal) · Railway (Produktion)                       │
│  Orchestriert Pipeline · Hält SQLite-DB · Ruft Claude API auf    │
│  Schreibt gefilterte Leads nach Close CRM                        │
└────────────────────────┬─────────────────────────────────────────┘
                         │ HTTP zu :3001/batch
┌────────────────────────▼─────────────────────────────────────────┐
│  SCRAPER  (Node.js + Playwright + TypeScript)                    │
│  Port: 3001 (lokal) · Railway (Produktion)                       │
│  Crawlt Websites: Screenshot, Tech-Stack, SEO-Signale, Kontakte  │
│  Kann auch Google Maps direkt scrapen (ohne Apify)               │
└──────────────────────────────────────────────────────────────────┘
```

---

## 3. Die Pipeline

```
Discovery → Pre-filter → Enrichment (Crawl) → Hard Filter → AI Scoring → Swipe-Review → CRM Export
```

**Kritische Invariante:** Nur Leads mit `review_status = 'accepted'` (Mensch hat rechts gewischt) werden an Close CRM exportiert. Die KI ist nur ein Pre-Filter — sie exportiert NIE automatisch.

### Schritt für Schritt

| Schritt | Service | Was passiert |
|---------|---------|-------------|
| **Discovery** | Backend → Apify | Apify `compass~crawler-google-places` liefert Firmennamen, Adresse, Telefon, ggf. Website-URL |
| **Website-Discovery** | Backend → Scraper `/find-website` | Falls Apify keine URL mitliefert: Google-Suche via Playwright nach `"Firmenname Stadt"` |
| **Enrichment (Crawl)** | Backend → Scraper `/batch` | Playwright crawlt jede Website: Screenshot, Tech-Stack, SEO-Signale, Kontaktdaten, Impressum-Parser |
| **Hard Filter** | Backend | Regelbasiert: kein Website → raus; kein Telefon (wenn gefordert) → raus; Tech-Stack-Filter; Quality-Score-Schranken |
| **AI Scoring** | Backend → Claude API | Claude bewertet Design (50%), SEO (30%), Conversion (20%) mit Multimodal-Screenshot. Niedrig = besserer Lead |
| **Swipe-Review** | Frontend | Vertriebler sieht Lead-Karte mit Score, Pain Points, Screenshot. Rechts = accept, Links = reject |
| **CRM Export** | Backend → Close CRM | Nur `accepted` Leads werden per API in Close CRM angelegt |

---

## 4. Deployment

| Service | Plattform | Branch | URL-Muster |
|---------|-----------|--------|------------|
| Frontend | **Vercel** | `main` (auto-deploy) | `*.vercel.app` |
| Backend | **Railway** | `main` (auto-deploy) | `*.railway.app` |
| Scraper | **Railway** | `main` (auto-deploy) | `*.railway.app` (anderer Service) |

**Aktiver Entwicklungs-Branch:** `claude/kind-planck-4jx17`

---

## 5. Umgebungsvariablen

### Backend (Railway Environment Variables)

| Variable | Beschreibung | Pflicht? |
|----------|-------------|---------|
| `ANTHROPIC_API_KEY` | Claude API-Schlüssel | Ja |
| `APIFY_TOKEN` | Apify-Token für Google Maps | Ja (sonst Playwright-Fallback) |
| `SCRAPER_URL` | URL des Railway-Scraper-Service | Ja (z.B. `https://scraper.railway.app`) |
| `DATABASE_URL` | SQLite-Pfad (auto-generiert) | Nein |
| `DATA_DIR` | Wo SQLite gespeichert wird | Nein |
| `MASTER_ENCRYPTION_KEY` | Fernet-Key für Credential-Verschlüsselung | Empfohlen (sonst ephemeral) |
| `CORS_ORIGINS` | JSON-Array mit Frontend-URLs | Ja (Vercel-URL eintragen!) |
| `CLOSE_CRM_API_KEY` | Kann auch über Settings-UI gesetzt werden | Nein |

### Scraper (Railway Environment Variables)

| Variable | Beschreibung |
|----------|-------------|
| `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH` | Pfad zu Chromium (Railway setzt das automatisch wenn Playwright installiert) |

### Kritische CORS-Falle
`CORS_ORIGINS` muss als JSON-Array gesetzt sein:
```
CORS_ORIGINS=["https://deine-app.vercel.app","http://localhost:5173"]
```
Ohne die Vercel-URL: Frontend bekommt 403/CORS-Fehler auf alle API-Calls.

---

## 6. Datenbankschema (SQLite)

**Datei:** `data/leads.db` (auto-erstellt beim Start via `init_db()`, kein Alembic)

### Tabellen
- `scrape_sessions` — eine pro Suchanfrage (Nische + Stadt)
- `leads` — alle gefundenen/verarbeiteten Leads
- `filter_criteria` — pro Session gespeicherte Filterregeln
- `app_settings` — Runtime-Config (Close CRM API Key, etc.)

### Wichtige Lead-Status-Felder
```
enrichment_status: pending | crawling | done | failed | skipped
filter_status: pending | passed | rejected
ai_score_status: pending | scored | failed | skipped
review_status: pending | accepted | rejected
```

---

## 7. Key-Files im Code

| Datei | Funktion |
|-------|---------|
| `backend/services/scrape_orchestrator.py` | **Herzstück.** Orchestriert die gesamte Pipeline, Session-Lifecycle, Batch-Crawl-Calls |
| `backend/services/ai_scorer.py` | Claude-Aufruf, System-Prompt mit Scoring-Rubrik, Tool-Use für strukturierten Output |
| `backend/services/lead_source.py` | Apify-Integration, Payload-Aufbau, Fehlerbehandlung |
| `backend/services/lead_filter.py` | Hard-Filter-Regeln (regelbasiert, kein AI) |
| `backend/services/close_crm.py` | Close CRM Export-Logik |
| `backend/services/credentials.py` | Verschlüsselte Credential-Speicherung (Fernet) |
| `backend/schemas/lead.py` | Pydantic-Schemas, inkl. JSON-String→List Fix für SQLite |
| `backend/config.py` | Settings (Pydantic BaseSettings, lädt `.env`) |
| `scraper/src/services/crawler.ts` | **Playwright-Crawler.** Navigiert, screenshottet, extrahiert alles |
| `scraper/src/services/seoSignals.ts` | DOM-Auswertung für SEO-Signale via `page.evaluate()` |
| `scraper/src/services/browser.ts` | Chromium-Singleton-Management |
| `scraper/src/services/techDetector.ts` | Tech-Stack-Erkennung (WordPress, Wix, React, etc.) |
| `scraper/src/services/contactExtractor.ts` | E-Mail, Telefon, Social-Links aus HTML |
| `scraper/src/services/findWebsite.ts` | Google-Suche via Playwright wenn Apify keine URL liefert |
| `scraper/src/services/discover.ts` | Direktes Google-Maps-Scraping via Playwright (Fallback ohne Apify) |
| `frontend/src/components/ReviewCard.tsx` | Swipe-UI-Karte (Tinder-Stil) |
| `frontend/src/pages/SessionDetail.tsx` | Session-Detailansicht mit Lead-Liste |

---

## 8. AI Scoring im Detail

**Modell:** `claude-haiku-4-5` (bulk) + `claude-sonnet-4-6` (judge) — konfigurierbar in `config.py`

**Input pro Lead:**
- Screenshot (JPEG, above-fold + full-page)
- Tech-Stack-Daten (CMS, Frameworks, etc.)
- SEO-Signale (title, h1_count, has_schema_org, has_sitemap, etc.)

**Output via `score_website` Tool-Use:**
```json
{
  "design_score": 0-100,
  "seo_score": 0-100,
  "conversion_score": 0-100,
  "overall_score": 0-100,
  "reasoning": "2-3 Sätze Deutsch",
  "pain_points": ["Pain Point 1", "Pain Point 2"],
  "redesign_pitch_angle": "Gesprächseinstieg für Kaltanruf"
}
```

**Gewichtung overall_score:** 50% Design + 30% SEO + 20% Conversion

**Qualifizierungsschwellen:**
- `design_score < 72` → qualifiziert (Relaunch-Pitch)
- `seo_score < 68` → qualifiziert (SEO-Pitch)
- `conversion_score < 65` → qualifiziert (Conversion-Pitch)
- Nur NICHT qualifiziert wenn ALLE drei Schwellen überschritten

**Absolutes Verbot im Prompt:**
- Kein HTTPS als Pain Point (unzuverlässige Messung)
- Keine Ladezeit/Page-Speed-Aussagen (Railway-Netzwerk verfälscht Messung)

---

## 9. Apify-Integration

**Actor:** `compass~crawler-google-places`

**Minimal-Payload (nur diese zwei Felder — mehr führt zu 400-Fehlern):**
```python
payload = {
    "searchStringsArray": [f"{niche} {location} Deutschland"],
    "maxCrawledPlaces": max_results,
}
```

**Wichtige Limits:**
- Timeout: 600 Sekunden
- Apify liefert oft Leads **ohne Website-URL** → `_discover_missing_websites()` macht dann Google-Suche

**Fallback:** Wenn kein `APIFY_TOKEN` gesetzt → direktes Google-Maps-Scraping via Playwright (`discover.ts`)

---

## 10. Bekannte Bugs (behoben) & deren Ursachen

### ✅ Apify 400 Bad Request
**Ursache:** Ungültige Parameter im Payload (`scrapeContacts`, `maxImages`, `deeperCityScrape`, `countryCode`, `language` — Apify-Actor akzeptiert diese nicht)
**Fix:** Payload auf absolutes Minimum reduziert

### ✅ 42 Leads auto-qualifiziert mit Fake-Daten
**Ursache:** `_enrich_batch` fing Service-Level-Fehler still ab und markierte alle Leads als `failed` → `_auto_qualify_broken_lead()` wurde für ALLE aufgerufen (nicht nur per-Lead-Fehler)
**Fix:** Service-Level-Fehler werden jetzt re-raised → Session schlägt sauber fehl

### ✅ 0 crawlbare Leads (Website-Discovery fehlte)
**Ursache:** `_discover_missing_websites()` wurde nur bei CSV-Uploads aufgerufen, nicht bei regulären Apify-Sessions
**Fix:** Discovery-Step in `run_session()` hinzugefügt

### ✅ Browser-Crash (--single-process Flag)
**Ursache:** `--single-process` Chromium-Flag ist in Docker/Railway fatal ("Cannot use V8 Proxy resolver in single process mode")
**Fix:** Flag entfernt; Browser-Singleton-Recovery verbessert

### ✅ Massenhafter Crawl-Timeout (KERNURSACHE der meisten Fehler)
**Ursache:** `page.locator().getAttribute()` und `page.locator().count()` haben 30-Sekunden-Standard-Timeout. Wenn ein Element nicht existiert, wartet Playwright 30 Sekunden bevor es aufgibt. Bei 20 solchen Aufrufen = 10 Minuten pro Seite.
**Betroffene Dateien:**
- `seoSignals.ts` — title, meta, h1, images, links, analytics-Checks
- `crawler.ts` — Impressum-Link-Erkennung
**Fix:** Alle DOM-Abfragen auf `page.evaluate()` umgestellt (liest bereits geladenes DOM sofort, kein Timeout)

### ✅ 500 auf /api/leads/accepted
**Ursache:** `ai_pain_points` wird in SQLite als JSON-String gespeichert, Pydantic erwartete eine Liste
**Fix:** `BeforeValidator` in `backend/schemas/lead.py` der JSON-String → Python-Liste konvertiert

### ✅ Vercel Build-Fehler
**Ursache 1:** Fehlender `React`-Import in `Upload.tsx` (alle JSX-Fehler)
**Ursache 2:** Falscher Feldname `rejected_no_url` statt `needs_website_discovery`
**Fix:** Beide in `frontend/src/pages/Upload.tsx` korrigiert

---

## 11. Aktuelle potenzielle Problemstellen

### 🔶 Deduplication kann "0 gefunden" verursachen
Das System dedupliziert über Hostnamen UND Telefonnummer. Wenn dieselbe Nische + Stadt mehrfach gesucht wird, werden bekannte Leads übersprungen. Das ist kein Bug, aber verwirrend: Session endet mit "0 leads found" obwohl Apify 20 zurückgibt.
**Hinweis für Nutzer:** Neue Nischen/Städte verwenden oder Datenbank zurücksetzen.

### 🔶 SQLite auf Railway = persistentes Volume erforderlich
Railway-Services sind ephemeral (Neustart = neue Instanz). Ohne gemountetes persistentes Volume wird die SQLite-DB bei jedem Neustart gelöscht.
**Prüfen:** Railway → Backend Service → Settings → "Add Volume" mit Mount Path `/app/data`

### 🔶 Screenshot-Pfade zwischen Backend und Scraper
Der Scraper speichert Screenshots lokal in `/screenshots/`. Das Backend referenziert sie. Bei Railway sind das zwei separate Services mit separatem Filesystem.
**Problem:** Backend kann Scraper-Screenshots nicht lesen wenn sie auf unterschiedlichen Railway-Instanzen laufen.
**Lösung:** Entweder Screenshots per Base64 im API-Response übertragen, oder ein Shared Volume (Railway unterstützt das nur eingeschränkt), oder Screenshots in Cloud-Storage (S3/R2) auslagern.

### 🔶 master_encryption_key ephemeral ohne ENV-Variable
Wenn `MASTER_ENCRYPTION_KEY` nicht in Railway gesetzt ist, wird ein zufälliger Key beim Start generiert. Nach jedem Neustart sind alle verschlüsselten Credentials (Close CRM API Key, etc.) unlesbar.
**Fix:** `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"` ausführen → Output als `MASTER_ENCRYPTION_KEY` in Railway eintragen.

### 🔶 CORS_ORIGINS muss Vercel-URL enthalten
Wenn die Vercel-Deployment-URL wechselt (neues Projekt, neuer Branch), muss `CORS_ORIGINS` in Railway aktualisiert werden.

### 🔶 scraper_concurrency = 3 (bewusst niedrig)
Nach Browser-Crashes wurde die Parallelität von 5 auf 3 reduziert. Das verlangsamt Batch-Crawls. Kann nach erfolgreicher Stabilisierung auf 4-5 erhöht werden.

### 🔶 findWebsite.ts — Locator mit 2s Timeout
In `findWebsite.ts` wird für den Google Cookie-Banner `page.locator().isVisible({ timeout: 2000 })` verwendet. Das ist OK (kurzer Timeout), aber könnte bei langsamen Google-Antworten gelegentlich zu Problemen führen.

### 🔶 discover.ts — voller Locator-Einsatz
`discover.ts` (direktes Google-Maps-Scraping ohne Apify) verwendet viele `locator()` Aufrufe. Falls der Apify-Fallback aktiv wird, könnten dieselben Timeout-Probleme auftreten.

---

## 12. Datenbankmodelle (Kurzübersicht)

```python
class Lead:
    id, session_id
    name, website_url, phone, email, address, city, niche
    # Enrichment
    enrichment_status  # pending|crawling|done|failed|skipped
    cms, tech_stack (JSON), emails_found (JSON), phones_found (JSON)
    social_links (JSON), contact_persons (JSON)
    quality_score, quality_breakdown (JSON)
    seo_signals (JSON)
    has_contact_form, last_updated_date, last_updated_source
    screenshot_path, above_fold_screenshot_path
    # AI Scoring
    ai_score_status  # pending|scored|failed|skipped
    ai_design_score, ai_seo_score, ai_conversion_score, ai_overall_score
    ai_reasoning, ai_pain_points (JSON), ai_redesign_pitch_angle
    ai_qualified  # Boolean
    # Filter
    filter_status  # pending|passed|rejected
    filter_fail_reason
    # Review
    review_status  # pending|accepted|rejected
```

---

## 13. Lokale Entwicklung

```bash
# Voraussetzung: Node.js 18+, Python 3.11+

cp .env.example .env
# .env bearbeiten: ANTHROPIC_API_KEY und APIFY_TOKEN eintragen

# Scraper
cd scraper
npm install
npx playwright install chromium
npm run dev        # läuft auf :3001

# Backend
cd backend
pip install -r requirements.txt
uvicorn main:app --reload   # läuft auf :8000

# Frontend
cd frontend
npm install
npm run dev        # läuft auf :5173
```

Öffne http://localhost:5173

---

## 14. API-Endpunkte (wichtigste)

| Methode | Pfad | Funktion |
|---------|------|---------|
| POST | `/api/sessions` | Neue Session starten (Nische + Stadt) |
| GET | `/api/sessions` | Alle Sessions auflisten |
| GET | `/api/sessions/{id}` | Session-Details + Lead-Liste |
| POST | `/api/sessions/{id}/rescore` | AI-Scoring wiederholen |
| GET | `/api/leads/accepted` | Alle akzeptierten Leads (für CRM-Export) |
| PATCH | `/api/leads/{id}/review` | Lead akzeptieren/ablehnen |
| POST | `/api/export/close-crm` | Akzeptierte Leads → Close CRM pushen |
| GET | `/api/settings` | App-Einstellungen lesen |
| POST | `/api/settings` | API-Keys etc. speichern |
| POST | `/api/uploads` | CSV-Upload für manuelle Lead-Liste |

**Scraper-Endpunkte (intern, nur vom Backend aufgerufen):**
| Methode | Pfad | Funktion |
|---------|------|---------|
| POST | `/batch` | Batch-Crawl von Websites |
| POST | `/find-website` | Google-Suche nach Website-URL |

---

## 15. Geplante/mögliche Verbesserungen

- **Screenshot-Sharing lösen:** S3/Cloudflare R2 für Scraper-Screenshots statt lokalem Filesystem (kritisch für Railway-Deployment)
- **PostgreSQL statt SQLite:** SQLite auf Railway mit persistentem Volume funktioniert, ist aber fragil. Migration auf PostgreSQL (Railway bietet das an) wäre stabiler
- **Webhook statt Polling:** Frontend pollt aktuell `/api/sessions/{id}` für Status-Updates. Server-Sent Events oder WebSocket wäre effizienter
- **Retry-Logik für Crawl-Fehler:** Fehlgeschlagene Crawls werden nicht wiederholt. Ein einfacher 1x-Retry würde transiente Fehler abfangen
- **discover.ts Locator-Timeouts:** Falls Apify-Fallback benötigt wird, sollten auch die `locator()` Calls in `discover.ts` auf `page.evaluate()` umgestellt werden
- **Rate Limiting auf Backend-Seite:** Kein Schutz gegen zu viele gleichzeitige Sessions vom Frontend

---

## 16. Wichtige Konfigurationswerte

```python
# config.py
scraper_concurrency = 3        # Parallele Crawl-Requests (bewusst niedrig nach Crashes)
ai_model_bulk = "claude-haiku-4-5"
ai_model_judge = "claude-sonnet-4-6"
kaufkraft_threshold = 50        # Minimum Kaufkraft-Score
quality_threshold = 75          # Minimum Quality-Score

# crawler.ts
NAV_TIMEOUT = 45_000            # ms — Navigation Timeout
networkidle_timeout = 8_000     # ms — Warten bis Netzwerk idle

# lead_source.py
apify_timeout = 600             # Sekunden — Apify Actor Timeout
```
