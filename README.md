# WFAPP DFIR AIEngine

Moteur d'investigation **DFIR (Digital Forensics & Incident Response)** autonome et distribué, propulsé par **DuckDB** et n'importe quel LLM compatible OpenAI (**Ollama**, **vLLM**, **LM Studio**, **LiteLLM**, **OpenAI**, **Gemini**, etc.).

`AIEngine` n'a **aucune dépendance sur `APPEngine`, `api` ou `frontend`**. Il peut tourner seul sur un poste d'analyste ou sur un serveur GPU déporté accédant aux résultats parsés via un partage réseau (NFS / SMB).

---

## Fonctionnalités clés

- **Multi-OS DFIR** : analyse les artefacts parsés Windows (**ORC / KAPE / OGRE**) et Linux (**UAC**).
- **Double format d'entrée** : exploite en priorité `parsed/parsed_for_ia/` (`schema_catalog.json`, `host_summary.json`, `high_signal_timeline.jsonl`, `timeline_buckets.json`, `artifacts/*.jsonl`, `bulk/*.jsonl`) avec repli transparent sur `parsed/parsed_for_human/*.csv` et `parsed/timeline/*.csv`.
- **Pipeline multi-agent en 3 étapes** (`agents.py`) :
  1. **4 agents spécialisés en parallèle** (`LLM_FAST_MODEL`) : *Triage & Context*, *Persistence & Privileges*, *Execution & User Activity*, *Auth & Network*.
  2. **Timeline Pivot Agent** : corrélation temporelle et recherche d'IOCs autour des événements marquants.
  3. **Lead DFIR Incident Commander** (`LLM_MODEL`) : synthèse structurée avec verdict, chronologie corrélée, mapping MITRE ATT&CK et recommandations dans `parsed/ai_report/dfir_ai_report.md` et `dfir_ai_report.json`.
- **4 interfaces d'utilisation** :
  - Serveur HTTP autonome (`server.py`) combinant **Mini Web UI**, **API OpenAI-compatible** et **MCP HTTP / OpenAPI Tools**
  - Serveur **MCP stdio** (`mcp_server.py`) pour Claude Desktop, Cursor, Antigravity, etc.
  - **CLI terminal** directe (`cli.py`) sans serveur Web ni Redis
  - **Worker Celery** distribué (`tasks.py`) pour intégration avec le Redis du serveur WFAPP principal
- **Zéro dépendance lourde** : le serveur HTTP, le client LLM et le pont MCP utilisent uniquement la bibliothèque standard Python (seul `duckdb` est recommandé pour les requêtes SQL analytiques).

---

## Architecture du pipeline

```text
                ┌──────────────────┐
                │  Share NFS / SMB │
                │  work/<case>/    │
                │    <machine>/    │
                └────────┬─────────┘
                         │
                         ▼
                 ┌───────────────┐
                 │  DfirToolbox  │  (DuckDB / JSONL / CSV en lecture seule)
                 └───────┬───────┘
                         │
     ┌───────────────────┼───────────────────┬───────────────────┐
     ▼                   ▼                   ▼                   ▼
┌──────────┐      ┌─────────────┐     ┌─────────────┐     ┌──────────────┐
│  Triage  │      │ Persistence │     │  Execution  │     │ Auth/Network │
└────┬─────┘      └──────┬──────┘     └──────┬──────┘     └───────┬──────┘
     └───────────────────┴─────────┬─────────┴────────────────────┘
                                   ▼
                      ┌─────────────────────────┐
                      │  Timeline Pivot Agent   │
                      └────────────┬────────────┘
                                   ▼
                      ┌─────────────────────────┐
                      │ Lead Incident Commander │
                      └────────────┬────────────┘
                                   ▼
             parsed/ai_report/dfir_ai_report.{md,json}
```

---

## Démarrage rapide

### 1. Avec Docker Compose (recommandé)

