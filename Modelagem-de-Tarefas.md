# Modelagem de Tarefas – Sistema VITA

---
# Membro 1: Luis
## 1. HTA (Hierarchical Task Analysis) – Submissão de Imagem para Análise

O HTA abaixo representa o fluxo completo de submissão de imagens faciais para inferência algorítmica no sistema VITA. Além da decomposição hierárquica das tarefas, o modelo considera estados do sistema, feedback visual, riscos operacionais e recomendações relacionadas à segurança da informação e conformidade com a LGPD.

### Tabela Auxiliar do HTA

| Objetivos/Operações | Problemas e Recomendações |
| :--- | :--- |
| **0. Submeter imagem para análise clínica 1>2>3>4>5** | **Input:** Imagem facial capturada em consultório.<br><br>**Feedback:** Barra de progresso indicando status da inferência.<br><br>**Plano:** Preparar ambiente, inserir dados, processar informações e visualizar resultados clínicos.<br><br>**Recomendação:** Garantir criptografia ponta a ponta e mascaramento de metadados sensíveis. |
| **1. Preparar ambiente no sistema 1>2** | **Plano:** Acessar a aplicação e iniciar nova análise clínica. |
| 1.1. Acessar aplicação web autenticada | **Problema:** Sessão aberta em computador compartilhado.<br><br>**Recomendação:** Implementar timeout automático de sessão autenticada. |
| 1.2. Selecionar opção “Nova Análise” | |
| **2. Inserir dados para inferência 1>2>3** | **Plano:** Inserir imagem válida e acompanhar processamento. |
| 2.1. Fazer upload da imagem facial | **Problema:** Upload de imagem borrada ou sem face detectável.<br><br>**Recomendação:** Validar presença facial automaticamente utilizando MediaPipe antes do processamento em GPU. |
| 2.2. Validar presença da face automaticamente | |
| 2.3. Exibir feedback de status do processamento | |
| **3. Processamento da IA 1>2>3** | **Plano:** Executar inferência algorítmica e aplicar segurança biométrica. |
| 3.1. Executar inferência algorítmica | |
| 3.2. Aplicar proteção criptográfica | |
| 3.3. Gerar score de predição | |
| **4. Exibir resultados diagnósticos 1>2>3>4>5** | **Plano:** Exibir resultados clínicos explicáveis para apoio à decisão. |
| 4.1. Mostrar score Autista/Não-Autista | |
| 4.2. Mostrar nível de confiança | |
| 4.3. Exibir Heatmap Grad-CAM++ | |
| 4.4. Exibir gráfico regional MediaPipe | |
| 4.5. Gerar relatório textual simplificado | |
| **5. Encerrar análise 1>2>3** | **Plano:** Finalizar fluxo clínico e registrar rastreabilidade. |
| 5.1. Exportar laudo PDF | |
| 5.2. Registrar log de auditoria | |
| 5.3. Encerrar sessão autenticada | |

---

---
```mermaid
---
config:
  layout: elk
---
flowchart TD

    A["Acessar Aplicação Web<br/>Autenticada"]
        --> B["Selecionar<br/>Nova Análise"]

    B --> C["Upload da<br/>Imagem Facial"]

    C --> D{"Validar Presença<br/>da Face"}

    D -->|Falha| E["Exibir Feedback<br/>de Erro"]

    E --> C

    D -->|Sucesso| F["Exibir Status<br/>de Processamento"]

    F --> G["Executar Inferência<br/>Algorítmica"]

    G --> H["Aplicar Proteção<br/>Criptográfica"]

    H --> I["Gerar Score<br/>de Predição"]

    I --> J["Mostrar Score<br/>Autista/Não-Autista"]

    J --> K["Mostrar Nível<br/>de Confiança"]

    K --> L["Exibir Heatmap<br/>Grad-CAM++"]

    L --> M["Exibir Gráfico<br/>Regional"]

    M --> N["Gerar Relatório<br/>Textual"]

    N --> O["Exportar Laudo"]

    O --> P["Registrar<br/>Auditoria"]

    P --> Q["Encerrar<br/>Sessão"]

    classDef auth fill:#eef2ff,stroke:#818cf8,color:#111827
    classDef input fill:#f0fdf4,stroke:#4ade80,color:#111827
    classDef process fill:#ecfeff,stroke:#22d3ee,color:#111827
    classDef ai fill:#f5f3ff,stroke:#a78bfa,color:#111827
    classDef output fill:#fff7ed,stroke:#fb923c,color:#111827
    classDef endNode fill:#fef2f2,stroke:#f87171,color:#111827

    class A auth
    class B,C,D input
    class E,F process
    class G,H,I ai
    class J,K,L,M,N output
    class O,P,Q endNode
```

## 2. GOMS  
### Funcionalidade: Inspeção Visual de IA Explicável (Mapas de Calor)

### Explicação da Funcionalidade
Para confiar no sistema "caixa-branca", o médico inspeciona visualmente o Mapa de Calor (Grad-CAM++) sobreposto ao rosto da criança, identificando áreas quentes (vermelhas/amarelas) que fundamentaram a decisão.

