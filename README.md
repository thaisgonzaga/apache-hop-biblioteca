# 📚 ETL de Empréstimos de Biblioteca — Apache Hop

Projeto prático de um pipeline **ETL (Extract, Transform, Load)** construído no **Apache Hop**, processando dados de empréstimos de livros de uma biblioteca.

Este projeto faz parte dos estudos de **Ciência de Dados** e demonstra, de forma visual e sem código, o ciclo clássico de tratamento de dados: extrair de uma fonte bruta, transformar/limpar as informações e carregar o resultado final.

---

## 🎯 Objetivo

Ler um arquivo CSV com dados "sujos" (nomes despadronizados, campos faltantes), aplicar transformações de limpeza e cálculo, e gerar um novo arquivo organizado e enriquecido.

A analogia que guia o projeto é a do **suco de laranja**:
- **Extrair** → pegar as laranjas (ler o CSV)
- **Transformar** → espremer e coar (limpar nomes e calcular dias)
- **Carregar** → engarrafar (salvar o resultado)

---

## 🗂️ Estrutura do Projeto

```
etl-biblioteca-hop/
├── dados/
│   ├── emprestimos.csv                # Arquivo de entrada (dados brutos)
│   └── emprestimos_processados.csv    # Saída gerada pelo pipeline
├── pipeline/
│   └── emprestimos.hpl                # Pipeline do Apache Hop
└── README.md                          # Este arquivo
```

---

## 🔄 O Pipeline

O fluxo é composto por 4 transformações encadeadas:

```
[CSV file input] → [String operations] → [Calculator] → [Text file output]
     EXTRAIR            TRANSFORMAR         TRANSFORMAR         CARREGAR
```

| Etapa | Transform | O que faz |
|-------|-----------|-----------|
| 1 | **CSV file input** | Lê o arquivo `emprestimos.csv` e detecta as colunas |
| 2 | **String operations** | Padroniza os nomes dos leitores em MAIÚSCULAS |
| 3 | **Calculator** | Calcula os dias de empréstimo (devolução − empréstimo) |
| 4 | **Text file output** | Salva o resultado em `emprestimos_processados.csv` |

---

## 📊 Dados de Exemplo

**Entrada** (`dados/emprestimos.csv`):

| id | livro | leitor | data_emprestimo | data_devolucao |
|----|-------|--------|-----------------|----------------|
| 1 | Dom Casmurro | ana silva | 2025-06-01 | 2025-06-10 |
| 2 | 1984 | BRUNO COSTA | 2025-06-03 | 2025-06-08 |
| 3 | O Cortiço | carla dias | 2025-06-05 | *(em aberto)* |

Repare que os nomes estão despadronizados e há um campo de devolução vazio — dados reais costumam ser assim, e a etapa de transformação resolve isso.

**Saída** (`dados/emprestimos_processados.csv`):

| id | livro | leitor | dias_emprestado |
|----|-------|--------|-----------------|
| 1 | Dom Casmurro | ANA SILVA | 9 |
| 2 | 1984 | BRUNO COSTA | 5 |
| 3 | O Cortiço | CARLA DIAS | *(em aberto)* |

---

## ▶️ Como Executar

1. Instale o [Apache Hop](https://hop.apache.org/download/).
2. Abra o **Hop Gui**.
3. Registre este diretório como projeto: seletor de **Project** → **Add a new project** → aponte a *Home folder* para a pasta `etl-biblioteca-hop`.
4. Abra o pipeline em `pipeline/emprestimos.hpl`.
5. Clique em **Run** (▶).
6. Confira o resultado em `dados/emprestimos_processados.csv`.

> Os caminhos dos arquivos usam a variável `${PROJECT_HOME}`, então o pipeline funciona em qualquer máquina que abra o projeto — sem precisar ajustar caminhos manualmente.

---

## 🛠️ Tecnologias

- **Apache Hop** — orquestração de dados visual (ETL/ELT)
- **CSV** — formato dos dados de entrada e saída

---

## 📖 Conceitos Aplicados

- **ETL (Extract, Transform, Load)** — o ciclo fundamental de processamento de dados
- **Limpeza de dados** — padronização de texto e tratamento de campos faltantes
- **Data pipeline** — encadeamento de etapas de transformação
