# dbt-cdp-dev
Dbt for CPD

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip wheel setuptools
```

## Install lib

```bash
pip install dbt-bigquery
```

or

```bash
pip install dbt-postgres
```

or

```bash
pip install dbt-spark
```

## Khởi tạo project

```bash
dbt init dbt_cdp_dev
```

## cmd

```bash
dbt debug
dbt parse
dbt compile
dbt run
dbt test
dbt docs generate
dbt docs serve
``