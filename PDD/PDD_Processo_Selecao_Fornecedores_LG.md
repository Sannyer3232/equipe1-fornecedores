# Documento de Definição de Processo (PDD)
## Automação Inteligente no Processo de Seleção de Fornecedores

---

### Metadados do Projeto
* **Empresa:** LG Electronics do Brasil (Divisão de Suprimentos Industriais)
* **Disciplina:** Técnicas de Hyperautomation — Turma T02
* **Professor Responsável:** Prof. Moisés Levy
* **Equipe Responsável:** Equipe 03
* **Processo:** Automação Inteligente no Processo de Seleção de Fornecedores
* **Área / Departamento:** Suprimentos / Procurement & Global Sourcing
* **Gestor do Processo:** Laerte Souza (Gestor de Suprimentos)
* **Versão:** 1.0 (Oficial)
* **Data:** 2026

---

## 1. Apresentação da Atividade e Contexto Organizacional

O presente **Documento de Definição de Processo (PDD — Process Definition Document)** consolida o trabalho da **Equipe 03** na disciplina de **Técnicas de Hyperautomation** (Prof. Moisés Levy / Turma T02), focado no desafio real da **LG Electronics do Brasil**, sob a gestão de **Laerte Souza**.

A seleção de fornecedores industriais é um processo de alta criticidade, impactando diretamente o Custo dos Produtos Vendidos (COGS/BOM), a qualidade dos componentes eletrônicos/mecânicos, os prazos de entrega e a mitigação de riscos operacionais nas linhas de montagem fabril.

### Fluxo da Atividade Executado:
$$\text{Processo Real da LG} \longrightarrow \text{Mapeamento} \longrightarrow \text{BPMN AS-IS} \longrightarrow \text{Melhorias e Automação} \longrightarrow \text{BPMN TO-BE} \longrightarrow \text{PDD} \longrightarrow \text{GitHub}$$

---

## 2. Etapa 1 — Mapeamento do Processo Atual (AS-IS)

### Diagnóstico Estruturado dos Elementos do Processo

| Elemento | Descrição Detalhada |
| :--- | :--- |
| **1. Entrada** | Emissão de Requisição de Compras (PR) no ERP GERP pelo Solicitante (Engenharia de Novos Produtos, PCP ou Manutenção), contendo especificações técnicas, desenhos CAD e volume planejado. |
| **2. Atividades** | Consulta de fornecedores no GERP; envio de RFQs por e-mail; recebimento de cotações em formatos heterogêneos; cópia e colagem manual no Excel; consulta manual ao GERP; cálculo manual de TCO; elaboração de parecer; aprovação gestora; criação manual da PO no ERP. |
| **3. Responsáveis** | Solicitante (PCP/Engenharia), Comprador / Analista de Suprimentos, Fornecedores Externos e Gestor de Suprimentos (Laerte Souza). |
| **4. Sistemas** | ERP GERP (SAP LG), Microsoft Outlook / E-mail corporativo, Microsoft Excel (Planilhas locais) e Portais de Compras. |
| **5. Documentos** | Requisições de Compras, Especificações Técnicas (BOM/Desenhos CAD), Propostas Comerciais (PDF/XLSX), Planilha Excel de Matriz Comparativa e Parecer de Homologação. |
| **6. Dados** | Preço unitário, NCM, tributos (ICMS, IPI, PIS, COFINS), Frete (Incoterms CIF/FOB), Lead Time de entrega, Capacidade de produção mensal, Condição de pagamento e Histórico de Qualidade (PPM/OTIF). |
| **7. Decisões** | Fornecedores a cotar; conformidade técnica; ponderação entre Custo x Prazo x Capacidade; aprovação final do Gestor Laerte Souza; necessidade de renegociação ou split de volume. |
| **8. Regras de Negócio** | Quórum mínimo de 3 cotações válidas para compras > R$ 50k; cálculo obrigatório de TCO; capacidade do fornecedor cobrindo no mínimo 120% da demanda mensal; CND ativa e regularidade fiscal. |
| **9. Exceções** | Propostas incompletas ou ilegíveis; quórum insuficiente (<3 cotações); divergência tributária; rejeição do parecer pelo gestor gerando loops de retrabalho manual. |
| **10. Saída Final** | Fornecedor vencedor homologado, parecer comparativo formalizado e Pedido de Compra (PO) registrado e emitido no ERP GERP. |

