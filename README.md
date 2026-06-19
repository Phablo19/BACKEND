# API de Produtos

## Subir os bancos

```bash
docker-compose up -d
```

Verificar containers:

```bash
docker ps
```

## Executar testes

```bash
pytest -v
```

## Cobertura

```bash
pytest --cov=main --cov-report=term-missing
```

## Comando final solicitado

```bash
docker-compose up -d db_test && pytest --cov=main -v
```

## Saída esperada

```text
======================== test session starts ========================

collected 10 items

tests/test_produtos.py .......... [100%]

======================== 10 passed ========================
```

## Isolamento dos testes

A fixture client cria as tabelas antes de cada teste usando:

Base.metadata.create_all()

e remove todas as tabelas ao final com:

Base.metadata.drop_all()

Além disso, o FastAPI utiliza dependency_overrides para substituir
a conexão padrão pela conexão do banco de testes PostgreSQL.

Dessa forma cada teste inicia com um banco limpo e independente.