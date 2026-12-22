# bigfiles

CLI en Python 3.10+ (rich, click) para encontrar archivos grandes. Opciones y ejemplos en `README.md` o `bigfiles --help`. Versión con interfaz: `../FindBigFiles`.

```bash
pip install -e .
python3 -m bigfiles.cli -d ~/Downloads -m 500
```

- Todo el código está en `bigfiles/cli.py`.
- Exclusiones automáticas: `node_modules`, `.git`, `Caches`.
- Se distribuye por Homebrew (`polidisio/tap/bigfiles`): al publicar versión, actualizar el tap.