```bash
cp .env.example .env
# Renseigner SHARE_PATH, LLM_BASE_URL, LLM_MODEL (et LLM_FAST_MODEL) dans .env

docker compose -f docker-compose.standalone.yml up -d --build ai_server
```

L'interface Web, l'endpoint OpenAI et le serveur MCP/OpenAPI sont alors accessibles sur `http://<IP_SERVEUR>:8090`.

### 2. Directement en Python (sans Docker)

Prérequis : Python 3.10+ (`duckdb` recommandé ; `celery` et `redis` uniquement nécessaires pour le mode worker).

```bash
# Pour le serveur standalone, la CLI et MCP :
pip install duckdb

# Ou pour inclure aussi le worker Celery :
pip install -r requirements.txt

cp .env.example .env
python3 server.py --share /mnt/wfapp_share --port 8090 --mode all
```

---

## Configuration (`.env`)

| Variable | Défaut | Description |
| :--- | :--- | :--- |
| `SHARE_PATH` | `./shared_files` | Chemin hôte monté dans Docker contenant `<share>/work/<case>/<machine>/parsed/...` (utilisé aussi en local). |
| `SHARED_FOLDER_PATH` | *(auto)* | Surcharge explicite du chemin du partage (prioritaire sur `SHARE_PATH` en exécution Python locale). |
| `LLM_BASE_URL` | `http://host.docker.internal:11434/v1` | URL de base d'une API compatible OpenAI (Ollama, vLLM, LM Studio, LiteLLM, OpenAI, etc.). |
| `LLM_API_KEY` | `ollama` | Clé API transmise en `Bearer` au fournisseur LLM. |
| `LLM_MODEL` | *(requis)* | Modèle principal utilisé pour le chat interactif et la synthèse finale du rapport. |
| `LLM_FAST_MODEL` | `LLM_MODEL` | Modèle léger/rapide utilisé par les agents spécialistes (Étape 1 & 2) et les méta-tâches Open WebUI. |
| `LLM_TIMEOUT` | `300` (Docker) / `120` (code) | Timeout HTTP (en secondes) par requête vers le LLM. |
| `AI_SERVER_HOST` | `0.0.0.0` | Adresse d'écoute de `server.py`. |
| `AI_SERVER_PORT` | `8090` | Port HTTP exposé par `server.py` / `ai_server`. |
| `AI_SERVER_MODE` | `all` | Interfaces activées : `all` ou sous-ensemble séparé par des virgules parmi `webui,openai,mcp`. |
| `AI_SERVER_API_KEY` | *(vide)* | Jeton Bearer optionnel pour protéger les endpoints HTTP (laisser vide sur réseau de confiance). |
| `AI_DEFAULT_MACHINE` | *(vide)* | Cible `<case>/<machine>` par défaut si le client MCP/OpenAI n'en précise pas. |
| `CELERY_BROKER_URL` | `redis://redis:6379/0` | URL Redis du broker Celery (uniquement pour `--profile worker`). |
| `CELERY_RESULT_BACKEND` | `redis://redis:6379/0` | URL Redis du backend de résultats Celery (uniquement pour `--profile worker`). |

---

## Modes d'utilisation

### 1. Serveur HTTP autonome (`server.py`)

Activez tout ou partie des interfaces via `AI_SERVER_MODE` ou `--mode` (`all`, `webui`, `openai`, `mcp`) :

```bash
python3 server.py --share /mnt/wfapp_share --port 8090 --mode webui,openai
```

#### A. Mini Web UI autonome (`webui`)
Ouvrez **`http://<IP_SERVEUR>:8090/`** :
- Découverte automatique des couples `<case>/<machine>` sur le partage
- Chat interactif DFIR avec affichage des outils DuckDB invoqués
- Lancement et suivi du rapport multi-agent + téléchargement de `dfir_ai_report.md`

