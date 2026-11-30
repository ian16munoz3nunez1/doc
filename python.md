# pyinstaller

- `pyinstaller --onefile --windowed --clean <filename>.py` para crear un ejecutable de python
- `pyinstaller --onefile --windowed --clean --icon <filename.ico> <filename>.py` para agregar un icono a la aplicacion de python
- `pyinstaller --onefile --windowed --clean --add-data "<origin>:<destiny>" <filename>.py` para agregar archivos de recursos al empaquetado. Se usa ":" para Linux y ";" para Windows