### Modelo CMN-GOMS

GOAL 0: VALIDAR-PREDICAO-DA-IA

  GOAL 1: COMPREENDER-O-RACIOCINIO-DO-MODELO (XAI)

    METHOD 1.A: INSPECIONAR-VISUALMENTE-MAPA-DE-CALOR
    (SEL. RULE: O usuário possui preferência por análise geométrica e o Heatmap apresenta áreas de ativação bem definidas)

      OP 1.A.1: Deslocar o olhar para a imagem Grad-CAM++
      OP 1.A.2: Identificar áreas quentes sobre olhos e boca

    METHOD 1.B: LER-RELATORIO-EM-LINGUAGEM-NATURAL
    (SEL. RULE: O usuário prefere interpretação descritiva ou o Heatmap gerou dúvida cognitiva)

      OP 1.B.1: Rolar interface até o relatório textual
      OP 1.B.2: Ler descrição dos padrões faciais atípicos

---

## 3. CTT (ConcurTaskTrees)  
### Funcionalidade: Leitura do Relatório em Linguagem Natural

O modelo CTT representa o comportamento concorrente da exploração visual do painel de resultados do VITA. A análise diagnóstica ocorre de maneira não linear, permitindo que o especialista alterne entre diferentes componentes explicáveis da interface.

### Modelo CTT

Analisar_Painel_de_Resultados

Aguardar_Processamento
>>

Renderizar_Dashboard_XAI
>>

Exploracao_Diagnostica

||| Ler_Score_de_Confianca
||| Examinar_Mapa_de_Calor
||| Analisar_Grafico_Regional
||| Ler_Relatorio_Textual

>>

Tomada_de_Decisao

[] Confirmar_Predicao
[] Corrigir_Predicao

---
---

```mermaid
---
config:
  layout: elk
---
flowchart TD

    A["Analisar Painel de Resultados"]

    A --> B["Aguardar Processamento"]

    B --> C["Renderizar Dashboard XAI"]

    C --> D["Exploração Diagnóstica"]

    subgraph D1["Exploração Diagnóstica (Tarefas Concorrentes)"]

        D1a["Ler Score de Confiança"]

        D1b["Examinar Mapa de Calor"]

        D1c["Analisar Gráfico Regional"]

        D1d["Ler Relatório Textual"]

        D1a & D1b & D1c & D1d --> E["Tomada de Decisão"]

    end

    E --> F["Confirmar Predição"]

    E --> G["Corrigir Predição"]

    classDef main fill:#f0fdf4,stroke:#4ade80,color:#111827
    classDef concurrent fill:#fff7ed,stroke:#fb923c,color:#111827
    classDef decision fill:#f5f3ff,stroke:#a78bfa,color:#111827

    class A,B,C main
    class D1,D1a,D1b,D1c,D1d concurrent
    class E,F,G decision
```
# Membro 2: Stella 

---

## 4. HTA (Hierarchical Task Analysis)  
### Funcionalidade: Ciclo de Feedback (Human-in-the-loop)

### Explicação da Funcionalidade
Antes de encerrar a sessão, o médico valida ou corrige a predição da IA.  
Esses dados alimentam o módulo de Active Learning para retreinamento futuro.

### Tabela Auxiliar do HTA

| Objetivos/Operações | Problemas e Recomendações |
| :--- | :--- |
| **0. Fornecer feedback sobre a predição 1>2>3>4** | **Input:** Avaliação clínica do especialista.<br><br>**Feedback:** Mensagem de sucesso após alimentação do aprendizado ativo.<br><br>**Plano:** Confirmar ou corrigir a decisão da IA. |
| **1. Avaliar predição gerada 1>2>3** | **Plano:** Comparar resultado algorítmico com julgamento clínico. |
| 1.1. Ler score de predição | |
| 1.2. Ler relatório textual | |
| 1.3. Comparar com julgamento clínico | |
| **2. Confirmar diagnóstico concordante 1>2** | **Plano:** Registrar concordância diagnóstica. |
| 2.1. Clicar em “Confirmar Predição” | |
| 2.2. Sistema armazena interação | |
| **3. Corrigir diagnóstico discordante 1>2>3>4>5** | **Problema:** Risco de envio de feedback vazio ou incorreto, comprometendo o retreinamento (*Data Poisoning*).<br><br>**Recomendação:** Manter botão de envio desabilitado até preenchimento obrigatório da classe correta. |
| 3.1. Clicar em “Corrigir Predição” | |
| 3.2. Selecionar classe correta | |
| 3.3. Validar preenchimento obrigatório | |
| 3.4. Enviar correção | |
| 3.5. Sistema prioriza amostra para retreinamento | |
| **4. Finalizar feedback 1>2** | **Plano:** Registrar rastreabilidade da interação clínica. |
| 4.1. Exibir mensagem de sucesso | |
| 4.2. Registrar log de auditoria | |


