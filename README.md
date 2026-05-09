# Playbook de Refactoring Enterprise — Revue Analytique Comptable
> **Stack cible** : Python 3.11+, Streamlit, Pydantic v2, structlog, tenacity, pytest, hypothesis  
> **Workflow IA** : Gemini CLI (audit large contexte) + Claude Sonnet 4.6 (refactoring chirurgical)  
> **Public visé** : Senior / Staff Engineer en environnement corporate régulé

---

## 0. Principes directeurs

Avant tout code, fixer les invariants non-négociables :

| Invariant | Justification métier |
|---|---|
| **`decimal.Decimal` partout** sur les montants | Pas de drift IEEE-754 sur les calculs comptables (TVA, ratios, agrégats) |
| **Fail-fast en lecture, fail-soft en écriture** | Mieux vaut bloquer une revue qu'émettre un rapport faux ; mieux vaut un draft local qu'une perte |
| **Traçabilité = données + version du code + horodatage** | Audit interne / CAC : reproductibilité d'un calcul N+1 |
| **Aucun secret en code ni en logs** | RGPD, ISO 27001, politique groupe |
| **Toute erreur a deux faces** : technique (logs) + métier (UI) | Confiance utilisateur = clé d'adoption |

### Pourquoi un workflow dual Gemini CLI + Claude Sonnet

| Capacité | Gemini CLI | Claude Sonnet 4.6 |
|---|---|---|
| Fenêtre de contexte effective | Très large (~1M tokens) → ingère le repo entier | Plus restreinte mais raisonnement plus profond |
| Usage idéal | **Audit panoramique**, cartographie, détection de patterns transverses | **Refactoring chirurgical**, design de patterns, génération de tests |
| Orchestration | CLI scriptable (intégrable en CI) | Conversation itérative IDE / API |
| Risque principal | Hallucinations sur détails fins | Vue partielle si on ne lui donne pas les bons fichiers |

**Règle opérationnelle** : Gemini CLI produit le *diagnostic et le plan*. Claude Sonnet *exécute le refactoring* fichier par fichier avec validation humaine.

---

## 1. Audit & Diagnostic Assisté par IA

### 1.1. Setup Gemini CLI

```bash
npm install -g @google/gemini-cli
gemini auth login
# Variables d'environnement utiles
export GEMINI_MODEL="gemini-2.5-pro"
export GEMINI_MAX_TOKENS=1000000
```

Créer un fichier `.gemini/context.md` à la racine du projet pour ancrer l'IA :

```markdown
# Contexte projet
- Application : Revue analytique comptable trimestrielle (~200 entités)
- Utilisateurs : Contrôleurs de gestion, auditeurs internes
- Criticité : Haute (sortie utilisée en CODIR + transmission CAC)
- Stack : Streamlit, Pandas, Office365-REST-Python-Client, docxtpl
- Règles : Decimal pour les montants, traçabilité obligatoire des sources
```

### 1.2. Prompt n°1 — Audit de dette technique

```bash
gemini -p "$(cat <<'EOF'
Tu es un Principal Engineer auditeur. Analyse l'INTÉGRALITÉ du code source 
de ce repository Python/Streamlit.

Produis un rapport Markdown structuré avec EXACTEMENT ces sections :

## 1. Hotspots de complexité
Tableau : fichier | LOC | complexité cyclomatique estimée | nombre de responsabilités | criticité (1-5)

## 2. Couplage problématique
Liste les modules qui mélangent : I/O réseau, parsing, logique métier, UI.
Pour chacun : fichier, ligne, type de mélange, refacto suggéré (sans code).

## 3. Gestion d'erreurs
Recense :
- `except Exception` génériques
- `except: pass` silencieux
- Erreurs techniques affichées brutes en UI Streamlit
- Absence de logging structuré

## 4. Risques d'intégration
SharePoint, Excel, Word : points où une instabilité réseau ou un schéma 
inattendu provoque un crash non-récupérable.

## 5. Tests & observabilité
Couverture estimée, modules sans tests, absence de logs/métriques.

## 6. Top 10 priorités de refactoring
Format : priorité | effort (S/M/L) | gain | fichier(s) concerné(s)

Ne propose AUCUN code. Reste factuel, cite des numéros de ligne.
EOF
)" --include "**/*.py" --include "**/*.toml" --exclude "**/.venv/**"
```

**Output attendu** : `audit/technical_debt_report.md` (versionné Git → diff entre sprints).

### 1.3. Prompt n°2 — Cartographie des breaking points

```bash
gemini -p "$(cat <<'EOF'
Génère une cartographie des dépendances externes au format Mermaid + tableau.

1. Diagramme Mermaid `flowchart LR` :
   - Nœuds = modules internes
   - Nœuds externes = SharePoint, fichiers Excel, template Word, Streamlit runtime
   - Arêtes annotées avec : protocole, gestion d'erreur (oui/non), retry (oui/non)

2. Tableau "Breaking Points" :
   | Point | Type de défaillance | Probabilité | Impact utilisateur | Mitigation actuelle | Mitigation cible |

Concentre-toi sur :
- Authentification SharePoint (token expiré, MFA)
- Lecture Excel (feuille manquante, colonnes renommées, types incohérents)
- Génération Word (template introuvable, placeholders manquants)
- État Streamlit (rerun intempestif, perte de session)
EOF
)" --include "**/*.py"
```

### 1.4. Prompt n°3 — Audit sécurité & conformité