### Resposta à Pergunta Principal do Desafio da LG
> **Pergunta:** *"Como os dados dispersos dos fornecedores são transformados em uma decisão de seleção confiável, padronizada e rastreável?"*

**Resposta Técnica:**  
No modelo atual (**AS-IS**), a agregação e interpretação de dados depende exclusivamente do esforço manual e cognitivo do comprador, gerando lentidão (ciclo de 5 a 10 dias), riscos de erros de cálculo tributário e baixa rastreabilidade para auditorias (SOX).  
A solução de **Hyperautomation** transforma esse cenário: robôs **RPA** e motores de **Intelligent Document Processing (IDP)** com IA Generativa ingerem e estruturam automaticamente as cotações heterogêneas; serviços de **API** consultam em tempo real a regularidade fiscal (Sintegra/CND) e o histórico de OTIF no GERP; um **Motor de Decisão Multi-Critério (MCDA)** aplica algoritmo de scoring ponderado para ranquear objetivamente as propostas; e um **Dashboard Human-in-the-Loop** permite ao Comprador validar cenários e ao **Gestor Laerte Souza** aprovar a seleção em 1 clique, disparando a emissão imediata da PO no GERP.

---

## 3. Etapa 2 — Modelagem BPMN do Processo Atual (AS-IS)

### Diagrama Visual BPMN AS-IS
![BPMN AS-IS LG](../../evidencias/BPMN_AS_IS_LG.png)

> **Arquivo Draw.io Nativo:** [`docs/BPMN/processo_AS-IS.drawio`](../BPMN/processo_AS-IS.drawio)  
> *Para abrir no Draw.io: Acesse https://app.diagrams.net, selecione "Open Existing Diagram" e aponte para `docs/BPMN/processo_AS-IS.drawio`.*

### Detalhamento das Etapas do Fluxo AS-IS:
1. **Início e Requisição:** O Solicitante (Engenharia/PCP) cadastra a Requisição de Compras no GERP.
2. **Envio de RFQs:** O Comprador consulta fornecedores cadastrados no GERP e envia e-mails manuais de solicitação de cotação.
3. **Recepção Heterogênea:** Fornecedores enviam propostas comerciais anexadas em múltiplos formatos (PDF, Excel, texto no corpo do e-mail).
4. **Digitação e Consolidação:** O Comprador baixa os arquivos e digita manualmente preços, NCM, alíquotas e lead times em planilha Excel local.
5. **Cálculo de TCO e Análise:** O Comprador busca histórico de qualidade no GERP e calcula manualmente o TCO em fórmulas da planilha.
6. **Emissão de Parecer:** O Comprador monta ranking subjetivo e envia recomendação por e-mail ao Gestor Laerte Souza.
7. **Avaliação Gestora:** O Gestor Laerte Souza revisa os dados. Em caso de dúvidas ou erros, devolve a planilha gerando loops de retrabalho manual.
8. **Homologação e PO:** Aprovada a indicação, o Comprador digita a cotação no GERP e emite manualmente o Pedido de Compra (PO).

---

## 4. Etapa 4 — Análise de Oportunidades de Melhoria e Hyperautomation