---

```mermaid
---
config:
  layout: elk
---
flowchart TD

    A["Ler Score de Predição"]
        --> B["Ler Relatório Textual"]

    B --> C["Comparar com Julgamento Clínico"]

    C -->|Concordante| D["Clicar em 'Confirmar Predição'"]

    D --> E["Sistema Armazena Interação"]

    C -->|Discordante| F["Clicar em 'Corrigir Predição'"]

    F --> G["Selecionar Classe Correta"]

    G --> H["Validar Preenchimento Obrigatório"]

    H --> I["Enviar Correção"]

    I --> J["Sistema Prioriza Amostra para Retreinamento"]

    E --> K["Exibir Mensagem de Sucesso"]

    J --> K

    K --> L["Registrar Log de Auditoria"]

    classDef review fill:#f0fdf4,stroke:#4ade80,color:#111827
    classDef confirm fill:#f5f3ff,stroke:#a78bfa,color:#111827
    classDef correct fill:#fff7ed,stroke:#fb923c,color:#111827
    classDef endNode fill:#fef2f2,stroke:#f87171,color:#111827

    class A,B,C review
    class D,E confirm
    class F,G,H,I,J correct
    class K,L endNode
```
---

## 5. GOMS  
### Funcionalidade: Análise da Contribuição Regional Anatômica

### Explicação da Funcionalidade
O usuário analisa gráficos de barras gerados a partir da malha facial do MediaPipe, que quantificam a importância percentual de regiões como olhos, boca e nariz para a predição final.

### Modelo CMN-GOMS

GOAL 0: REGISTRAR-EVIDENCIAS-NO-PRONTUARIO

  GOAL 1: CAPTURAR-DADOS-DA-ANALISE-REGIONAL

    METHOD 1.A: EXPORTAR-LAUDO-PDF-COMPLETO
    (SEL. RULE: O prontuário eletrônico aceita anexos PDF)

      OP 1.A.1: Posicionar cursor em “Exportar Laudo PDF”
      OP 1.A.2: Clicar com botão principal do mouse
      OP 1.A.3: Salvar arquivo em diretório seguro

    METHOD 1.B: COPIAR-DADOS-DE-CONTRIBUICAO-PERCENTUAL
    (SEL. RULE: O prontuário não suporta anexos)

      OP 1.B.1: Observar gráfico regional MediaPipe
      OP 1.B.2: Copiar percentuais biométricos
      OP 1.B.3: Transcrever valores para prontuário textual

---

## 6. CTT (ConcurTaskTrees)  
### Funcionalidade: Exportação e Encerramento da Sessão

### Explicação da Funcionalidade
A última etapa consiste em gerar um laudo em PDF para anexação ao prontuário eletrônico do paciente, concluindo a triagem clínica.

Legenda:  
>>  → relação sequencial  

### Modelo CTT

Sessao_Diagnostica_VITA

Processo_de_Analise
|>

Tratar_Duvida_dos_Pais

>>

Retornar_Para_Analise

>>

Decisao_de_Encerramento

[] Fornecer_Feedback_Para_IA
[] Pular_Feedback

>>

Acao_Final

||| Exportar_Laudo_PDF
||| Registrar_Log_de_Auditoria
||| Encerrar_Sessao

---
```mermaid
---
config:
  layout: elk
---
flowchart TD

    A(["Sessão Diagnóstica VITA<br/>(Tarefa Abstrata)"]):::abstrata
        --> B(["Processo de Análise<br/>(Tarefa Abstrata)"]):::abstrata

    B --> C(["Tratar Dúvida dos Pais<br/>(Tarefa Interativa)"]):::interativa

    C --> D(["Retornar para Análise<br/>(Tarefa de Sistema)"]):::sistema

    D --> E(["Decisão de Encerramento<br/>(Tarefa Abstrata)"]):::abstrata

    E --> F(["Fornecer Feedback para IA<br/>(Tarefa de Usuário)"]):::usuario

    E --> G(["Pular Feedback<br/>(Tarefa de Usuário)"]):::usuario

    F --> H(["Ação Final<br/>(Tarefa Abstrata)"]):::abstrata

    G --> H

    subgraph H1["Ação Final (||| Tarefas Concorrentes)"]

        H1a["Exportar Laudo PDF<br/>(Tarefa de Sistema)"]:::sistema

        H1b["Registrar Log de Auditoria<br/>(Tarefa de Sistema)"]:::sistema

        H1c["Encerrar Sessão<br/>(Tarefa de Sistema)"]:::sistema

    end

    H --> H1

    %% Estilos padronizados CTT conforme ISO 9241-210

    classDef abstrata stroke:#818cf8,fill:#eef2ff,color:#111827,rx:60,ry:40
    classDef interativa stroke:#4ade80,fill:#f0fdf4,color:#111827
    classDef sistema stroke:#22d3ee,fill:#ecfeff,color:#111827
    classDef usuario stroke:#fb923c,fill:#fff7ed,color:#111827

```