```bash
gemini -p "$(cat <<'EOF'
Audit sécurité orienté environnement bancaire/corporate.

Recherche et liste :
1. Secrets hardcodés (clés, URLs internes, identifiants) — fichier:ligne
2. Credentials passés en clair dans les logs ou stack traces
3. Données comptables (montants, raisons sociales) écrites sur disque non chiffré
4. Absence de masquage PII dans les logs
5. Utilisation de `pickle`, `eval`, `exec`, `subprocess shell=True`
6. Dépendances avec CVE connues (croise avec pyproject.toml / requirements.txt)
7. Fichiers Excel/Word téléchargés sans validation de type MIME ni taille max

Format de sortie : tableau CVSS-like (gravité, exploitabilité, remédiation).
EOF
)"
```

> **Note** : versionner ces trois rapports dans `docs/audits/YYYY-MM-DD/` permet de mesurer la trajectoire de remédiation.

---

## 2. Architecture Cible & Design Patterns

### 2.1. Clean / Hexagonal Architecture adaptée Streamlit

Le piège courant : Streamlit pousse à mettre toute la logique dans un `app.py` monolithique. On inverse ce flux par une **architecture en pelure d'oignon** où Streamlit n'est qu'un *entrypoint* parmi d'autres possibles (futurs : API REST, batch CLI).

```
┌─────────────────────────────────────────────────────────┐
│  Presentation Layer (Streamlit pages, components)       │
│  ─ ne contient AUCUNE logique métier                    │
└──────────────────┬──────────────────────────────────────┘
                   │ appelle
┌──────────────────▼──────────────────────────────────────┐
│  Application Layer (Use Cases / Services)               │
│  ─ orchestre, transactionne, gère les erreurs           │
└──────────────────┬──────────────────────────────────────┘
                   │ utilise
┌──────────────────▼──────────────────────────────────────┐
│  Domain Layer (Entities, Value Objects, Domain Services)│
│  ─ PUR Python, zéro I/O, zéro framework                 │
└──────────────────▲──────────────────────────────────────┘
                   │ implémenté par
┌──────────────────┴──────────────────────────────────────┐
│  Infrastructure Layer (Adapters)                        │
│  ─ SharePoint, Excel, Word, logging, cache              │
└─────────────────────────────────────────────────────────┘
```

### 2.2. Arborescence cible

```
revue-analytique/
├── pyproject.toml
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
├── .gemini/context.md
├── docs/
│   ├── audits/
│   ├── architecture.md
│   └── REFACTORING_PLAYBOOK.md
├── src/
│   └── revue_analytique/
│       ├── __init__.py
│       ├── domain/                    # Pur, testable sans I/O
│       │   ├── entities.py            # Entité, Compte, LigneRevue
│       │   ├── value_objects.py       # Montant, Période, Ratio
│       │   ├── services.py            # Calculs analytiques
│       │   └── errors.py              # BusinessError hiérarchie
│       ├── application/               # Orchestration use cases
│       │   ├── use_cases/
│       │   │   ├── charger_donnees.py
│       │   │   ├── calculer_revue.py
│       │   │   └── generer_rapport.py
│       │   └── ports/                 # Interfaces (Protocol)
│       │       ├── document_store.py
│       │       ├── excel_parser.py
│       │       └── report_generator.py
│       ├── infrastructure/            # Adapters concrets
│       │   ├── sharepoint/
│       │   │   ├── client.py
│       │   │   ├── retry.py
│       │   │   └── auth.py
│       │   ├── excel/
│       │   │   ├── schemas.py         # Pydantic
│       │   │   └── parser.py
│       │   ├── word/
│       │   │   └── docx_generator.py
│       │   ├── logging/
│       │   │   └── config.py
│       │   └── errors/
│       │       └── mapper.py          # Technical → User-friendly
│       └── presentation/
│           └── streamlit/
│               ├── app.py
│               ├── pages/
│               ├── components/
│               └── state.py           # Wrapper SessionState typé
├── tests/
│   ├── unit/
│   │   ├── domain/
│   │   └── application/
│   ├── integration/
│   │   └── infrastructure/
│   └── e2e/
└── scripts/
    └── run_local.sh
```

### 2.3. Définition des ports (interfaces)

Le domaine ne connaît **jamais** SharePoint. Il ne connaît qu'un `DocumentStore`.

```python
# src/revue_analytique/application/ports/document_store.py
from typing import Protocol, BinaryIO
from pathlib import PurePosixPath

class DocumentStore(Protocol):
    """Port d'accès à un stockage documentaire (SharePoint, S3, FS local...)."""
    
    def read_binary(self, path: PurePosixPath) -> bytes: ...
    def write_binary(self, path: PurePosixPath, content: BinaryIO) -> None: ...
    def exists(self, path: PurePosixPath) -> bool: ...
    def list_files(self, folder: PurePosixPath, pattern: str = "*") -> list[PurePosixPath]: ...
```

Ce contrat permet de **mocker SharePoint en test** avec un `InMemoryDocumentStore` et de switcher d'implémentation sans toucher au domaine.

---

## 3. Engineering de la Résilience

### 3.1. Hiérarchie d'exceptions + mapping métier

#### Avant (typique d'une codebase legacy)

```python
def charger_balance(path):
    try:
        ctx = ClientContext(SHAREPOINT_URL).with_credentials(...)
        file = ctx.web.get_file_by_server_relative_url(path).download().execute_query()
        df = pd.read_excel(io.BytesIO(file.content), sheet_name="Balance")
        return df
    except Exception as e:
        st.error(f"Erreur : {e}")  # ← le métier voit "401 Unauthorized" ou un stacktrace
        return None                  # ← propage un None silencieux dans toute l'appli
```

**Problèmes** : `except Exception`, message technique en UI, retour `None` ambigu, aucune trace structurée.

#### Après — hiérarchie typée

