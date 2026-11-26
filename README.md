# Bot de automatización de facturas

Proyecto personal. Es un bot en Python que lee facturas en PDF, saca sus datos, comprueba que sean correctos y las guarda en una base de datos. Las que tienen algún problema las separa para revisarlas a mano. También genera un informe en Excel y tiene un pequeño panel web para verlo todo.

## Herramientas

Python, PyMuPDF, Tesseract (OCR), SQLite, openpyxl, pandas, Streamlit y pytest.

## Cómo funciona

El bot coge los PDF de una carpeta de entrada y saca el texto. Si la factura está escaneada, usa OCR. Después busca los campos principales (número, fecha, emisor, NIF, base, IVA y total) y los valida: el dígito de control del NIF/CIF, que los importes cuadren, que la fecha no sea futura y que la factura no esté repetida. Las válidas se guardan en SQLite y se archivan por mes; las que fallan van a una carpeta de revisión con el motivo.

## Requisitos

- Python 3.11 o superior
- Las dependencias de `requirements.txt`
- El modelo de español de Tesseract (`spa.traineddata`) para las facturas escaneadas

## Resultados

Con las 9 facturas de ejemplo (ficticias), 5 salen válidas y 4 van a revisión por errores de importes, NIF o duplicados. Una factura con texto se procesa en menos de 0,01 s y una escaneada en unos 0,8 s.