#### B. Endpoint OpenAI-compatible (`openai`)
Compatible avec **Open WebUI**, **LibreChat**, **AnythingLLM**, etc. :
- **Base URL :** `http://<IP_SERVEUR>:8090/v1`
- **API Key :** `dummy` (ou votre `AI_SERVER_API_KEY` s'il est défini)
- Chaque machine parsée sur le partage est exposée comme un modèle sélectionnable : `dfir/<case>/<machine>`.
- Supporte le streaming SSE (`stream: true`) et redirige automatiquement les méta-prompts Open WebUI (`### Task:...`) vers `LLM_FAST_MODEL` sans déclencher de boucle d'outils.

#### C. Serveur MCP HTTP & OpenAPI Tools (`mcp`)
- **Open WebUI External Tools (OpenAPI 3.1) :** `http://<IP_SERVEUR>:8090/openapi.json`
- **MCP HTTP (JSON-RPC 2.0) :** `POST http://<IP_SERVEUR>:8090/mcp`
- **Appels directs d'outils :** `POST http://<IP_SERVEUR>:8090/tools/<tool_name>`

#### Référence des endpoints HTTP

| Méthode | Endpoint | Mode | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | `webui` | Interface Web autonome (`static/index.html`) |
| `GET` | `/api/health` | *(toujours)* | État du serveur, partage, modes actifs et configuration LLM |
| `GET` | `/api/cases` | `webui` | Liste des machines parsées découvertes |
| `POST` | `/api/chat` | `webui` | Tour de chat interactif (`target`, `message`, `history`) |
| `POST` | `/api/analyze` | `webui` | Lance une analyse multi-agent asynchrone (`target`, `analystPrompt`) |
| `GET` | `/api/report` | `webui` | Récupère l'état/contenu d'un rapport (`?jobId=...` ou `?target=...`) |
| `GET` | `/v1/models` | `openai` | Liste les machines au format modèles OpenAI (`dfir/<case>/<machine>`) |
| `POST` | `/v1/chat/completions` | `openai` | Chat Completions (streaming SSE ou réponse standard) |
| `POST` | `/mcp` | `mcp` | Point d'entrée JSON-RPC 2.0 MCP (`initialize`, `ping`, `tools/list`, `tools/call`) |
| `GET` | `/openapi.json` | `mcp` | Spécification OpenAPI 3.1 des outils DFIR |
| `POST` | `/tools/<tool_name>` | `mcp` | Exécution directe d'un outil DFIR |

---

### 2. Serveur MCP stdio (`mcp_server.py`)

Pour connecter directement un client MCP local (Claude Desktop, Cursor, Antigravity, etc.) :

```bash
python3 mcp_server.py --share /mnt/wfapp_share
```

Exemple de configuration client MCP :

```json
{
  "mcpServers": {
    "wfapp-dfir": {
      "command": "python3",
      "args": ["/chemin/vers/APP_AIEngine/mcp_server.py", "--share", "/mnt/wfapp_share"]
    }
  }
}
```

---

### 3. CLI terminal (`cli.py`)

Permet d'enchaîner diagnostics, explorations et investigations sans serveur HTTP ni Redis :

```bash
# Vérifier DuckDB et la connectivité au LLM
python3 cli.py check

# Lister les machines parsées sur le partage (--json pour sortie structurée)
python3 cli.py --share /mnt/wfapp_share list

# Lancer une investigation multi-agent complète (génère dfir_ai_report.md/.json)
python3 cli.py --share /mnt/wfapp_share analyze <case>/<machine> --prompt "Focus persistance & SSH"

# Poser une question ponctuelle
python3 cli.py --share /mnt/wfapp_share ask <case>/<machine> "Quels comptes ont des échecs SSH ?"

# Démarrer une session de chat interactive
python3 cli.py --share /mnt/wfapp_share chat <case>/<machine>
```

Avec Docker Compose (`--profile cli`) :

```bash
docker compose -f docker-compose.standalone.yml --profile cli run --rm ai_cli list
```

---

### 4. Worker Celery distribué (`tasks.py`)

Pour raccorder un serveur GPU distant à la file `ai` du serveur Redis principal de WFAPP :

```bash
# Configurer CELERY_BROKER_URL et CELERY_RESULT_BACKEND dans .env
docker compose -f docker-compose.standalone.yml --profile worker up -d --build ai_worker
```

Tâches exposées sur la queue `ai` :
- `ai.analyze_machine` (`caseName`, `machineFolder`, `analystPrompt`)
- `ai.chat_machine` (`caseName`, `machineFolder`, `message`, `history`)

---

## Outils analytiques exposés aux agents & MCP

| Outil | Description |
| :--- | :--- |
| `list_machines` | *(MCP / OpenAPI)* Liste les dossiers `<case>/<machine>` disponibles sur le partage. |
| `list_artifacts` | Inventorie les artefacts parsés disponibles (`schema_catalog.json` + résumé `timeline_buckets`, ou CSV fallback). |
| `get_system_summary` | Retourne le profil hôte, les comptes notables, l'état réseau et les alertes de `host_summary.json`. |
| `query_csv` | Requête SQL DuckDB en lecture seule (`SELECT`, `WHERE`, `ORDER BY`, `LIMIT`) sur un artefact JSONL ou CSV. |
| `aggregate_artifact` | Agrégation `GROUP BY` + `COUNT(*) DESC` sur n'importe quelle colonne d'un artefact. |
| `query_timeline` | Interroge la `high_signal_timeline.jsonl` (ou timeline CSV fallback) par plage horaire, mot-clé ou source. |
| `search_ioc` | Recherche regex / sous-chaîne insensible à la casse (y compris chemins Windows) sur tous les artefacts. |

---

## Structure du projet

```text
.
├── agent_runner.py                 # Boucle d'exécution tool-calling (spécialistes & chat)
├── agents.py                       # Orchestrateur multi-agent en 3 étapes
├── cli.py                          # CLI autonome + découverte et résolution des partages
├── dfir_tools.py                   # Boîte à outils analytique DuckDB / JSONL / CSV (lecture seule)
├── llm_client.py                   # Client HTTP OpenAI-compatible zéro dépendance (avec retries)
├── mcp_server.py                   # Routeur d'outils & serveur MCP JSON-RPC 2.0 (stdio / HTTP) + OpenAPI
├── server.py                       # Serveur HTTP standalone (Web UI, OpenAI API, MCP/OpenAPI)
├── tasks.py                        # Tâches Celery (ai.analyze_machine, ai.chat_machine)
├── static/
│   └── index.html                  # Interface Web autonome (chat + génération/téléchargement de rapport)
├── tests/
│   └── test_aiengine.py            # Suite de tests unitaires (stdlib unittest)
├── Dockerfile                      # Image Python 3.11-slim
├── docker-compose.standalone.yml   # Déploiement Docker (ai_server, ai_worker, ai_cli)
├── requirements.txt                # Dépendances Python (celery, redis, duckdb)
└── .env.example                    # Modèle de configuration d'environnement
```

---

## Sécurité et garde-fous

- **Requêtes SQL strictement en lecture seule** : `_validate_where` bloque toute instruction d'écriture, point-virgule, commentaire SQL, `UNION`, `ATTACH`, `COPY`, `PRAGMA` ou fonction d'accès fichier DuckDB (`read_csv`, `read_json`, `glob`, etc.) en dehors des chaînes littérales entre guillemets simples.
- **Confinement des chemins** : les endpoints HTTP (`server.py`) et le worker Celery (`tasks.py`) interdisent toute sortie hors du répertoire `SHARE_PATH` configuré ; `_resolve_safe_file` empêche toute traversée de répertoire sur les noms d'artefacts.
- **Authentification optionnelle** : définir `AI_SERVER_API_KEY` active la vérification par jeton `Bearer` (comparaison en temps constant via `hmac.compare_digest`) sur toutes les routes protégées.

---

## Tests

La suite de tests fonctionne avec la bibliothèque standard Python (avec ou sans `duckdb` installé) :

```bash
python3 -m unittest discover -s tests -v
```