```python
# src/revue_analytique/domain/errors.py
class AppError(Exception):
    """Racine de toutes les exceptions métier de l'application."""
    code: str = "APP_GENERIC"
    user_message: str = "Une erreur est survenue."
    
    def __init__(self, *, technical_detail: str = "", **context):
        super().__init__(technical_detail)
        self.technical_detail = technical_detail
        self.context = context

# --- Erreurs métier (le domaine les lève) ---
class BusinessError(AppError):
    code = "BUSINESS_GENERIC"

class BalanceIncoherenteError(BusinessError):
    code = "BAL_001"
    user_message = "La balance ne respecte pas l'égalité débit / crédit."

class PeriodeInvalideError(BusinessError):
    code = "BAL_002"
    user_message = "La période sélectionnée est invalide ou incomplète."

# --- Erreurs d'infrastructure (les adapters les lèvent) ---
class InfrastructureError(AppError):
    code = "INFRA_GENERIC"

class DocumentStoreUnavailableError(InfrastructureError):
    code = "INF_SP_001"
    user_message = (
        "Impossible de joindre SharePoint. "
        "Vérifiez votre connexion VPN et réessayez dans quelques instants."
    )

class DocumentNotFoundError(InfrastructureError):
    code = "INF_SP_002"
    user_message = "Le fichier demandé est introuvable sur SharePoint."

class AuthExpiredError(InfrastructureError):
    code = "INF_SP_003"
    user_message = "Votre session SharePoint a expiré. Reconnectez-vous."

class ExcelSchemaError(InfrastructureError):
    code = "INF_XL_001"
    user_message = (
        "Le fichier Excel ne respecte pas le format attendu. "
        "Vérifiez les colonnes et feuilles requises."
    )
```

#### Mapping centralisé technique → métier

```python
# src/revue_analytique/infrastructure/errors/mapper.py
from office365.runtime.client_request_exception import ClientRequestException
import requests
from revue_analytique.domain.errors import (
    AuthExpiredError, DocumentNotFoundError, DocumentStoreUnavailableError,
    InfrastructureError,
)

def map_sharepoint_exception(exc: BaseException) -> InfrastructureError:
    """Convertit une exception bas niveau en erreur applicative typée."""
    if isinstance(exc, ClientRequestException):
        status = getattr(exc.response, "status_code", None)
        if status == 401:
            return AuthExpiredError(technical_detail=str(exc))
        if status == 404:
            return DocumentNotFoundError(technical_detail=str(exc))
    if isinstance(exc, (requests.ConnectionError, requests.Timeout)):
        return DocumentStoreUnavailableError(technical_detail=str(exc))
    return InfrastructureError(technical_detail=repr(exc))
```

#### Affichage UX dans Streamlit

```python
# src/revue_analytique/presentation/streamlit/components/error_display.py
import streamlit as st
import structlog
from revue_analytique.domain.errors import AppError

log = structlog.get_logger()

def render_error(exc: AppError, *, correlation_id: str) -> None:
    log.error(
        "user_visible_error",
        code=exc.code,
        technical=exc.technical_detail,
        correlation_id=correlation_id,
        **exc.context,
    )
    st.error(
        f"❌ **{exc.user_message}**\n\n"
        f"_Code de référence : `{exc.code}` — `{correlation_id[:8]}`_"
    )
    with st.expander("Détails techniques (support IT)", expanded=False):
        st.code(exc.technical_detail or repr(exc))
```

> Le métier voit un message clair + un code court à transmettre au support. Le support retrouve la trace complète dans les logs via le `correlation_id`.

### 3.2. Validation Pydantic des fichiers Excel

```python
# src/revue_analytique/infrastructure/excel/schemas.py
from datetime import date
from decimal import Decimal
from pydantic import BaseModel, Field, field_validator, ConfigDict

class LigneBalance(BaseModel):
    model_config = ConfigDict(strict=True, frozen=True)
    
    compte: str = Field(min_length=1, max_length=20, pattern=r"^\d{3,20}$")
    libelle: str = Field(min_length=1, max_length=255)
    debit: Decimal = Field(ge=0, max_digits=18, decimal_places=2)
    credit: Decimal = Field(ge=0, max_digits=18, decimal_places=2)
    date_ecriture: date
    
    @field_validator("debit", "credit", mode="before")
    @classmethod
    def coerce_decimal(cls, v):
        if isinstance(v, float):
            # Refus explicite : un float comptable est un bug
            raise ValueError("Les montants doivent être chargés en str ou Decimal, pas float")
        return v

class FeuilleBalance(BaseModel):
    entite: str
    periode: str = Field(pattern=r"^\d{4}-Q[1-4]$")
    lignes: list[LigneBalance] = Field(min_length=1)
```

#### Parser robuste

```python
# src/revue_analytique/infrastructure/excel/parser.py
from io import BytesIO
import openpyxl
from pydantic import ValidationError
from revue_analytique.domain.errors import ExcelSchemaError
from .schemas import FeuilleBalance, LigneBalance

REQUIRED_SHEET = "Balance"
REQUIRED_COLS = {"Compte", "Libellé", "Débit", "Crédit", "Date"}

def parse_balance(content: bytes, *, entite: str, periode: str) -> FeuilleBalance:
    try:
        wb = openpyxl.load_workbook(BytesIO(content), data_only=True, read_only=True)
    except Exception as e:
        raise ExcelSchemaError(
            technical_detail=f"openpyxl failed: {e}",
            file_size=len(content),
        ) from e
    
    if REQUIRED_SHEET not in wb.sheetnames:
        raise ExcelSchemaError(
            technical_detail=f"Feuille '{REQUIRED_SHEET}' absente. Trouvées: {wb.sheetnames}",
        )
    
    ws = wb[REQUIRED_SHEET]
    headers = {cell.value for cell in next(ws.iter_rows(max_row=1))}
    missing = REQUIRED_COLS - headers
    if missing:
        raise ExcelSchemaError(
            technical_detail=f"Colonnes manquantes: {sorted(missing)}",
        )
    
    raw_rows = [dict(zip(headers, row)) for row in ws.iter_rows(min_row=2, values_only=True)]
    
    try:
        lignes = [
            LigneBalance(
                compte=str(r["Compte"]),
                libelle=r["Libellé"],
                debit=str(r["Débit"] or 0),  # str pour éviter float
                credit=str(r["Crédit"] or 0),
                date_ecriture=r["Date"],
            )
            for r in raw_rows if r["Compte"] is not None
        ]
    except ValidationError as ve:
        raise ExcelSchemaError(
            technical_detail=ve.json(indent=2),
            row_count=len(raw_rows),
        ) from ve
    
    return FeuilleBalance(entite=entite, periode=periode, lignes=lignes)
```

