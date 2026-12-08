# bnz-visa-pdf-to-csv

Convert a BNZ Visa statement PDF to CSV with columns `date,merchant,amount`.

- Debits are positive, credits (refunds) are negative.
- Card payments (`PAYMENT - THANK YOU`) are skipped.

## Requirements

- bash
- awk
- `pdftotext` from poppler-utils

## Usage

```sh
./bnz-visa-pdf-to-csv.sh statement.pdf > statement.csv
```

### NixOS

Run it in a temporary shell instead of installing poppler:

```sh
nix-shell -p poppler-utils --run './bnz-visa-pdf-to-csv.sh statement.pdf > statement.csv'
```

Or with flakes:

```sh
nix shell nixpkgs#poppler-utils -c ./bnz-visa-pdf-to-csv.sh statement.pdf > statement.csv
```
