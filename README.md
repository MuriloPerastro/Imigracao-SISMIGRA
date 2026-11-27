
<div align="center">

# SISMIGRA | Análise Migratória Brasileira

### Dashboard de Business Intelligence desenvolvido com Power BI

<p>
  <img src="https://img.shields.io/badge/Power%20BI-Analytics-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" />
  <img src="https://img.shields.io/badge/Power%20Query-ETL-217346?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Microsoft-Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" />
  <img src="https://img.shields.io/badge/Data-Analytics-6C63FF?style=for-the-badge" />
</p>

**Transformando dados migratórios em informações visuais e estratégicas.**

</div>

---

## Sobre o projeto

O **SISMIGRA — Análise Migratória Brasileira** é um projeto de Business Intelligence desenvolvido no Power BI, com o objetivo de transformar dados públicos do Sistema de Registro Nacional Migratório em informações organizadas, interativas e visualmente acessíveis.

O projeto utiliza bases históricas de registros migratórios para explorar padrões de distribuição geográfica, nacionalidades, classificações migratórias e variações ao longo do tempo.

O desenvolvimento envolveu a construção de um processo de ETL utilizando Power Query e linguagem M, permitindo automatizar a importação, transformação, padronização e consolidação de arquivos CSV mensais.

A solução também conta com tabelas auxiliares para enriquecimento geográfico e consultas específicas para acompanhamento da qualidade e continuidade dos dados.

## Dashboard

### Visão geral

![Dashboard Geral](documentacao/imagens/dashboard-geral.png)

### Análise geográfica

![Análise Geográfica](documentacao/imagens/analise-geografica.png)

### Análise temporal

![Análise Temporal](documentacao/imagens/analise-temporal.png)

### Indicadores

![Indicadores](documentacao/imagens/indicadores.png)

---

## Objetivos

- Transformar bases de dados migratórios em informações analíticas.
- Automatizar a importação e o processamento de arquivos mensais.
- Identificar padrões geográficos e temporais da migração.
- Desenvolver indicadores para facilitar a interpretação dos registros.
- Melhorar a organização, padronização e consistência dos dados.
- Criar visualizações interativas para exploração das informações.

## Análises disponíveis

O dashboard contempla diferentes perspectivas de análise:

| Dimensão | Análises |
|---|---|
| Geográfica | Distribuição por estados, regiões, países e continentes |
| Temporal | Evolução dos registros e comparação entre períodos |
| Nacionalidade | Países de origem e distribuição dos registros |
| Classificação | Análise das classificações migratórias |
| Indicadores | Estoque atual, variações históricas e métricas de evasão |

---

## Tecnologias e ferramentas

| Ferramenta | Aplicação |
|---|---|
| Power BI | Desenvolvimento e visualização do dashboard |
| Power Query | Extração, transformação e carregamento dos dados |
| Linguagem M | Automação e construção das consultas |
| Microsoft Excel | Organização de informações geográficas |
| CSV | Armazenamento das bases mensais |

---

## Pipeline de ETL

O processamento foi estruturado em consultas independentes no Power Query, organizadas de acordo com suas responsabilidades.

### 1. Extração

A consulta `Estoque_Historico` utiliza `Folder.Files()` para localizar os arquivos CSV disponíveis no diretório configurado.

Os arquivos são identificados a partir de seus nomes, permitindo extrair informações de mês e ano para posterior consolidação.

### 2. Transformação

São realizadas operações de:

- Padronização de textos e nacionalidades.
- Conversão de tipos de dados.
- Limpeza e tratamento de registros.
- Agrupamento de informações.
- Organização dos dados por período, estado e classificação.

### 3. Enriquecimento

A função `fEnriquecer` integra os registros com tabelas auxiliares de países e unidades federativas.

Esse processo permite adicionar informações geográficas e classificações complementares às bases originais.

### 4. Processamento analítico

A partir da estrutura histórica, são construídas consultas específicas:

- `Saldo_Mensal`: cálculo das variações entre períodos consecutivos.
- `Estoque_Atual`: consolidação do estoque mais recente e comparação com períodos anteriores.

### 5. Monitoramento

Consultas auxiliares permitem acompanhar a consistência das informações:

- `Paises_Sem_Mapeamento`: identificação de nacionalidades sem correspondência na tabela auxiliar.
- `Meses_Carregados`: verificação dos períodos disponíveis na base histórica.

---

## Estrutura do projeto

```text
Imigracao SISMIGRA/
│
├── documentacao/
│   └── imagens/
│       ├── analise-geografica.png
│       ├── analise-temporal.png
│       ├── dashboard-geral.png
│       └── indicadores.png
│
├── Imigracao/
│   ├── CSV/
│   │   └── Arquivos mensais de 2022 a 2026
│   │
│   └── Mapas_Imigracao.xlsx
│
├── relatorios/
│   └── README.md
│
├── .gitignore
├── dashboard-sismigra.pbix
├── LICENSE
└── README.md
```

## Como visualizar o projeto

Para explorar o dashboard:

1. Faça o download ou clone deste repositório.
2. Instale o Microsoft Power BI Desktop.
3. Abra o arquivo `dashboard-sismigra.pbix`.
4. Caso necessário, ajuste o caminho das fontes de dados no Power Query.
5. Atualize as consultas para carregar os arquivos disponíveis.

**Importante:** o processo de importação utiliza um diretório configurado localmente. Para executar o projeto em outro computador, pode ser necessário ajustar a consulta `CaminhoPasta`.

---

## Fonte dos dados

**SISMIGRA — Sistema de Registro Nacional Migratório**

Fonte: Polícia Federal, por meio dos dados públicos disponibilizados no portal de dados abertos.

Os arquivos utilizados estão organizados mensalmente na pasta `Imigracao/CSV`.

---

## Desenvolvimento

**Autor:** Murilo Perastro

Projeto desenvolvido no contexto acadêmico da Unidade Curricular de Análise de Dados, com foco na aplicação prática de conceitos de Business Intelligence, ETL, tratamento de dados, automação de consultas e visualização de informações.

O desenvolvimento proporcionou experiência prática na transformação de bases de dados brutas em estruturas analíticas e indicadores visuais.

---

## Licença

Este projeto utiliza a licença MIT para os materiais originais de autoria do desenvolvedor, respeitando os direitos e as condições de distribuição das bases de dados de terceiros.

Consulte o arquivo [LICENSE](LICENSE) para mais informações.

---

<div align="center">

**Desenvolvido por Murilo Perastro**

*Data Analytics | Business Intelligence | Power BI*

</div>