### 3.3. Wrapper SharePoint avec retry intelligent

```python
# src/revue_analytique/infrastructure/sharepoint/retry.py
from tenacity import (
    retry, stop_after_attempt, wait_exponential,
    retry_if_exception_type, before_sleep_log,
)
import logging
import requests
from office365.runtime.client_request_exception import ClientRequestException

_log = logging.getLogger(__name__)

# On ne retry QUE les erreurs transitoires : timeout, 5xx, 429.
# JAMAIS 401 (auth) ou 404 (logique applicative).
_TRANSIENT_HTTP = {429, 500, 502, 503, 504}

def _is_transient(exc: BaseException) -> bool:
    if isinstance(exc, (requests.ConnectionError, requests.Timeout)):
        return True
    if isinstance(exc, ClientRequestException):
        status = getattr(exc.response, "status_code", None)
        return status in _TRANSIENT_HTTP
    return False

sharepoint_retry = retry(
    retry=retry_if_exception_type(Exception) & retry_if_exception_type(
        (requests.ConnectionError, requests.Timeout, ClientRequestException)
    ),
    stop=stop_after_attempt(4),
    wait=wait_exponential(multiplier=1, min=2, max=15),
    before_sleep=before_sleep_log(_log, logging.WARNING),
    reraise=True,
)
```

```python
# src/revue_analytique/infrastructure/sharepoint/client.py
from pathlib import PurePosixPath
from io import BytesIO
from office365.sharepoint.client_context import ClientContext
from revue_analytique.application.ports.document_store import DocumentStore
from revue_analytique.infrastructure.errors.mapper import map_sharepoint_exception
from .retry import sharepoint_retry

class SharePointDocumentStore(DocumentStore):
    def __init__(self, ctx: ClientContext):
        self._ctx = ctx
    
    @sharepoint_retry
    def _download(self, path: str) -> bytes:
        try:
            file = self._ctx.web.get_file_by_server_relative_url(path)
            buf = BytesIO()
            file.download(buf).execute_query()
            return buf.getvalue()
        except Exception as e:
            # Mapping AVANT le retry décide : on laisse passer si transitoire
            mapped = map_sharepoint_exception(e)
            from revue_analytique.domain.errors import (
                DocumentStoreUnavailableError,
            )
            if isinstance(mapped, DocumentStoreUnavailableError):
                raise  # tenacity va réessayer
            raise mapped from e
    
    def read_binary(self, path: PurePosixPath) -> bytes:
        return self._download(str(path))
    
    # ... write_binary, exists, list_files
```

### 3.4. Précision décimale — règles d'or comptables

```python
# src/revue_analytique/domain/value_objects.py
from decimal import Decimal, ROUND_HALF_EVEN, getcontext
from dataclasses import dataclass

# Banker's rounding par défaut, conforme aux normes comptables européennes
getcontext().rounding = ROUND_HALF_EVEN

@dataclass(frozen=True, slots=True)
class Montant:
    valeur: Decimal
    devise: str = "EUR"
    
    def __post_init__(self):
        if not isinstance(self.valeur, Decimal):
            raise TypeError("Montant.valeur doit être Decimal, pas float ni int")
        if self.devise not in {"EUR", "USD", "GBP", "CHF"}:
            raise ValueError(f"Devise non supportée: {self.devise}")
    
    def __add__(self, other: "Montant") -> "Montant":
        if self.devise != other.devise:
            raise ValueError(f"Devises incompatibles: {self.devise} + {other.devise}")
        return Montant(self.valeur + other.valeur, self.devise)
    
    def arrondi_centime(self) -> "Montant":
        return Montant(self.valeur.quantize(Decimal("0.01")), self.devise)
```

---

## 4. Observabilité & UX

### 4.1. Logs structurés JSON

```python
# src/revue_analytique/infrastructure/logging/config.py
import logging
import sys
import structlog

def configure_logging(level: str = "INFO", json_output: bool = True) -> None:
    timestamper = structlog.processors.TimeStamper(fmt="iso", utc=True)
    
    shared_processors = [
        structlog.contextvars.merge_contextvars,
        structlog.processors.add_log_level,
        timestamper,
        structlog.processors.StackInfoRenderer(),
        structlog.processors.format_exc_info,
    ]
    
    renderer = (
        structlog.processors.JSONRenderer()
        if json_output
        else structlog.dev.ConsoleRenderer(colors=True)
    )
    
    structlog.configure(
        processors=[*shared_processors, renderer],
        wrapper_class=structlog.make_filtering_bound_logger(
            getattr(logging, level)
        ),
        logger_factory=structlog.PrintLoggerFactory(file=sys.stdout),
        cache_logger_on_first_use=True,
    )
```

#### Correlation ID par session Streamlit

```python
# src/revue_analytique/presentation/streamlit/state.py
import uuid
import streamlit as st
import structlog

def get_correlation_id() -> str:
    if "correlation_id" not in st.session_state:
        st.session_state.correlation_id = str(uuid.uuid4())
    return st.session_state.correlation_id

def bind_logger() -> structlog.BoundLogger:
    structlog.contextvars.bind_contextvars(
        correlation_id=get_correlation_id(),
        user=st.experimental_user.email if hasattr(st, "experimental_user") else "anon",
    )
    return structlog.get_logger()
```

