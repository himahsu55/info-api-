# 🐱 Script Kittens Info API

A high-performance Flask-based REST API for fetching player profiles, game statistics, and search records for Garena Free Fire across multiple international game servers.

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-Flask-green.svg)](https://flask.palletsprojects.com/)
[![Protobuf](https://img.shields.io/badge/Protobuf-v6.32.0-orange.svg)](https://protobuf.dev/)
[![CORS](https://img.shields.io/badge/CORS-Enabled-brightgreen.svg)](https://flask-cors.readthedocs.io/)

---

## 📌 Features

- **Player Profile Lookup (`/get_player_personal_show`)**: Retrieve complete player overview, avatar/banner data, social info, badge info, guild details, equipped items, pet information, and gallery assets.
- **Match & Career Statistics (`/get_player_stats`)**: Fetch detailed statistics for Battle Royale (BR) and Clash Squad (CS) across Career, Normal, and Ranked modes.
- **Player Search (`/get_search_account_by_keyword`)**: Search active player accounts and UIDs using in-game nicknames and keywords.
- **Multi-Region Support**: Out-of-the-box support for 12 major Garena server regions.
- **Protobuf & AES Decryption**: Robust handling of raw game network protocols and packet serialization/deserialization.

---

## 🌍 Supported Server Regions

| Region Code | Server / Country |
|:-----------:|:-----------------|
| `IND`       | India (Default)  |
| `SG`        | Singapore        |
| `RU`        | Russia           |
| `ID`        | Indonesia        |
| `TW`        | Taiwan           |
| `US`        | United States    |
| `VN`        | Vietnam          |
| `TH`        | Thailand         |
| `ME`        | Middle East      |
| `PK`        | Pakistan         |
| `CIS`       | CIS Region       |
| `BR`        | Brazil           |

---

## 🚀 Getting Started

### Prerequisites

- **Python 3.10+**
- **pip** (Python package installer)
- *(Optional)* **protoc** (Protocol Buffers compiler if recompiling `.proto` schemas)

### 1. Clone the Repository

```bash
git clone https://github.com/himahsu55/info-api-.git
cd info-api-
```

### 2. Create and Activate Virtual Environment

**Windows (PowerShell):**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**Linux / macOS:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configuration

- **`Configuration/AccountConfiguration.json`**: Store account credentials (`uid` and hashed `password`) for each region.
- **`Configuration/APIConfiguration.py`**: Configure release version (e.g., `RELEASEVERSION = "OB54"`) and `DEBUG` mode.
- **`Configuration/AESConfiguration.py`**: Contains AES encryption keys and initialization vectors for secure packet communication.

### 5. Run the Server

```bash
python app.py
```

The server will start on `http://0.0.0.0:5000` (or `http://localhost:5000`).

---

## 📡 API Endpoints & Usage

### 1. Get Player Personal Show (Profile Info)

Retrieves full player overview, badges, equipped cosmetics, guild information, and pet details.

- **Endpoint**: `GET /get_player_personal_show`
- **Query Parameters**:
  - `uid` *(required)*: The target player's in-game UID (Numeric).
  - `server` *(optional)*: Server region code (Default: `IND`).
  - `need_gallery_info` *(optional)*: `true` / `false` (Default: `false`).
  - `call_sign_src` *(optional)*: Integer source code (Default: `7`).

**Example Request:**
```bash
curl -X GET "http://localhost:5000/get_player_personal_show?uid=123456789&server=IND"
```

---

### 2. Get Player Statistics

Retrieves match counts, win rates, kills, KD ratio, and stats for Battle Royale (BR) or Clash Squad (CS).

- **Endpoint**: `GET /get_player_stats`
- **Query Parameters**:
  - `uid` *(required)*: Target player's in-game UID.
  - `server` *(optional)*: Server region code (Default: `IND`).
  - `gamemode` *(optional)*: `br` or `cs` (Default: `br`).
  - `matchmode` *(optional)*: `CAREER`, `NORMAL`, or `RANKED` (Default: `CAREER`).

**Example Request:**
```bash
curl -X GET "http://localhost:5000/get_player_stats?uid=123456789&server=IND&gamemode=br&matchmode=CAREER"
```

---

### 3. Search Player by Keyword

Searches accounts by in-game nickname/keyword.

- **Endpoint**: `GET /get_search_account_by_keyword`
- **Query Parameters**:
  - `keyword` *(required)*: Search term (Minimum 3 characters).
  - `server` *(optional)*: Server region code (Default: `IND`).

**Example Request:**
```bash
curl -X GET "http://localhost:5000/get_search_account_by_keyword?keyword=Kitten&server=IND"
```

---

## 📂 Project Structure

```
├── Api/
│   ├── Account.py              # Garena authentication & major login handlers
│   └── InGame.py               # Player show, stats, and search API wrappers
├── Configuration/
│   ├── AccountConfiguration.json # Region account credentials
│   ├── AESConfiguration.py     # AES cryptographic keys & IVs
│   └── APIConfiguration.py     # API release version & flags
├── Proto/
│   ├── compiled/               # Compiled protobuf python files (_pb2.py)
│   ├── MajorLogin.proto        # Protocol definition for login
│   ├── PlayerCSStats.proto     # Clash Squad stats schema
│   ├── PlayerPersonalShow.proto# Player profile schema
│   ├── PlayerStats.proto       # Player BR stats schema
│   ├── SearchAccountByName.proto # Search schema
│   ├── SetPlayerGalleryShowInfo.proto
│   └── build.sh                # Proto compilation script
├── Utilities/
│   └── until.py                # Helper functions, config loading & crypto utils
├── app.py                      # Main Flask application & routes
├── requirements.txt            # Python dependencies
├── .gitignore                  # Git ignore rules
└── README.md                   # Project documentation
```

---

## 🔒 Security & Best Practices

- **Keep Credentials Secure**: Ensure sensitive account credentials in `Configuration/AccountConfiguration.json` are maintained safely and rotated if needed.
- **Rate Limiting**: When deploying to production, consider using a reverse proxy (Nginx / Cloudflare) and rate limiting to prevent abuse.

---

## ⚖️ Disclaimer

This project is intended strictly for educational and research purposes. All game assets, trademarks, and protocols belong to Garena and their respective owners.
