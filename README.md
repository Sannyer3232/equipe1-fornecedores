# 🏢 Automação Inteligente no Processo de Seleção de Fornecedores — LG Electronics

![LG Electronics](https://img.shields.io/badge/LG%20Electronics-Procurement-A50034?style=for-the-badge&logo=lg&logoColor=white)
![Hyperautomation](https://img.shields.io/badge/Hyperautomation-RPA%20%7C%20IDP%20%7C%20MCDA-4A148C?style=for-the-badge)
![BPMN 2.0](https://img.shields.io/badge/BPMN-2.0%20(Draw.io)-D6B656?style=for-the-badge&logo=diagramsdotnet)
![Status](https://img.shields.io/badge/Status-Entregue%20%2F%20Concluído-success?style=for-the-badge)

Repositório oficial de documentação técnica, mapeamento de processos, modelagem BPMN (AS-IS e TO-BE) e **Documento de Definição de Processo (PDD)** desenvolvido pela **Equipe 03** na disciplina de **Técnicas de Hyperautomation** (Turma T02), sob orientação do **Prof. Moisés Levy**.

---

## 📌 1. Informações Gerais do Projeto

| Campo | Detalhamento |
| :--- | :--- |
| **Organização / Empresa:** | **LG Electronics do Brasil** (Divisão Fabril / Suprimentos) |
| **Processo de Negócio:** | **Automação Inteligente no Processo de Seleção de Fornecedores** (*Strategic Sourcing*) |
| **Equipe Responsável:** | **Equipe 03** |
| **Gestor do Processo:** | **Laerte Souza** (Gestor de Suprimentos / Procurement) |
| **Área / Departamento:** | **Suprimentos / Procurement & Global Sourcing** |
| **Disciplina / Curso:** | **Técnicas de Hyperautomation** — Turma T02 |
| **Professor Orientador:** | **Prof. Moisés Levy** |
| **Versão & Ano:** | **Versão 1.0 (Oficial) — 2026** |

---

## 🎯 2. Objetivo do Processo e da Automação

Transformar o processo crítico de seleção de fornecedores da **LG Electronics** por meio de uma esteira integrada de **Hyperautomation**, eliminando a manipulação manual de planilhas Excel despadronizadas e a troca descentralizada de e-mails.

### Principais Metas Atingidas:
* ⚡ **Redução de 95% do Tempo de Ciclo:** Redução do lead time de decisão de 5-10 dias úteis para **menos de 4 horas**.
* 📉 **Eliminação do Trabalho Braçal:** Redução de ~95% no esforço operacional de compradores (de 8h manuais para ~20min de validação estratégica).
* 🎯 **Acurácia e Imparcialidade:** Cálculo automatizado e 100% auditável do Custo Total de Aquisição (**TCO**) e ranqueamento via **Motor de Decisão Multi-Critério (MCDA)**.
* 🛡️ **Conformidade e Rastreabilidade Total:** 100% de conformidade com normas de governança corporativa (**SOX** e **ISO 9001/14001**), com emissão automática de Ordens de Compra (**PO**) no ERP **GERP (SAP LG)**.

---

## 📖 3. Descrição Resumida do Processo

```mermaid
graph LR
    A[Demanda no GERP] --> B[RPA: Coleta RFQ]
    B --> C[IDP: Extração com IA]
    C --> D[API: Compliance & Histórico]
    D --> E[Motor MCDA: Ranking TCO]
    E --> F[Dashboard Human-in-Loop]
    F --> G[Aprovação Laerte Souza]
    G --> H[RPA: Emissão de PO no GERP]
```

* **Cenário Atual (AS-IS):** O Comprador recebe requisições no GERP e dispara e-mails de cotação. Fornecedores respondem em formatos heterogêneos (PDF/Excel). O Comprador transcreve dados manualmente para planilhas locais, busca histórico no GERP, calcula o TCO em fórmulas manuais e envia parecer por e-mail ao **Gestor Laerte Souza**, gerando riscos de erro tributário e loops de retrabalho.
* **Cenário Futuro com Hyperautomation (TO-BE):** Robôs **RPA** monitoram cotações; motores **IDP** com IA Generativa extraem preços, tributos, lead time e capacidade; **APIs** checam certidões (CND/Sintegra) e histórico de OTIF; o **Motor MCDA** aplica o algoritmo de ranking ponderado; o Comprador valida cenários no Dashboard; e o **Gestor Laerte Souza** aprova com 1 clique, disparando a criação automática da PO no GERP.

---

## 🗺️ 4. Modelagem BPMN (Draw.io e Visualização)

Os diagramas foram desenvolvidos no formato nativo do **Draw.io** (`.drawio`), seguindo rigorosamente o padrão **BPMN 2.0**:

| Diagrama | Arquivo Draw.io Nativo | Imagem em Alta Resolução |
| :--- | :--- | :--- |
| **BPMN AS-IS** *(Processo Atual Manual)* | [`docs/BPMN/processo_AS-IS.drawio`](docs/BPMN/processo_AS-IS.drawio) | [`evidencias/BPMN_AS_IS_LG.png`](evidencias/BPMN_AS_IS_LG.png) |
| **BPMN TO-BE** *(Processo com Hyperautomation)* | [`docs/BPMN/processo_TO-BE.drawio`](docs/BPMN/processo_TO-BE.drawio) | [`evidencias/BPMN_TO_BE_LG.png`](evidencias/BPMN_TO_BE_LG.png) |

### 🖼️ Visualização Rápida dos Diagramas:

#### BPMN AS-IS — Processo Manual Vigente
![BPMN AS-IS](evidencias/BPMN_AS_IS_LG.png)

#### BPMN TO-BE — Processo Inteligente com Hyperautomation
![BPMN TO-BE](evidencias/BPMN_TO_BE_LG.png)

> 💡 **Como abrir e editar os arquivos no Draw.io:**
> 1. Acesse o [app.diagrams.net](https://app.diagrams.net/) (ou abra o software Draw.io Desktop).
> 2. Clique em **"Open Existing Diagram"** (Abrir Diagrama Existente).
> 3. Selecione [`docs/BPMN/processo_AS-IS.drawio`](docs/BPMN/processo_AS-IS.drawio) ou [`docs/BPMN/processo_TO-BE.drawio`](docs/BPMN/processo_TO-BE.drawio).

---

## 📄 5. Documento de Definição de Processo (PDD)

A documentação técnica completa atende a **todos os 17 tópicos obrigatórios** definidos no roteiro da atividade:

* 📘 **Documento Oficial em Word (.docx com tabelas e imagens incorporadas):**  
  👉 [**`docs/PDD/PDD_Processo_Selecao_Fornecedores_LG.docx`**](docs/PDD/PDD_Processo_Selecao_Fornecedores_LG.docx)
* 📝 **Documento Completo em Markdown (.md):**  
  👉 [**`docs/PDD/PDD_Processo_Selecao_Fornecedores_LG.md`**](docs/PDD/PDD_Processo_Selecao_Fornecedores_LG.md)

---

## 🚀 6. Principais Oportunidades de Hyperautomation

| Atividade Atual (AS-IS) | Problema Identificado | Solução de Hyperautomation | Benefício Esperado |
| :--- | :--- | :--- | :--- |
| **Coleta de Cotações por E-mail** | Dispersão de arquivos e perda de prazos de cotação. | **Robô RPA** para monitoramento 24/7 de caixas de entrada e portal de RFQ. | Ingestão instantânea de 100% das propostas sem extravios. |
| **Digitação de Dados em Planilhas** | Erros de digitação de preços, tributos e moedas (USD/BRL). | **IDP com IA Generativa** para extração estruturada de tabelas e PDFs. | 0% de erro de digitação e extração concluída em segundos. |
| **Consulta Cadastral e de Histórico** | Consultas fragmentadas e lentas em múltiplos sistemas. | **Integração via APIs** com Sintegra, Receita Federal e GERP (OTIF). | Validação automática e bloqueio de fornecedores irregulares. |
| **Cálculo de TCO e Ranqueamento** | Critérios subjetivos e fórmulas manuais sem auditoria. | **Motor de Decisão Multi-Critério (MCDA)** com pesos ponderados objetivos. | Ranking imparcial, cálculo de TCO exato e simulação de *split*. |
| **Aprovação e Emissão da PO** | Demora em trocas de e-mail e cadastro manual de PO no ERP. | **Dashboard Human-in-the-Loop** com aprovação em 1 clique e RPA para PO. | Redução do ciclo de aprovação para minutos e PO criada no GERP. |

---

## 📐 7. Modelo Matemático de Ranqueamento (MCDA)

O algoritmo ponderado avalia os fornecedores através da equação:

$$
\text{Score Global} = (0.40 \cdot S_{\text{Custo TCO}}) + (0.30 \cdot S_{\text{Prazo/OTIF}}) + (0.20 \cdot S_{\text{Capacidade/Qualidade}}) + (0.10 \cdot S_{\text{Compliance/ESG}})
$$

* **Custo Total (TCO - 40%):** Preço unitário líquido + frete (Incoterms) + impostos não recuperáveis + custo financeiro.
* **Prazo e Confiabilidade (30%):** Lead time de entrega e histórico de pontualidade OTIF no GERP.
* **Capacidade e Qualidade (20%):** Capacidade fabril mensal cobrindo $\ge 120\%$ da demanda e histórico de PPM < 50.
* **Compliance e Governança (10%):** CND ativa, certidões fiscais e certificações ISO 9001/14001.

---

## 📁 8. Estrutura Completa do Repositório

```
projeto-lg-selecao-fornecedores/
│
├── docs/
│   ├── BPMN/
│   │   ├── processo_AS-IS.drawio       # Diagrama BPMN AS-IS nativo do Draw.io
│   │   └── processo_TO-BE.drawio       # Diagrama BPMN TO-BE nativo do Draw.io
│   │
│   └── PDD/
│       ├── PDD_Processo_Selecao_Fornecedores_LG.docx  # PDD Oficial em Word
│       └── PDD_Processo_Selecao_Fornecedores_LG.md    # PDD Oficial em Markdown
│
├── evidencias/
│   ├── BPMN_AS_IS_LG.png               # Imagem BPMN AS-IS (Alta Resolução)
│   ├── BPMN_TO_BE_LG.png               # Imagem BPMN TO-BE (Alta Resolução)
│   └── README.md                       # Detalhamento das Evidências
│
└── README.md                           # Visão Geral do Projeto (Este arquivo)
```

---

## 📬 9. Mensagem de Entrega (Clarom / Classroom)

```text
Equipe: Equipe 03
Processo: Automação Inteligente no Processo de Seleção de Fornecedores
Gestor: Laerte Souza
Área: Suprimentos / Procurement
Repositório GitHub: [Inserir Link do Repositório da Equipe]
```