> Chaque ligne de log contient `correlation_id`, `user`, `entite`, `periode`. Une recherche Splunk / Datadog par `correlation_id` reconstitue la session complète.

### 4.2. UX Streamlit — patterns à connaître

#### Avant — UX fragile

```python
if st.button("Charger"):
    df = charger_balance(path)            # bloquant, pas de feedback
    st.session_state["df"] = df            # état perdu au moindre rerun
    st.success("Chargé")
```

#### Après — UX robuste

```python
# src/revue_analytique/presentation/streamlit/pages/01_chargement.py
import streamlit as st
from revue_analytique.application.use_cases.charger_donnees import ChargerDonneesUseCase
from revue_analytique.domain.errors import AppError
from revue_analytique.presentation.streamlit.state import bind_logger, get_correlation_id
from revue_analytique.presentation.streamlit.components.error_display import render_error

log = bind_logger()

st.title("📥 Chargement des données")

with st.form("form_chargement"):
    entite = st.selectbox("Entité", st.session_state.entites_dispo)
    periode = st.selectbox("Période", ["2025-Q1", "2025-Q2", "2025-Q3", "2025-Q4"])
    submitted = st.form_submit_button("Charger la balance")

if submitted:
    use_case: ChargerDonneesUseCase = st.session_state.di.charger_donnees
    
    with st.status("Chargement en cours...", expanded=True) as status:
        try:
            st.write("→ Connexion SharePoint")
            st.write("→ Téléchargement du fichier")
            balance = use_case.execute(entite=entite, periode=periode)
            st.write(f"→ {len(balance.lignes)} lignes validées")
            
            st.session_state.balance = balance
            status.update(label="✅ Chargement terminé", state="complete")
            st.toast(f"Balance {entite} {periode} chargée", icon="✅")
        
        except AppError as e:
            status.update(label="❌ Échec", state="error")
            render_error(e, correlation_id=get_correlation_id())
        
        except Exception as e:  # noqa: BLE001 — filet de sécurité
            log.exception("unhandled_exception")
            status.update(label="❌ Erreur inattendue", state="error")
            st.error(
                "Une erreur inattendue est survenue. "
                f"Code support : `{get_correlation_id()[:8]}`"
            )

if "balance" in st.session_state:
    st.divider()
    st.dataframe(
        [l.model_dump() for l in st.session_state.balance.lignes],
        use_container_width=True,
    )
```

**Points clés** :
- `st.form` empêche les reruns parasites pendant la saisie
- `st.status` donne un feedback progressif et stockable (versus `st.spinner` éphémère)
- `st.toast` notifie sans coller un bloc rouge ou vert permanent
- L'état métier (`balance`) survit aux reruns via `session_state`
- Le filet `except Exception` ne montre **jamais** le stacktrace au métier

### 4.3. Container d'injection de dépendances

```python
# src/revue_analytique/presentation/streamlit/di.py
from dataclasses import dataclass
from revue_analytique.application.use_cases.charger_donnees import ChargerDonneesUseCase
from revue_analytique.application.use_cases.calculer_revue import CalculerRevueUseCase
from revue_analytique.application.use_cases.generer_rapport import GenererRapportUseCase

@dataclass(frozen=True)
class Container:
    charger_donnees: ChargerDonneesUseCase
    calculer_revue: CalculerRevueUseCase
    generer_rapport: GenererRapportUseCase

@st.cache_resource
def build_container() -> Container:
    # Construire ici les adapters concrets, ré-utilisés tant que la session vit
    ...
```

---

## 5. Workflow de Refactoring IA-First

### 5.1. Plan en 5 sprints (10 jours-homme chacun)

| Sprint | Objectif | Livrable | Outil IA dominant |
|---|---|---|---|
| **1 — Filet de sécurité** | Tests caractérisation sur calculs critiques + pipeline CI minimal | Couverture ≥ 60% sur `domain/services.py`, CI bloquante | Claude (génération de tests) |
| **2 — Extraction du domaine** | Sortir la logique comptable des fichiers Streamlit ; valeurs en `Decimal` | Module `domain/` autonome, testable hors Streamlit | Claude (refacto chirurgical) |
| **3 — Adapters & ports** | Wrapper SharePoint + parser Excel Pydantic ; mocks en test | Use cases injectables, tests d'intégration | Claude (design de patterns) |
| **4 — Erreurs & observabilité** | Hiérarchie d'exceptions, logs JSON, mapping UX | Tableau de bord d'erreurs métier ; aucun stacktrace UI | Claude + Gemini (revue transverse) |
| **5 — Industrialisation** | Pipeline CI complet, pre-commit, doc, runbook incident | Repo prêt pour passage à l'échelle équipe | Gemini (audit final) |

> **Règle d'or** : **chaque sprint ne casse rien**. On utilise systématiquement des tests caractérisation Avant/Après pour prouver l'iso-fonctionnel.

### 5.2. Matrice de décision Gemini CLI vs Claude Sonnet

| Tâche | Gemini CLI | Claude Sonnet | Pourquoi |
|---|:-:|:-:|---|
| Audit dette technique repo entier | ✅ | | Contexte large |
| Cartographie dépendances | ✅ | | Vue panoramique |
| Détection de patterns dupliqués | ✅ | | Scan transverse |
| Design d'une architecture hexagonale | | ✅ | Raisonnement profond |
| Refacto d'un module en injection de dépendances | | ✅ | Précision chirurgicale |
| Génération de tests `pytest` + `hypothesis` | | ✅ | Connaissance idiomatique |
| Revue de code pull request | | ✅ | Critique fine |
| Génération doc API à partir du code | ✅ | | Volume |
| Migration Pydantic v1 → v2 multi-fichiers | ✅ | ✅ | Audit Gemini, exécution Claude |
| Génération de prompts pour l'autre IA | | ✅ | Méta-raisonnement |