| Atividade Atual (AS-IS) | Problema / Gargalo Identificado | Melhoria / Automação Proposta | Benefício Esperado |
| :--- | :--- | :--- | :--- |
| **Coleta e Download de Cotações por E-mail** | Processo moroso, dispersão de anexos e risco de extravio de propostas no prazo. | Robô RPA monitora caixa de e-mails dedicada e portal de cotações, realizando download e catalogação instantânea. | Redução de 100% no esforço de coleta; eliminação de extravios de propostas; triagem em tempo real. |
| **Digitação Manual de Dados no Excel** | Erros de transcrição de preços, erros na conversão de moedas (USD/BRL) e lentidão. | Intelligent Document Processing (IDP) com OCR e IA Generativa para extração estruturada automática dos campos da proposta. | Extração precisa em segundos; 0% de erro de digitação; padronização de dados independente do formato do fornecedor. |
| **Verificação de Compliance e Histórico** | Consultas manuais fragmentadas no GERP e portais de certidões (CND/Sintegra). | Integração via APIs para consulta automatizada de compliance fiscal e leitura via RPA do histórico de qualidade (PPM/OTIF) no GERP. | Validação instantânea de compliance; mitigação total de riscos de fornecedores inidôneos ou bloqueados. |
| **Cálculo de TCO e Ranqueamento** | Critérios subjetivos aplicados por cada comprador, risco de erro em fórmulas e falta de rastreabilidade. | Motor de Decisão Multi-Critério (MCDA) aplicando algoritmo matemático ponderado padronizado (Custo 40%, Prazo 30%, Capacidade 20%, Compliance 10%). | Ranking totalmente objetivo e auditável; cálculo preciso de TCO (Landed Cost); simulações de cenários em segundos. |
| **Aprovação e Emissão da PO** | Troca manual de e-mails com gestor, demora de aprovação e digitação manual da PO no ERP GERP. | Dashboard Human-in-the-Loop para aprovação do Gestor Laerte Souza com 1 clique, seguido de emissão automática da PO no GERP via RPA. | Redução do ciclo de aprovação de dias para minutos; criação imediata da PO no GERP; trilha de auditoria digital completa. |

---

## 5. Etapa 2 — Modelagem BPMN do Processo Proposto (TO-BE)

### Diagrama Visual BPMN TO-BE
![BPMN TO-BE LG](../../evidencias/BPMN_TO_BE_LG.png)

> **Arquivo Draw.io Nativo:** [`docs/BPMN/processo_TO-BE.drawio`](../BPMN/processo_TO-BE.drawio)  
> *Para abrir no Draw.io: Acesse https://app.diagrams.net, selecione "Open Existing Diagram" e aponte para `docs/BPMN/processo_TO-BE.drawio`.*

### Detalhamento das Etapas do Fluxo TO-BE:
1. **Disparo Integrado:** O GERP registra a demanda de compras e dispara o evento de RFQ de forma integrada ao portal de fornecedores.
2. **Monitoramento RPA:** O robô RPA monitora caixas de e-mail e portal de compras, capturando propostas e anexos instantaneamente.
3. **Extração IDP/IA:** O módulo IDP com IA Generativa extrai campos comerciais, tributários e prazos de documentos PDF/Excel com alta acurácia.
4. **Validação de Compliance:** Serviços de API validam certidões fiscais (CND/Sintegra) e o histórico de pontualidade/qualidade (OTIF/PPM) no GERP.
5. **Scoring Multi-Critério:** O Motor de Decisão executa o algoritmo MCDA ponderado, calculando o TCO e gerando o ranking comparativo com alertas de risco.
6. **Validação Estratégica:** O Analista de Suprimentos analisa o scorecard no Dashboard Human-in-the-Loop, valida cenários e submete o parecer consolidado.
7. **Aprovação Executiva (Laerte Souza):** O Gestor Laerte Souza recebe notificação com o resumo executivo no dashboard e formaliza a aprovação em 1 clique.
8. **Criação Automática da PO e Logs:** O robô RPA cria o Pedido de Compra (PO) no GERP, notifica os fornecedores e arquiva logs de auditoria.

---

## 6. Etapa 3 — PDD (Process Definition Document) Completo

### 6.1. Identificação do Processo
* **Nome do Processo:** Automação Inteligente no Processo de Seleção de Fornecedores (Strategic Sourcing & Supplier Selection).
* **Área / Departamento:** Suprimentos / Procurement & Global Sourcing — LG Electronics do Brasil.
* **Gestor do Processo:** Laerte Souza (Gestor de Suprimentos / Procurement Manager).
* **Equipe Responsável:** Equipe 03 (Técnicas de Hyperautomation — Turma T02 / Prof. Moisés Levy).

