# -*- coding: utf-8 -*-
"""BZP: przyrostowe pobieranie API -> istniejąca SQLite -> raport HTML + XLSX.

Samodzielny skrypt. Parser i deduplikacja bazują na notebooku
analiza_BZP_20GB_SQLite_v6_sprostowania_HTML_8_2.ipynb użytkownika.
Nie kasuje historycznych rekordów finalnych ani korekt QA. Nie przelicza całej bazy.
Dane do pobrania są archiwizowane w JSONL.GZ (atomowo), a import jest transakcyjny.
Wersja 2: szerszy zakres pobierania, nakładające się okna API, lokalny filtr UTC,
obsługa powtórzeń objectId i osobna statystyka rekordów spoza zakresu.
Wersja 3: pobieranie tylko do końca wczorajszego dnia w Polsce.
Wersja 4: bezpieczne otwieranie SQLite tylko do odczytu, automatyczny raport
z ostatnich 30 pełnych dni przy aktualnej bazie, bez API i bez zapisu w SQLite.
Wersja 5: pomyślny odczyt próbny przed walidacją schematu; jeśli SQLite
potrzebuje zapisu technicznego (odzyskanie dziennika/WAL), kontrolowany fallback
mode=rw z blokadą zmian SQL w bazie głównej.
Wersja 6: bezwzględna bramka przed API oparta na liczbie publikacji z wczoraj
(według daty w Polsce, nie tylko MAX(pub_utc)). Jeśli są, tylko raport 30 dni
i zakończenie działania. Ochrona przed niekończącą się paginacją API.
Python 3.10+; pip install requests beautifulsoup4 pandas numpy matplotlib tzdata openpyxl

V7: czyta listy TOP100 z TXT (AST, bez exec), stosuje algorytmy audytu
z notebooka, zachowuje wcześniejsze korekty i wykluczenia. Przy aktualnej
bazie tworzy wyłącznie nakładkę raportową TEMP i raport, bez API/zapisu.
Przy rzeczywistym imporcie stosuje plan QA po kopii zapasowej w transakcji.
V8: bezwzględny STOP całego pobierania po pierwszej publikacji po końcu
wczorajszego dnia (także na stronie mieszanej). Log pokazuje faktyczne
daty każdej strony w Europe/Warsaw. Baza z publikacją dzisiejszą lub
wczorajszą przechodzi do raportu bez API. Niepełne pobranie nie zmienia SQLite.
V9: zawsze eksportuje dwa tygodniowe XLSX (udzielone i wykonane), po 10
arkuszy, oraz TOP100. Wszystko z pełnej bazy, z tych samych widoków QA
i migawki SQLite co HTML. Wyliczenia weryfikowane przed publikacją plików.
V10: rzeczywiste daty Excel (yyyy-mm-dd), stałe nazwy BZP_ZAWARTE_source.xlsx
i BZP_WYKONANIE_source.xlsx w głównym katalogu aktualizacje_bzp (lub --output).
Tryb TEST zapisuje pliki wyłącznie w katalogu testowym. Pozostałe zasady bez zmian.
V11: trzeci plik BZP_OGLOSZONE_source.xlsx – nowo ogłoszone postępowania
z wartością szacunkową (announced_unique), z tym samym panelem tygodniowym
i dodatkową kontrolą pokrycia kwotami wszystkich ogłoszeń ContractNotice.
Nie są to zawarte umowy. Brak wartości nie jest zerową wartością postępowania.
V12: naprawiono przedwczesne zakończenie importu przy publikacjach z dzisiaj.
Zapytania i import wyłącznie do zamrożonego końca wczoraj (Europe/Warsaw).
Publikacje późniejsze są pomijane, bez przerywania stron, typów i okien.
Luki w ostatnich 45 dniach kalendarzowych (kontrola pon.–pt.) uruchamiają
uzupełnianie mimo nowszych pojedynczych rekordów.
Zakończone zapytania są zapisywane lokalnie, by po błędzie wznowić ten sam zakres.
Eksport pokazuje rzeczywisty zakres bazy i ostatnią datę w danej mierze.
--from-date pozwala wymusić uzupełnienie od wskazanej daty.
Reguły V12 zastępują wcześniejszy bezwzględny STOP z V8–V11.
"""
from __future__ import annotations

import argparse, ast, base64, calendar, csv, gc, gzip, hashlib, html as html_lib
import io, json, logging, math, os, re, shutil, sqlite3, sys, time, unicodedata, uuid
from collections import Counter, defaultdict
from contextlib import closing
from datetime import date, datetime, timedelta, timezone
from decimal import Decimal, InvalidOperation, ROUND_HALF_UP
from datetime import datetime as _dt82, timezone as _tz82
from email.utils import parsedate_to_datetime
from functools import lru_cache
from pathlib import Path
from typing import Any, Iterator
from zoneinfo import ZoneInfo

os.environ.setdefault('OMP_NUM_THREADS', '1')
os.environ.setdefault('OPENBLAS_NUM_THREADS', '1')
os.environ.setdefault('MKL_NUM_THREADS', '1')
import numpy as np
import pandas as pd
import requests
import urllib3
from bs4 import BeautifulSoup

# ========================== KONFIGURACJA ==========================
DB_PATH = Path(r'c:\Users\S1624089\3D Objects\!BAZA_PLIKOW\Zamowienia_publiczne_API\bzp_21_26.sqlite')
OUTPUT_DIR = DB_PATH.parent / 'aktualizacje_bzp'
API_URL = 'https://ezamowienia.gov.pl/mo-board/api/v1/notice'
TIMEZONE = 'Europe/Warsaw'
LOCAL_TZ = ZoneInfo(TIMEZONE)
OVERLAP_DAYS = 7  # ponowne pobranie 7 dni wstecz od MAX(pub_utc), bez podwójnego liczenia
API_WINDOW_PADDING_DAYS = 1  # poszerz okna, ale nigdy poza koniec wczorajszego dnia
START_DATE_IF_EMPTY = None  # np. '2026-01-01'; normalnie baza istnieje i zawiera dane
CHUNK_DAYS = 7  # krótkie okna, każda odpowiedź strumieniowo do archiwum
PAGE_SIZE = 100  # gotowe na zmianę produkcyjną 11.01.2027
MAX_API_PAGES_PER_QUERY = 1000  # bezpiecznik dla pojedynczego okna i typu
MAX_API_DOWNLOAD_MINUTES = 120  # skończony budżet, także dla zaległości kilku tygodni
CHECK_RECENT_GAPS_DAYS = 45  # liczba dni kalendarzowych do kontroli brakujących dni roboczych
API_CHECKPOINT_VERSION = 'v12'  # ukończone zapytania wznawiane dla tego samego zakresu i bazy
REQUEST_INTERVAL_SECONDS = 2.2  # oficjalny limit 30 zapytań/min/IP
REQUEST_TIMEOUT_SECONDS = 90
MAX_TRANSIENT_RETRIES = 6
MAX_RATE_LIMIT_RETRIES = 12
FIRST_RATE_LIMIT_WAIT = 60.0  # 403/429: respektuj Retry-After i odczekaj co najmniej minutę
VERIFY_SSL = True  # zmień wyłącznie świadomie; preferuj firmowy pakiet CA
CA_BUNDLE = os.environ.get('BZP_CA_BUNDLE')  # opcjonalna ścieżka do PEM firmowego CA
SQLITE_CACHE_MB = 96
# Zezwól SQLite na odzyskanie dziennika/WAL przy odczycie, jeśli mode=ro zawodzi.
# False = wymuś ścisły mode=ro; True nie zezwala aplikacji na zmianę rekordów.
ALLOW_SQLITE_READ_RECOVERY = True
REQUIRE_FINISHED_IMPORT = True
CREATE_BACKUP = True
KEEP_RAW_ARCHIVE = True
LARGE_CONTRACT_PLN = 300_000_000.0
REPORT_RECENT_WEEKS = 16
REPORT_DAYS_IF_CURRENT = 30  # pełne dni kalendarzowe do wczoraj włącznie
# Kursy i konwencje z dotychczasowej bazy v6 (nie kursy bieżące NBP).
FX_TO_PLN = {'PLN':1.0, 'EUR':4.30, 'USD':3.75, 'GBP':5.00}
FX_UNSPECIFIED_CURRENCY = 'PLN'
AUTO_APPLY_BZP_82_X100 = True  # tylko udokumentowana, jednoznaczna zmiana 8.2
AUTO_APPLY_BZP_82_OTHER = False  # inne mnożniki kieruj do audytu
PKO_FONT_PATH = Path(r'\\bank.ad.pkobp.pl\dfs\DaneGrupowe\DAE\MAKRO\Wlasne\Szymon\PKOFont2024-Regular.ttf')
FONT_PATH_OVERRIDE = os.environ.get('BZP_FONT_PATH_OVERRIDE')
REQUIRE_PKO_FONT = True  # brak cichej zamiany czcionki; --allow-font-fallback do testów
CHART_COLORS = ['#000066','#3366FF','#FF2038','#B1D2FF','#00D746','#3333CC','#FFCC00','#939393']
NOTICE_TYPES = [
    'ContractNotice','AgreementIntentionNotice','TenderResultNotice','CompetitionNotice',
    'CompetitionResultNotice','NoticeUpdateNotice','AgreementUpdateNotice','ContractPerformingNotice',
    'CircumstancesFulfillmentNotice','SmallContractNotice','ConcessionNotice',
    'ConcessionIntentionAgreementNotice','NoticeUpdateConcession','ConcessionAgreementNotice',
    'ConcessionUpdateAgreementNotice',
]
logging.basicConfig(level=logging.INFO,format='%(asctime)s | %(levelname)s | %(message)s',datefmt='%Y-%m-%d %H:%M:%S')
logger = logging.getLogger('bzp_incremental')
conn = None  # oryginalny parser i funkcje deduplikacji korzystają z połączenia globalnego
RUN_ID = None
KEYS = {'announced_unique':'procedure_key','awarded_final':'award_key','performance_final':'performance_key'}
STAGES = {'announced_unique':'announced','awarded_final':'awarded','performance_final':'performed'}


# --- downloader ---
def format_api_datetime(value: datetime) -> str:
    return value.strftime("%Y-%m-%dT%H:%M:%S")

def extract_records(payload: Any) -> list[dict[str, Any]]:
    if isinstance(payload, list):
        if not all(isinstance(item, dict) for item in payload):
            raise ValueError("Lista z API zawiera elementy inne niz obiekty.")
        return payload

    if isinstance(payload, dict):
        for key in ("items", "results", "data", "notices", "value", "content"):
            value = payload.get(key)
            if isinstance(value, list):
                if not all(isinstance(item, dict) for item in value):
                    raise ValueError(f"Pole {key!r} z API zawiera elementy inne niz obiekty.")
                return value

    raise ValueError(f"Nieobslugiwany format odpowiedzi API: {type(payload).__name__}")

def get_object_id(record: dict[str, Any]) -> str | None:
    for key in ("objectId", "ObjectId", "objectID", "id"):
        if record.get(key) is not None:
            return str(record[key])
    return None

class DownloadWindowError(RuntimeError):
    """Pobieranie przerwane dla bezpieczeństwa; zakres nie jest kompletny."""


class RequestController:
    """Ogranicza tempo zapytan i zwieksza odstep po HTTP 403/429."""

    def __init__(self, deadline=None) -> None:
        self.last_request_at: float | None = None
        self.next_rate_limit_wait = FIRST_RATE_LIMIT_WAIT
        self.deadline = deadline

    def remaining_time(self):
        if self.deadline is None:
            return None
        remaining = self.deadline - time.monotonic()
        if remaining <= 0:
            raise DownloadWindowError('Przekroczono budżet czasu pobierania API. Import niekompletny.')
        return remaining

    def sleep_with_budget(self, seconds):
        remaining = self.remaining_time()
        if remaining is not None and seconds >= remaining:
            raise DownloadWindowError('Wymagany czas oczekiwania na API przekracza budżet pobierania. Import niekompletny.')
        time.sleep(seconds)

    def before_request(self) -> None:
        self.remaining_time()
        if self.last_request_at is not None:
            remaining = (
                self.last_request_at + REQUEST_INTERVAL_SECONDS - time.monotonic()
            )
            if remaining > 0:
                self.sleep_with_budget(remaining)
        self.last_request_at = time.monotonic()

    def wait_after_rate_limit(self, response: requests.Response) -> float:
        wait_seconds = self.next_rate_limit_wait
        self.next_rate_limit_wait = min(300.0, self.next_rate_limit_wait * 2.0)

        retry_after = response.headers.get("Retry-After")
        if retry_after:
            try:
                server_wait = float(retry_after)
            except ValueError:
                try:
                    until = parsedate_to_datetime(retry_after)
                    if until.tzinfo is None:
                        until = until.replace(tzinfo=timezone.utc)
                    server_wait = (until - datetime.now(timezone.utc)).total_seconds()
                except (TypeError, ValueError, OverflowError):
                    server_wait = 0.0
            wait_seconds = max(wait_seconds, server_wait)

        wait_seconds = max(0.0, wait_seconds)
        logger.warning(
            "HTTP %s (ograniczenie zapytan). Przerwa %.1f s; kolejna %.1f s.",
            response.status_code,
            wait_seconds,
            self.next_rate_limit_wait,
        )
        self.sleep_with_budget(wait_seconds)
        return wait_seconds

def get_json_with_retries(
    session: requests.Session,
    controller: RequestController,
    params: dict[str, Any],
) -> Any:
    rate_limit_failures = 0
    transient_failures = 0

    while True:
        controller.before_request()
        remaining = controller.remaining_time()
        request_timeout = REQUEST_TIMEOUT_SECONDS if remaining is None else min(REQUEST_TIMEOUT_SECONDS,remaining)
        try:
            response = session.get(
                API_URL,
                params=params,
                timeout=request_timeout,
                verify=(CA_BUNDLE or VERIFY_SSL),
            )
        except (requests.exceptions.Timeout, requests.exceptions.ConnectionError) as error:
            transient_failures += 1
            if transient_failures >= MAX_TRANSIENT_RETRIES:
                raise RuntimeError("Zbyt wiele bledow polaczenia lub timeoutow.") from error
            wait_seconds = min(2 * transient_failures, 30)
            logger.warning("Blad polaczenia: %s; ponawiam za %s s.", error, wait_seconds)
            controller.sleep_with_budget(wait_seconds)
            continue

        if response.status_code == 200:
            try:
                return response.json()
            except ValueError as error:
                raise RuntimeError("API zwrocilo niepoprawny JSON.") from error

        if response.status_code == 400:
            raise RuntimeError(f"HTTP 400 (niepoprawne parametry): {response.text[:1000]}")

        if response.status_code in (403, 429):
            rate_limit_failures += 1
            if rate_limit_failures >= MAX_RATE_LIMIT_RETRIES:
                raise RuntimeError(
                    f"HTTP {response.status_code}: limit zapytan albo odmowa dostepu "
                    f"po {rate_limit_failures} probach; odpowiedz: {response.text[:500]}"
                )
            controller.wait_after_rate_limit(response)
            continue

        if 500 <= response.status_code < 600:
            transient_failures += 1
            if transient_failures >= MAX_TRANSIENT_RETRIES:
                raise RuntimeError(f"HTTP {response.status_code}: zbyt wiele bledow serwera.")
            wait_seconds = min(2 * transient_failures, 30)
            logger.warning("HTTP %s; ponawiam za %s s.", response.status_code, wait_seconds)
            controller.sleep_with_budget(wait_seconds)
            continue

        raise RuntimeError(f"Nieoczekiwany HTTP {response.status_code}: {response.text[:1000]}")

def csv_safe(record: dict[str, Any]) -> dict[str, Any]:
    return {
        key: json.dumps(value, ensure_ascii=False, separators=(",", ":"))
        if isinstance(value, (list, dict))
        else ("" if value is None else value)
        for key, value in record.items()
    }

