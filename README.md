# NewRepo


1. Projektbeskrivning -Τι αφορά η εργασία



2. Jupyter Notebook -Ποιο αρχείο πρέπει να ανοίξει ο καθηγητής




3. Pythonpaket - Ποιες βιβλιοθήκες χρειάζονται


4. Databasanslutning- Πώς ρυθμίζεται η σύνδεση με τη βάση


# Försäljningsuppföljning på AdventureWorks (SQL & Python)

Detta repository innehåller min individuella inlämningsuppgift för G och VG i kursen (SQL Server + Python/Jupyter Notebook)[cite: 1, 2, 3, 4].

## Innehåll
- `Sales - Prouct.ipynb` – Huvudnotebook som fungerar som både program och rapport (databasbeskrivning, G-analyserna 1–3, resultatkontroller, indexering samt VG-avsnittet med återanvändbar rapportfunktion och periodjämförelse)[cite: 1, 2, 3, 4, 5, 6].
- `README.md` – Köranvisningar och krav för lokal miljö[cite: 5, 12].

## Förkrav
- SQL Server 2025 med databasen `AdventureWorks2025` återställd från `AdventureWorks2025.bak`[cite: 1, 8].
- ODBC-drivrutin: `ODBC Driver 18 for SQL Server`[cite: 6, 13].
- Python (testat i `.venv` med Python 3.13) och paketen[cite: 6, 13]:
  - `sqlalchemy`
  - `pyodbc`
  - `pandas`
  - `numpy`
  - `matplotlib`

## Lokal anslutning och körning
1. Öppna `Sales - Prouct.ipynb` i VS Code eller Jupyter[cite: 5, 6, 12, 13].
2. Kontrollera anslutningsvariablerna i första kodcellen (`server`, `port`, `auth = "windows"`, `database = "AdventureWorks2025"`, `trust_local_certificate = True`)[cite: 1, 6, 13].
3. Kör notebooken uppifrån och ned (**Restart & Run All**) och spara den med synliga tabeller, kontroller och diagram[cite: 4, 5, 11, 12].

## Säkerhet
- Inga lösenord eller hemligheter lagras i repot eller i sparade cellutdata[cite: 5, 12].

