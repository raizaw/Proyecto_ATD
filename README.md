# Proyecto ATD — Property Data Integration

**Authors:** Dilyana Dimchovska · Kristin Slungård Grimsbo · Ksenia Ishutina · Raiza Wunsch Pinto

This project combines Spanish cadastral references from an Excel file with geographic, administrative and rental data, producing an integrated dataset and an interactive map.

## Project Files

- `Proyecto_Integrated.ipynb` — TCP server, data acquisition, integration and map generation.
- `client.py` — local client for uploading Excel files and downloading results.
- `received_files/` — results downloaded by the client.

## Workflow

1. Read, normalize and validate cadastral references.
2. Retrieve and combine data from Catastro, INE, SERPAVI, Idealista, IEEV.CV and OpenStreetMap.
3. Integrate parcel geometry, addresses, construction details, area-level prices and nearby services.
4. Export CSV and Excel datasets and an interactive HTML map.
5. Transfer the results to the client.

The client and server communicate through TCP at `localhost:10000`.

## Requirements

- Python 3.10+
- Internet connection
- Google Drive for desktop, with access to the shared project data folder
- Jupyter, or VS Code with the Python and Jupyter extensions

## Setup

1. Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows:

```powershell
.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```bash
python -m pip install jupyter ipykernel beautifulsoup4 branca folium openpyxl pandas pyproj python-dotenv requests shapely
```

3. Create `.env` in the project root, using your local path to the shared Google Drive folder:

```dotenv
PROJECT_DATA_DIR="/absolute/path/to/shared/project/folder"
```

The notebook uses these subfolders:

- `datos_originales/` — source files, including `SERPAVI.xlsx`, `idealista_venta.html` and `idealista_alquiler.html`.
- `datos_procesados/` — cached and intermediate data.
- `resultados/` — final outputs.

4. Select `.venv` as the notebook kernel.

The current Excel reader expects one column of cadastral references without a header. Ensure that its input path matches the file saved by the TCP receiver.

## Run

1. Open Proyecto_Integrated.ipynb, select .venv as the kernel, and run the imports and configuration cells. Then run the TCP server cell, which waits for a client connection.
2. Open another terminal in the project folder and run:

```bash
python client.py
```

3. Select the Excel file to upload.
4. Continue running the remaining notebook cells in order.
5. Once processing finishes, request the results from the client:

| Command | Result |
|---|---|
| `map` | HTML map |
| `csv` | CSV dataset |
| `xlsx` | Excel dataset |
| `both` | CSV and Excel |
| `all` | All three files |
| `quit` | Close the connection |

Downloaded files are saved in `received_files/`.

## Outputs

| File | Description |
|---|---|
| `parcelas_integradas.csv` | Integrated dataset |
| `parcelas_integradas.xlsx` | Integrated dataset in Excel format |
| `mapa_parcelas.html` | Interactive parcel and services map |

## Notes

- External services may be unavailable, and some references may return incomplete data.
- Rental and price indicators describe areas, not individual property valuations.
- Communication currently runs locally through `localhost`.
- Keep `.env`, `.venv/` and `received_files/` in `.gitignore`.