# --- oryginalny schemat v6 ---
SCHEMA_V6 = '\nCREATE TABLE IF NOT EXISTS input_files (\n    file_path TEXT PRIMARY KEY, file_sig TEXT NOT NULL,\n    row_checkpoint INTEGER NOT NULL DEFAULT 0,\n    completed INTEGER NOT NULL DEFAULT 0,\n    inserted INTEGER NOT NULL DEFAULT 0,\n    duplicate_rows INTEGER NOT NULL DEFAULT 0,\n    replaced_rows INTEGER NOT NULL DEFAULT 0,\n    malformed_rows INTEGER NOT NULL DEFAULT 0,\n    started_at TEXT, finished_at TEXT\n);\nCREATE TABLE IF NOT EXISTS notices (\n    notice_key TEXT PRIMARY KEY, object_id TEXT, tender_id TEXT, ocds_id TEXT,\n    bzp_number TEXT, bzp_family TEXT, notice_type TEXT, requested_notice_type TEXT,\n    pub_utc TEXT, pub_local_day TEXT, week_start TEXT, iso_week_key TEXT,\n    order_type TEXT, title TEXT, cpv TEXT, cpv_division TEXT, cpv_division_name TEXT,\n    sector_code TEXT, sector TEXT, province TEXT,\n    organization_id TEXT, organization_national_id TEXT, organization_name TEXT,\n    organization_city TEXT, client_type TEXT, tender_type TEXT,\n    procedure_result TEXT, submitting_offers_utc TEXT, is_below_eu TEXT,\n    html_chars INTEGER, parsed_events INTEGER, n_cpv INTEGER,\n    contractors_json_ok INTEGER, estimate_pln REAL, estimate_basis TEXT,\n    quality_score INTEGER, source_hash TEXT\n);\nCREATE TABLE IF NOT EXISTS facts (\n    notice_key TEXT NOT NULL, ordinal INTEGER NOT NULL,\n    kind TEXT, part_id TEXT, field_code TEXT,\n    amount REAL, currency TEXT, currency_effective TEXT, fx_rate REAL,\n    amount_pln REAL, raw_value TEXT, contract_date TEXT,\n    PRIMARY KEY (notice_key, ordinal),\n    FOREIGN KEY (notice_key) REFERENCES notices(notice_key) ON DELETE CASCADE\n);\nCREATE TABLE IF NOT EXISTS award_candidates (\n    notice_key TEXT NOT NULL, ordinal INTEGER NOT NULL,\n    part_id TEXT, part_name TEXT, slot INTEGER,\n    signed_date TEXT, contractor_name TEXT, contractor_id TEXT,\n    contractor_token TEXT, contractor_name_token TEXT,\n    procedure_status TEXT, is_framework INTEGER,\n    amount_raw TEXT, amount REAL, currency TEXT, currency_effective TEXT,\n    fx_rate REAL, amount_pln REAL, vat_status TEXT, evidence_text TEXT,\n    PRIMARY KEY(notice_key,ordinal),\n    FOREIGN KEY (notice_key) REFERENCES notices(notice_key) ON DELETE CASCADE\n);\nCREATE TABLE IF NOT EXISTS performance_candidates (\n    notice_key TEXT NOT NULL, part_id TEXT NOT NULL,\n    contract_reference TEXT, contractor_name TEXT, contractor_id TEXT,\n    signed_date TEXT, performed_date TEXT,\n    performance_status INTEGER, paid_pln REAL, contract_value_pln REAL,\n    PRIMARY KEY(notice_key,part_id),\n    FOREIGN KEY(notice_key) REFERENCES notices(notice_key) ON DELETE CASCADE\n);\nCREATE TABLE IF NOT EXISTS row_errors (\n    source_file TEXT, row_number INTEGER, object_id TEXT,\n    message TEXT, created_at TEXT\n);\nCREATE TABLE IF NOT EXISTS proc_alias (\n    tender_id TEXT PRIMARY KEY, ocds_id TEXT\n);\nCREATE TABLE IF NOT EXISTS announced_unique (\n    procedure_key TEXT PRIMARY KEY, notice_key TEXT, tender_id TEXT, ocds_id TEXT,\n    first_pub_utc TEXT, first_pub_day TEXT, week_start TEXT,\n    amount_pln REAL, estimate_basis TEXT,\n    sector_code TEXT, sector TEXT, cpv_division TEXT,\n    order_type TEXT, province TEXT\n);\nCREATE TABLE IF NOT EXISTS awarded_final (\n    award_key TEXT PRIMARY KEY, proc_key TEXT, tender_id TEXT, ocds_id TEXT,\n    part_id TEXT, slot INTEGER, signed_date TEXT, contractor_token TEXT,\n    contractor_name TEXT, amount REAL, currency TEXT,\n    amount_pln REAL, first_pub_utc TEXT, first_pub_day TEXT, week_start TEXT,\n    last_pub_utc TEXT, bzp_number TEXT, notice_key TEXT, title TEXT,\n    organization_id TEXT, organization_name TEXT, order_type TEXT,\n    cpv_division TEXT, cpv_division_name TEXT, sector_code TEXT, sector TEXT, province TEXT,\n    confidence TEXT, is_included INTEGER, exclusion_reason TEXT,\n    sources_count INTEGER, is_framework INTEGER\n);\nCREATE TABLE IF NOT EXISTS performance_final (\n    performance_key TEXT PRIMARY KEY, proc_key TEXT, tender_id TEXT, ocds_id TEXT,\n    part_id TEXT, contract_reference TEXT, signed_date TEXT, performed_date TEXT,\n    duration_days INTEGER, contractor_name TEXT, contractor_id TEXT,\n    amount_pln REAL, contract_value_pln REAL,\n    first_pub_utc TEXT, first_pub_day TEXT, week_start TEXT,\n    notice_key TEXT, bzp_number TEXT, title TEXT,\n    organization_id TEXT, organization_name TEXT, order_type TEXT,\n    cpv_division TEXT, cpv_division_name TEXT, sector_code TEXT, sector TEXT, province TEXT,\n    confidence TEXT, is_included INTEGER, exclusion_reason TEXT,\n    sources_count INTEGER, performance_status INTEGER\n);\nCREATE INDEX IF NOT EXISTS ix_notices_notice_type ON notices(notice_type,pub_utc);\nCREATE INDEX IF NOT EXISTS ix_notices_tender ON notices(tender_id);\nCREATE INDEX IF NOT EXISTS ix_notices_ocds ON notices(ocds_id);\nCREATE INDEX IF NOT EXISTS ix_notices_week ON notices(week_start);\nCREATE INDEX IF NOT EXISTS ix_facts_kind ON facts(kind);\nCREATE INDEX IF NOT EXISTS ix_award_candidates_part ON award_candidates(part_id);\nCREATE INDEX IF NOT EXISTS ix_awarded_proc_part ON awarded_final(tender_id,part_id);\nCREATE INDEX IF NOT EXISTS ix_awarded_week ON awarded_final(week_start,is_included);\nCREATE INDEX IF NOT EXISTS ix_performance_week ON performance_final(week_start,is_included);\n'
SCHEMA_82 = '\nCREATE TABLE IF NOT EXISTS bzp_82_amendments (\n  source_notice_key TEXT NOT NULL,\n  item_no INTEGER NOT NULL,\n  source_bzp_number TEXT,\n  original_bzp_number TEXT,\n  original_bzp_family TEXT,\n  part_id TEXT,\n  old_cents INTEGER NOT NULL,\n  new_cents INTEGER NOT NULL,\n  exact_x100 INTEGER NOT NULL,\n  pub_utc TEXT,\n  source_description TEXT,\n  PRIMARY KEY (source_notice_key, item_no),\n  FOREIGN KEY (source_notice_key) REFERENCES notices(notice_key) ON DELETE CASCADE\n);\nCREATE INDEX IF NOT EXISTS ix_bzp_82_original ON bzp_82_amendments(original_bzp_family, pub_utc);\nCREATE INDEX IF NOT EXISTS ix_notices_bzp_family_82 ON notices(bzp_family);\nCREATE INDEX IF NOT EXISTS ix_awarded_notice_82 ON awarded_final(notice_key);\nCREATE TABLE IF NOT EXISTS bzp_82_apply_audit (\n  source_notice_key TEXT NOT NULL,\n  item_no INTEGER NOT NULL,\n  source_bzp_number TEXT,\n  original_bzp_number TEXT,\n  part_id TEXT,\n  old_pln REAL,\n  new_pln REAL,\n  award_key TEXT,\n  result TEXT NOT NULL,\n  detail TEXT,\n  checked_at TEXT NOT NULL,\n  PRIMARY KEY (source_notice_key, item_no)\n);\nCREATE TABLE IF NOT EXISTS bzp_82_scanned_files (\n  file_path TEXT PRIMARY KEY,\n  file_sig TEXT NOT NULL,\n  method TEXT NOT NULL,\n  completed_at TEXT NOT NULL,\n  amendments_found INTEGER NOT NULL\n);\n'

# --- parser v6 (z dodatkową kontrolą walut) ---
# Parser przeniesiony z ostatniego notebooka BZP (bez wczytywania pandas DataFrame).
# EKSTRAKCJA PÓL FINANSOWYCH Z NUMEROWANYCH SEKCJI HTML BZP
# Parser świadomie nie wyciąga dowolnych kwot z opisów, SIWZ, RODO itp.
from bs4 import BeautifulSoup
from collections import defaultdict
import unicodedata

FINANCIAL_NOTICE_TYPES = {
    'ContractNotice', 'TenderResultNotice',
    'ContractPerformingNotice', 'AgreementUpdateNotice', 'SmallContractNotice',
}
FIELD_START = re.compile(r'^\s*(?P<code>\d+(?:\.\d+){1,3})\.?\)\s*(?P<text>.*)$')
PART_HEADING = re.compile(r'^(?:cz[eę]s[cć]|cz[eę]ść)\s*(?:zam[oó]wienia\s*)?(?:nr\s*)?(\d+)\s*$', re.I)
PART_SECTION = re.compile(r'\(\s*dla\s+cz[eę]ści\s*(?:nr\s*)?(\d+)\s*\)', re.I)
MONEY_TOKEN = re.compile(
    r'^\s*(?:(?:PLN|EUR|USD|GBP)\s*)?'
    r'(?P<number>[-+]?\d{1,3}(?:[ \u00a0\u202f.]\d{3})+(?:[,.]\d{1,2})?|[-+]?\d+(?:[,.]\d{1,2})?)'
    r'\s*(?P<unit>PLN|EUR|USD|GBP|zł(?:otych)?|zł\.|€|\$)?(?=\s|$|[;,])', re.I
)
CURRENCY_TOKEN = re.compile(r'\b(PLN|EUR|USD|GBP)\b|(?:^|\s)(zł|€|\$)(?=\s|$)', re.I)
NUMBER_DATE = re.compile(r'\b(20\d{2}-\d{2}-\d{2})\b')


def _normalize(s):
    return re.sub(r'\s+', ' ', unicodedata.normalize('NFKC', str(s or ''))).strip()


def _label_has(label, *terms):
    z = _normalize(label).casefold()
    return all(term.casefold() in z for term in terms)


def _money_parser(raw):
    """Zwraca (kwota, kod waluty); brak domyslnej waluty to celowa kontrola."""
    v = _normalize(raw)
    prefix_other = re.match(r'^([A-Z]{3})\s+(?=[-+]?\d)', v)
    if prefix_other and prefix_other.group(1) not in FX_TO_PLN:
        value, _ = _money_parser(v[prefix_other.end():])
        return value, prefix_other.group(1)
    m = MONEY_TOKEN.match(v)
    if not m:
        return np.nan, None
    s = m.group('number').replace(' ', '').replace('\u00a0', '').replace('\u202f', '')
    # Polski: 1.234.567,89; alternatywnie 1234567.89 lub 1,234.56.
    if ',' in s and '.' in s:
        if s.rfind(',') > s.rfind('.'):
            s = s.replace('.', '').replace(',', '.')
        else:
            s = s.replace(',', '')
    elif ',' in s:
        s = s.replace(',', '.')
    elif s.count('.') > 1:
        s = s.replace('.', '')
    elif s.count('.') == 1 and len(s.split('.')[-1]) == 3:
        s = s.replace('.', '')
    try:
        amount = float(s)
    except ValueError:
        return np.nan, None
    unit = (m.group('unit') or '').upper()
    if unit.startswith('ZŁ'):
        unit = 'PLN'
    elif unit == '€':
        unit = 'EUR'
    elif unit == '$':
        unit = 'USD'
    if not unit:
        trailing = CURRENCY_TOKEN.search(v[m.end():m.end()+22])
        if trailing:
            unit = (trailing.group(1) or trailing.group(2)).upper()
            unit = {'ZŁ': 'PLN', '€': 'EUR', '$': 'USD'}.get(unit, unit)
        elif re.match(r'^\s*(PLN|EUR|USD|GBP)\s*[-+]?\d', v, re.I):
            unit = v[:3].upper()
    if not unit:
        explicit = re.match(r'^\s*([A-Z]{3})(?:\s|$|[;,])', v[m.end():])
        if explicit and explicit.group(1) not in {'VAT','NET'}:
            unit = explicit.group(1)
    if not unit:
        # Jawnie podany nieobsługiwany kod waluty NIE jest tym samym co brak waluty.
        known_other = re.search(r'(?<![A-Za-z])(?:CHF|CZK|SEK|NOK|DKK|HUF|JPY|CNY|KRW|CLP|COP|XOF|XAF|CAD|AUD|NZD|NOK|RON|BGN|UAH|TRY|INR|MXN|BRL|ARS|ZAR|AED|SAR|ILS|SGD|HKD|TWD|IDR|THB|MYR|PHP|VND|EGP|MAD|DZD|KZT|GEL|RSD|RUB|BYN|ISK|KWD|QAR|PKR|NGN|PEN|UYU|BOB|CRC|DOP|HNL|GTQ|NIO|PYG|JOD|BHD|OMR|LKR|BDT|NPR|KES|TZS|UGX|GHS|ETB|MNT|AMD|AZN|UZS|ALL|BAM|MKD|MUR|ZMW)(?![A-Za-z])', v, re.I)
        if known_other:
            unit = known_other.group(0).upper()
    return amount, (unit or None)


def conversion_to_pln(amount, currency):
    """(kwota_PLN, waluta_do_przeliczenia, kurs, brak_waluty).

    None/NaN/pusty symbol waluty -> PLN, ale tylko gdy kwota jest liczbą.
    Inna jawna waluta, np. CHF, pozostaje nieobsłużona (NaN) do audytu.
    """
    try:
        number = float(amount)
    except (ValueError, TypeError):
        number = np.nan
    if not np.isfinite(number):
        return np.nan, None, np.nan, False
    unspecified = currency is None or (isinstance(currency, str) and not currency.strip())
    if not unspecified:
        try:
            unspecified = bool(pd.isna(currency))
        except (ValueError, TypeError):
            pass
    effective = FX_UNSPECIFIED_CURRENCY if unspecified else str(currency).strip().upper()
    rate = FX_TO_PLN.get(effective)
    if rate is None:
        return np.nan, effective, np.nan, unspecified
    return round(number * rate, 2), effective, float(rate), unspecified


# Testy założeń FX; suma wartości musi być identyczna we wszystkich etapach.
assert conversion_to_pln(100, None)[:2] == (100.0, 'PLN')
assert conversion_to_pln(100, 'EUR')[0] == 430.0
assert conversion_to_pln(100, 'USD')[0] == 375.0
assert conversion_to_pln(100, 'GBP')[0] == 500.0
assert np.isnan(conversion_to_pln(np.nan, None)[0])
assert np.isnan(conversion_to_pln(100, 'CHF')[0])


def _field_category(notice_type, code, label):
    """Klasyfikacja wyłącznie na podstawie kodu I etykiety, i odpowiedniego noticeType."""
    if notice_type == 'SmallContractNotice':
        if code == '3.4' and _normalize(label).casefold() == 'wartość':
            return 'small_contract_reported'
        if code == '3.5' and _label_has(label, 'kod waluty'):
            return 'change_currency'
    if notice_type == 'ContractNotice':
        if code == '4.1.5' and _label_has(label, 'wartość', 'zamówienia'):
            if _label_has(label, 'łączna', 'części'):
                return 'estimate_other_proceedings'  # nigdy do sumy głównej
            return 'estimate_total'
        if code == '4.1.6' and _label_has(label, 'wartość', 'postępowania'):
            return 'estimate_current_proceeding'
        if code == '4.2.5' and _label_has(label, 'wartość części'):
            return 'estimate_part'
    if notice_type == 'TenderResultNotice':
        if code == '8.1' and _label_has(label, 'data zawarcia umowy'):
            return 'contract_date'
        if code == '8.2' and _label_has(label, 'wartość umowy'):
            return 'awarded_contract'
        if code == '6.1' and _label_has(label, 'liczba', 'ofert'):
            return 'offers_count'
        if code == '6.2' and _label_has(label, 'oferty', 'najniższą'):
            return 'lowest_offer'
        if code == '6.3' and _label_has(label, 'oferty', 'najwyższą'):
            return 'highest_offer'
        if code == '6.4' and _label_has(label, 'oferty', 'udzielono zamówienia'):
            return 'awarded_offer'
    if notice_type == 'ContractPerformingNotice':
        if code == '4.4' and _label_has(label, 'wartość umowy'):
            return 'performed_original_contract'
        if code == '5.5' and _label_has(label, 'łączna wartość wynagrodzenia', 'wypłacona'):
            return 'performed_paid'
        if code == '5.4.6' and _label_has(label, 'wartość zmiany'):
            return 'performing_amendment'
        if code == '5.4.7' and _label_has(label, 'kod waluty'):
            return 'change_currency'
        if code == '5.4.8' and _label_has(label, 'wzrost ceny'):
            return 'change_increase'
    if notice_type == 'AgreementUpdateNotice':
        if code == '5.1' and _label_has(label, 'data zmiany umowy'):
            return 'change_date'
        if code == '5.5.1' and _label_has(label, 'wartość zmiany'):
            return 'agreement_amendment'
        if code == '5.5.2' and _label_has(label, 'kod waluty'):
            return 'change_currency'
        if code == '5.5.3' and _label_has(label, 'wzrost ceny'):
            return 'change_increase'
    return None


def _events_from_html(raw_html):
    """Wydobywa pola z podziałem na części; zachowuje kolejność pól dokumentu."""
    if not isinstance(raw_html, str) or not raw_html.strip():
        return []
    soup = BeautifulSoup(raw_html, 'html.parser')
    for tag in soup(['script', 'style', 'noscript']):
        tag.decompose()
    lines = [_normalize(v) for v in soup.get_text('\n').splitlines()]
    lines = [v for v in lines if v]
    events, part, current_code, buffer = [], 'całość', None, []

    def flush():
        if current_code is not None:
            raw = _normalize(' '.join(buffer))
            if ':' in raw:
                label, value = raw.split(':', 1)
                events.append({'part': part, 'code': current_code,
                               'label': _normalize(label), 'text': _normalize(value),
                               'position': len(events)})

    for line in lines:
        # Nagłówek części jest odrębnym blokiem, a nie wzmianką o części w opisie.
        m_part = PART_HEADING.fullmatch(line)
        m_section = PART_SECTION.search(line) if line.upper().startswith('SEKCJA ') else None
        if m_part or m_section:
            flush()
            current_code, buffer = None, []
            part = str(int((m_part or m_section).group(1)))
            continue
        field = FIELD_START.match(line)
        if field:
            flush()
            current_code = field.group('code')
            buffer = [field.group('text')]
            continue
        if current_code is not None:
            # Wartość pola na kolejnych liniach HTML do następnej pozycji numerowanej.
            buffer.append(line)
    flush()
    return events