### 6.2. Objetivo do Processo
Garantir que a LG Electronics selecione os fornecedores mais qualificados e competitivos para o suprimento de componentes industriais, matérias-primas e serviços, equilibrando custo total (TCO), prazos de entrega, capacidade produtiva e conformidade fiscal. O processo visa mitigar riscos de interrupção nas linhas de montagem da fábrica, assegurar a conformidade com normas de governança (SOX) e maximizar a rentabilidade operacional.

### 6.3. Descrição do Processo
O processo compreende a recepção de demandas fabris de compra, envio de solicitações de cotação (RFQ) ao mercado, coleta e consolidação de propostas comerciais de múltiplos fornecedores, validação cadastral e de compliance, análise comparativa de custos (TCO), lead times e capacidade técnica, submissão de parecer ao Gestor Laerte Souza e emissão da Ordem de Compra (PO) no ERP corporativo.

### 6.4. Gatilho (Trigger)
* **Gatilho Primário:** Criação de Requisição de Compra (PR) no ERP GERP pelo PCP, Engenharia de Novos Produtos ou Manutenção.
* **Gatilho Secundário:** Renovação periódica de acordos contratuais de fornecimento ou revisão de custos de materiais (Cost Reduction Projects).

### 6.5. Entradas (Inputs)
* **Requisição do GERP:** Requisição de Compras (PR) com part number, descrição técnica e volume demandado.
* **Especificações Técnicas:** Desenhos técnicos, especificações de engenharia e normas de qualidade LG.
* **Cotações Externas:** Propostas comerciais recebidas de fornecedores em PDF, XLSX ou corpo de e-mail.
* **Dados Históricos do GERP:** Histórico de fornecimento, taxas de defeito (PPM) e índice de entregas pontuais (OTIF).
* **Certidões de Compliance:** Certidões negativas de débito (CND), Sintegra e relatórios de auditoria da qualidade.

### 6.6. Sistemas Utilizados
* **GERP (SAP LG):** Sistema ERP corporativo da LG para gestão de materiais, compras e finanças.
* **Microsoft Outlook / E-mail:** Ferramenta de comunicação para envio de RFQs e recepção de propostas de fornecedores.
* **Microsoft Excel:** Ferramenta utilizada no AS-IS para consolidação de tabelas e cálculo manual de TCO.
* **Portal de Fornecedores LG:** Plataforma web para interação com parceiros comerciais e submissão de lances.
* **Plataforma de Hyperautomation:** Módulos de RPA, IDP com IA Generativa, API Gateway e Dashboard Human-in-the-Loop.

### 6.7. Atividades do Processo (Detalhamento Passo a Passo)
1. **Disparo de Demanda:** O solicitante registra a necessidade de materiais e o sistema dispara a RFQ.
2. **Monitoramento de Propostas:** Robô RPA monitora caixas de e-mail e portal de compras, capturando propostas e anexos recebidos.
3. **Extração Inteligente (IDP):** Módulo IDP extrai dados técnicos e comerciais de documentos PDF/Excel com IA Generativa.
4. **Validação de Compliance:** Sistema consulta CND, Sintegra e histórico de OTIF/PPM no GERP via API/RPA.
5. **Cálculo e Ranqueamento:** Algoritmo MCDA calcula o TCO e ranqueia fornecedores com pesos ponderados.
6. **Validação Estratégica (Comprador):** Comprador analisa o scoreboard no dashboard, valida premissas e submete parecer.
7. **Aprovação Executiva (Gestor):** Gestor Laerte Souza avalia o resumo executivo no dashboard e aprova em 1 clique.
8. **Fechamento e PO:** Robô RPA cria o Pedido de Compra (PO) no GERP, dispara feedback e grava logs de auditoria.

### 6.8. Responsáveis e Papéis (Matriz RACI)

| Atividade do Processo | Solicitante | Comprador | Gestor (Laerte) | Robô / Hyperautomation |
| :--- | :---: | :---: | :---: | :---: |
| **1. Criar Requisição & Especificações** | **R / A** | I | I | C |
| **2. Coletar Propostas & Extrair Dados (IDP)** | I | I | I | **R / A** |
| **3. Validar Compliance Fiscal & Histórico GERP** | I | I | I | **R / A** |
| **4. Calcular TCO & Gerar Ranking MCDA** | I | C | I | **R / A** |
| **5. Validar Scoreboard e Simulações de Cenário** | I | **R** | I | C |
| **6. Aprovar Seleção e Homologação Final** | I | C | **R / A** | I |

