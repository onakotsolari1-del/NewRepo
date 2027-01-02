# Försäljningsuppföljning på AdventureWorks (SQL & Python)

Individuell inlämningsuppgift (G och VG): analys av registrerad försäljning
i AdventureWorks2025 med SQL Server och Jupyter Notebook.

## Innehåll
- `Sales_Product.ipynb` – huvudnotebook (program + rapport): databasbeskrivning,
  analyserna 1–3, resultatkontroller, indexering samt VG-rapportfunktion
  och periodjämförelse
- `README.md` – köranvisningar

## Förkrav
- SQL Server 2025 med databasen `AdventureWorks2025` återställd från backup
- ODBC Driver 18 for SQL Server
- Python 3.13 (eller kompatibel) med:
  - sqlalchemy
  - pyodbc
  - pandas
  - numpy
  - matplotlib
  - jinja2 (för formaterade tabeller i pandas)


## Lokal anslutning och körning
1. Öppna `Sales_Product.ipynb` i VS Code eller Jupyter.
2. I första kodcellen fyll i:
   - `server` (utan port i samma fält)
   - `port` om det behövs (annars `None`)
   - `auth = "windows"` eller `auth = "sql"`
   - vid SQL-inloggning: `username` (lösenord matas in dolt vid körning)
   - `database = "AdventureWorks2025"`
   - `trust_local_certificate = True` endast för lokal server med självsignerat certifikat
3. Kör **Restart & Run All** uppifrån och ned.
4. Spara notebooken med synliga resultattabeller, kontroller och diagram.

## Säkerhet
Inga lösenord eller hemligheter lagras i repot eller i sparade cellutdata.