def _parse_bool_pl(value):
    x = _normalize(value).casefold()
    if x in ('tak', 'true', 'yes'):
        return True
    if x in ('nie', 'false', 'no'):
        return False
    return None


def _parse_currency_code(value):
    m = re.search(r'\b[A-Z]{3}\b', _normalize(value).upper())
    return m.group(0).upper() if m else None


def extract_financial_facts(raw_html, notice_type, events=None):
    events = _events_from_html(raw_html) if events is None else events
    facts = []
    last_award_date = {}  # Data 8.1 dla najbliższej wartości 8.2 w tej części.
    award_seq = defaultdict(int)
    for i, e in enumerate(events):
        kind = _field_category(notice_type, e['code'], e['label'])
        if kind is None:
            continue
        p = e['part']
        if kind == 'contract_date':
            dm = NUMBER_DATE.search(e['text'])
            last_award_date[p] = dm.group(1) if dm else None
            continue
        if kind in {'change_currency', 'change_increase', 'change_date'}:
            continue
        if kind == 'offers_count':
            m = re.match(r'^\s*(\d{1,6})(?!\d)', e['text'])
            if m:
                facts.append({'kind': kind, 'part_id': p, 'field_code': e['code'],
                              'amount': int(m.group(1)), 'currency': None,
                              'raw_value': e['text'][:100], 'label': e['label'],
                              'contract_date': None, 'change_date': None,
                              'price_increase': None, 'contract_ordinal': None})
            continue
        amount, currency = _money_parser(e['text'])
        contract_date = None
        change_date = None
        increase = None
        contract_ordinal = None
        if kind == 'awarded_contract':
            award_seq[p] += 1
            contract_ordinal = award_seq[p]
            contract_date = last_award_date.get(p)
            last_award_date[p] = None
        if kind in {'performing_amendment', 'agreement_amendment', 'small_contract_reported'}:
            following = events[i+1:i+5]
            for next_e in following:
                if next_e['part'] != p:
                    break
                next_kind = _field_category(notice_type, next_e['code'], next_e['label'])
                if next_kind in {'performing_amendment', 'agreement_amendment'}:
                    break
                if next_kind == 'change_currency' and currency is None:
                    currency = _parse_currency_code(next_e['text'])
                if next_kind == 'change_increase':
                    increase = _parse_bool_pl(next_e['text'])
            if kind == 'agreement_amendment':
                for previous in reversed(events[:i]):
                    prior_kind = _field_category(notice_type, previous['code'], previous['label'])
                    if prior_kind == 'change_date':
                        dm = NUMBER_DATE.search(previous['text'])
                        change_date = dm.group(1) if dm else None
                        break
        facts.append({'kind': kind, 'part_id': p, 'field_code': e['code'],
                      'amount': amount, 'currency': currency,
                      'raw_value': e['text'][:150], 'label': e['label'],
                      'contract_date': contract_date, 'change_date': change_date,
                      'price_increase': increase, 'contract_ordinal': contract_ordinal})
    return facts




# ============================================================================
# JEDNOSTKA EKONOMICZNA BZP: unikalne udzielenie zamowienia / czesc umowy
# Definicja: TenderResultNotice -> sekcja VIII -> pole 8.2, z kontrola 5.1.
# Nie laczyc z 4.1.x (szacunek), 6.4 (oferta), aneksami i platnosciami.
# ============================================================================
from collections import defaultdict
import hashlib
import ast
import json
import re
import unicodedata

# KONSERWATYWNA KONFIGURACJA WSKAZNIKA:
INCLUDE_FRAMEWORK_AGREEMENTS = False    # kwoty umow ramowych moga oznaczac maksymalny pulap
INCLUDE_LOW_CONFIDENCE = False         # bez daty/wykonawcy pozycja wymaga audytu
INCLUDE_CONFLICTING_AWARDS = False     # rozbieznosci kwot pomiedzy publikacjami
INCLUDE_ZERO_VALUE = False

# Szacowanie WDB jest opcjonalne, bez domyslnych mnoznikow:
# WDB = nominalna wartosc umowy / (1 + efektywny VAT) * krajowy udzial WDB.
# Dopiero po podaniu wlasnych parametrow. Brak danych -> brak estymacji WDB.
ASSUMED_EFFECTIVE_VAT_RATE = None
DOMESTIC_GVA_PER_NET_CONTRACT = {'Works': None, 'Delivery': None, 'Services': None}

OCDS_PATTERN = re.compile(r'\bocds-148610-[a-zA-Z0-9-]{8,}\b', re.I)
BZP_BASE_PATTERN = re.compile(r'(20\d{2}/BZP\s*\d+)', re.I)


def _norm_id(value):
    if value is None or pd.isna(value):
        return ''
    return re.sub(r'\s+', ' ', str(value)).strip()


def _norm_label(value):
    if value is None or pd.isna(value):
        return ''
    x = unicodedata.normalize('NFKC', str(value)).casefold()
    x = ''.join(ch for ch in unicodedata.normalize('NFKD', x) if not unicodedata.combining(ch))
    return re.sub(r'[^\w]+', '', x)


def _parse_contractors_json(raw):
    if not isinstance(raw, str) or not raw.strip():
        return []
    try:
        parsed = json.loads(raw)
    except (TypeError, ValueError):
        try:
            parsed = ast.literal_eval(raw)
        except (SyntaxError, ValueError):
            return []
    if isinstance(parsed, dict):
        parsed = [parsed]
    if not isinstance(parsed, list):
        return []
    entries = []
    for item in parsed:
        if not isinstance(item, dict):
            continue
        name = item.get('contractorName') or item.get('name')
        nid = item.get('contractorNationalId') or item.get('nationalId')
        if name or nid:
            entries.append({'name': str(name or '').strip(), 'id': str(nid or '').strip()})
    # Nie przypisujemy calej listy wykonawcow do pojedynczej czesci zamowienia.
    return entries


def _result_status(text):
    value = _norm_label(text)
    if 'uniewaznien' in value:
        return 'unieważniono'
    if 'zawarciemumowy' in value or 'udzielonozamowienia' in value:
        return 'udzielono'
    return 'nieustalony'


def _vat_status(label):
    label = _normalize(label).casefold()
    if '(bez vat)' in label or 'netto' in label:
        return 'netto (wg etykiety)'
    if 'brutto' in label or '(z vat)' in label:
        return 'brutto (wg etykiety)'
    return 'nieustalony'


def _bzp_family(number):
    number = _norm_id(number).replace('  ', ' ')
    match = BZP_BASE_PATTERN.search(number)
    return re.sub(r'\s+', '', match.group(1)).upper() if match else ''


def _parse_one_result_html(html_body, contractors_raw=None, events=None):
    events = _events_from_html(html_body) if events is None else events
    if not events:
        return [], None, False
    framework = False
    ocds_id = None
    status = {}
    parts_description = {}
    # Odczyt 5.1 i identyfikator 2.4 jest niezalezny od pozycji sekcji VIII.
    for e in events:
        p = e['part']
        code = e['code']
        if code == '2.4' and 'identyfikator' in _norm_label(e['label']):
            m = OCDS_PATTERN.search(e['text'])
            if m:
                ocds_id = m.group(0).lower()
        if code == '2.1' and 'dotyczy' in _norm_label(e['label']):
            framework = bool('umowyramowej' in _norm_label(e['text']))
        if code == '5.1' and 'zakoncz' in _norm_label(e['label']):
            status[p] = _result_status(e['text'])
        if code in ('4.2.2', '4.2.1') and p != 'całość':
            description = e['text'].strip()
            if description and len(description) < 300:
                parts_description.setdefault(p, description[:180])
    contractor_list = _parse_contractors_json(contractors_raw)
    fallback_contractor = contractor_list[0] if len(contractor_list) == 1 else {}
    per_part = defaultdict(lambda: {'date': None, 'contractor': None, 'national_id': None})
    ordinal = defaultdict(int)
    results = []
    for e in events:
        p, code, label = e['part'], e['code'], e['label']
        field = per_part[p]
        if code == '7.3.1' and 'nazwa' in _norm_label(label):
            field['contractor'] = e['text'].strip()[:300]
        elif code == '7.3.2' and 'numeridentyfikacyjny' in _norm_label(label):
            field['national_id'] = e['text'].strip()[:80]
        elif code == '8.1' and 'datazawarciaumowy' in _norm_label(label):
            m = NUMBER_DATE.search(e['text'])
            field['date'] = m.group(1) if m else None
        elif code == '8.2' and 'wartoscumowy' in _norm_label(label):
            ordinal[p] += 1
            value, currency = _money_parser(e['text'])
            contractor_name = field['contractor']
            contractor_id = field['national_id']
            contractor_source = 'sekcja 7.3.1/7.3.2' if contractor_name or contractor_id else 'brak'
            if not contractor_name and not contractor_id and fallback_contractor:
                contractor_name = fallback_contractor.get('name') or None
                contractor_id = fallback_contractor.get('id') or None
                contractor_source = 'contractors (jedna pozycja dla całego ogłoszenia)'
            results.append({
                'part_id': p,
                'part_number': p if p != 'całość' else None,
                'part_name': parts_description.get(p, 'Część ' + p if p != 'całość' else 'Całość zamówienia'),
                'contract_ordinal': ordinal[p],
                'contract_date': field['date'],
                'contractor_name': contractor_name,
                'contractor_national_id': contractor_id,
                'contractor_source': contractor_source,
                'procedure_status': status.get(p, status.get('całość', 'nieustalony')),
                'amount_raw': e['text'][:240],
                'amount_value': value,
                'currency': currency,
                'vat_status': _vat_status(label),
                'field_code': code,
                'extraction_method': 'numerowane pole HTML 8.2',
                'evidence_text': f"{code}.) {label}: {e['text'][:220]}",
                'award_or_contract_id': None,
                'is_framework': framework,
                'ocds_id': ocds_id,
            })
    return results, ocds_id, framework




# ============================================================================
# ZGŁOSZONE WYKONANIE UMOWY - osobna miara ekonomiczna i audyt
# ============================================================================
# Zgłoszone wykonanie jest liczone wg publicationDate ContractPerformingNotice.
# Do sumy trafia tylko 5.1 = Tak i pieniężne pole 5.5 (kwota wypłacona).
# 4.4 to wartość UMOWY, a nie wypłata: nie podstawiamy jej automatycznie za 5.5.
# Czas realizacji: 5.2 (data faktycznego wykonania) - 4.1 (data zawarcia).
# Jeśli 4.1 nie ma, korzystamy z 8.1 TenderResultNotice WYŁĄCZNIE dla
# jednoznacznego dopasowania procedury/części; bez dopasowania -> brak czasu.
from collections import defaultdict
import hashlib

PERF_COLUMNS = [
    'notice_row', 'objectId', 'bzpNumber', 'tenderId', 'organizationId',
    'organizationName', 'orderObject', 'orderType', 'cpvCode', 'orderTypePL',
    'provincePL', 'cpv_division_name', 'publicationDateParsed', 'part_id',
    'ocds_id', 'contract_reference', 'contractor_name', 'contractor_id',
    'performance_status', 'performance_date', 'contract_date',
    'contract_date_source', 'original_amount_pln', 'paid_amount_pln',
    'amount_pln', 'perform_key', 'sources_count', 'confidence',
    'include_in_main_total', 'exclusion_reason', 'duration_days',
]


def _performance_fields(html, events=None):
    events = _events_from_html(html) if events is None else events
    ocds = None
    parts = defaultdict(lambda: {
        'status': None, 'execution_date': pd.NaT,
        'signing_date': pd.NaT, 'contract_reference': None,
        'contractor_name': None, 'contractor_id': None,
    })
    for e in events:
        code, label, value, part = e['code'], _norm_label(e['label']), e['text'], e['part']
        item = parts[part]
        if code == '2.4' and 'identyfikator' in label:
            m = OCDS_PATTERN.search(value)
            if m: ocds = m.group(0).lower()
        # Pola formularza OGŁOSZENIA O WYKONANIU (nie wyniku):
        if code == '4.1' and ('dataudzielenia' in label or 'datazawarciaumowy' in label):
            m = NUMBER_DATE.search(value)
            if m: item['signing_date'] = pd.to_datetime(m.group(1), errors='coerce')
        elif code == '5.1' and 'umowa' in label and 'wykonan' in label:
            item['status'] = _parse_bool_pl(value)
        elif code == '5.2' and 'terminwykonaniaumowy' in label:
            m = NUMBER_DATE.search(value)
            if m: item['execution_date'] = pd.to_datetime(m.group(1), errors='coerce')
        elif 'numerumowy' in label and code.startswith(('3.', '4.')):
            # Tylko pole jawnie opisane jako numer umowy, nigdy numer BZP.
            item['contract_reference'] = _normalize(value)[:130]
        elif ('nazwa' in label and 'wykonawc' in label and code.startswith('4.')):
            item['contractor_name'] = _normalize(value)[:220]
        elif 'numeridentyfikacyjny' in label and 'wykonawc' in label:
            item['contractor_id'] = _normalize(value)[:80]
    return dict(parts), ocds


def _compact_performance_key(r):
    # Nie utożsamia się automatycznie wszystkich umów z tym samym tenderId.
    family = _bzp_family(r.get('bzpNumber'))
    tender = _norm_id(r.get('tenderId'))
    ocds = _norm_id(r.get('ocds_id'))
    proc = ('T:' + tender) if tender else ('OCDS:' + ocds if ocds else '')
    part = str(r['part_id'])
    ref = _norm_label(r.get('contract_reference'))
    signed = pd.to_datetime(r.get('contract_date'), errors='coerce')
    signed_str = signed.strftime('%Y-%m-%d') if pd.notna(signed) else ''
    contractor = _norm_label(r.get('contractor_id') or r.get('contractor_name'))
    if proc and ref:
        identity = f'{proc}|PART:{part}|REF:{ref}'
    elif proc and part != 'całość' and signed_str and contractor:
        identity = f'{proc}|PART:{part}|SIGNED:{signed_str}|CONTR:{contractor}'
    elif family:
        # Bez jednoznacznego numeru umowy kolejna edycja tego samego ogłoszenia
        # liczy się raz, ale różne rodziny BZP nie są bez dowodu scalane.
        identity = f'BZP_FAMILY:{family}|PART:{part}'
    else:
        identity = f'OBJECT:{_norm_id(r.get("objectId")) or str(r["notice_row"])}|PART:{part}'
    return 'PERF:' + hashlib.sha256(identity.encode('utf-8')).hexdigest()[:24]




CPV_PATTERN = re.compile(r'(?<!\d)(\d{8})(?:-\d)?(?!\d)')
CPV_DIVISIONS = {
    '03': 'Rolnictwo i leśnictwo', '09': 'Paliwa i energia',
    '15': 'Żywność i napoje', '18': 'Odzież i akcesoria',
    '22': 'Druki i materiały drukowane', '30': 'Sprzęt biurowy i komputerowy',
    '31': 'Urządzenia elektryczne', '32': 'Sprzęt telekomunikacyjny',
    '33': 'Sprzęt medyczny i farmaceutyczny', '34': 'Środki transportu',
    '38': 'Sprzęt laboratoryjny i pomiarowy', '39': 'Meble i wyposażenie',
    '42': 'Maszyny przemysłowe', '44': 'Materiały i konstrukcje',
    '45': 'Roboty budowlane', '48': 'Oprogramowanie',
    '50': 'Naprawy i konserwacja', '55': 'Hotelarstwo i gastronomia',
    '60': 'Usługi transportowe', '63': 'Usługi pomocnicze transportu',
    '65': 'Usługi użyteczności publicznej', '66': 'Usługi finansowe',
    '71': 'Architektura i inżynieria', '72': 'Usługi informatyczne',
    '73': 'Badania i rozwój', '75': 'Administracja publiczna',
    '77': 'Rolnictwo i leśnictwo – usługi',
    '79': 'Usługi dla przedsiębiorstw', '80': 'Edukacja i szkolenia',
    '85': 'Zdrowie i opieka społeczna', '90': 'Odpady i środowisko',
    '92': 'Kultura i rekreacja', '98': 'Pozostałe usługi',
}

def extract_cpv(value):
    if value is None or (isinstance(value, float) and np.isnan(value)):
        return []
    text = str(value)
    # Słowniki/listy JSON i listy zapisane jako Python obsługuje ten sam regex.
    return list(dict.fromkeys(CPV_PATTERN.findall(text)))