*Legenda: R = Responsável (Responsible), A = Aprovador (Accountable), C = Consultado (Consulted), I = Informado (Informed).*

### 6.9. Regras de Negócio e Políticas Corporativas
* **RN01 — Quórum Mínimo:** Concorrências para aquisições acima de R$ 50.000,00 exigem obrigatoriamente um mínimo de 3 propostas válidas de fornecedores distintos.
* **RN02 — Fórmula de TCO:** O custo avaliado deve ser o Custo Total de Aquisição ($TCO = Preço\ Líquido + Frete + Impostos\ Não\ Recuperáveis + Custos\ de\ Armazenamento/Qualidade$).
* **RN03 — Compliance Obrigatório:** Fornecedores com certidões fiscais vencidas (CND) ou restrições graves de compliance são desclassificados automaticamente.
* **RN04 — Critérios de Qualidade:** Apenas fornecedores com histórico de qualidade PPM < 50 e OTIF (On-Time In-Full) > 95% podem receber pontuação máxima no critério técnico.
* **RN05 — Capacidade Mínima:** A capacidade produtiva mensal declarada deve atender a no mínimo 120% da demanda média projetada da fábrica da LG.
* **RN06 — Alçada de Aprovação:** Compras de até R$ 100.000,00 requerem aprovação do Gestor Laerte Souza; valores acima demandam aprovação adicional da Diretoria de Suprimentos.

### 6.10. Decisões e Modelo Matemático de Avaliação
O ranqueamento é definido pelo algoritmo de **Scoring Multi-Critério (MCDA Ponderado)**:
1. **Critério de Custo (TCO):** Peso 40% — Score inversamente proporcional ao TCO ofertado em relação ao menor preço de mercado.
2. **Critério de Prazo e Logística:** Peso 30% — Ponderação entre menor Lead Time em dias corridos e histórico de pontualidade OTIF.
3. **Critério de Capacidade e Qualidade:** Peso 20% — Avaliação da capacidade instalada mensal e histórico de taxa de defeito PPM.
4. **Critério de Compliance e Governança:** Peso 10% — Certificações ISO 9001/14001, saúde financeira e práticas sustentáveis (ESG).

$$	ext{Score Global} = (0.40 \cdot S_{	ext{Custo}}) + (0.30 \cdot S_{	ext{Prazo}}) + (0.20 \cdot S_{	ext{Capacidade}}) + (0.10 \cdot S_{	ext{Compliance}})$$

### 6.11. Exceções e Plano de Contingência
* **Exceção E01 (Proposta Ilegível/Incompleta):** O motor IDP sinaliza campos ilegíveis e envia e-mail automático ao fornecedor solicitando reenvio corrigido em até 24 horas.
* **Exceção E02 (Quórum Insuficiente < 3 cotações):** O sistema gera notificação ao Comprador para prorrogação do prazo da RFQ ou autorização de exceção junto ao Gestor Laerte Souza.
* **Exceção E03 (Capacidade Insuficiente para Lote Total):** Caso o fornecedor vencedor não possua capacidade para 100% da demanda, o algoritmo calcula automaticamente uma divisão ótima de fornecimento (Split 70%/30%).
* **Exceção E04 (Indisponibilidade do GERP):** As transações de criação de PO são enfileiradas no orquestrador RPA para reprocessamento automático assim que a conectividade for restabelecida.

### 6.12. Saídas do Processo (Outputs)
* **Matriz Comparativa de Cotações:** Tabela comparativa detalhada com scores ponderados, notas e memorial de cálculo de TCO.
* **Parecer de Seleção Homologado:** Relatório consolidado com a recomendação da melhor proposta, assinado digitalmente pelo Gestor Laerte Souza.
* **Pedido de Compra (PO):** Pedido de Compra cadastrado, aprovado e emitido no GERP (SAP LG).
* **Comunicados aos Fornecedores:** Notificações automáticas enviadas ao fornecedor selecionado e comunicados de agradecimento aos demais participantes.
* **Trilha de Auditoria Digital (Logs):** Registro histórico de todas as interações, cotações e decisões para conformidade com auditoria interna e normas SOX.

