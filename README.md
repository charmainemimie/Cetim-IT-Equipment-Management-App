# CETIM IT Equipment Management App

> **Gestion de Parc Informatique**: a Java EE (Servlet + JSP) web app for tracking an organisation's IT equipment: computers, printers, routers, phones, UPS units and so on. Data is stored in MySQL.

The app was built in July 2022 for **CETIM**, an organisation whose branding is the **GICA** group logo found in `web/LOGO_GICA/`. The user interface is in **French**.

Administrators and IT technicians (*techniciens / informaticiens*) can:

- sign in with role-based landing pages (admin or technician),
- define new **equipment models** (*modèles de matériel*). Each one is a category such as "Imprimante" or "PC_Portable" with its own custom fields,
- browse the equipment registered under each model,
- edit equipment records and model definitions,
- view and edit technician accounts.

> ⚠️ **Status: prototype / work in progress.** The core read paths work. Several features are stubs or have known bugs, and there is no real security layer yet. Read [Known Issues & Limitations](#-known-issues--limitations) and [Security Notes](#-security-notes) before deploying this anywhere.

---

## 📑 Table of Contents

1. [Features](#-features)
2. [Tech Stack](#-tech-stack)
3. [Architecture](#-architecture)
4. [Project Structure](#-project-structure)
5. [Database Design](#-database-design)
6. [Routes & Endpoints](#-routes--endpoints)
7. [User Flows](#-user-flows)
8. [Getting Started](#-getting-started)
9. [Configuration](#-configuration)
10. [File-by-File Reference](#-file-by-file-reference)
11. [Known Issues & Limitations](#-known-issues--limitations)
12. [Security Notes](#-security-notes)
13. [Roadmap / Suggested Improvements](#-roadmap--suggested-improvements)
14. [Glossary (French → English)](#-glossary-french--english)
15. [Credits](#-credits)

---

## ✨ Features

| Area | Feature | Status |
|---|---|---|
| **Authentication** | Login form (`index.jsp`) that checks technicians against the `technicien` table and the admin against credentials in `web.xml` | ✅ Works (no sessions, see Security) |
| | Separate admin home (`homeadmin.jsp`) and technician home (`hometech.jsp`) | ✅ Works |
| **Equipment models** | List all models (code + name) | ✅ Works (servlet version skips the first row, see bugs) |
| | **Create a model with custom fields.** The form adds field rows dynamically and the backend runs `CREATE TABLE` + `ALTER TABLE` for that model | ⚠️ Partially works (see bugs) |
| | Edit a model's code / name | ✅ Works via `modifier1.jsp`; ❌ fails via `modifier_modele.jsp` (POST vs GET) |
| **Equipment** | List equipment types (one per model) with links to each inventory | ✅ Works |
| | List all equipment of one type, with every column rendered dynamically from table metadata | ✅ Works |
| | Edit an equipment record (form generated dynamically from the columns) | ⚠️ Form works; the update query targets a wrong column name |
| | Add a new equipment item | ❌ Stub only (`ajoute_materiel` servlet and page are empty) |
| **Technicians** | List technicians (name, first name, username, password) | ✅ Works |
| | Edit a technician | ❌ Form posts to an unmapped URL |
| | Add / delete a technician | ❌ Target pages/servlets not in the repo |
| **Organisation** | Offices (*Bureaux*), Departments, Suppliers (*Fournisseurs*) | 🗄️ DB tables only, no UI yet |
| **Dashboard** | Sidebar "Charts" section (area / bar / pie / line) | 🚧 Placeholder links only |
| | Top-bar search box | 🚧 Not wired up |

---

## 🛠 Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| Language | **Java** (JDK 8+) | Classes live in the default (unnamed) package |
| Web tier | **Java Servlets 3.1** (`javax.servlet.*`) + **JSP** with scriptlets | Deployment descriptor: `web/WEB-INF/web.xml` (`web-app version="3.1"`) |
| Servlet container | **Apache Tomcat 8.5 / 9.x** (or GlassFish / Payara 4–5) | ❗ Tomcat **10+** uses `jakarta.*` and will **not** run this code unchanged |
| Database | **MySQL** 5.7 / 8.x | Database name: `cetim` |
| DB driver | **MySQL Connector/J 8.x** (`com.mysql.cj.jdbc.Driver`) | Not bundled. You must add the JAR yourself |
| Front end | **Bootstrap 4.6.1** *and* **Bootstrap 5.1.3** (both loaded from jsDelivr CDN), **jQuery 3.6.0** (Google CDN) on the model-creation page, **Popper.js 1.16.1** | |
| Icons | **Font Awesome Free 6.1.1**, bundled locally in `web/fontawesome-free-6.1.1-web/`, plus a Font Awesome Kit script | |
| Styling | `web/custom.css` | Navy theme (`#223a66`, `rgb(0,0,77)`), fixed left sidebar, styled tables |
| IDE (original) | **NetBeans** | Inferred from the NetBeans template headers. The `nbproject/` folder and `build.xml` were not committed |

---

## 🏗 Architecture

The app uses a classic **"Model 1½"** Java web layout. Some pages are pure JSP with JDBC code in scriptlets. Others are servlets that write HTML with `PrintWriter` and then `include` or `forward` to a JSP. There is no service or DAO layer: every servlet and JSP opens its own JDBC connection.

```mermaid
flowchart LR
    B[Browser] -->|HTTP GET/POST| T[Tomcat]

    subgraph WebApp["cetim web app"]
        direction TB
        S["Servlets<br/>(src/java/*.java)"]
        J["JSP pages<br/>(web/*.jsp)"]
        S -- forward / include --> J
    end

    T --> S
    T --> J
    S -- JDBC<br/>DriverManager --> DB[(MySQL<br/>database: cetim)]
    J -- JDBC in scriptlets --> DB
```

### Request lifecycle (example: viewing a model's inventory)

```mermaid
sequenceDiagram
    actor U as User
    participant M as /Materiaux (servlet)
    participant L as /liste_materiel (servlet)
    participant DB as MySQL (cetim)

    U->>M: GET /Materiaux
    M->>DB: SELECT * FROM modele
    DB-->>M: rows (Num_Modele, Code, Nom, Admin_id)
    M-->>U: HTML table of model names (links)<br/>+ include Materiaux.jsp
    U->>L: GET /liste_materiel?modele=Imprimante
    L->>DB: SELECT * FROM Imprimante
    DB-->>L: rows + ResultSetMetaData
    L-->>U: Dynamic table (one column per DB column)<br/>+ "Modifier" link per row
```

### The "dynamic model" idea

The most distinctive design choice is that **each equipment model gets its own MySQL table**:

1. A row is inserted into the `modele` catalogue table (`Code`, `Nom`).
2. A new table named after the model is created with a fixed base schema (`Code_barre`, `Modele`, `Date_acquisition`, `Situation`, `Num_id`, `Matricule`).
3. One `ALTER TABLE … ADD` clause is generated for each custom field the user defined in the form (name, SQL type, length).

Listing and editing pages never hard-code columns. They read `ResultSetMetaData` and render whatever columns the table has. A printer table can have `IPadress` and `MACaddress` while a PC table also has `RAM`, `Processeur`, `Systeme_Exploitation` and so on.

---

## 📁 Project Structure

```
Cetim-IT-Equipment-Management-App/
├── src/
│   ├── conf/
│   │   └── MANIFEST.MF                 # Empty JAR manifest (NetBeans default)
│   └── java/                           # Servlets + DB bootstrap (default package)
│       ├── database.java               # Stand-alone main(): creates DB + base tables
│       ├── home.java                   # /home: login / role routing
│       ├── Materiaux.java              # /Materiaux: list equipment types
│       ├── liste_materiel.java         # /liste_materiel: list items of one type
│       ├── liste_modele.java           # /liste_modele: list models
│       ├── ajoute_modele.java          # /ajoute_modele: create model + its table
│       ├── modifier.java               # /modifier: rename a model
│       ├── modifier_materiel.java      # /modifier_materiel: update an item
│       ├── ajoute_materiel.java        # /ajoute_materiel: STUB (empty page)
│       ├── modifierTechnicien.java     # Update a technician (NOT mapped to a URL)
│       └── ytr.java                    # /ytr: NetBeans "hello" test servlet
│
└── web/                                # Web root (deployed as-is)
    ├── WEB-INF/
    │   └── web.xml                     # Servlet mappings, welcome files, admin creds
    ├── index.html                      # Welcome file: two plain links (dev menu)
    ├── index.jsp                       # 🔐 Login page
    ├── homeadmin.jsp                   # Admin dashboard (technician table)
    ├── hometech.jsp                    # Technician dashboard
    ├── afficheTrchnicians.jsp          # Technician list (styled)
    ├── modifierTechnicien.jsp          # Edit-technician form
    ├── Modele_list.jsp                 # Model list (styled, JSP-only version)
    ├── modele_materiel.jsp             # Fragment included by /liste_modele
    ├── ajoute_modele.jsp               # Create-model form (styled, with sidebar)
    ├── ajoute1_modele.jsp              # Create-model form (older, unstyled)
    ├── modifier_modele.jsp             # Edit-model form (styled) → POST /modifier
    ├── modifier1.jsp                   # Edit-model form (unstyled) → GET /modifier
    ├── Materiaux.jsp                   # Fragment included by /Materiaux
    ├── class_material_list.jsp         # Equipment-type list (styled, JSP-only)
    ├── material_list.jsp               # Items of one type (styled, JSP-only)
    ├── liste_materiel.jsp              # Feedback fragment (alert)
    ├── modifier_materiel.jsp           # Edit-item form (styled)
    ├── modifier1_materiel.jsp          # Edit-item form (unstyled)
    ├── ajoute_materiel.jsp             # Add-item page: layout only, no form yet
    ├── custom.css                      # Theme / layout styles
    ├── LOGO_GICA/                      # Branding images (horizontal + vertical)
    └── fontawesome-free-6.1.1-web/     # Vendored Font Awesome 6.1.1 (css, js, svgs, webfonts…)
```

> **Pattern you'll notice:** many screens exist twice, as an older unstyled version and a newer Bootstrap version with the sidebar layout (`modifier1.jsp` vs `modifier_modele.jsp`, `Materiaux` servlet vs `class_material_list.jsp`, and so on). The styled JSP-only versions are the newer direction of the UI.

---

## 🗄 Database Design

All JDBC code connects to:

```
jdbc:mysql://localhost:3306/cetim      user: root      password: (empty)
```

### Base schema (as written in `src/java/database.java`)

```mermaid
erDiagram
    DEPARTEMENT ||--o{ BUREAU : "has"
    BUREAU ||--o{ EQUIPMENT_TABLE : "located in"
    FOURNISSEUR ||--o{ EQUIPMENT_TABLE : "supplied by"
    TECHNICIEN ||--o{ MODELE : "created by (Admin_id)"
    MODELE ||--|| EQUIPMENT_TABLE : "one table per model"

    DEPARTEMENT {
        varchar Code PK
        varchar Nom
    }
    BUREAU {
        varchar Num_id PK
        varchar Bloc
        varchar Code FK
    }
    FOURNISSEUR {
        varchar Matricule PK
        varchar Nom
    }
    TECHNICIEN {
        int ID PK
        varchar Nom "used by JSPs, not in database.java"
        varchar Prenom "used by JSPs, not in database.java"
        varchar Username UK
        varchar Password
        int Admin_id
    }
    MODELE {
        int Num_Modele PK
        varchar Code
        varchar Nom
        int Admin_id
    }
    EQUIPMENT_TABLE {
        varchar Code_barre PK
        varchar Modele UK
        date Date_acquisition
        varchar Situation
        varchar Num_id FK
        varchar Matricule FK
        any custom_fields "added via ALTER TABLE"
    }
```

| Table | Purpose | Key columns |
|---|---|---|
| `Departement` | Organisational departments | `Code` (PK), `Nom` |
| `Bureau` | Offices / rooms, each belonging to a department | `Num_id` (PK), `Bloc`, `Code` → `Departement` |
| `Fournisseur` | Equipment suppliers | `Matricule` (PK), `Nom` |
| `Technicien` | IT staff accounts | `ID` (PK, auto), `Username` (unique), `Password`, `Admin_id` |
| `Modele` | Catalogue of equipment models/categories | `Num_Modele` (PK, auto), `Code`, `Nom`, `Admin_id` |
| *`<model name>`* | **One table per model**, created at runtime by `/ajoute_modele` | `Code_barre` (PK), `Modele`, `Date_acquisition`, `Situation`, `Num_id` → `Bureau`, `Matricule` → `Fournisseur`, plus custom fields |

### Legacy fixed equipment tables (commented out)

`database.java` also contains a large **commented-out** block that used to create one hard-coded table per device type. It shows the domain the app is meant to cover:

| Table | Extra columns beyond the common ones* |
|---|---|
| `Camera`, `Imprimante` (printer), `Scanner`, `Router`, `Onduleur` (UPS), `Telephone_Portable` (mobile), `Poste_telephone` (desk phone) | — |
| `PC_Bureau` (desktop), `PC_Portable` (laptop), `Serveur` (server) | `Carte_Graphique`, `RAM`, `Disque_Dur`, `SystemeType`, `Processuer`, `Systeme_Exploitation`, `Domaine` |

\* Common: `Code_barre`, `Modele`, `Marque`, `Date_Acquisition`, `Statu`, `Reformé` (decommissioned flag), `IPadress`, `MACaddress`, `Num_id`, `Matricule`.

That approach was replaced by the dynamic "create a model → create a table" feature.

### ✅ Recommended setup script

Running `database.java` as-is will **fail**. It never selects the `cetim` database before creating tables, and the `Technicien`/`Modele` foreign keys point at a non-key column. The JSPs also expect `Nom`/`Prenom` columns on `technicien` that the script never creates. This script reproduces the schema **the code actually expects**:

```sql
CREATE DATABASE IF NOT EXISTS cetim CHARACTER SET utf8mb4;
USE cetim;

CREATE TABLE IF NOT EXISTS Departement (
  Code VARCHAR(10) PRIMARY KEY,
  Nom  VARCHAR(20) NOT NULL
);

CREATE TABLE IF NOT EXISTS Bureau (
  Num_id VARCHAR(10) PRIMARY KEY,
  Bloc   VARCHAR(50) NOT NULL,
  Code   VARCHAR(10) NOT NULL,
  FOREIGN KEY (Code) REFERENCES Departement(Code)
);

CREATE TABLE IF NOT EXISTS Fournisseur (
  Matricule VARCHAR(10) PRIMARY KEY,
  Nom       VARCHAR(150) NOT NULL
);

-- Name is lower-case on purpose: the JSPs query `technicien` (matters on Linux MySQL)
CREATE TABLE IF NOT EXISTS technicien (
  ID       INT AUTO_INCREMENT PRIMARY KEY,
  Nom      VARCHAR(100) NOT NULL,
  Prenom   VARCHAR(100) NOT NULL,
  Username VARCHAR(150) NOT NULL UNIQUE,
  Password VARCHAR(30)  NOT NULL,
  Admin_id INT
);

CREATE TABLE IF NOT EXISTS modele (
  Num_Modele INT AUTO_INCREMENT PRIMARY KEY,
  Code       VARCHAR(10) NOT NULL,
  Nom        VARCHAR(50) NOT NULL,
  Admin_id   INT
);

-- The model-creation servlet creates a FK to a table spelled "Founisseur" (typo).
-- Until that is fixed in ajoute_modele.java, this temporary duplicate table lets it succeed:
CREATE TABLE IF NOT EXISTS Founisseur LIKE Fournisseur;

-- Sample data
INSERT INTO Departement VALUES ('INF', 'Informatique');
INSERT INTO Bureau      VALUES ('B01', 'Bloc A', 'INF');
INSERT INTO Fournisseur VALUES ('F001', 'Fournisseur Demo');
INSERT INTO Founisseur  VALUES ('F001', 'Fournisseur Demo');
INSERT INTO technicien (Nom, Prenom, Username, Password, Admin_id)
VALUES ('Doe', 'John', 'tech1', 'tech1pass', 1);
```

> **Table-name case:** the Java code mixes `technicien`/`Technicien` and `modele`/`Modele`. On Windows (where the app was developed) MySQL table names are case-insensitive. On Linux they are case-sensitive by default. Either create tables in lower case as above, or set `lower_case_table_names=1` in MySQL **before** initialising the data directory.

---

## 🌐 Routes & Endpoints

### Servlets (mapped in `web/WEB-INF/web.xml`)

| URL | Class | Method | Parameters | What it does |
|---|---|---|---|---|
| `/home` | `home` | **POST** | `username`, `password` | Checks `technicien` → forwards to `hometech.jsp`; else matches admin creds from init-params → `homeadmin.jsp`; else back to `index.jsp` with an error |
| `/Materiaux` | `Materiaux` | GET | — | Lists every model name as a link to `/liste_materiel?modele=…`, then includes `Materiaux.jsp` |
| `/liste_materiel` | `liste_materiel` | GET | `modele` (table name) | `SELECT * FROM <modele>` and renders a dynamic table with a "Modifier" link per row → `modifier_materiel.jsp` |
| `/liste_modele` | `liste_modele` | GET | — | Lists models (code, name, edit link → `modifier.jsp`*), then includes `modele_materiel.jsp` |
| `/ajoute_modele` | `ajoute_modele` | GET | `code`, `model_name`, `num_dynamic`, `field_name{i}`, `type{i}`, `number{i}` | Inserts into `modele`, `CREATE TABLE <model_name>`, `ALTER TABLE` to add custom fields, forwards to `/liste_modele` with feedback |
| `/modifier` | `modifier` | GET only | `code0`, `nom_modele0` (old), `code1`, `nom_modele1` (new) | Updates the model's code and name in `modele`, forwards to `/liste_modele` |
| `/modifier_materiel` | `modifier_materiel` | GET | `table_name`, `code_barre`, `count`, `column{n}`, `column_name{n}` | Builds an `UPDATE <table> … WHERE Code_barre=…`, forwards to `/liste_materiel` |
| `/ajoute_materiel` | `ajoute_materiel` | GET | — | **Stub:** returns an empty HTML page |
| `/ytr` | `ytr` | GET/POST | — | NetBeans template test servlet |

\* `liste_modele` links to `modifier.jsp`, which does not exist. The working edit pages are `modifier1.jsp` and `modifier_modele.jsp`.

**Not mapped:** `modifierTechnicien` (class exists, but it has no `web.xml` entry and no `@WebServlet` annotation).

### JSP pages (served directly)

| Page | Role |
|---|---|
| `/index.jsp` | **Login screen.** This is the real entry point |
| `/index.html` | Default welcome file: plain links to `Materiaux` and `liste_modele` (developer shortcut) |
| `/homeadmin.jsp` | Admin home: sidebar + technician table |
| `/hometech.jsp` | Technician home: reduced sidebar + technician table |
| `/afficheTrchnicians.jsp` | Technician list with edit/delete icons |
| `/modifierTechnicien.jsp?id=…` | Edit-technician form (posts to `modifier_Technicien`, which is unmapped) |
| `/Modele_list.jsp` | Styled list of models |
| `/ajoute_modele.jsp` | Styled "add model" form with dynamic field rows |
| `/ajoute1_modele.jsp` | Older unstyled "add model" form |
| `/modifier_modele.jsp?code=…&nom_modele=…` | Styled edit-model form |
| `/modifier1.jsp?code=…&nom_modele=…` | Unstyled edit-model form |
| `/class_material_list.jsp` | Styled list of equipment types |
| `/material_list.jsp?modele=…` | Styled inventory of one type |
| `/modifier_materiel.jsp?code_barre=…&nom_table=…` | Styled edit-item form |
| `/modifier1_materiel.jsp?code_barre=…&nom_table=…` | Unstyled edit-item form |
| `/ajoute_materiel.jsp` | Layout shell for "add item" (no form yet) |

**Referenced but missing from the repo:** `offices.jsp`, `ajouteMaintenance.jsp`, `afficheDirections.jsp`, `affiche_techniciens.jsp`, `deleteTech`, `modifier.jsp`, `modifier_Technicien`.

---

## 🧭 User Flows

### 1. Login & role routing

```mermaid
flowchart TD
    A["/index.jsp<br/>Login form"] -->|POST username, password| B["/home servlet"]
    B --> C{"Found in<br/>technicien table?"}
    C -- yes --> D["hometech.jsp<br/>(technician home)"]
    C -- no --> E{"Matches admin<br/>init-params?"}
    E -- yes --> F["homeadmin.jsp<br/>(admin home)"]
    E -- no --> G["index.jsp + red error:<br/>'Mot de passe ou nom d'utilisateur erroné!'"]
```

Note that technicians are checked **first**, so a technician account named `admincetim` would shadow the admin.

### 2. Creating an equipment model

1. Open **`/ajoute_modele.jsp`** (or the sidebar link *Modèles de Matériaux* → `/liste_modele` → "+ Ajouter un Modele de materiel").
2. Enter a **Code** (2–5 chars, e.g. `F1`) and a **Nom Modele**, e.g. `Imprimante`. Non-alphanumeric characters are stripped as you type, because the name becomes a table name.
3. Click **"+ add field"** once per custom attribute. Each row asks for:
   - **Field name** (alphanumeric only),
   - **Type**: `String` (`varchar`), `Integer` (`int`), `Date` (`date`), `Float` (`float`),
   - **Number**: the length/precision, e.g. `50` → `varchar(50)`.
4. Submit. The servlet:
   ```sql
   INSERT INTO modele (Code, Nom, Admin_id) VALUES (?, ?, 1);
   CREATE TABLE IF NOT EXISTS Imprimante (
       Code_barre VARCHAR(10) PRIMARY KEY, Modele VARCHAR(150) NOT NULL,
       Date_acquisition DATE NOT NULL, Situation VARCHAR(20) NOT NULL,
       Num_id VARCHAR(10) NOT NULL, Matricule VARCHAR(10) NOT NULL,
       UNIQUE(Modele),
       FOREIGN KEY (Num_id) REFERENCES Bureau(Num_id),
       FOREIGN KEY (Matricule) REFERENCES Founisseur(Matricule));
   ALTER TABLE Imprimante ADD IPadress varchar(50), ADD MACaddress varchar(50);
   ```
5. You are forwarded to the model list with a feedback message.

> At least **one** custom field is required. With zero fields the servlet throws `ArrayIndexOutOfBoundsException`.

### 3. Browsing & editing equipment

```mermaid
flowchart LR
    A["Sidebar: Materials<br/>/Materiaux or class_material_list.jsp"] -->|click a type| B["/liste_materiel?modele=X<br/>or material_list.jsp?modele=X"]
    B -->|Modifier ✏️| C["modifier_materiel.jsp<br/>?code_barre=…&nom_table=X"]
    C -->|submit| D["/modifier_materiel"]
    D -->|forward + feedback| B
```

On the edit form, the first three columns (barcode, model, acquisition date) are **read-only**. Every other column shows as an editable text box.

### 4. Technicians

- Admin and technician homes list all technicians, sorted by `Nom`.
- ✏️ opens `modifierTechnicien.jsp?id=…`, pre-filled with name, first name, username and password.
- 🗑️ links to `deleteTech?id=…` after a JS `confirm()`. That servlet is **not** in the repo yet.

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| JDK | 8, 11 or 17 |
| Apache Tomcat | **8.5.x or 9.x** (must be `javax.servlet`, not Tomcat 10+) |
| MySQL Server | 5.7 or 8.x |
| MySQL Connector/J | 8.x (`mysql-connector-j-8.x.x.jar`) |
| *(optional)* NetBeans / IntelliJ IDEA / Eclipse | Any recent version |

### 1. Clone

```bash
git clone https://github.com/charmainemimie/Cetim-IT-Equipment-Management-App.git
cd Cetim-IT-Equipment-Management-App
```

### 2. Create the database

Start MySQL and run the [recommended setup script](#-recommended-setup-script):

```bash
mysql -u root -p < setup.sql      # after saving the script above as setup.sql
```

The code connects as `root` with an **empty password**. Either match that locally, or change the credentials in the source (see [Configuration](#-configuration)).

### 3a. Run with NetBeans (closest to the original setup)

1. **File → New Project → Java Web → Web Application with Existing Sources.**
2. Location: the cloned folder. Web pages folder: `web/`. Source package folder: `src/java/`.
3. Choose **Apache Tomcat 8.5/9** (or GlassFish) as the server and Java EE 7.
4. Right-click **Libraries → Add JAR/Folder** → select `mysql-connector-j-8.x.x.jar`.
5. **Run** the project, then open `http://localhost:8080/<context>/index.jsp`.

### 3b. Build & deploy manually (no IDE)

```bash
# Paths: adjust to your machine
TOMCAT=/opt/tomcat9
MYSQL_JAR=/path/to/mysql-connector-j-8.x.x.jar

# 1. Prepare an exploded WAR directory
rm -rf build && mkdir -p build/cetim
cp -r web/* build/cetim/
mkdir -p build/cetim/WEB-INF/classes build/cetim/WEB-INF/lib
cp "$MYSQL_JAR" build/cetim/WEB-INF/lib/

# 2. Compile servlets against the Servlet API shipped with Tomcat
#    (database.java is a stand-alone tool and is not needed at runtime)
javac -encoding UTF-8 \
      -cp "$TOMCAT/lib/servlet-api.jar:$MYSQL_JAR" \
      -d build/cetim/WEB-INF/classes \
      $(ls src/java/*.java | grep -v database.java)

# 3. Package and deploy
(cd build/cetim && jar cf ../cetim.war .)
cp build/cetim.war "$TOMCAT/webapps/"
"$TOMCAT/bin/startup.sh"
```

Then browse to **`http://localhost:8080/cetim/index.jsp`**.

> `liste_materiel.java` imports `com.mysql.cj.protocol.Resultset`, so Connector/J must be on the **compile** classpath as well as at runtime.

### 4. Log in

| Role | Username | Password | Lands on |
|---|---|---|---|
| Administrator | `admincetim` | `admincetim22` | `homeadmin.jsp` |
| Technician | any row in `technicien` (e.g. `tech1` / `tech1pass` from the sample data) | | `hometech.jsp` |

> The default welcome file is `index.html`, a bare link page. Go to **`/index.jsp`** for the login screen, or swap the order in `web.xml` (see below).

---

## ⚙ Configuration

There is no external config file. Settings are hard-coded in these places:

| Setting | Where | Default |
|---|---|---|
| DB URL / user / password | Every servlet (`DriverManager.getConnection(...)`) and every JSP scriptlet that queries the DB | `jdbc:mysql://localhost:3306/cetim`, `root`, `""` |
| Admin username / password | `web/WEB-INF/web.xml` → `<servlet name="home">` `<init-param>`s | `admincetim` / `admincetim22` |
| Welcome page | `web/WEB-INF/web.xml` → `<welcome-file-list>` | `index.html`, then `homeadmin.jsp` (`index.jsp` is commented out) |
| Session timeout | `web.xml` → `<session-timeout>` | 30 minutes (sessions aren't used for auth yet) |
| Theme colours | `web/custom.css` | Navy `#223a66` / `rgb(0,0,77)`, light-blue table cells |

**To make the login page the default**, edit `web.xml`:

```xml
<welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
</welcome-file-list>
```

**To change DB credentials**, search the project for `getConnection(` and update every occurrence. Better: move them into one helper class or a JNDI `DataSource` (see Roadmap).

---

## 📚 File-by-File Reference

### Java (`src/java/`)

<details>
<summary><b><code>database.java</code></b>: schema bootstrap (stand-alone)</summary>

- Plain `public static void main` program, not a servlet. Run it once from the IDE.
- Connects to `jdbc:mysql://localhost:3306/cetim?serverTimezone=UTC` and runs `CREATE DATABASE IF NOT EXISTS cetim`. The connection URL already names `cetim`, so the database must exist first, which defeats the purpose.
- Creates `Departement`, `Bureau`, `Fournisseur`, `Technicien`, `Modele`.
- A large `/* … */` block holds the old fixed per-device tables (Camera, Imprimante, Scanner, Router, Onduleur, phones, PCs, Serveur). It also holds a migration sequence: add `Marque`, move `MACaddress`, drop `IPadress`, make `Fournisseur.Matricule` auto-increment.
- ⚠️ The FK `Technicien(Admin_id) REFERENCES Technicien(Admin_id)` (and the same on `Modele`) is invalid because `Admin_id` is not a key. MySQL rejects these statements.
</details>

<details>
<summary><b><code>home.java</code></b>: authentication (<code>/home</code>, POST)</summary>

- Reads `username`/`password` from the form and admin credentials from servlet init-params.
- Uses a **PreparedStatement** for the technician lookup (safe from SQL injection).
- Forwards to `/hometech.jsp`, `/homeadmin.jsp` or back to `/index.jsp` with attribute `x` holding a red error message.
- Mapped both via `@WebServlet("/home")` and in `web.xml`. The `web.xml` entry supplies the init-params.
</details>

<details>
<summary><b><code>Materiaux.java</code></b>: equipment types (<code>/Materiaux</code>)</summary>

- `SELECT * FROM modele`, then prints column 3 (`Nom`) of each row as a link to `liste_materiel?modele=<Nom>`.
- Then `include`s `Materiaux.jsp`. That JSP's sidebar layout is entirely commented out, so the result is the bare table.
</details>

<details>
<summary><b><code>liste_materiel.java</code></b>: items of one type (<code>/liste_materiel</code>)</summary>

- `SELECT * FROM <modele>` with the table name taken straight from the query string.
- Uses `ResultSetMetaData` to print every column header and value dynamically, plus a "Modifier" link to `modifier_materiel.jsp?code_barre=…&nom_table=…` and a "+ Ajouter un materiel" link to `/ajoute_materiel`.
</details>

<details>
<summary><b><code>liste_modele.java</code></b>: models (<code>/liste_modele</code>)</summary>

- Lists `Code` and `Nom` from `modele` with a "Modifier" link, then includes `modele_materiel.jsp` (heading + "+ Ajouter un Modele" link + feedback).
- 🐞 Calls `res.next()` in the `if` and again in the `while`, so the **first model is never shown**.
</details>

<details>
<summary><b><code>ajoute_modele.java</code></b>: create model (<code>/ajoute_modele</code>)</summary>

- Reads `code`, `model_name`, `num_dynamic` (field count) and `field_name{i}` / `type{i}` / `number{i}`.
- `INSERT INTO modele (Code, Nom, Admin_id)` with `Admin_id` hard-coded to `1`.
- `CREATE TABLE IF NOT EXISTS <model_name> (…)` with the base columns and FKs to `Bureau` and **`Founisseur`** (typo).
- Builds one `ALTER TABLE <model> ADD f1 type(n), ADD f2 type(n) …` statement.
- 🐞 `executeUpdate` returns `0` for DDL, so the check `res2 > 0` is always false and users always see **"Adding model failed!"**, even when it worked.
- 🐞 Prints an `<html><head>…<body>` block once per field inside the loop (debug output).
</details>

<details>
<summary><b><code>modifier.java</code></b>: edit model (<code>/modifier</code>)</summary>

- Runs `UPDATE modele SET code=? WHERE code=? AND nom=?`, then `UPDATE modele SET nom=? WHERE code=? AND nom=?`.
- 🐞 The second `WHERE` uses the **old** code, which the first update may already have changed. Changing both code and name at once updates only the code.
- Only implements `doGet`, so `modifier_modele.jsp` (which uses `method="POST"`) gets **HTTP 405**.
- Swallows all exceptions silently (`catch (Exception e) {}`).
</details>

<details>
<summary><b><code>modifier_materiel.java</code></b>: edit item (<code>/modifier_materiel</code>)</summary>

- Collects `column{4..count}` / `column_name{4..count}` from the form.
- Builds `UPDATE <table> SET Status='<value>' WHERE Code_barre='<code>'` through string concatenation.
- 🐞 The column is called **`Situation`** in generated tables, not `Status`, so the update fails. Only the first editable field is ever applied. The loop that would set the others is commented out.
</details>

<details>
<summary><b><code>modifierTechnicien.java</code></b>: edit technician (unmapped)</summary>

- `UPDATE technicien SET Nom=?, Prenom=?, Username=?, Password=? WHERE ID=<id>` (ID concatenated).
- Forwards to `afficheTrchnicians.jsp` with `x = "modifier"` or `"n'est pas modifier"`.
- Request values are stored in **static fields**, which is a thread-safety bug under concurrent use.
- Needs a mapping (`/modifier_Technicien`) to be reachable from `modifierTechnicien.jsp`.
</details>

<details>
<summary><b><code>ajoute_materiel.java</code>, <code>ytr.java</code></b>: placeholders</summary>

- `ajoute_materiel`: returns an empty HTML document. The "add equipment" feature still needs to be written.
- `ytr`: NetBeans template servlet ("Servlet ytr at /context"). Safe to delete.
</details>

### Front end (`web/`)

- **Layout:** most styled pages share a copy-pasted fixed **left sidebar** (`#sidebar.vertical-nav`) with the GICA logo and links (Home, Materials, Bureaux, Departements, Techniciens, Modèles de Matériaux, Charts). They also share a fixed **top navbar** with a search box and a `#content.page-content` area. `homeadmin.jsp` shows the full admin menu, while `hometech.jsp` hides Departements / Techniciens / Modèles.
- **`ajoute_modele.jsp` / `ajoute1_modele.jsp`:** jQuery appends a new field row each time a `<button>` is clicked and stores the running count in the hidden `num_dynamic` input. `chText()` strips non-alphanumeric characters from name inputs.
- **Feedback display:** servlets set a `feedback` (or `x`) request attribute. `modele_materiel.jsp` / `liste_materiel.jsp` try to `alert()` it, but they print the literal JavaScript `alert(request.getAttribute('feedback'))`, which throws a JS error in the browser. The value needs to be output with `<%= %>` instead.
- **`custom.css`:** sidebar/content offsets, navy navbar & sidebar, light-blue `td` / blue `th` table cells, red trash icon, green `.success` box, and button styles for `#registre` / `#cancel`.

---

## 🐞 Known Issues & Limitations

| # | Issue | Location | Effect |
|---|---|---|---|
| 1 | `res.next()` called twice | `liste_modele.java` | First model is hidden in the list |
| 2 | DDL `executeUpdate` returns 0 | `ajoute_modele.java` | "Adding model failed!" shown even on success |
| 3 | FK references `Founisseur` (typo) | `ajoute_modele.java` | `CREATE TABLE` fails unless a `Founisseur` table exists |
| 4 | Zero custom fields → `field_name[0]` | `ajoute_modele.java` | `ArrayIndexOutOfBoundsException` |
| 5 | Updates column `Status` instead of `Situation`, and only one field | `modifier_materiel.java` | Equipment edits never save |
| 6 | Form uses POST, servlet has only `doGet` | `modifier_modele.jsp` → `modifier.java` | HTTP 405 |
| 7 | Second `UPDATE` matches on the old code | `modifier.java` | Changing code + name together loses the name change |
| 8 | Links to non-existent `modifier.jsp` | `liste_modele.java` | 404 (use `modifier1.jsp`) |
| 9 | `modifierTechnicien` servlet unmapped; form posts to `modifier_Technicien` | `web.xml`, `modifierTechnicien.jsp` | Technician edits 404 |
| 10 | Missing pages/servlets: `offices.jsp`, `ajouteMaintenance.jsp`, `afficheDirections.jsp`, `affiche_techniciens.jsp`, `deleteTech` | Sidebar & tables | 404 on click |
| 11 | "Add equipment" not implemented | `ajoute_materiel.*` | No way to insert items through the UI |
| 12 | `technicien.Nom` / `Prenom` not created by `database.java`; invalid self-FKs | `database.java` | Bootstrap script fails; JSPs error on missing columns |
| 13 | JS `alert(request.getAttribute(...))` | `liste_materiel.jsp`, `modele_materiel.jsp` | Browser JS error, no message shown |
| 14 | Bootstrap 4 **and** 5 loaded on the same pages | Most JSPs | CSS conflicts / inconsistent styling |
| 15 | Leftover broken inline JS (`Modifier article.php.document…`, `getElementById("tableA")`) | `homeadmin.jsp`, `hometech.jsp`, `afficheTrchnicians.jsp` | Console syntax errors |
| 16 | Unclosed `</table` tags, `<center>` wrapping `<body>`, HTML printed before an included JSP's `<html>` | Several servlets | Invalid HTML (browsers mostly cope) |
| 17 | JDBC resources not closed on exceptions; `Materiaux` closes the connection before the statement | Everywhere | Connection leaks under errors |
| 18 | Mixed-case table names | Java + JSP | Breaks on Linux MySQL unless `lower_case_table_names=1` |

---

## 🔐 Security Notes

This is a learning/prototype project. **Do not expose it to the internet** without addressing:

- **No access control.** Login only forwards to a page. No session flag is set and no filter checks it, so every JSP and servlet URL can be opened directly without logging in.
- **Hard-coded admin credentials** in `web.xml`, committed to a public repository. Rotate them and move them out of source control.
- **Plain-text passwords** are stored in `technicien` and **displayed in the HTML tables** on the home pages. Hash them (BCrypt/Argon2) and never render them.
- **SQL injection.** Table names and values are concatenated into SQL in `liste_materiel`, `material_list.jsp`, `modifier_materiel`, `modifier1_materiel.jsp`, `modifier_materiel.jsp`, `modifierTechnicien` (`ID=` + id) and `modifierTechnicien.jsp`. `ajoute_modele` builds **DDL** (`CREATE`/`ALTER TABLE`) from user input. Client-side regex filtering is trivially bypassed. Whitelist table names against the `modele` table, and use `PreparedStatement` parameters for values.
- **XSS.** Database values and request parameters are written into HTML without escaping (`<%= … %>`, `out.print`). Use JSTL `<c:out>` or an encoder such as OWASP Java Encoder.
- **CSRF.** State-changing actions run over GET (`/modifier`, `/modifier_materiel`, `/ajoute_modele`, `deleteTech`).
- **Database runs as `root`** with an empty password. Create a dedicated least-privilege MySQL user.

---

## 🗺 Roadmap / Suggested Improvements

**Short term: make the existing features work**
- [ ] Fix bugs #1–#9 above (each is a one- or two-line change).
- [ ] Implement `ajoute_materiel` (dynamic insert form driven by `ResultSetMetaData`, similar to the edit page).
- [ ] Add `deleteTech`, an add-technician page (`ajouteMaintenance.jsp`), and CRUD pages for Bureaux, Départements and Fournisseurs.
- [ ] Make `index.jsp` the welcome file.
- [ ] Replace `database.java` with a versioned `schema.sql` (or Flyway migrations).

**Medium term: structure & security**
- [ ] Add an `AuthFilter` plus `HttpSession` attributes (`role = ADMIN | TECH`) and protect every route.
- [ ] Hash passwords. Stop displaying them.
- [ ] Extract one `Db` helper or a JNDI `DataSource` (Tomcat `context.xml`) and use try-with-resources everywhere.
- [ ] Move SQL into DAO classes. Move HTML out of servlets and into JSPs with JSTL/EL (proper MVC).
- [ ] Put classes in a package (e.g. `dz.cetim.parc`) and use `@WebServlet` annotations consistently.
- [ ] Pick **one** Bootstrap version. Extract the sidebar into a `<jsp:include>` fragment instead of copy-pasting it into each page.
- [ ] Add a Maven/Gradle build (`war` packaging) so the project builds outside NetBeans.

**Longer term: features**
- [ ] Reconsider "one table per model". A generic `equipment` table plus an `attribute`/`value` table, or a JSON column, avoids runtime DDL and makes cross-type search and reporting possible.
- [ ] Wire up the search bar and the Charts section (e.g. Chart.js: equipment by type, by office, by status, by acquisition year).
- [ ] Equipment assignment history, maintenance logs, decommissioning (*réforme*) workflow.
- [ ] Barcode scanning / label printing, using `Code_barre`.
- [ ] Export to CSV/PDF.

---

## 🔤 Glossary (French → English)

| French (in code/UI) | English |
|---|---|
| Gestion de parc informatique | IT asset management |
| Matériel / Matériaux | Equipment / hardware |
| Modèle (de matériel) | Equipment model / category |
| Ajouter / Ajoute | Add |
| Modifier | Edit / update |
| Supprimer | Delete |
| Liste | List |
| Technicien / Informaticien | IT technician |
| Bureau | Office / room |
| Bloc | Building block |
| Département / Direction | Department |
| Fournisseur | Supplier |
| Matricule | Registration / ID number (supplier ID here) |
| Code barre | Barcode (asset tag) |
| Date d'acquisition | Purchase / acquisition date |
| Situation / Statut | Status |
| Marque | Brand |
| Réformé | Decommissioned / retired |
| Imprimante | Printer |
| Onduleur | UPS (uninterruptible power supply) |
| Poste téléphonique | Desk phone |
| Téléphone portable | Mobile phone |
| PC de bureau / PC portable | Desktop / laptop |
| Serveur | Server |
| Carte graphique / Disque dur / Processeur | Graphics card / hard drive / CPU |
| Système d'exploitation | Operating system |
| Domaine | (Network) domain |
| Nom / Prénom | Last name / first name |
| Nom d'utilisateur / Mot de passe | Username / password |
| Se connecter | Log in |
| Retour | Back |

---

## 👥 Credits

- **Authors (from file headers):** *Vickie Romad* (models, equipment and creation forms) and a second contributor whose files are signed *"HP"* (login, home pages, technician pages, styled list pages).
- **Repository:** [charmainemimie/Cetim-IT-Equipment-Management-App](https://github.com/charmainemimie/Cetim-IT-Equipment-Management-App)
- **Built:** July 2022 (per JSP `Created on` headers).
- **Third-party:** [Bootstrap](https://getbootstrap.com/) (MIT), [jQuery](https://jquery.com/) (MIT), [Popper.js](https://popper.js.org/) (MIT), [Font Awesome Free 6.1.1](https://fontawesome.com/) (icons CC BY 4.0, fonts SIL OFL 1.1, code MIT; see `web/fontawesome-free-6.1.1-web/LICENSE.txt`).
- Logo images in `web/LOGO_GICA/` belong to their respective owner.

> **License:** the repository has no license file. Until one is added, all rights are reserved by the authors.