CPV_SECTOR_GROUPS = {
    'BUD': ('Budownictwo i inżynieria', ['44', '45', '71']),
    'IT': ('IT i telekomunikacja', ['30', '32', '48', '64', '72']),
    'ZDROW': ('Zdrowie i farmacja', ['33', '85']),
    'ENER': ('Energia, media i infrastruktura sieciowa', ['09', '31', '41', '65']),
    'TRANS': ('Transport i logistyka', ['34', '60', '63']),
    'PRZEM': ('Przemysł, urządzenia, naprawy', ['14', '16', '24', '28', '29', '35', '37', '38', '39', '42', '43', '50', '51']),
    'ROL': ('Rolnictwo i żywność', ['03', '15', '77']),
    'EDU': ('Edukacja, kultura i rekreacja', ['80', '92']),
    'BIZ': ('Usługi biznesowe, administracja, finanse', ['22', '66', '70', '75', '79']),
    'SROD': ('Środowisko i gospodarka odpadami', ['90']),
    'HOT': ('Hotelarstwo i gastronomia', ['55']),
    'INNE': ('Inne rozpoznane działy CPV', ['18', '98']),
}
CPV_TO_SECTOR = {
    code: (sector_code, label)
    for sector_code, (label, divisions) in CPV_SECTOR_GROUPS.items()
    for code in divisions
}


def parse_cpv_sector(value):
    codes = extract_cpv(value)
    division = codes[0][:2] if codes else 'XX'
    if division == 'XX':
        code, label = 'BRAK', 'Brak CPV'
    else:
        code, label = CPV_TO_SECTOR.get(division, ('INNE', 'Inne działy CPV'))
    return division, code, label, len(codes)


def parse_date_utc(value):
    if not value or not str(value).strip():
        return None, None, None, None
    try:
        s = str(value).strip().replace('Z', '+00:00')
        dt = datetime.fromisoformat(s)
        if dt.tzinfo is None:
            dt = dt.replace(tzinfo=timezone.utc)
        utc = dt.astimezone(timezone.utc)
        local = dt.astimezone(LOCAL_TZ)
        d = local.date()
        monday = d - timedelta(days=d.weekday())
        iso = d.isocalendar()
        return utc.isoformat(timespec='seconds'), d.isoformat(), monday.isoformat(), f'{iso.year}-W{iso.week:02d}'
    except (ValueError, TypeError, OverflowError):
        return None, None, None, None


def iso_week_from_day(s):
    if not s:
        return None
    d = date.fromisoformat(s)
    return (d - timedelta(days=d.weekday())).isoformat()


def clean_text(value, maxlen=300):
    return re.sub(r'\s+', ' ', str(value or '').strip())[:maxlen] or None


def normalized_province(value):
    s = clean_text(value,100) or 'Nieustalone'
    return re.sub(r'^(wojew[oó]dztwo|woj\.)\s*', '', s, flags=re.I).capitalize()


def fine_amount(value):
    return value if value is not None and math.isfinite(float(value)) else None




# --- sprostowania 8.2 ---
_BZP_82_AMOUNT = re.compile(r'^[+-]?\d[\d \u00a0\u202f.,]*$', flags=re.U)
_BZP_82_PAIR = re.compile(
    r'Przed\s+zmian[ąa]\s*:\s*(.*?)\s*Po\s+zmianie\s*:\s*(.*)$', re.I | re.S)
_BZP_82_HEADING = re.compile(
    r'^\s*8\s*\.\s*2\s*\.?\)?\s*Warto[śs][ćc]\s+umowy\s*/\s*umowy\s+ramowej\b', re.I)
_BZP_82_PART = re.compile(
    r'cz[eę][śs]ci\s*(?:zam[oó]wienia\s*)?(?:nr\s*)?(\d+)\b', re.I)


def _bzp_82_cents(value):
    """Jedna polska kwota bez tekstu pobocznego; zwróć grosze jako int."""
    text = str(value or '').replace('\u00a0', ' ').replace('\u202f', ' ').strip()
    text = re.sub(r'^(?:PLN)\s+', '', text, flags=re.I)
    text = re.sub(r'\s*(?:PLN|zł|złotych)\s*$', '', text, flags=re.I)
    if not text or not _BZP_82_AMOUNT.fullmatch(text):
        return None
    compact = text.replace(' ', '')
    if ',' in compact and '.' in compact:
        if compact.rfind(',') > compact.rfind('.'):
            compact = compact.replace('.', '').replace(',', '.')
        else:
            compact = compact.replace(',', '')
    elif ',' in compact:
        if not re.fullmatch(r'\d+,\d{1,2}', compact):
            return None
        compact = compact.replace(',', '.')
    elif '.' in compact:
        if compact.count('.') > 1:
            if not re.fullmatch(r'\d{1,3}(?:\.\d{3})+(?:\.\d{1,2})?',compact):
                return None
            *groups, last = compact.split('.')
            # np. 1.234.567; 1.234.567.89
            if len(last) <= 2:
                compact = ''.join(groups) + '.' + last
            else:
                compact = ''.join(groups) + last
        elif len(compact.rsplit('.',1)[-1]) == 3:
            compact = compact.replace('.', '')
    try:
        v = Decimal(compact)
        if v < 0 or v >= Decimal('100000000000000'):
            return None
        cents = v * 100
        return int(cents) if cents == cents.to_integral_value() else None
    except (InvalidOperation, ValueError):
        return None


def _bzp_82_parse(html_body):
    """Odczytaj 3.2 i wszystkie pozycje 3.4.1 odnoszące się do wartości umowy 8.2."""
    if not isinstance(html_body, str) or '3.4.1' not in html_body:
        return []
    events = _events_from_html(html_body)
    if not events:
        return []
    orig_number = ''
    orig_kind = ''
    for e in events:
        norm_label = str(e['label']).casefold()
        if e['code'] == '3.2' and 'zmienianego ogłoszenia' in norm_label:
            orig_number = e['text'].strip()
        if e['code'] == '3.1' and 'zmienianego ogłoszenia' in norm_label:
            orig_kind = e['text'].casefold()
    orig_family = _bzp_family(orig_number)
    if not orig_family:
        return []  # nie wiemy, KTÓRE ogłoszenie należy poprawić
    # 8.2 może oznaczać MIEJSCE SKŁADANIA OFERT, dlatego wymagamy nazwy pola.
    if orig_kind and 'wyniku postępowania' not in orig_kind:
        return []
    result = []
    section_is_agreement = False
    for e in events:
        if e['code'] == '3.4':
            section_is_agreement = bool(re.search(r'SEKCJA\s+VIII\s*[-–—]\s*UMOWA',e['text'],re.I))
        if e['code'] != '3.4.1':
            continue
        desc = e['text']
        if not _BZP_82_HEADING.match(desc):
            continue
        if not section_is_agreement and any(x['code']=='3.4' for x in events):
            continue
        match = _BZP_82_PAIR.search(desc)
        if not match:
            continue
        old_cents = _bzp_82_cents(match.group(1))
        new_cents = _bzp_82_cents(match.group(2))
        if old_cents is None or new_cents is None or new_cents <= 0:
            continue
        head = desc[:match.start()]
        part_match = _BZP_82_PART.search(head)
        result.append({
            'original_bzp_number':orig_number,
            'original_bzp_family':orig_family,
            'part_id':str(int(part_match.group(1))) if part_match else None,
            'old_cents':old_cents, 'new_cents':new_cents,
            'exact_x100':int(old_cents == new_cents * 100),
            'source_description':desc[:600],
        })
    return result


def register_bzp_82(conn, source_notice_key, source_bzp_number, pub_utc, html_body):
    """Wywoływane tylko przy imporcie wiersza zawierającego 3.4.1; małe zużycie RAM."""
    if '3.4.1' not in html_body:
        return 0
    changes = _bzp_82_parse(html_body)
    for seq, item in enumerate(changes, start=1):
        conn.execute('''INSERT OR REPLACE INTO bzp_82_amendments
          (source_notice_key,item_no,source_bzp_number,original_bzp_number,
           original_bzp_family,part_id,old_cents,new_cents,exact_x100,
           pub_utc,source_description) VALUES (?,?,?,?,?,?,?,?,?,?,?)''',
          (source_notice_key,seq,source_bzp_number,
           item['original_bzp_number'],item['original_bzp_family'],
           item['part_id'],item['old_cents'],item['new_cents'],
           item['exact_x100'],pub_utc,item['source_description']))
    return len(changes)


def _bzp82_audit(conn, x, result, detail='', award_key=None):
    now = _dt82.now(_tz82.utc).isoformat(timespec='seconds')
    conn.execute('''INSERT INTO bzp_82_apply_audit
      (source_notice_key,item_no,source_bzp_number,original_bzp_number,part_id,
       old_pln,new_pln,award_key,result,detail,checked_at)
      VALUES (?,?,?,?,?,?,?,?,?,?,?)
      ON CONFLICT(source_notice_key,item_no) DO UPDATE SET
       award_key=excluded.award_key,result=excluded.result,detail=excluded.detail,
       checked_at=excluded.checked_at,old_pln=excluded.old_pln,new_pln=excluded.new_pln''',
       (x['source_notice_key'],x['item_no'],x['source_bzp_number'],
        x['original_bzp_number'],x['part_id'],
        x['old_cents']/100.0,x['new_cents']/100.0,
        award_key,result,detail,now))


def apply_bzp_82_changes(conn):
    """Po deduplikacji: aktualizuj awarded_final tylko dla JEDNOZNACZNEJ umowy.

    Żadnego automatycznego dzielenia bez wskazanego numeru BZP, pola 8.2,
    wartości przed/po, źródłowego kandydata i zgodności kwot. Źródła bez zmian.
    """
    changes = conn.execute('''SELECT a.* FROM bzp_82_amendments a
       WHERE a.source_notice_key IN (SELECT notice_key FROM upd_new)
          OR (a.original_bzp_family IN (SELECT n.bzp_family FROM notices n JOIN upd_new u ON n.notice_key=u.notice_key)
              AND NOT EXISTS (SELECT 1 FROM bzp_82_apply_audit b WHERE b.source_notice_key=a.source_notice_key AND b.item_no=a.item_no AND b.result IN ('APPLIED_X100','APPLIED_OTHER','ALREADY_CORRECT')))
       ORDER BY COALESCE(pub_utc,''),source_bzp_number,item_no''').fetchall()
    count = Counter()
    for x in changes:
        original_no = x['original_bzp_family']
        old = x['old_cents'] / 100.0
        new = x['new_cents'] / 100.0
        if not x['exact_x100'] and not AUTO_APPLY_BZP_82_OTHER:
            status, detail = 'REVIEW_OTHER_RATIO', 'Sprostowanie jawne, ale stosunek inny niz x100'
        elif x['exact_x100'] and not AUTO_APPLY_BZP_82_X100:
            status, detail = 'REVIEW_X100', 'Automatyczny zapis wylaczony w konfiguracji'
        else:
            status, detail = None, ''
        if status:
            _bzp82_audit(conn,x,status,detail); count[status]+=1
            continue
        # Udowodnij związek z pierwotnym OGŁOSZENIEM O WYNIKU, a nie tylko tender_id.
        originals = conn.execute('''SELECT ac.notice_key,ac.part_id,ac.slot,
                  ac.amount_pln,ac.contractor_token,ac.signed_date,
                  n.tender_id,n.ocds_id,n.bzp_number
               FROM award_candidates ac JOIN notices n ON n.notice_key=ac.notice_key
               WHERE n.bzp_family=? AND n.notice_type='TenderResultNotice'
               AND n.pub_utc<=COALESCE(?,n.pub_utc)
               ORDER BY n.pub_utc,n.notice_key,ac.ordinal''',
               (original_no,x['pub_utc'])).fetchall()
        if x['part_id'] is not None:
            originals = [r for r in originals if r['part_id']==x['part_id']]
        if not originals:
            status='NO_ORIGINAL';detail='Brak ogloszenia 3.2 w zaimportowanym CSV'
            _bzp82_audit(conn,x,status,detail); count[status]+=1
            continue
        # Łańcuch zmian: po pierwszej korekcie kwota w pierwotnym HTML może
        # różnić się od pola "Przed zmianą" w kolejnym sprostowaniu.
        source_matching = [r for r in originals if r['amount_pln'] is not None and
                           abs(r['amount_pln']-old)<0.011]
        if source_matching:
            originals = source_matching
        # Nie kopiujemy zmian pomiędzy niepowiązanymi umowami w jednym postępowaniu.
        identities = {(r['part_id'],r['slot'],r['contractor_token'] or '',r['signed_date'] or '')
                      for r in originals}
        if len(identities) != 1:
            status='AMBIGUOUS_SOURCE';detail=f'Pierwotne ogloszenie ma {len(identities)} potencjalnych umow'
            _bzp82_audit(conn,x,status,detail);count[status]+=1
            continue
        ref=originals[0]
        if ref['tender_id']:
            finals = conn.execute('''SELECT * FROM awarded_final
                WHERE tender_id=? AND part_id=?''',(ref['tender_id'],ref['part_id'])).fetchall()
        elif ref['ocds_id']:
            finals = conn.execute('''SELECT * FROM awarded_final
                WHERE ocds_id=? AND part_id=?''',(ref['ocds_id'],ref['part_id'])).fetchall()
        else:
            finals = conn.execute('''SELECT * FROM awarded_final
                WHERE notice_key=? AND part_id=?''',(ref['notice_key'],ref['part_id'])).fetchall()
        valid=[]
        for f in finals:
            if f['currency'] != 'PLN' or f['slot'] != ref['slot']:
                continue
            if ref['contractor_token'] and f['contractor_token'] and ref['contractor_token']!=f['contractor_token']:
                continue
            if ref['signed_date'] and f['signed_date'] and ref['signed_date']!=f['signed_date']:
                continue
            if f['amount_pln'] is not None and (
               abs(f['amount_pln']-old)<0.011 or abs(f['amount_pln']-new)<0.011):
                valid.append(f)
        if len(valid)!=1:
            status='NO_UNIQUE_FINAL'
            detail=f'Pasujacych unikalnych umow finalnych: {len(valid)}'
            _bzp82_audit(conn,x,status,detail);count[status]+=1
            continue
        f=valid[0]
        if abs(f['amount_pln']-new)<0.011:
            status='ALREADY_CORRECT';detail='Wartosc juz odpowiada polu Po zmianie'
        elif f['is_included'] != 1 or is_protected('awarded_final', f['award_key']):
            status='REVIEW_PROTECTED';detail='Zachowano istniejącą korektę lub wykluczenie; wymaga decyzji'
        else:
            conn.execute('''UPDATE awarded_final
                SET amount=?,amount_pln=? WHERE award_key=?
                  AND ABS(amount_pln-?)<0.011 AND currency='PLN' ''',
                (new,new,f['award_key'],old))
            if conn.execute('SELECT changes()').fetchone()[0] != 1:
                status='CONFLICT';detail='Zmiana row affected != 1; kontrola wyscigu'
            else:
                status='APPLIED_X100' if x['exact_x100'] else 'APPLIED_OTHER'
                detail=f'Pole 8.2: {old:.2f} -> {new:.2f} PLN; bez zmian w danych źródłowych'
                audit_event('awarded_final', f['award_key'], 'SPROSTOWANIE_82', f['bzp_number'], old, new, detail)
        _bzp82_audit(conn,x,status,detail,f['award_key'])
        count[status]+=1
    print('Sprostowania 8.2:',len(changes),'; statusy:',dict(count))
    return count




# --- import rekordów ---
def csv_value(row, name):
    if name in row:
        return row.get(name)
    lower = name.casefold()
    for k, v in row.items():
        if isinstance(k, str) and k.casefold() == lower:
            return v
    return None


def compute_estimate(facts):
    # NIE dodajemy osobno kwot 4.1.5, 4.1.6 i 4.2.5.
    # Najpierw bieżące postępowanie, potem całe zamówienie, potem komplet części.
    for kind in ('estimate_current_proceeding', 'estimate_total'):
        values = [f['amount_pln'] for f in facts
                  if f['kind'] == kind and f['amount_pln'] is not None
                  and f['amount_pln'] >= 0]
        if values:
            return float(values[-1]), kind
    parts = [f for f in facts if f['kind'] == 'estimate_part']
    if parts and all(f['amount_pln'] is not None and f['amount_pln'] >= 0 for f in parts):
        # Jezeli 4.2.5 powtorzono w jednej czesci, zachowujemy ostatnia wartosc.
        by_part = {}
        for f in parts:
            by_part[f['part_id']] = f['amount_pln']
        return float(sum(by_part.values())), 'sum_estimate_parts'
    return None, None