### 6.13. Frequência
Operação contínua sob demanda, com abertura de novas concorrências ocorrendo diariamente conforme o plano de produção e solicitações de novos projetos.

### 6.14. Volume Estimado
* **Processos Concorrenciais:** 40 a 60 processos de seleção de fornecedores por mês.
* **Propostas Avaliadas:** 200 a 350 cotações comerciais e documentos técnicos processados mensalmente.
* **Volume Financeiro:** Dezenas de milhões de reais em compras industriais anuais gerenciadas sob esta esteira.

### 6.15. Tempo e Métricas de Desempenho (SLA e Ganhos)
* **Tempo de Ciclo Atual (AS-IS):** 5 a 10 dias úteis (~40 a 80 horas de lead time total; ~8 horas de esforço manual direto por processo).
* **Tempo de Ciclo Proposto (TO-BE):** Menos de 4 horas de lead time total; ~20 minutos de esforço humano direto (revisão e aprovação).
* **Redução de Esforço Manual:** Redução de ~95% no esforço manual de digitação e compilação de dados.
* **Acurácia Operacional:** Redução de erros de digitação e tributários de 12% para 0% através da validação automatizada.

### 6.16. Problemas Atuais (Dores do AS-IS)
* **Dispersão e Despadronização:** Propostas enviadas em diferentes formatos dificultam a leitura e exigem esforço repetitivo de digitação.
* **Risco de Falha Humana:** Erros frequentes em fórmulas de planilhas locais e confusão na conversão cambial (USD para BRL).
* **Baixa Rastreabilidade:** Dificuldade em comprovar a imparcialidade e os critérios exatos utilizados em contratações passadas durante auditorias SOX.
* **Loops de Retrabalho:** Devolução constante de planilhas entre o Comprador e o Gestor Laerte Souza devido a dúvidas ou premissas não documentadas.

### 6.17. Oportunidades de Automação e Arquitetura Tecnológica
1. **Camada de Robótica (RPA):** Robôs em UiPath/Python para captura de e-mails, download de arquivos e criação de PO no GERP.
2. **Camada Cognitiva (IDP com IA):** Módulos de OCR com IA Generativa (Google Document AI / Claude / Gemini) para leitura inteligente de tabelas de preços e propostas desestruturadas.
3. **Camada Analítica (Motor MCDA):** Motor em Python com biblioteca de otimização matemática para cálculo padronizado de TCO e ranqueamento MCDA.
4. **Camada de Governança (Human-in-the-Loop):** Painel Web intuitivo para visualização dos comparativos, simulação de split de fornecimento e aprovação executiva do Gestor Laerte Souza.

---

## 7. Etapa 5 — Organização do Repositório GitHub e Instruções de Entrega

```
projeto/
│
├── docs/
│   ├── BPMN/
│   │   ├── processo_AS-IS.drawio       # Diagrama BPMN AS-IS nativo Draw.io
│   │   └── processo_TO-BE.drawio       # Diagrama BPMN TO-BE nativo Draw.io
│   │
│   └── PDD/
│       ├── PDD_Processo_Selecao_Fornecedores_LG.docx  # PDD Oficial em Word
│       └── PDD_Processo_Selecao_Fornecedores_LG.md    # PDD em Markdown
│
├── evidencias/
│   ├── BPMN_AS_IS_LG.png               # Imagem BPMN AS-IS em alta resolução
│   ├── BPMN_TO_BE_LG.png               # Imagem BPMN TO-BE em alta resolução
│   └── README.md                       # Guia de evidências
│
└── README.md                           # Visão geral do repositório
```

---

## 8. Mensagem Padrão de Entrega (Clarom / Classroom)

```text
Equipe: Equipe 03
Processo: Automação Inteligente no Processo de Seleção de Fornecedores
Gestor: Laerte Souza
Área: Suprimentos / Procurement
Repositório GitHub: [Inserir o link do repositório da equipe]
```