### 5.3. Trois prompts Claude Sonnet pour le refactoring

#### Prompt A — Refactoring vers injection de dépendances

```
Tu es Staff Engineer. Voici un module legacy qui mélange UI, accès SharePoint et 
logique de calcul :

[COLLER LE FICHIER]

Refactore-le en respectant strictement :
1. Architecture hexagonale (domain/application/infrastructure)
2. Le domaine ne doit JAMAIS importer Streamlit, Office365, openpyxl, requests
3. Les ports sont des `typing.Protocol`
4. Tous les montants en `decimal.Decimal`
5. Lever des exceptions typées (héritage de `AppError`) au lieu de retourner None
6. Type hints stricts (mypy --strict passe)

Livre-moi :
- L'arborescence des nouveaux fichiers
- Le code de chaque fichier
- Une fixture pytest avec un `InMemoryDocumentStore` pour tester sans SharePoint
- Un plan de migration en 3 commits atomiques (chaque commit doit faire passer 
  les tests existants)

Si une décision est ambiguë, propose 2 options avec trade-offs avant de coder.
```

#### Prompt B — Tests propriété pour calculs comptables

```
Génère une suite de tests `pytest` + `hypothesis` pour la fonction suivante :

[COLLER LA FONCTION]

Couvre AU MINIMUM ces invariants comptables :
1. Idempotence : f(f(x)) == f(x) sur les agrégations
2. Conservation : somme des sous-totaux == total
3. Précision : aucun écart > 0.01 EUR sur des balances de 1M lignes
4. Symétrie débit/crédit : pour toute balance équilibrée, le résultat est équilibré
5. Robustesse aux montants extrêmes : Decimal("0.01") jusqu'à Decimal("1E15")
6. Refus explicite des float (test attendu = TypeError)

Utilise des stratégies `hypothesis` qui génèrent des `Decimal` réalistes 
(2 décimales, plage [-1E12, 1E12]).

Fournis aussi 3 cas de régression manuels tirés de bugs typiques en compta 
(arrondi de TVA, change EUR/USD, écriture de centralisation).
```

#### Prompt C — Hiérarchie d'exceptions + mapping i18n

```
Conçois la hiérarchie complète des exceptions pour cette application de revue 
analytique. Contraintes :

1. Une racine `AppError` avec `code: str`, `user_message: str`, `technical_detail`
2. Deux familles : `BusinessError` (levée par le domaine) et `InfrastructureError` 
   (levée par les adapters)
3. Chaque exception a un code unique sur 6 caractères (ex: BAL_001)
4. Les `user_message` sont en français, ton professionnel, sans jargon technique
5. Un fichier `errors_catalog.yaml` listant tous les codes pour la doc utilisateur
6. Un mapper qui convertit :
   - `requests.ConnectionError` → `DocumentStoreUnavailableError`
   - `office365.ClientRequestException(401)` → `AuthExpiredError`
   - `pydantic.ValidationError` sur Excel → `ExcelSchemaError`
   - `KeyError` sur template Word → `TemplatePlaceholderMissingError`

Couvre AU MOINS ces cas métier :
- Balance déséquilibrée
- Période fiscale clôturée
- Compte hors plan comptable
- Devise non autorisée
- Template Word absent ou corrompu
- Variables manquantes dans le template

Livre le code Python + le YAML + un test unitaire par classe d'exception.
```

### 5.4. Trois prompts Gemini CLI pour l'audit

#### Prompt D — Détection de duplication métier

```bash
gemini -p "Identifie tous les calculs comptables dupliqués ou quasi-dupliqués 
dans le repo. Pour chaque cluster de duplication :
- Liste les fichiers + numéros de ligne
- Extrais la signature commune
- Évalue le risque de divergence (cas où les copies ont déjà divergé)
- Propose un emplacement unique dans domain/services.py
Format : tableau Markdown trié par criticité." --include "**/*.py"
```

#### Prompt E — Audit de la couverture de tests

```bash
gemini -p "Analyse les fichiers tests/ vs src/. Produis :
1. Tableau des modules src/ SANS test associé, classés par criticité métier
2. Tableau des tests qui sont en réalité des smoke tests (assertEqual sur des 
   valeurs hardcodées sans logique d'assertion)
3. Tests qui dépendent de SharePoint réel (pas de mock) — à isoler
4. Liste des fonctions publiques avec complexité cyclomatique > 8 sans test 
   property-based
Sortie : audits/test_coverage_gap.md" --include "**/*.py"
```

#### Prompt F — Préparation d'un grand refactoring

```bash
gemini -p "Je vais sortir toute la logique de calcul comptable des fichiers 
Streamlit vers un nouveau module domain/services.py.

1. Liste tous les fichiers concernés
2. Pour chaque fichier, extrais les fonctions/blocs qui sont de la logique 
   pure (sans I/O ni Streamlit)
3. Détecte les dépendances cachées vers st.session_state, st.cache_data, 
   ou des variables globales — celles-ci doivent devenir des paramètres
4. Génère un plan de refactoring en 5-7 commits atomiques, chacun :
   - Décrit ce qui bouge
   - Liste les tests à ajouter AVANT le commit
   - Liste les tests qui doivent rester verts APRÈS
5. Identifie les zones où Claude Sonnet sera plus efficace que toi (refacto 
   chirurgical sur fichier unique) et marque-les [→ CLAUDE]
" --include "**/*.py"
```

---

## 6. Industrialisation — Tests & CI/CD

### 6.1. Stratégie de tests (pyramide)