def process_csv_row(row, file_path, record_number):
    # Wczesny test powtorzonego objectId: nie parsuj ponownie HTML i nie hashuj
    # duzych tekstow, jesli i tak zostanie wybrana wczesniejsza wersja rekordu.
    object_id = clean_text(csv_value(row, 'objectId'), 160)
    notice_type = clean_text(csv_value(row, 'noticeType'), 90)
    html_body = csv_value(row, 'htmlBody') or ''
    if not isinstance(html_body, str):
        html_body = str(html_body)
    nonempty_meta = sum(bool(csv_value(row,c)) for c in
                        ('tenderId','bzpNumber','publicationDate','organizationId','organizationName','cpvCode','orderObject'))
    quality = nonempty_meta * 10 + (20 if html_body.strip() else 0) + min(len(html_body)//1000,100)
    key = 'OBJ:' + object_id if object_id else None
    previous = (conn.execute('SELECT quality_score, source_hash FROM notices WHERE notice_key=?',(key,)).fetchone()
                if key else None)
    if previous is not None:
        return 'duplicate'

    pub_utc, pub_day, week_start, iso_week = parse_date_utc(csv_value(row,'publicationDate'))
    if not pub_utc or not notice_type:
        raise ValueError('Brak prawidłowej daty publikacji lub typu ogłoszenia')
    title = clean_text(csv_value(row,'orderObject'), 650)
    tender_id = clean_text(csv_value(row,'tenderId'), 180)
    bzp_number = clean_text(csv_value(row,'bzpNumber'), 180)
    contractors_text = csv_value(row,'contractors')
    cpv_text = csv_value(row,'cpvCode')
    division, sector_code, sector, n_cpv = parse_cpv_sector(cpv_text)
    requested_type = clean_text(csv_value(row,'_requestedNoticeType'), 90)
    probe = ('|'.join([str(object_id),str(pub_utc),str(notice_type),str(bzp_number),str(tender_id)])).encode('utf-8')
    digest = hashlib.sha256(probe + html_body.encode('utf-8',errors='replace')).hexdigest()
    if key is None:
        key = 'HASH:' + digest
        previous = conn.execute('SELECT quality_score, source_hash FROM notices WHERE notice_key=?',(key,)).fetchone()
        if previous is not None:
            return 'duplicate'
    if previous is not None:
        conn.execute('DELETE FROM notices WHERE notice_key=?',(key,))
        action = 'replaced'
    else:
        action = 'inserted'

    relevant = notice_type in FINANCIAL_NOTICE_TYPES
    events = _events_from_html(html_body) if relevant else []
    ocds_match = OCDS_PATTERN.search(html_body) if relevant else None
    ocds_id = ocds_match.group(0).lower() if ocds_match else None
    contractors = _parse_contractors_json(contractors_text)
    contractor_check = 1 if not contractors_text or str(contractors_text).strip() in ('[]','null','None') or isinstance(contractors,list) and bool(contractors) else 0
    # Nieustalone currency -> PLN; waluty inne niz obslugiwane -> puste kwoty do audytu.
    facts = []
    if relevant:
        for ordinal, fact in enumerate(extract_financial_facts(html_body, notice_type, events=events),1):
            amount = fact.get('amount')
            if fact['kind'] == 'offers_count':
                converted, effective, fx_rate = None, None, None
            else:
                converted, effective, fx_rate, assumed = conversion_to_pln(amount,fact.get('currency'))
                converted = float(converted) if np.isfinite(converted) else None
            facts.append({'notice_key':key,'ordinal':ordinal,'kind':fact['kind'],
                          'part_id':fact['part_id'],'field_code':fact['field_code'],
                          'amount':fine_amount(amount),'currency':fact.get('currency'),
                          'currency_effective':effective,'fx_rate':fx_rate,
                          'amount_pln':converted,'raw_value':fact.get('raw_value'),
                          'contract_date':fact.get('contract_date')})
    estimated, estimate_basis = compute_estimate(facts) if notice_type=='ContractNotice' else (None,None)
    row_db = {
        'notice_key':key, 'object_id':object_id, 'tender_id':tender_id,
        'ocds_id':ocds_id, 'bzp_number':bzp_number, 'bzp_family':_bzp_family(bzp_number),
        'notice_type':notice_type, 'requested_notice_type':requested_type,
        'pub_utc':pub_utc, 'pub_local_day':pub_day, 'week_start':week_start,
        'iso_week_key':iso_week, 'order_type':clean_text(csv_value(row,'orderType'),90),
        'title':title,'cpv':clean_text(cpv_text,600), 'cpv_division':division,
        'cpv_division_name':CPV_DIVISIONS.get(division,'Nieopisany dział CPV'),
        'sector_code':sector_code, 'sector':sector,
        'province':normalized_province(csv_value(row,'organizationProvince')),
        'organization_id':clean_text(csv_value(row,'organizationId'),160),
        'organization_national_id':clean_text(csv_value(row,'organizationNationalId'),160),
        'organization_name':clean_text(csv_value(row,'organizationName'),350),
        'organization_city':clean_text(csv_value(row,'organizationCity'),160),
        'client_type':clean_text(csv_value(row,'clientType'),100),
        'tender_type':clean_text(csv_value(row,'tenderType') or csv_value(row,'TenderType'),100),
        'procedure_result':clean_text(csv_value(row,'procedureResult'),300),
        'submitting_offers_utc':parse_date_utc(csv_value(row,'submittingOffersDate'))[0],
        'is_below_eu':clean_text(csv_value(row,'isTenderAmountBelowEU'),20),
        'html_chars':len(html_body), 'parsed_events':len(events), 'n_cpv':n_cpv,
        'contractors_json_ok':contractor_check,'estimate_pln':estimated,
        'estimate_basis':estimate_basis, 'quality_score':quality, 'source_hash':digest,
    }
    add_row(conn, 'notices', row_db)
    for f in facts:
        add_row(conn,'facts',f)
    if notice_type == 'TenderResultNotice':
        awards, from_html_ocds, framework = _parse_one_result_html(
            html_body,contractors_text,events=events)
        if from_html_ocds and not ocds_id:
            conn.execute('UPDATE notices SET ocds_id=? WHERE notice_key=?',(from_html_ocds,key))
        slots = Counter()
        for n, a in enumerate(awards,1):
            amount_pln, effective, rate, assumed = conversion_to_pln(a['amount_value'],a['currency'])
            contractor_token = ('NAT:' + _norm_label(a.get('contractor_national_id'))
                if _norm_label(a.get('contractor_national_id')) else
                ('NAME:' + _norm_label(a.get('contractor_name')) if _norm_label(a.get('contractor_name')) else ''))
            slot_key = (a['part_id'],a.get('contract_date') or '',contractor_token)
            slots[slot_key] += 1
            add_row(conn,'award_candidates',{
                'notice_key':key,'ordinal':n,'part_id':a['part_id'],
                'part_name':a['part_name'],'slot':slots[slot_key],
                'signed_date':a['contract_date'],'contractor_name':a['contractor_name'],
                'contractor_id':a['contractor_national_id'],
                'contractor_token':contractor_token,
                'contractor_name_token':_norm_label(a.get('contractor_name')),
                'procedure_status':a['procedure_status'],
                'is_framework':int(bool(a['is_framework'])),
                'amount_raw':a['amount_raw'],'amount':fine_amount(a['amount_value']),
                'currency':a['currency'],'currency_effective':effective,
                'fx_rate':rate,'amount_pln':fine_amount(amount_pln),
                'vat_status':a['vat_status'],'evidence_text':a['evidence_text'],
            })
    if notice_type == 'ContractPerformingNotice':
        parts, perf_ocds = _performance_fields(html_body,events=events)
        if perf_ocds and not ocds_id:
            conn.execute('UPDATE notices SET ocds_id=? WHERE notice_key=?',(perf_ocds,key))
        money_parts = {f['part_id'] for f in facts
                       if f['kind'] in ('performed_paid','performed_original_contract')}
        part_ids = set(parts) | money_parts or {'całość'}
        sole = contractors[0] if len(contractors)==1 else {}
        for part_id in sorted(part_ids):
            part = dict(parts.get(part_id,parts.get('całość',{})))
            if part_id != 'całość' and part.get('status') is None:
                part['status'] = parts.get('całość',{}).get('status')
            def amount_for(kind):
                vals = [f['amount_pln'] for f in facts if f['kind']==kind and f['part_id']==part_id
                        and f['amount_pln'] is not None]
                return float(vals[-1]) if vals else None
            sd = part.get('signing_date')
            dd = part.get('execution_date')
            add_row(conn,'performance_candidates',{
                'notice_key':key,'part_id':part_id,
                'contract_reference':part.get('contract_reference'),
                'contractor_name':part.get('contractor_name') or sole.get('name'),
                'contractor_id':part.get('contractor_id') or sole.get('id'),
                'signed_date':sd.strftime('%Y-%m-%d') if pd.notna(sd) else None,
                'performed_date':dd.strftime('%Y-%m-%d') if pd.notna(dd) else None,
                'performance_status':None if part.get('status') is None else int(part.get('status')),
                'paid_pln':amount_for('performed_paid'),
                'contract_value_pln':amount_for('performed_original_contract'),
            })
    # Oficjalne sprostowania 8.2: rejestruj tylko zmiany w tym ogłoszeniu;
    # korekty zastosujemy PO globalnej deduplikacji.
    register_bzp_82(conn, key, bzp_number, pub_utc, html_body)
    return action




# --- deduplikacja ograniczona do powiązanych postępowań ---
PROC_SQL = '''COALESCE(
    CASE WHEN n.ocds_id IS NOT NULL AND n.ocds_id<>'' THEN 'OCDS:'||LOWER(n.ocds_id) END,
    CASE WHEN pa.ocds_id IS NOT NULL THEN 'OCDS:'||LOWER(pa.ocds_id) END,
    CASE WHEN n.tender_id IS NOT NULL AND n.tender_id<>'' THEN 'T:'||n.tender_id END,
    CASE WHEN n.bzp_family IS NOT NULL AND n.bzp_family<>'' THEN 'BZP:'||n.bzp_family END,
    'OBJ:'||n.notice_key)'''


def dedup_announcements():
    conn.execute('DELETE FROM stg_announced_unique')
    cursor = conn.execute(f'''SELECT n.notice_key, n.tender_id, n.ocds_id, n.pub_utc,
        n.pub_local_day,n.week_start,n.estimate_pln,n.estimate_basis,
        n.sector_code,n.sector,n.cpv_division,n.order_type,n.province,
        {PROC_SQL} AS proc_key
        FROM notices n LEFT JOIN proc_alias pa ON pa.tender_id=n.tender_id
        WHERE n.notice_key IN (SELECT notice_key FROM upd_scope) AND n.notice_type='ContractNotice' AND n.estimate_pln IS NOT NULL
          AND n.estimate_pln>=0 AND n.pub_utc IS NOT NULL
        ORDER BY proc_key,n.pub_utc,n.notice_key''')
    previous_key=None
    for row in cursor:
        k = row['proc_key']
        if k == previous_key: continue
        previous_key = k
        stage_source('announced_unique', k, [row['notice_key']])
        add_row(conn,'stg_announced_unique',{
            'procedure_key':k, 'notice_key':row['notice_key'],
            'tender_id':row['tender_id'],'ocds_id':row['ocds_id'],
            'first_pub_utc':row['pub_utc'], 'first_pub_day':row['pub_local_day'],
            'week_start':row['week_start'], 'amount_pln':row['estimate_pln'],
            'estimate_basis':row['estimate_basis'], 'sector_code':row['sector_code'],
            'sector':row['sector'], 'cpv_division':row['cpv_division'],
            'order_type':row['order_type'], 'province':row['province']})


def award_reason(r):
    if not r.get('tender_id') and not r.get('ocds_id') and not r.get('mapped_ocds'):
        return 'Brak tenderId i OCDS'
    if r['procedure_status']=='unieważniono':
        return 'Unieważniona część postępowania'
    if r['is_framework'] and not INCLUDE_FRAMEWORK_AGREEMENTS:
        return 'Umowa ramowa (pułap, nie wydatek)'
    if r['currency_effective'] not in FX_TO_PLN or r['amount_pln'] is None:
        return 'Brak poprawnej kwoty PLN / nieobsługiwana waluta'
    if r['amount_pln'] <= 0:
        return 'Kwota zerowa lub ujemna'
    return None


def matching_awards(a,b):
    if a['notice_key']==b['notice_key'] or a['slot']!=b['slot']:
        return False
    da,db = a.get('signed_date') or '',b.get('signed_date') or ''
    if da and db and da!=db: return False
    pa,pb=a.get('contractor_token') or '',b.get('contractor_token') or ''
    if pa and pb and pa!=pb:
        na,nb=a.get('contractor_name_token') or '',b.get('contractor_name_token') or ''
        if not na or na!=nb: return False
    same_person=bool(pa and pb and (pa==pb or (a.get('contractor_name_token') and a.get('contractor_name_token')==b.get('contractor_name_token'))))
    amounts_match=abs(float(a['amount_pln'])-float(b['amount_pln']))<0.011
    return (da and db and same_person) or amounts_match


def add_award_final(recs,proc,part):
    # Kilka publikacji jednego rozstrzygnięcia => jedna jednostka ekonomiczna.
    recs=sorted(recs,key=lambda r:(r.get('pub_utc') or '',r['notice_key'],r['ordinal']))
    latest=recs[-1]
    strong=sorted(recs,key=lambda r:(bool(r.get('signed_date'))+bool(r.get('contractor_token'))),reverse=True)[0]
    signed=latest.get('signed_date') or strong.get('signed_date')
    token=latest.get('contractor_token') or strong.get('contractor_token')
    name=latest.get('contractor_name') or strong.get('contractor_name')
    status=latest['procedure_status']
    conf = ('wysoka' if signed and token and status=='udzielono' else
            'średnia' if (signed or token) and status=='udzielono' else 'niska')
    distinct_amounts={round(r['amount_pln'],2) for r in recs}
    families={r['bzp_family'] for r in recs if r['bzp_family']}
    changed=len(distinct_amounts)>1
    same_family=bool(families) and len(families)==1
    exclusion=None
    if changed and not same_family and not INCLUDE_CONFLICTING_AWARDS:
        exclusion='Sprzeczne kwoty tej samej potencjalnej umowy'
    elif conf=='niska' and not INCLUDE_LOW_CONFIDENCE:
        exclusion='Niska pewność identyfikacji umowy'
    elif not latest.get('week_start'):
        exclusion='Brak daty publikacji'
    if changed and same_family:
        conf='średnia'  # świadomie obniżamy pewność zrewidowanej kwoty
    keytxt=f'{proc}|PART:{part}|DATE:{signed or "?"}|CONTR:{token or "?"}|SLOT:{latest["slot"]}'
    key='AWARD:'+hashlib.sha256(keytxt.encode()).hexdigest()[:32]
    first = recs[0]
    # Dwie odmienne umowy moga miec ten sam zestaw niepelnych identyfikatorow.
    # Nie wolno ich scalac ani powodowac kolizji klucza w bazie.
    if conn.execute('SELECT 1 FROM stg_awarded_final WHERE award_key=?',(key,)).fetchone():
        key='AWARD:'+hashlib.sha256((keytxt+'|SOURCE:'+first['notice_key']+'|ORD:'+str(first['ordinal'])).encode()).hexdigest()[:32]
    stage_source('awarded_final', key, [r['notice_key'] for r in recs])
    add_row(conn,'stg_awarded_final',{
        'award_key':key,'proc_key':proc,'tender_id':latest['tender_id'],
        'ocds_id':latest['ocds_id'] or latest['mapped_ocds'],
        'part_id':part,'slot':latest['slot'],'signed_date':signed,
        'contractor_token':token,'contractor_name':name,
        'amount':latest['amount'],'currency':latest['currency_effective'],
        'amount_pln':latest['amount_pln'],
        'first_pub_utc':first['pub_utc'],'first_pub_day':first['pub_local_day'],
        'week_start':first['week_start'],'last_pub_utc':latest['pub_utc'],
        'bzp_number':latest['bzp_number'],'notice_key':latest['notice_key'],
        'title':latest['title'],'organization_id':latest['organization_id'],
        'organization_name':latest['organization_name'],
        'order_type':latest['order_type'],'cpv_division':latest['cpv_division'],
        'cpv_division_name':latest['cpv_division_name'],
        'sector_code':latest['sector_code'],'sector':latest['sector'],
        'province':latest['province'],
        'confidence':conf, 'is_included':int(exclusion is None),
        'exclusion_reason':exclusion, 'sources_count':len(recs),
        'is_framework':int(latest['is_framework']),
    })


def excluded_award(r,reason):
    key='EXCL:'+hashlib.sha256(f'{r["notice_key"]}|{r["ordinal"]}'.encode()).hexdigest()[:32]
    stage_source('awarded_final', key, [r['notice_key']])
    add_row(conn,'stg_awarded_final',{
        'award_key':key,'proc_key':r['proc_key'],'tender_id':r['tender_id'],
        'ocds_id':r['ocds_id'],'part_id':r['part_id'],'slot':r['slot'],
        'signed_date':r['signed_date'],'contractor_token':r['contractor_token'],
        'contractor_name':r['contractor_name'],'amount':r['amount'],
        'currency':r['currency_effective'],'amount_pln':r['amount_pln'],
        'first_pub_utc':r['pub_utc'],'first_pub_day':r['pub_local_day'],
        'week_start':r['week_start'],'last_pub_utc':r['pub_utc'],
        'bzp_number':r['bzp_number'],'notice_key':r['notice_key'],
        'title':r['title'],'organization_id':r['organization_id'],
        'organization_name':r['organization_name'],
        'order_type':r['order_type'],'cpv_division':r['cpv_division'],
        'cpv_division_name':r['cpv_division_name'],
        'sector_code':r['sector_code'],'sector':r['sector'],
        'province':r['province'],'confidence':'niska','is_included':0,
        'exclusion_reason':reason,'sources_count':1,'is_framework':r['is_framework'],
    })


def process_award_bucket(rows,proc,part):
    if not rows: return
    # Najpierw mocne identyfikatory, pozniej niepelne publikacje. W pamieci tylko jedna czesc.
    rows.sort(key=lambda r:(-(bool(r.get('signed_date'))+bool(r.get('contractor_token'))),
                            r.get('pub_utc') or '',r['notice_key'],r['ordinal']))
    groups=[]
    for row in rows:
        reason=award_reason(row)
        if reason:
            excluded_award(row,reason)
            continue
        matched=[g for g in groups if any(matching_awards(m,row) for m in g)]
        if len(matched)>1:
            excluded_award(row,'Niejednoznaczne dopasowanie do kilku umów')
        elif matched:
            matched[0].append(row)
        else:
            groups.append([row])
    for group in groups:
        add_award_final(group,proc,part)


def dedup_awards():
    conn.execute('DELETE FROM stg_awarded_final')
    sql=f'''SELECT ac.*,n.tender_id,n.ocds_id,pa.ocds_id AS mapped_ocds,
        n.bzp_family,n.bzp_number,n.pub_utc,n.pub_local_day,n.week_start,
        n.title,n.organization_id,n.organization_name,n.order_type,
        n.cpv_division,n.cpv_division_name,n.sector_code,n.sector,n.province,
        {PROC_SQL} AS proc_key
        FROM award_candidates ac JOIN notices n ON n.notice_key=ac.notice_key
        LEFT JOIN proc_alias pa ON pa.tender_id=n.tender_id
        WHERE n.notice_key IN (SELECT notice_key FROM upd_scope)
        ORDER BY proc_key,ac.part_id,n.pub_utc,n.notice_key,ac.ordinal'''
    curr_key=None; buf=[]; done=0
    for r in conn.execute(sql):
        d=dict(r)
        k=(d['proc_key'],d['part_id'])
        if curr_key is not None and k!=curr_key:
            process_award_bucket(buf,*curr_key)
            done+=len(buf)
            if done%20000 < len(buf):
                print('  Dopasowano kandydatów umów:',f'{done:,}')
            buf=[]
        buf.append(d);curr_key=k
    if buf:
        process_award_bucket(buf,*curr_key)
    print('Unikalne kontrakty / części (w tym wykluczone):',
          f'{get_scalar("SELECT count(*) FROM stg_awarded_final"):,}')


def performance_identity(p):
    proc=('T:'+p['tender_id'] if p.get('tender_id') else
          'OCDS:'+str(p.get('ocds_id') or p.get('mapped_ocds'))
          if p.get('ocds_id') or p.get('mapped_ocds') else '')
    part=p['part_id']
    ref=_norm_label(p.get('contract_reference'))
    signed=p.get('signed_date') or ''
    contractor=_norm_label(p.get('contractor_id') or p.get('contractor_name'))
    if proc and ref:
        identity=f'{proc}|PART:{part}|REF:{ref}'
    elif proc and part!='całość' and signed and contractor:
        identity=f'{proc}|PART:{part}|SIGNED:{signed}|CONTR:{contractor}'
    elif p.get('bzp_family'):
        identity=f'BZP_FAMILY:{p["bzp_family"]}|PART:{part}'
    else:
        identity=f'OBJECT:{p["notice_key"]}|PART:{part}'
    return 'PERF:'+hashlib.sha256(identity.encode()).hexdigest()[:32]


def fallback_signing_date(tender_id, part_id):
    if not tender_id: return None
    dates=conn.execute('''SELECT signed_date FROM main.awarded_final
        WHERE tender_id=? AND part_id=? AND is_included=1 AND signed_date IS NOT NULL''',
        (tender_id,part_id)).fetchall()
    if len(dates)==1: return dates[0][0]
    if dates: return None
    dates=conn.execute('''SELECT signed_date FROM main.awarded_final
        WHERE tender_id=? AND is_included=1 AND signed_date IS NOT NULL''',(tender_id,)).fetchall()
    return dates[0][0] if len(dates)==1 else None


def add_stg_performance_final(group,perf_key):
    group.sort(key=lambda r:(r.get('pub_utc') or '',r['notice_key']))
    first,last=group[0],group[-1]
    signed=last.get('signed_date') or next((r['signed_date'] for r in reversed(group) if r.get('signed_date')),None)
    performed=last.get('performed_date') or next((r['performed_date'] for r in reversed(group) if r.get('performed_date')),None)
    if not signed:
        signed=fallback_signing_date(last.get('tender_id'),last['part_id'])
    duration=None
    if signed and performed:
        try:
            days=(date.fromisoformat(performed)-date.fromisoformat(signed)).days
            duration=days if 0<=days<=365*50 else None
        except (ValueError,TypeError): pass
    status=last['performance_status']
    paid=last['paid_pln']
    exclusion = ('5.1: umowa nie została wykonana' if status==0 else
                 'Brak potwierdzenia wykonania 5.1' if status is None else
                 'Brak poprawnej kwoty 5.5' if paid is None else
                 'Ujemna kwota wynagrodzenia' if paid<0 else
                 'Brak daty publikacji' if not first['pub_utc'] else None)
    stage_source('performance_final', perf_key, [r['notice_key'] for r in group])
    add_row(conn,'stg_performance_final',{
        'performance_key':perf_key,'proc_key':last['proc_key'],
        'tender_id':last['tender_id'],'ocds_id':last['ocds_id'] or last['mapped_ocds'],
        'part_id':last['part_id'],'contract_reference':last['contract_reference'],
        'signed_date':signed,'performed_date':performed,'duration_days':duration,
        'contractor_name':last['contractor_name'],'contractor_id':last['contractor_id'],
        'amount_pln':paid,'contract_value_pln':last['contract_value_pln'],
        'first_pub_utc':first['pub_utc'],'first_pub_day':first['pub_local_day'],
        'week_start':first['week_start'],'notice_key':last['notice_key'],
        'bzp_number':last['bzp_number'],'title':last['title'],
        'organization_id':last['organization_id'],'organization_name':last['organization_name'],
        'order_type':last['order_type'],'cpv_division':last['cpv_division'],
        'cpv_division_name':last['cpv_division_name'],
        'sector_code':last['sector_code'],'sector':last['sector'],
        'province':last['province'],
        'confidence':'wysoka' if signed and performed else 'średnia',
        'is_included':int(exclusion is None),'exclusion_reason':exclusion,
        'sources_count':len(group),'performance_status':status,
    })


def dedup_performance():
    conn.execute('DELETE FROM stg_performance_final')
    sql=f'''SELECT p.*,n.tender_id,n.ocds_id,pa.ocds_id AS mapped_ocds,
        n.bzp_family,n.bzp_number,n.pub_utc,n.pub_local_day,n.week_start,
        n.title,n.organization_id,n.organization_name,n.order_type,
        n.cpv_division,n.cpv_division_name,n.sector_code,n.sector,n.province,
        {PROC_SQL} AS proc_key
        FROM performance_candidates p JOIN notices n ON n.notice_key=p.notice_key
        LEFT JOIN proc_alias pa ON pa.tender_id=n.tender_id
        WHERE n.notice_key IN (SELECT notice_key FROM upd_scope)'''
    # Klucz jest obliczany rekord po rekordzie, w bazie nie ma pełnych HTML.
    conn.execute('DROP TABLE IF EXISTS temp.perf_sort')
    conn.execute('CREATE TEMP TABLE perf_sort (pkey TEXT, notice_key TEXT, part_id TEXT, PRIMARY KEY(pkey,notice_key,part_id))')
    for raw in conn.execute(sql):
        r=dict(raw)
        conn.execute('INSERT OR IGNORE INTO perf_sort VALUES (?,?,?)',
                     (performance_identity(r),r['notice_key'],r['part_id']))
    sorted_rows=conn.execute(f'''SELECT s.pkey,p.*,n.tender_id,n.ocds_id,
        pa.ocds_id AS mapped_ocds,n.bzp_family,n.bzp_number,n.pub_utc,
        n.pub_local_day,n.week_start,n.title,n.organization_id,n.organization_name,
        n.order_type,n.cpv_division,n.cpv_division_name,n.sector_code,n.sector,n.province,
        {PROC_SQL} AS proc_key
        FROM perf_sort s JOIN performance_candidates p
           ON p.notice_key=s.notice_key AND p.part_id=s.part_id
        JOIN notices n ON n.notice_key=p.notice_key
        LEFT JOIN proc_alias pa ON pa.tender_id=n.tender_id
        ORDER BY s.pkey,n.pub_utc,n.notice_key''')
    prev_key=None; buf=[]
    for raw in sorted_rows:
        r=dict(raw); key=r['pkey']
        if prev_key is not None and key!=prev_key:
            add_stg_performance_final(buf,prev_key)
            buf=[]
        buf.append(r);prev_key=key
    if buf: add_stg_performance_final(buf,prev_key)
    conn.execute('DROP TABLE perf_sort')
    print('Zgłoszone wykonania po deduplikacji:',
          f'{get_scalar("SELECT count(*) FROM stg_performance_final"):,}')




# --- aktualizacja ---
# ========================= AKTUALIZACJA =========================
# DDL jest wykonywane pojedynczymi instrukcjami: sqlite3.executescript()
# mogłoby niejawnie zatwierdzić transakcję aktualizacyjną.
def statements(script):
    pending = ''
    for line in script.splitlines(keepends=True):
        pending += line
        if sqlite3.complete_statement(pending):
            yield pending.strip()
            pending = ''
    if pending.strip():
        raise ValueError('Niepełna instrukcja DDL')


def ddl(c, script):
    for sql in statements(script):
        if sql:
            c.execute(sql)


def qi(name):
    return '"' + str(name).replace('"', '""') + '"'


def table_names(c):
    return {r[0] for r in c.execute("SELECT name FROM main.sqlite_master WHERE type='table'")}


def cols(c, table, schema='main'):
    return [r[1] for r in c.execute(f'PRAGMA {schema}.table_info({qi(table)})')]


def get_scalar(query, params=()):
    return conn.execute(query, params).fetchone()[0]


@lru_cache(maxsize=256)
def insert_sql(table, columns):
    names = ','.join(qi(x) for x in columns)
    marks = ','.join('?' for _ in columns)
    return f'INSERT INTO {qi(table)} ({names}) VALUES ({marks})'


def add_row(c, table, record):
    c.execute(insert_sql(table, tuple(record)), tuple(record.values()))


def utcnow():
    return datetime.now(timezone.utc).isoformat(timespec='seconds')


def _sqlite_readonly_error(exc):
    # Python 3.11+ udostępnia rozszerzone kody SQLite; starszy Python 3.10
    # może zwracać jedynie tekst błędu. 8 = główny kod SQLITE_READONLY.
    code = getattr(exc, 'sqlite_errorcode', None)
    if isinstance(code, int):
        return (code & 0xFF) == sqlite3.SQLITE_READONLY
    msg = str(exc).casefold()
    return 'readonly' in msg or 'read-only' in msg


def _sqlite_error_detail(exc):
    name = getattr(exc, 'sqlite_errorname', None)
    code = getattr(exc, 'sqlite_errorcode', None)
    return f'{name or type(exc).__name__} ({code if code is not None else "brak kodu"}): {exc}'


def _report_sql_authorizer(action, arg1, arg2, database, source):
    """Blokada logicznych zapisów, również gdy silnik otwarto przez mode=rw.

    SQLite nadal może wykonać własne odzyskiwanie dziennika i obsługę WAL.
    Raport używa TEMP VIEW, więc nie ustawiamy PRAGMA query_only=ON.
    """
    if action in (sqlite3.SQLITE_SELECT, sqlite3.SQLITE_READ,
                  sqlite3.SQLITE_FUNCTION, sqlite3.SQLITE_RECURSIVE,
                  sqlite3.SQLITE_TRANSACTION, sqlite3.SQLITE_SAVEPOINT):
        return sqlite3.SQLITE_OK
    if action == sqlite3.SQLITE_PRAGMA:
        # Tylko metadane schematu; nie zezwalaj np. na zmianę journal_mode.
        if (arg1 or '').lower() in {'table_info','table_xinfo','index_list','index_info','index_xinfo'}:
            return sqlite3.SQLITE_OK
        return sqlite3.SQLITE_DENY
    if database == 'temp' and action in (
        sqlite3.SQLITE_INSERT, sqlite3.SQLITE_UPDATE, sqlite3.SQLITE_DELETE,
        sqlite3.SQLITE_CREATE_TEMP_VIEW, sqlite3.SQLITE_DROP_TEMP_VIEW,
        sqlite3.SQLITE_CREATE_TEMP_TABLE, sqlite3.SQLITE_DROP_TEMP_TABLE,
        sqlite3.SQLITE_CREATE_TEMP_INDEX, sqlite3.SQLITE_DROP_TEMP_INDEX, sqlite3.SQLITE_REINDEX,
    ):
        return sqlite3.SQLITE_OK
    # Wszystko inne, w tym modyfikacja main, ATTACH, DDL, VACUUM i PRAGMA
    # zmieniające stan bazy, jest zabronione na połączeniu raportowym rw.
    return sqlite3.SQLITE_DENY


def _connect_db(path, mode):
    c = sqlite3.connect(path.resolve().as_uri()+'?mode='+mode, uri=True,
                        timeout=120, isolation_level=None)
    c.row_factory = sqlite3.Row
    return c


def _probe_db_read(c):
    # sqlite3.connect() może nie zgłosić problemu do pierwszego odczytu
    # rzeczywistej bazy. To zapytanie wymusza odczyt jej schematu.
    c.execute("SELECT name FROM main.sqlite_master WHERE type='table' LIMIT 1").fetchone()


def open_db(path, readonly=False):
    if not path.is_file():
        raise FileNotFoundError(f'Nie znaleziono istniejącej bazy: {path}')
    if not readonly:
        c = _connect_db(path, 'rw')
        try:
            c.execute('PRAGMA foreign_keys=ON')
            c.execute(f'PRAGMA cache_size=-{SQLITE_CACHE_MB*1024}')
            c.execute('PRAGMA temp_store=FILE')
            return c
        except BaseException:
            c.close()
            raise

    # 1. Preferuj rzeczywiste połączenie tylko do odczytu.
    c = None
    try:
        c = _connect_db(path, 'ro')
        _probe_db_read(c)
        return c
    except BaseException as exc:
        if c is not None:
            c.close()
        if not isinstance(exc, sqlite3.OperationalError) or not _sqlite_readonly_error(exc):
            raise
        ro_error = _sqlite_error_detail(exc)
        if not ALLOW_SQLITE_READ_RECOVERY:
            raise RuntimeError(f'Nie można odczytać SQLite w ścisłym mode=ro: {ro_error}. '
                               'Zamknij inne programy używające bazy i sprawdź stan/uprawnienia pliku. '
                               'Nie usuwaj plików -wal, -shm ani -journal.') from exc
        logger.warning('Odczyt mode=ro nie powiódł się: %s', ro_error)

    # 2. Mode=rw, nie rwc: nie tworzymy nowej bazy. Najpierw zakładamy
    # autoryzator ograniczający SQL do odczytu i tymczasowych widoków.
    # Pierwszy odczyt umożliwia silnikowi ewentualne odzyskanie dziennika;
    # nie usuwamy plików bocznych ręcznie ani nie omijamy blokad przez immutable.
    logger.warning('Próba kontrolowanego odczytu mode=rw: silnik SQLite może wykonać '
                   'odzyskanie dziennika/WAL; zapis SQL do main pozostaje zabroniony.')
    c = None
    try:
        c = _connect_db(path, 'rw')
        c.set_authorizer(_report_sql_authorizer)
        _probe_db_read(c)
        logger.info('Kontrolowany odczyt SQLite działa. Zmiany SQL w main są zablokowane.')
        return c
    except BaseException as exc:
        if c is not None:
            c.close()
        if not isinstance(exc, sqlite3.Error):
            raise
        raise RuntimeError(
            f'Nie można bezpiecznie odczytać bazy SQLite: {path}\n'
            f'Pierwotny błąd mode=ro: {ro_error}\n'
            f'Błąd kontrolowanego mode=rw: {_sqlite_error_detail(exc)}\n'
            'Zamknij inne programy/notebooki korzystające z bazy i sprawdź uprawnienia '
            'do pliku oraz katalogu. Nie usuwaj ani nie zmieniaj ręcznie plików '
            '-wal, -shm i -journal; mogą zawierać dane potrzebne do odzyskania. '
            'Nie pobrano nowych danych ani nie rozpoczęto importu na tym połączeniu.'
        ) from exc


def validate_schema(c):
    # Weryfikuj pełny zestaw kolumn z parsera v6, także jeśli baza powstała
    # przez scalanie wcześniejszych baz. Nie twórz od zera brakujących tabel danych.
    with closing(sqlite3.connect(':memory:')) as ref:
        ref.executescript(SCHEMA_V6)
        wanted = table_names(ref)
        actual = table_names(c)
        problems = []
        for table in sorted(wanted):
            if table not in actual:
                problems.append(f'brak tabeli {table}')
            else:
                missing = set(cols(ref, table)) - set(cols(c, table))
                if missing:
                    problems.append(f'{table}: brak kolumn {sorted(missing)}')
        for table, key in {'notices':'notice_key', **KEYS, 'proc_alias':'tender_id'}.items():
            if table in actual:
                pk = [r[1] for r in c.execute(f'PRAGMA main.table_info({qi(table)})') if r[5]]
                # Starsze/scalone bazy mogą mieć zamiast PK indeks UNIQUE.
                unique = pk == [key] or any(
                    r[2] and not r[4] and [x[2] for x in c.execute(f'PRAGMA main.index_info({qi(r[1])})')] == [key]
                    for r in c.execute(f'PRAGMA main.index_list({qi(table)})'))
                if not unique:
                    problems.append(f'{table}: wymagany unikalny klucz {key}')
        if problems:
            raise RuntimeError('Baza niezgodna ze schematem v6; brak zapisu.\n'+'\n'.join(problems))
    if REQUIRE_FINISHED_IMPORT:
        n = c.execute('SELECT COUNT(*) FROM input_files WHERE completed=0').fetchone()[0]
        if n:
            raise RuntimeError(f'{n} starszych importów CSV ma completed=0. Najpierw zakończ import lub świadomie zmień REQUIRE_FINISHED_IMPORT.')
    # Gdy tabela opcjonalna istnieje, wymagamy kolumn niezbędnych do zabezpieczenia korekt.
    for t, req in {
        'bzp_quality_overrides': {'stage','record_key','action','old_amount_pln','new_amount_pln'},
        'bzp_manual_overrides': {'performance_key','action','new_amount_pln'},
        'bzp_raport_korekty_log': {'tabela','klucz'},
        'bzp_82_amendments': {'source_notice_key','item_no','original_bzp_family'},
    }.items():
        if t in actual and not req.issubset(cols(c,t)):
            raise RuntimeError(f'Niezgodna tabela audytowa {t}; wstrzymano aktualizację.')


def latest_publication(c):
    return c.execute('SELECT MAX(pub_utc) FROM notices WHERE pub_utc IS NOT NULL AND pub_utc<>\'\'').fetchone()[0]


def as_utc(value):
    dt = datetime.fromisoformat(str(value).replace('Z','+00:00'))
    return (dt.replace(tzinfo=timezone.utc) if dt.tzinfo is None else dt.astimezone(timezone.utc))


def yesterday_end_utc(now):
    # Koniec wczorajszego dnia w Polsce, z uwzglednieniem zmiany czasu.
    midnight = now.astimezone(LOCAL_TZ).replace(hour=0, minute=0, second=0, microsecond=0)
    return midnight.astimezone(timezone.utc) - timedelta(microseconds=1)



def recent_report_bounds(now, days=REPORT_DAYS_IF_CURRENT):
    if days < 1:
        raise ValueError('Liczba dni raportu musi być dodatnia.')
    end_day = now.astimezone(LOCAL_TZ).date() - timedelta(days=1)
    start_day = end_day - timedelta(days=days-1)
    return start_day.isoformat(), end_day.isoformat()


def yesterday_presence(c, now):
    """Zwróć (wczorajsza data lokalna, liczba rekordów, podstawa kontroli).

    Nie wystarczy MAX daty: dzisiejsze ogłoszenie nie jest dowodem, że wczoraj
    cokolwiek zapisano. Nie sprawdzamy API ani tabel zagregowanych.
    """
    yesterday = now.astimezone(LOCAL_TZ).date() - timedelta(days=1)
    day = yesterday.isoformat()
    count = c.execute('SELECT COUNT(*) FROM main.notices WHERE pub_local_day=?',(day,)).fetchone()[0]
    if count:
        return day,count,'pub_local_day'
    # Dodatkowa kontrola na surowym znaczniku UTC, gdy pole lokalnej daty
    # nie zostało uzupełnione lub ma starszy format. Przedział półotwarty.
    left = datetime.combine(yesterday,datetime.min.time(),tzinfo=LOCAL_TZ).astimezone(timezone.utc)
    right = (yesterday_end_utc(now)+timedelta(microseconds=1))
    count = c.execute('''SELECT COUNT(*) FROM main.notices
        WHERE julianday(pub_utc)>=julianday(?) AND julianday(pub_utc)<julianday(?)''',(left.isoformat(),right.isoformat())).fetchone()[0]
    return day,count,'pub_utc (granice Europe/Warsaw)'


def latest_closed_publication(c, now, latest):
    """Początek uzupełniania wyznacz z zamkniętych dni, nie z dzisiejszych danych."""
    if not latest or as_utc(latest)<=yesterday_end_utc(now):
        return latest
    right = yesterday_end_utc(now)+timedelta(microseconds=1)
    row = c.execute('''SELECT pub_utc FROM main.notices
        WHERE julianday(pub_utc)<julianday(?)
        ORDER BY julianday(pub_utc) DESC LIMIT 1''',(right.isoformat(),)).fetchone()
    if row:
        return row[0]
    # Są tylko dzisiejsze dane: przy braku starszego punktu odniesienia
    # pobierz co najmniej wczorajszy dzień plus standardową zakładkę.
    return yesterday_end_utc(now).isoformat()


def _checked_days_v12(c, first_day, last_day):
    """Zakresy z pomyślnie zatwierdzonym, skończonym importem V12.
    Ukończenie paginacji nie dowodzi kompletności źródła, ale zapobiega
    ponownemu odpytywaniu o rzeczywiste dni bez publikacji.
    """
    required={'bzp_api_update_runs','bzp_api_update_download_stats'}
    if not required.issubset(table_names(c)):
        return set()
    left=datetime.combine(first_day,datetime.min.time(),tzinfo=LOCAL_TZ).astimezone(timezone.utc)
    covered=set()
    for r in c.execute("""SELECT r.range_from_utc,r.range_to_utc,d.diagnostics_json
       FROM main.bzp_api_update_runs r JOIN main.bzp_api_update_download_stats d USING(run_id)
       WHERE r.status='OK' AND r.range_to_utc>=?""",(left.isoformat(timespec='seconds'),)):
        try:
            stats=json.loads(r[2])
            if not stats.get('v12_completed') or stats.get('suspect_queries',0):
                continue
            start=as_utc(r[0]).astimezone(LOCAL_TZ)
            end=as_utc(r[1]).astimezone(LOCAL_TZ)
        except (ValueError,TypeError,AttributeError):
            continue
        a=start.date()+(timedelta(days=1) if start.time()!=datetime.min.time() else timedelta())
        # Rejestr importów zapisuje do pełnej sekundy; 23:59:59 oznacza pełny dzień.
        b=end.date()-(timedelta(days=1) if (end.hour,end.minute,end.second)!=(23,59,59) else timedelta())
        day=max(a,first_day)
        while day<=min(b,last_day):
            covered.add(day)
            day+=timedelta(days=1)
    return covered


def recent_missing_dates(c,now,day_check=None):
    """Znajdź nie sprawdzone dni bez danych, również PRZED MAX(pub_utc).
    Kontrolujemy pon.–pt. w ostatnich 45 dniach oraz zawsze wczoraj.
    Święto może dać fałszywy alarm; po pełnym sprawdzeniu nie wymusi powtórki.
    """
    if CHECK_RECENT_GAPS_DAYS<1:
        raise ValueError('CHECK_RECENT_GAPS_DAYS musi być dodatnie.')
    yesterday=now.astimezone(LOCAL_TZ).date()-timedelta(days=1)
    first=yesterday-timedelta(days=CHECK_RECENT_GAPS_DAYS-1)
    present={r[0] for r in c.execute("""SELECT DISTINCT pub_local_day FROM main.notices
        WHERE pub_local_day BETWEEN ? AND ?""",(first.isoformat(),yesterday.isoformat()))}
    if day_check and day_check[1]:
        present.add(day_check[0])
    checked=_checked_days_v12(c,first,yesterday)
    # Trzech lub więcej kolejnych pustych dni roboczych nie uznajemy za
    # zamknięte tylko dlatego, że API kiedyś zakończyło paginację. Chroni to
    # przed fałszywym sukcesem (np. błędnym filtrem zwracającym pusty zbiór).
    absent_workdays=[]
    prolonged=set()
    day=first
    while day<=yesterday:
        if day.weekday()<5:
            if day.isoformat() not in present:
                absent_workdays.append(day)
            else:
                if len(absent_workdays)>=3:prolonged.update(absent_workdays)
                absent_workdays=[]
        day+=timedelta(days=1)
    if len(absent_workdays)>=3:prolonged.update(absent_workdays)
    missing=[]
    day=first
    while day<=yesterday:
        if ((day.weekday()<5 or day==yesterday) and day.isoformat() not in present
                and (day not in checked or day in prolonged)):
            missing.append(day)
        day+=timedelta(days=1)
    return missing, yesterday in checked and yesterday not in prolonged


def download_bounds(latest, now, manual_from=None):
    end = yesterday_end_utc(now)
    if OVERLAP_DAYS < 0 or CHUNK_DAYS < 1:
        raise ValueError('OVERLAP_DAYS musi być >= 0, a CHUNK_DAYS >= 1.')
    if manual_from:
        # Sama data oznacza początek dnia w Polsce, nie 01:00/02:00 lokalnie.
        start=(datetime.combine(date.fromisoformat(manual_from),datetime.min.time(),tzinfo=LOCAL_TZ)
               .astimezone(timezone.utc) if re.fullmatch(r'\d{4}-\d{2}-\d{2}',manual_from)
               else as_utc(manual_from))
    elif latest:
        previous = as_utc(latest)
        if previous > now + timedelta(minutes=5):
            raise RuntimeError(f'MAX(pub_utc) jest w przyszłości: {latest}. Sprawdź bazę.')
        # Od początku dnia UTC (tak daty bez offsetu interpretuje parser v6).
        start = (min(previous,end) - timedelta(days=OVERLAP_DAYS)).replace(hour=0,minute=0,second=0,microsecond=0)
    elif START_DATE_IF_EMPTY:
        start = as_utc(START_DATE_IF_EMPTY)
    else:
        raise RuntimeError('Brak dat w notices. Ustaw START_DATE_IF_EMPTY lub --from-date.')
    if start > end:
        raise ValueError('Data początkowa jest późniejsza niż koniec wczorajszego dnia.')
    return start, end


def windows(start, end):
    # Wspólny punkt graniczny zapobiega pominięciu ułamków sekund.
    # Powtórzone ogłoszenia usuwane są przez notice_key.
    cursor = start
    while True:
        right = min(end, cursor+timedelta(days=CHUNK_DAYS))
        yield cursor, right
        if right >= end:
            break
        cursor = right


def api_query_bounds(start, end, global_end=None):
    """Pełne dni i margines dla API; właściwy zakres importu wyznacza Python w UTC."""
    if API_WINDOW_PADDING_DAYS < 0:
        raise ValueError('API_WINDOW_PADDING_DAYS nie może być ujemne.')
    left = (start - timedelta(days=API_WINDOW_PADDING_DAYS)).replace(
        hour=0, minute=0, second=0, microsecond=0)
    right = (end + timedelta(days=API_WINDOW_PADDING_DAYS)).replace(
        hour=23, minute=59, second=59, microsecond=0)
    if global_end is not None:
        right = min(right, global_end.replace(microsecond=0))
    return left, right


def download_pages(session, controller, notice_type, start, end,
                   global_start=None, global_end=None, diagnostics=None):
    """Pobieraj szerzej; filtruj dopiero względem całego zakresu aktualizacji.

    Nie przerywaj z powodu poprawnej daty spoza pojedynczego okna ani z powodu
    zwykłych powtórzeń objectId. Wszystkie rekordy w całym zakresie (także
    powtórzenia) trafiają do archiwum, a SQLite deduplikuje je po notice_key.
    Pozwala to również zachować audyt ewentualnej zmiany treści pod tym samym ID.
    Publikacje po global_end (koniec wczoraj w Polsce) są pomijane.
    Nie wolno przerwać po pierwszej takiej publikacji: API może zwracać
    przemieszane daty na stronie i w następnych stronach.
    Zapętlenie paginacji, brak ID, zły typ lub data także uniemożliwiają
    uznanie importu za kompletny.
    """
    global_start = start if global_start is None else global_start
    global_end = end if global_end is None else global_end
    diagnostics = Counter() if diagnostics is None else diagnostics
    api_start, api_end = api_query_bounds(start, end, global_end)
    cursor = None
    seen = set()
    used_cursors = set()
    page_no = 0
    stats = Counter()
    if MAX_API_PAGES_PER_QUERY < 1:
        raise ValueError('Limit stron API musi być dodatni.')
    diagnostics['queries'] += 1
    while True:
        if page_no >= MAX_API_PAGES_PER_QUERY:
            diagnostics.update(stats)
            raise DownloadWindowError(f'{notice_type}: osiągnięto limit {MAX_API_PAGES_PER_QUERY} stron. Import niekompletny.')
        page_no += 1
        params = {'NoticeType': notice_type, 'PublicationDateFrom': format_api_datetime(api_start),
                  'PublicationDateTo': format_api_datetime(api_end), 'PageSize': PAGE_SIZE}
        if cursor is not None:
            params['SearchAfter'] = cursor
        page = extract_records(get_json_with_retries(session, controller, params))
        diagnostics['pages'] += 1
        if not page:
            logger.info('%s | strona %s | rekordów 0 | koniec paginacji',notice_type,page_no)
            break
        ids = [get_object_id(x) for x in page]
        if any(not x or not x.strip() for x in ids):
            raise RuntimeError(f'Brak objectId w paginacji {notice_type}: {page_no}')
        new_ids = set(ids) - seen
        stats['repeated_ids'] += len(ids) - len(new_ids)
        stats['received'] += len(page)
        # Powtórzenia na granicach stron są dopuszczalne, ale dalsza strona
        # musi wprowadzać nowe ID i przesuwać kursor. Nie uznaj zapętlenia
        # SearchAfter za koniec kompletnego zbioru.
        full = len(page) >= PAGE_SIZE
        next_cursor = ids[-1]
        if full and (not new_ids or next_cursor == cursor or next_cursor in used_cursors):
            raise DownloadWindowError(f'Brak postępu SearchAfter w paginacji {notice_type}: {page_no}, kursor {next_cursor}. Import niekompletny.')
        seen.update(ids)
        future_count = 0
        min_stamp = max_stamp = None
        for raw in page:
            row = dict(raw)
            actual = str(csv_value(row,'noticeType') or notice_type).strip()
            if actual.casefold()!=notice_type.casefold():
                raise RuntimeError(f'API zwróciło {actual} zamiast {notice_type}.')
            row['objectId'] = get_object_id(raw)
            row['noticeType'] = notice_type
            row['_requestedNoticeType'] = notice_type
            raw_pub = csv_value(row,'publicationDate')
            pub = parse_date_utc(raw_pub)[0]
            if not pub:
                raise RuntimeError(f'Nieprawidłowa publicationDate dla {row["objectId"]}')
            # Zachowaj dokładność ułamków sekund do kontroli zakresu; parser
            # bazy zapisuje daty z dokładnością do sekund, tak jak poprzednio.
            stamp = as_utc(raw_pub)
            min_stamp = stamp if min_stamp is None else min(min_stamp,stamp)
            max_stamp = stamp if max_stamp is None else max(max_stamp,stamp)
            # PublicationDateTo w API ma dokładność sekund; cały ostatni
            # ułamek sekundy mieści się w żądanym dniu.
            if stamp < api_start or stamp >= api_end + timedelta(seconds=1):
                stats['outside_requested_api_window'] += 1
            else:
                stats['inside_requested_api_window'] += 1
            # Jedyną granicą akceptacji jest CAŁY zakres aktualizacji.
            # Starsze lub późniejsze rekordy nie zmieniają bazy ani MAX(pub_utc).
            if stamp < global_start:
                stats['skipped_before_range'] += 1
                continue
            if stamp > global_end:
                stats['skipped_after_range'] += 1
                future_count += 1
                continue
            if stamp < start or stamp > end:
                stats['kept_outside_nominal_window'] += 1
            stats['kept'] += 1
            yield row
        # Faktyczny zakres publikacji (nie godzina pobrania) dla każdej strony.
        # Granica daty jest zamrożona na początku main, także przy zmianie dnia
        # podczas długiego pobierania. Nie zakładamy kolejności po objectId.
        logger.info('%s | strona %s | rekordów %s | publikacje PL: %s — %s | '
                    'po końcu wczoraj: %s',notice_type,page_no,len(page),
                    min_stamp.astimezone(LOCAL_TZ).isoformat(timespec='seconds'),
                    max_stamp.astimezone(LOCAL_TZ).isoformat(timespec='seconds'),future_count)
        # Nie kończ pobierania z powodu daty nowszej niż wczoraj.
        # API może zwrócić późniejszą datę PRZED rekordami z zaległych dni.
        if future_count:
            logger.info('%s | pominięto %s publikacji z dzisiaj lub później; kontynuuję zamknięty zakres',
                        notice_type,future_count)
        if not full:
            break
        used_cursors.add(next_cursor)
        cursor = next_cursor
    diagnostics.update(stats)
    if stats['outside_requested_api_window']:
        logger.warning('%s | API zwróciło %s rekordów poza nawet poszerzonym oknem %s — %s. '
                       'Zastosowano lokalny filtr całego zakresu.', notice_type,
                       stats['outside_requested_api_window'],api_start,api_end)
    if stats['received'] and not stats['inside_requested_api_window']:
        diagnostics['suspect_queries'] += 1
        logger.warning('%s | żaden z %s zwróconych rekordów nie mieści się w żądanym oknie API; '
                       'filtr serwera może działać nieprawidłowo. Sprawdź kompletność w raporcie.',
                       notice_type,stats['received'])
    if stats['skipped_before_range'] or stats['skipped_after_range'] or stats['kept_outside_nominal_window'] or stats['repeated_ids']:
        logger.info('%s | do archiwum: %s | poza oknem (zachowano): %s | '
                    'za stare: %s | za nowe: %s | powtórzenia ID w paginacji: %s',
                    notice_type,stats['kept'],stats['kept_outside_nominal_window'],
                    stats['skipped_before_range'],stats['skipped_after_range'],stats['repeated_ids'])


def partial_archive_path(path):
    return path.with_name('ogloszenia_api_NIEPELNE.jsonl.gz')


def fetch_archive(path, start, end, diagnostics=None, checkpoint_root=None):
    """Wszystkie typy i okna kończą się przed transakcją SQLite.
    Udane zapytania zapisujemy w oddzielnych plikach GZIP i poświadczeniu JSON.
    Przy przerwaniu można wznowić ten sam zakres, nie pobierając ich ponownie.
    Nigdy nie wznawiamy niedokończonej strony ani nie importujemy częściowego zbioru.
    """
    tmp = path.with_suffix(path.suffix+'.tmp')
    counts = Counter()
    diagnostics = Counter() if diagnostics is None else diagnostics
    if not VERIFY_SSL and not CA_BUNDLE:
        logger.warning('WERYFIKACJA SSL WYŁĄCZONA tylko dla tej sesji API.')
        urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
    if MAX_API_DOWNLOAD_MINUTES <= 0:
        raise ValueError('MAX_API_DOWNLOAD_MINUTES musi być dodatnie.')
    if checkpoint_root is not None:
        checkpoint_root.mkdir(parents=True,exist_ok=True)
    try:
        with requests.Session() as session, gzip.open(tmp,'wt',encoding='utf-8',newline='\n') as f:
            session.headers.update({'Accept':'application/json','User-Agent':'BZP-Incremental-SQLite/2.0 (public procurement economic analysis)'})
            controller = RequestController(deadline=time.monotonic()+MAX_API_DOWNLOAD_MINUTES*60)
            for left,right in windows(start,end):
                api_left,api_right = api_query_bounds(left,right,end)
                logger.info('Okno nominalne UTC: %s — %s | zapytanie API: %s — %s',left,right,api_left,api_right)
                for notice_type in NOTICE_TYPES:
                    query_stats=Counter()
                    if checkpoint_root is None:
                        for row in download_pages(session,controller,notice_type,left,right,start,end,query_stats):
                            f.write(json.dumps(row,ensure_ascii=False,separators=(',',':'))+'\n')
                            counts[notice_type]+=1
                        diagnostics.update(query_stats)
                        continue
                    signature=[API_CHECKPOINT_VERSION,API_URL,notice_type, PAGE_SIZE,
                               left.isoformat(),right.isoformat(),start.isoformat(),end.isoformat(),
                               api_left.isoformat(),api_right.isoformat()]
                    token=hashlib.sha256(json.dumps(signature).encode('utf-8')).hexdigest()
                    cache=checkpoint_root/(token+'.jsonl.gz')
                    meta=checkpoint_root/(token+'.json')
                    hit=False
                    if cache.is_file() and meta.is_file():
                        try:
                            info=json.loads(meta.read_text(encoding='utf-8'))
                            # Sprawdź integralność skompresowanego pliku bez ładowania do RAM.
                            with cache.open('rb') as ck:
                                digest=hashlib.sha256()
                                for block in iter(lambda:ck.read(1024*1024),b''):
                                    digest.update(block)
                            hit=(info['signature']==signature and info['sha256']==digest.hexdigest()
                                 and not info['stats'].get('suspect_queries',0))
                            if hit:
                                query_stats.update(info['stats'])
                        except (OSError,ValueError,KeyError,TypeError,AttributeError):
                            hit=False
                    if hit:
                        diagnostics['resumed_queries']+=1
                        logger.info('%s | wznowiono ukończone zapytanie (%s rekordów)',notice_type,query_stats['kept'])
                    else:
                        # Unikalne tymczasowe pliki; meta opublikowana dopiero po zamknięciu GZIP.
                        tag=uuid.uuid4().hex
                        ct=cache.with_name(cache.name+'.'+tag+'.tmp')
                        mt=meta.with_name(meta.name+'.'+tag+'.tmp')
                        try:
                            with gzip.open(ct,'wt',encoding='utf-8',newline='\n') as cf:
                                for row in download_pages(session,controller,notice_type,left,right,start,end,query_stats):
                                    cf.write(json.dumps(row,ensure_ascii=False,separators=(',',':'))+'\n')
                            with ct.open('rb') as ck:
                                digest=hashlib.sha256()
                                for block in iter(lambda:ck.read(1024*1024),b''):
                                    digest.update(block)
                            mt.write_text(json.dumps({'signature':signature,'sha256':digest.hexdigest(),
                                                       'stats':dict(query_stats)},ensure_ascii=False),encoding='utf-8')
                            ct.replace(cache)
                            mt.replace(meta)
                        finally:
                            ct.unlink(missing_ok=True)
                            mt.unlink(missing_ok=True)
                    copied=0
                    with gzip.open(cache,'rt',encoding='utf-8') as cf:
                        for line in cf:
                            f.write(line)
                            copied+=1
                    if copied!=query_stats['kept']:
                        raise DownloadWindowError(f'Niepoprawny checkpoint {notice_type}: {copied} != {query_stats["kept"]}.')
                    counts[notice_type]+=copied
                    diagnostics.update(query_stats)
        if diagnostics['kept'] != sum(counts.values()) or diagnostics['received'] != (
                diagnostics['kept'] + diagnostics['skipped_before_range'] + diagnostics['skipped_after_range']):
            raise RuntimeError('Niespójne liczniki lokalnego filtra dat API.')
        expected_queries=sum(1 for _ in windows(start,end))*len(NOTICE_TYPES)
        if diagnostics['queries']!=expected_queries:
            raise RuntimeError(f'Niepełna liczba zapytań API: {diagnostics["queries"]}/{expected_queries}.')
        diagnostics['v12_completed']=1
        tmp.replace(path)
    except BaseException:
        if KEEP_RAW_ARCHIVE and tmp.is_file() and sum(counts.values()):
            tmp.replace(partial_archive_path(path))
        else:
            tmp.unlink(missing_ok=True)
        raise
    logger.info('API razem: odebrano %s | do importu %s | pominięto za stare %s, za nowe %s | '
                'wznowione zapytania %s | zachowano spoza okien nominalnych %s',
                diagnostics['received'],diagnostics['kept'],diagnostics['skipped_before_range'],
                diagnostics['skipped_after_range'],diagnostics['resumed_queries'],
                diagnostics['kept_outside_nominal_window'])
    if diagnostics['suspect_queries']:
        logger.warning('Liczba zapytań z podejrzeniem nieprawidłowego filtra API: %s. '
                       'Nie jest to dowód kompletności źródła.',diagnostics['suspect_queries'])
    return dict(counts)


AUDIT_SCHEMA = '''
CREATE TABLE IF NOT EXISTS bzp_api_update_runs (
 run_id TEXT PRIMARY KEY, started_utc TEXT NOT NULL, finished_utc TEXT,
 range_from_utc TEXT NOT NULL, range_to_utc TEXT NOT NULL, latest_before TEXT, latest_after TEXT,
 downloaded INTEGER NOT NULL, inserted INTEGER NOT NULL DEFAULT 0,
 duplicate_rows INTEGER NOT NULL DEFAULT 0, counts_json TEXT NOT NULL,
 backup_path TEXT, raw_archive TEXT, status TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS bzp_api_update_download_stats (
 run_id TEXT PRIMARY KEY, diagnostics_json TEXT NOT NULL
);
CREATE TABLE IF NOT EXISTS bzp_api_update_notices (
 run_id TEXT NOT NULL, notice_key TEXT NOT NULL, PRIMARY KEY(run_id,notice_key)
);
CREATE TABLE IF NOT EXISTS bzp_api_update_events (
 id INTEGER PRIMARY KEY, run_id TEXT NOT NULL, table_name TEXT NOT NULL,
 record_key TEXT NOT NULL, status TEXT NOT NULL, bzp_number TEXT,
 old_amount_pln REAL, new_amount_pln REAL, detail TEXT
);
CREATE INDEX IF NOT EXISTS ix_api_update_events_run ON bzp_api_update_events(run_id,status,table_name);
'''


def init_audit():
    ddl(conn,SCHEMA_82)
    ddl(conn,AUDIT_SCHEMA)
    # Tylko indeksy potrzebne do lokalnego przeliczenia. Nie usuwamy istniejących.
    for t, fields in {
        'notices': ['pub_utc','tender_id','ocds_id','bzp_family'],
        'announced_unique':['tender_id','ocds_id','notice_key'],
        'awarded_final':['tender_id','ocds_id','proc_key','notice_key'],
        'performance_final':['tender_id','ocds_id','proc_key','notice_key'],
    }.items():
        for f in fields:
            # Nie dubluj istniejącego indeksu, którego pierwszą kolumną jest f.
            existing = [r[1] for r in conn.execute(f'PRAGMA main.index_list({qi(t)})') if not r[4]]
            if any(next(iter(conn.execute(f'PRAGMA main.index_info({qi(idx)})')), (None,None,None))[2]==f for idx in existing):
                continue
            conn.execute(f'CREATE INDEX IF NOT EXISTS {qi("ix_api_"+t+"_"+f)} ON {qi(t)}({qi(f)})')
    ddl(conn,'''CREATE TEMP TABLE upd_new(notice_key TEXT PRIMARY KEY);
CREATE TEMP TABLE upd_scope(notice_key TEXT PRIMARY KEY);
CREATE TEMP TABLE upd_ids(kind TEXT, value TEXT, PRIMARY KEY(kind,value));
CREATE TEMP TABLE upd_lineage(table_name TEXT,record_key TEXT,notice_key TEXT,PRIMARY KEY(table_name,record_key,notice_key));
''')


def audit_event(table, key, status, bzp=None, old=None, new=None, detail=''):
    conn.execute('''INSERT INTO bzp_api_update_events
       (run_id,table_name,record_key,status,bzp_number,old_amount_pln,new_amount_pln,detail)
       VALUES (?,?,?,?,?,?,?,?)''',(RUN_ID,table,key,status,bzp,old,new,str(detail)[:2500]))


def import_archive(path, start=None, end=None):
    stats = Counter()
    with gzip.open(path,'rt',encoding='utf-8') as f:
        for i,line in enumerate(f,1):
            raw = json.loads(line)
            if start is not None and end is not None:
                stamp=as_utc(csv_value(raw,'publicationDate'))
                if not start<=stamp<=end:
                    raise RuntimeError(f'Archiwum zawiera datę poza zamkniętym zakresem: {stamp}. Wiersz {i}.')
            row = csv_safe(raw)
            oid = clean_text(csv_value(row,'objectId'),160)
            if not oid:
                raise ValueError(f'Brak objectId, wiersz {i}')
            key = 'OBJ:'+oid
            old = conn.execute('SELECT notice_type,source_hash,bzp_number FROM notices WHERE notice_key=?',(key,)).fetchone()
            if old:
                # Nie nadpisuj starszych źródeł. Konflikt treści pod tym samym
                # objectId może wymagać ponownego audytu, a nie zwykłego UPSERT.
                pub = parse_date_utc(csv_value(row,'publicationDate'))[0]
                ntype = clean_text(csv_value(row,'noticeType'),90)
                bzp = clean_text(csv_value(row,'bzpNumber'),180)
                tid = clean_text(csv_value(row,'tenderId'),180)
                body = str(csv_value(row,'htmlBody') or '')
                digest = hashlib.sha256('|'.join(map(str,(oid,pub,ntype,bzp,tid))).encode('utf-8')+body.encode('utf-8',errors='replace')).hexdigest()
                if old['source_hash'] and old['source_hash']!=digest and not conn.execute('''SELECT 1 FROM bzp_api_update_events WHERE run_id=? AND table_name='notices' AND record_key=? AND status='KONFLIKT_TRESCI' ''',(RUN_ID,key)).fetchone():
                    audit_event('notices',key,'KONFLIKT_TRESCI',bzp,detail='Ten sam objectId, inny hash. Zachowano poprzednią treść; surowy rekord w archiwum.')
                stats['duplicate']+=1
                continue
            action = process_csv_row(row,str(path),i)
            if action!='inserted':
                raise RuntimeError(f'Nieoczekiwany wynik importu {action}: {key}')
            conn.execute('INSERT INTO upd_new VALUES (?)',(key,))
            conn.execute('INSERT INTO bzp_api_update_notices VALUES (?,?)',(RUN_ID,key))
            stats['inserted']+=1
            if row['noticeType'] in FINANCIAL_NOTICE_TYPES and not csv_value(row,'htmlBody'):
                audit_event('notices',key,'BRAK_HTML',csv_value(row,'bzpNumber'),detail='Brak treści HTML potrzebnej do ekstrakcji kwot.')
            elif row['noticeType']=='TenderResultNotice' and not conn.execute('SELECT 1 FROM award_candidates WHERE notice_key=? LIMIT 1',(key,)).fetchone():
                audit_event('notices',key,'BRAK_8_2',csv_value(row,'bzpNumber'),detail='Nie odczytano wartości umowy 8.2. Może być prawidłowe przy unieważnieniu; wymaga kontroli, jeśli zamówienia udzielono.')
            if i%1000==0:
                logger.info('Import: %s wierszy | nowe %s',i,stats['inserted'])
    return stats


def affected_scope():
    conn.execute('INSERT INTO upd_scope SELECT notice_key FROM upd_new')
    while True:
        before = get_scalar('SELECT COUNT(*) FROM upd_scope')
        for field in ('tender_id','ocds_id','bzp_family'):
            conn.execute(f'''INSERT OR IGNORE INTO upd_ids
              SELECT ?,n.{qi(field)} FROM notices n JOIN upd_scope u USING(notice_key)
              WHERE n.{qi(field)} IS NOT NULL AND n.{qi(field)}<>'' ''',(field,))
        # Sprostowania mogą wskazywać stary wynik wyłącznie numerem BZP.
        conn.execute('''INSERT OR IGNORE INTO upd_ids
             SELECT 'bzp_family',a.original_bzp_family FROM bzp_82_amendments a
             JOIN upd_scope u ON u.notice_key=a.source_notice_key
             WHERE a.original_bzp_family IS NOT NULL AND a.original_bzp_family<>'' ''')
        for field in ('tender_id','ocds_id','bzp_family'):
            conn.execute(f'''INSERT OR IGNORE INTO upd_scope
             SELECT n.notice_key FROM upd_ids d JOIN notices n ON n.{qi(field)}=d.value
             WHERE d.kind=?''',(field,))
        # Uwzględnij wcześniej zaimportowane sprostowania do nowych wyników.
        conn.execute('''INSERT OR IGNORE INTO upd_scope
           SELECT a.source_notice_key FROM upd_ids d JOIN bzp_82_amendments a ON a.original_bzp_family=d.value
           WHERE d.kind='bzp_family' ''')
        after = get_scalar('SELECT COUNT(*) FROM upd_scope')
        if after==before:
            break
    logger.info('Zakres lokalnej deduplikacji: %s ogłoszeń (nowe i powiązane)',after)
    # Aktualizujemy wyłącznie aliasy identyfikatorów dotkniętych przez import.
    conn.execute("DELETE FROM proc_alias WHERE tender_id IN (SELECT value FROM upd_ids WHERE kind='tender_id')")
    conn.execute('''INSERT INTO proc_alias(tender_id,ocds_id)
         SELECT n.tender_id,MIN(n.ocds_id) FROM notices n JOIN upd_ids d
         ON d.kind='tender_id' AND d.value=n.tender_id
         WHERE n.ocds_id IS NOT NULL AND n.ocds_id<>'' GROUP BY n.tender_id
         HAVING COUNT(DISTINCT n.ocds_id)=1''')


def make_stages():
    # Odtwarzamy tylko trzy KANONICZNE schematy w TEMP. Nie naruszamy main.
    for sql in statements(SCHEMA_V6):
        for table in KEYS:
            prefix = 'CREATE TABLE IF NOT EXISTS '+table+' ('
            if sql.startswith(prefix):
                conn.execute(sql.replace(prefix,'CREATE TEMP TABLE stg_'+table+' (',1))
    for table in KEYS:
        if not cols(conn,'stg_'+table,'temp'):
            raise RuntimeError(f'Brak tabeli tymczasowej {table}')


def stage_source(table, key, sources):
    conn.executemany('INSERT OR IGNORE INTO upd_lineage VALUES (?,?,?)',((table,key,x) for x in sources))


def is_protected(table, key):
    names = table_names(conn)
    if 'bzp_quality_overrides' in names and conn.execute('''SELECT 1 FROM bzp_quality_overrides
        WHERE stage=? AND record_key=? LIMIT 1''',(STAGES[table],key)).fetchone():
        return True
    if table=='performance_final' and 'bzp_manual_overrides' in names and conn.execute('SELECT 1 FROM bzp_manual_overrides WHERE performance_key=? LIMIT 1',(key,)).fetchone():
        return True
    if 'bzp_raport_korekty_log' in names and conn.execute('SELECT 1 FROM bzp_raport_korekty_log WHERE tabela=? AND klucz=? LIMIT 1',(table,key)).fetchone():
        return True
    return False


def equal_money(a,b):
    return a is None and b is None or a is not None and b is not None and abs(float(a)-float(b))<0.011


def related_existing(table, row):
    # OR realizuje wyszukiwanie po indeksach. Nie używamy samej kwoty ani
    # nazwy zamawiającego jako identyfikatora ekonomicznego.
    cond, args = [], []
    for field in ('tender_id','ocds_id','notice_key','proc_key','procedure_key'):
        if row.get(field) and field in row:
            cond.append(qi(field)+'=?');args.append(row[field])
    # Stare rekordy mogą zachować wcześniejsze notice_key z tej samej grupy.
    cond.append('notice_key IN (SELECT notice_key FROM upd_lineage WHERE table_name=? AND record_key=?)')
    args.extend([table,row[KEYS[table]]])
    return conn.execute(f'''SELECT * FROM main.{qi(table)} t WHERE ({' OR '.join(cond)})
        AND NOT EXISTS(SELECT 1 FROM bzp_api_update_events e WHERE e.run_id=? AND e.table_name=?
       