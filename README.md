# AS License Check

A small Python script that checks whether articles have a signed license by querying the internal Wiley Admin API. The script reads a list of article IDs, requests each article's details from the API, and writes a CSV with the license status for each article.

# AS License Check

A small Python script that checks whether articles have a signed license by querying the internal Wiley Admin API. The script reads a list of article IDs, requests each article's details from the API, and writes a CSV with the license status for each article.

## What this does

- Reads article IDs from `input/article_list.csv` (one ID per line).
- Calls the Wiley Admin product details API for each article ID.
- Writes the results to `output/results.csv` with two columns: `ArticleID` and `LicenseStatus`.

LicenseStatus values:
- `SIGNED` — license is signed
- `NOT SIGNED` — license is present but not signed
- `ERROR` — there was an error querying the API for this ID

## Files in this repository

- `main.py` — main script that performs the checks.
- `cookies.txt` — file that must contain authentication cookies required to access the API (see format below).
- `input/article_list.csv` — input CSV containing article IDs to check (one ID per line).
- `output/results.csv` — output CSV created by the script with the check results.

## Prerequisites

- Python 3.8+ installed
- `requests` library (install with `pip install requests` if not already present)

You can install dependencies with:

```bash
python -m pip install --user requests
```

## Authentication / cookies.txt format

The script sends the contents of `cookies.txt` as the `Cookie` header. Place the authentication cookies (name=value pairs) in `cookies.txt`, one per line or separated by semicolons. Example content:

```
WPP_AUTH_TOKEN=your_token_here
almSessionId=your_session_id_here
```

Notes:
- Replace `your_token_here` and `your_session_id_here` with the real values from Wiley Admin.
- These values typically expire and must be refreshed periodically.

## Input format

Place article IDs in `input/article_list.csv`, one ID per line. The script will strip whitespace and any trailing commas. Example:

```csv
100288049
100287683
100288157
```

## Run the script

Ensure the `cookies.txt` and `input/article_list.csv` are populated, then run:

```bash
python main.py
```

The script will create an `output` directory (if missing) and write `output/results.csv`.

## Output

The output CSV `output/results.csv` will contain a header and one row per article:

```
ArticleID,LicenseStatus
100288049,SIGNED
100287683,NOT SIGNED
100288157,ERROR
```

## Configuration

You can tune `MAX_WORKERS` in `main.py` to control concurrent requests.

## Notes and caveats

- This script requires access to the internal Wiley Admin API and valid authentication cookies.
- Use responsibly and follow your organization's security policies when handling authentication tokens.
- The script performs simple error handling; failures are marked as `ERROR` in the output. Consider expanding error logging for debugging.

## License

This repository contains utility code. Add an appropriate license file if needed.

## Input format

Place article IDs in `input/article_list.csv`, one ID per line. The script will strip whitespace and any trailing commas. Example:

```csv
100288049
100287683
100288157
```

## Run the script

Ensure the `cookies.txt` and `input/article_list.csv` are populated, then run:

```bash
python main.py
```

The script will create an `output` directory (if missing) and write `output/results.csv`.

## Output

The output CSV `output/results.csv` will contain a header and one row per article:

```
ArticleID,LicenseStatus
100288049,SIGNED
100287683,NOT SIGNED
100288157,ERROR
```

## Configuration

You can tune `MAX_WORKERS` in `main.py` to control concurrent requests.

## Notes and caveats

- This script requires access to the internal Wiley Admin API and valid authentication cookies.
- Use responsibly and follow your organization's security policies when handling authentication tokens.
- The script performs simple error handling; failures are marked as `ERROR` in the output. Consider expanding error logging for debugging.

## License

This repository contains utility code. Add an appropriate license file if needed.
# AS License Check

Projeto em Python para verificar se artigos possuem licença assinada ou não, consultando a API interna do Wiley Admin.

## Objetivo

O script lê uma lista de IDs de artigos, acessa a API do Wiley Admin e verifica se a licença de cada artigo está assinada. O resultado é salvo em um CSV para análise.

## Arquivos do projeto

- **main.py**: Script principal que realiza a verificação de licenças.  
- **cookies.txt**: Arquivo que deve conter os cookies de autenticação necessários para acessar a API. Deve ser preenchido com:
```
WPP\_AUTH\_TOKEN=...
almSessionId=...
```
Substitua `...` pelos valores reais obtidos no Wiley Admin. Estes valores expiram periodicamente e precisam ser atualizados.  

- **input/article_list.csv**: Arquivo CSV que deve conter os IDs dos artigos a serem verificados, um ID por linha.  
Exemplo:

```csv
100288049,
100287683,
100288157
```
- **output/results.csv**: Arquivo gerado pelo script contendo o resultado da verificação. Cada linha terá o ID do artigo e o status da licença (`SIGNED`, `NOT SIGNED` ou `ERROR`).

## Como usar

1. Preencha o arquivo `cookies.txt` com os valores corretos.  
2. Adicione os IDs de artigos no `input/article_list.csv`.  
3. Execute o script:

```bash
python main.py
```
4. Confira o arquivo `output/results.csv` para os resultados.