```
       ┌─────────────┐
       │ E2E (≤ 5%)  │  Streamlit + SharePoint fixture
       ├─────────────┤
       │ Integration │  Adapters réels vs fakes
       │   (~ 20%)   │
       ├─────────────┤
       │             │
       │   Unit      │  Domain pur + Application
       │   (~ 75%)   │
       └─────────────┘
```

### 6.2. Tests unitaires du moteur comptable

```python
# tests/unit/domain/test_revue_service.py
from decimal import Decimal
from hypothesis import given, strategies as st
import pytest

from revue_analytique.domain.entities import LigneBalance
from revue_analytique.domain.services import calculer_variation, totaliser
from revue_analytique.domain.errors import BalanceIncoherenteError

# --- Stratégie hypothesis : montants comptables réalistes ---
montants = st.decimals(
    min_value=Decimal("-1E10"),
    max_value=Decimal("1E10"),
    places=2,
    allow_nan=False,
    allow_infinity=False,
)

@given(a=montants, b=montants)
def test_variation_est_symetrique(a, b):
    assert calculer_variation(a, b) == -calculer_variation(b, a)

@given(montants_list=st.lists(montants, min_size=1, max_size=1000))
def test_totalisation_associative(montants_list):
    total = totaliser(montants_list)
    moitie = len(montants_list) // 2
    assert total == totaliser(montants_list[:moitie]) + totaliser(montants_list[moitie:])

def test_balance_desequilibree_leve_business_error():
    lignes = [
        LigneBalance(compte="411", debit=Decimal("100"), credit=Decimal("0")),
        LigneBalance(compte="707", debit=Decimal("0"), credit=Decimal("99")),  # écart 1€
    ]
    with pytest.raises(BalanceIncoherenteError) as exc_info:
        totaliser(lignes, verifier_equilibre=True)
    assert exc_info.value.code == "BAL_001"
    assert "débit" in exc_info.value.user_message.lower()
```

### 6.3. Mock de SharePoint — fake en mémoire

```python
# tests/fixtures/fake_document_store.py
from pathlib import PurePosixPath
from io import BytesIO
from revue_analytique.application.ports.document_store import DocumentStore
from revue_analytique.domain.errors import DocumentNotFoundError

class FakeDocumentStore(DocumentStore):
    def __init__(self, files: dict[str, bytes] | None = None):
        self._files = {PurePosixPath(k): v for k, v in (files or {}).items()}
        self.read_calls: list[PurePosixPath] = []
    
    def read_binary(self, path: PurePosixPath) -> bytes:
        self.read_calls.append(path)
        if path not in self._files:
            raise DocumentNotFoundError(technical_detail=f"fake: {path} absent")
        return self._files[path]
    
    def write_binary(self, path: PurePosixPath, content) -> None:
        self._files[path] = content.read() if hasattr(content, "read") else content
    
    def exists(self, path: PurePosixPath) -> bool:
        return path in self._files
    
    def list_files(self, folder: PurePosixPath, pattern: str = "*") -> list[PurePosixPath]:
        return [p for p in self._files if p.match(str(folder / pattern))]
```

```python
# tests/integration/test_charger_donnees_use_case.py
from pathlib import PurePosixPath
from tests.fixtures.fake_document_store import FakeDocumentStore
from revue_analytique.application.use_cases.charger_donnees import ChargerDonneesUseCase

def test_chargement_reel_fichier_excel(sample_excel_bytes):
    store = FakeDocumentStore({"/Shared/balance_2025Q1.xlsx": sample_excel_bytes})
    uc = ChargerDonneesUseCase(store=store)
    
    balance = uc.execute(entite="FR01", periode="2025-Q1")
    
    assert balance.entite == "FR01"
    assert len(balance.lignes) > 0
    assert store.read_calls == [PurePosixPath("/Shared/balance_2025Q1.xlsx")]

def test_fichier_absent_leve_erreur_typee():
    store = FakeDocumentStore({})
    uc = ChargerDonneesUseCase(store=store)
    
    with pytest.raises(DocumentNotFoundError) as exc:
        uc.execute(entite="FR01", periode="2025-Q1")
    assert exc.value.code == "INF_SP_002"
```

### 6.4. Pipeline GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push: { branches: [main, develop] }
  pull_request: { branches: [main, develop] }

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11", cache: "pip" }
      
      - name: Install
        run: |
          pip install -e ".[dev]"
      
      - name: Lint (ruff)
        run: ruff check src tests
      
      - name: Format check
        run: ruff format --check src tests
      
      - name: Type check (mypy strict)
        run: mypy --strict src/revue_analytique
      
      - name: Security (bandit)
        run: bandit -r src/ -ll
      
      - name: Dependency vuln (pip-audit)
        run: pip-audit --strict
  
  test:
    runs-on: ubuntu-latest
    needs: quality
    strategy:
      matrix: { python: ["3.11", "3.12"] }
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "${{ matrix.python }}", cache: "pip" }
      
      - name: Install
        run: pip install -e ".[dev]"
      
      - name: Tests unitaires
        run: pytest tests/unit -x --cov=revue_analytique --cov-report=xml --cov-fail-under=80
      
      - name: Tests intégration (mocks)
        run: pytest tests/integration -x
        env:
          # Aucun secret réel : on utilise les fakes
          REVUE_ENV: "ci"
      
      - uses: codecov/codecov-action@v4
  
  smoke-streamlit:
    runs-on: ubuntu-latest
    needs: test
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.11" }
      - name: Install
        run: pip install -e ".[dev]"
      - name: Démarrage headless Streamlit
        run: |
          streamlit run src/revue_analytique/presentation/streamlit/app.py \
            --server.headless true --server.port 8501 &
          sleep 10
          curl --fail http://localhost:8501/_stcore/health
```

### 6.5. `pre-commit` hooks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.6.9
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format
  
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.11.2
    hooks:
      - id: mypy
        additional_dependencies: [pydantic, types-requests]
        args: [--strict]
  
  - repo: https://github.com/PyCQA/bandit
    rev: 1.7.10
    hooks:
      - id: bandit
        args: [-c, pyproject.toml]
  
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks   # bloque tout secret commité
```

### 6.6. Configuration `pyproject.toml` clé

```toml
[tool.ruff]
line-length = 100
target-version = "py311"

[tool.ruff.lint]
select = [
    "E", "F", "I", "N", "UP", "B", "C4", "SIM", "ARG",
    "PL", "TRY", "RUF", "S",  # bandit-like via ruff
]
ignore = ["TRY003"]  # messages d'exception longs autorisés (UX)

[tool.mypy]
strict = true
disallow_any_generics = true
warn_unused_ignores = true
warn_return_any = true
plugins = ["pydantic.mypy"]

[tool.pytest.ini_options]
addopts = "-ra --strict-markers --strict-config"
testpaths = ["tests"]
markers = [
    "slow: marks tests as slow (deselect with -m 'not slow')",
    "sharepoint: requires real SharePoint (skipped in CI)",
]

[tool.coverage.run]
branch = true
source = ["src/revue_analytique"]
omit = ["src/revue_analytique/presentation/streamlit/pages/*"]
```

---

## 7. Runbook incident & gouvernance

### 7.1. Codes d'erreur → action support

Maintenir un fichier `docs/error_catalog.md` partagé avec le support N1 :

| Code | Symptôme utilisateur | Action support | Action développeur |
|---|---|---|---|
| `INF_SP_001` | "Impossible de joindre SharePoint" | Vérifier VPN, statut SP | Vérifier circuit breaker, métriques retry |
| `INF_SP_003` | "Session expirée" | Demander reconnexion | Vérifier renouvellement token |
| `INF_XL_001` | "Format Excel invalide" | Comparer au template de référence | Vérifier si schéma a changé côté métier |
| `BAL_001` | "Balance déséquilibrée" | Renvoyer vers contrôleur | Aucune (problème données source) |

### 7.2. Métriques à surveiller (Prometheus / Datadog)

```python
# src/revue_analytique/infrastructure/metrics.py
from prometheus_client import Counter, Histogram

erreurs_par_code = Counter(
    "revue_analytique_errors_total",
    "Erreurs par code applicatif",
    ["code", "layer"],
)

duree_chargement = Histogram(
    "revue_analytique_load_duration_seconds",
    "Durée de chargement des balances",
    ["entite", "periode"],
    buckets=(0.5, 1, 2, 5, 10, 30, 60, 120),
)

retries_sharepoint = Counter(
    "revue_analytique_sharepoint_retries_total",
    "Retries SharePoint déclenchés",
    ["operation"],
)
```

Trois alertes minimales :
- Taux d'erreur `INFRA_*` > 5% sur 5 min → pager équipe IT infra
- P95 chargement > 60s → investigation perf
- Aucun chargement réussi en 30 min en heures ouvrées → alerte business

---

## 8. Anti-patterns à proscrire

| ❌ Anti-pattern | ✅ Bonne pratique |
|---|---|
| `st.write(traceback.format_exc())` | `render_error(exc, correlation_id)` |
| `df = pd.read_excel(path)` direct dans la page | Use case via port `ExcelParser` |
| `try: ... except: pass` | Hiérarchie typée + `except AppError` |
| Montants en `float` | `Decimal` partout, validation Pydantic |
| Token SharePoint en clair dans `secrets.toml` commité | Azure Key Vault / variables d'env CI |
| Tests qui appellent SharePoint réel | `FakeDocumentStore` + tests d'intégration séparés |
| Une seule branche `main`, refacto en 1 PR de 3000 lignes | Sprints, PR < 400 lignes, feature flags |
| Logs en texte libre `print(f"...")` | `structlog` + correlation ID |
| Tout dans un `app.py` de 2000 lignes | Pages + composants + DI |

---

## 9. Checklist de sortie de refactoring

- [ ] `mypy --strict` passe sur `src/`
- [ ] Couverture ≥ 80% `domain/` et ≥ 70% `application/`
- [ ] Aucun `except Exception` non documenté
- [ ] Aucun montant en `float` détectable par grep (`grep -r "float(" src/domain`)
- [ ] Tous les codes d'erreur documentés dans `error_catalog.md`
- [ ] Logs JSON validés sur un sample (parser dans Datadog OK)
- [ ] CI verte + smoke test Streamlit OK
- [ ] Dependabot / Renovate activé
- [ ] Runbook incident testé en blameless post-mortem fictif
- [ ] Documentation `architecture.md` à jour (avec diagramme C4 niveau 2)

---

## Annexe — Ordre d'exécution recommandé pour la première semaine

| Jour | Action | Outil |
|---|---|---|
| J1 matin | `gemini` Prompt n°1 (audit dette) + n°3 (sécurité) | Gemini CLI |
| J1 aprem | Lecture critique des rapports + priorisation avec PO | Humain |
| J2 | Mise en place CI minimale + pre-commit + ruff/mypy | Claude (génération yaml) |
| J3 | Tests caractérisation sur les 3 calculs les plus critiques | Claude (Prompt B) |
| J4 | `gemini` Prompt n°2 (cartographie) + Prompt F (plan refacto) | Gemini CLI |
| J5 matin | Création de la structure `src/revue_analytique/{domain,application,infrastructure,presentation}` | Claude (Prompt A sur 1 module pilote) |
| J5 aprem | Premier merge en `main` du module pilote refactoré | Humain + revue Claude |

---

*Document à versionner. Révision recommandée après chaque sprint.*
