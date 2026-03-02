# Modelagem de Tarefas – Sistema VITA

---
# Membro 1: Luis
## 1. HTA (Hierarchical Task Analysis)  
### Funcionalidade: Submissão de Imagem para Análise (Upload)

### Explicação da Funcionalidade
Esta é a tarefa gatilho do sistema.  
O usuário acessa a plataforma e envia a imagem facial do paciente.

O sistema:
- Recebe a imagem  
- Redimensiona para 224x224  
- Normaliza as cores (pré-processamento)  
- Inicia a análise com o modelo EfficientNet-B0  

O plano utiliza:
- >  → ordem sequencial  
- +  → tarefas paralelas  

### Modelo HTA

0. Submeter imagem para análise 1>2  

1. Preparar o ambiente no sistema 1>2  
   1.1 Acessar a aplicação web do VITA  
   1.2 Selecionar a opção "Nova Análise"  

2. Inserir dados do paciente 1+2  
   2.1 Fazer o upload da imagem facial capturada  
   2.2 Visualizar a barra de progresso do sistema (feedback de status)  

Plano 0: Fazer 1, depois 2.  
Plano 1: Fazer 1.1, depois 1.2.  
Plano 2: Fazer 2.1 e 2.2 concorrentemente.  

---
```mermaid
flowchart TD

A0["0. Submeter imagem para análise"]

A1["1. Preparar o ambiente no sistema"]
A11["1.1 Acessar a aplicação web do VITA"]
A12["1.2 Selecionar 'Nova Análise'"]

A2["2. Inserir dados do paciente"]
A21["2.1 Fazer upload da imagem facial"]
A22["2.2 Visualizar barra de progresso"]

A0 --> A1
A0 --> A2

A1 --> A11 --> A12
A2 --> A21
A2 --> A22
```

## 2. GOMS  
### Funcionalidade: Inspeção Visual de IA Explicável (Mapas de Calor)

### Explicação da Funcionalidade
Para confiar no sistema "caixa-branca", o médico inspeciona visualmente o Mapa de Calor (Grad-CAM++) sobreposto ao rosto da criança, identificando áreas quentes (vermelhas/amarelas) que fundamentaram a decisão.

### Modelo CMN-GOMS

GOAL 0: validar predição da IA visualmente  

GOAL 1: inspecionar o mapa de calor  

METHOD 1.A: examinar as áreas de ativação na tela  
SEL. RULE: o Score de Predição e a imagem sobreposta estão visíveis  

OP 1.A.1: deslocar o olhar para o Heatmap gerado pelo Grad-CAM++  
OP 1.A.2: examinar se as regiões quentes estão localizadas nos olhos e na boca  
OP 1.A.3: comparar mentalmente as áreas destacadas com o conhecimento clínico sobre marcadores de TEA  

---
```mermaid
flowchart TD

G0["GOAL 0: Validar predição da IA visualmente"]
G1["GOAL 1: Inspecionar mapa de calor"]

M1["METHOD 1.A: Examinar áreas de ativação"]
SR["Selection Rule: Score e imagem visíveis"]

O1["OP 1.A.1: Olhar para o Heatmap"]
O2["OP 1.A.2: Verificar regiões quentes (olhos/boca)"]
O3["OP 1.A.3: Comparar com conhecimento clínico"]

G0 --> G1 --> M1 --> SR --> O1 --> O2 --> O3
```

## 3. CTT (ConcurTaskTrees)  
### Funcionalidade: Leitura do Relatório em Linguagem Natural

### Explicação da Funcionalidade
O sistema traduz as saídas técnicas e percentuais para um texto explicativo em linguagem natural, facilitando a comunicação com a família do paciente.

Legenda:  
>>  → relação sequencial (a próxima tarefa só inicia após a anterior terminar)

### Modelo CTT

Compreender_Relatório_Diagnóstico (Tarefa Abstrata)  

Rolar_Página_Até_Relatório (Tarefa Interativa)  
>>  
Exibir_Texto_Linguagem_Natural (Tarefa do Sistema)  
>>  
Ler_Explicação_Detalhada_dos_Padrões (Tarefa do Usuário)  

---
```mermaid
flowchart LR

C0["Compreender Relatório Diagnóstico"]
C1["Rolar Página até Relatório"]
C2["Exibir Texto em Linguagem Natural"]
C3["Ler Explicação Detalhada"]

C0 --> C1 --> C2 --> C3
```

# Membro 2: Stella 

---

## 4. HTA (Hierarchical Task Analysis)  
### Funcionalidade: Ciclo de Feedback (Human-in-the-loop)

### Explicação da Funcionalidade
Antes de encerrar a sessão, o médico valida ou corrige a predição da IA.  
Esses dados alimentam o módulo de Active Learning para retreinamento futuro.

O plano utiliza:
- /  → escolha/seleção  
- >  → sequência  

### Modelo HTA

0. Fornecer feedback sobre a predição 1/2  

1. Confirmar diagnóstico concordante 1>2  
   1.1 Clicar no botão "Confirmar Predição"  
   1.2 O sistema armazena a interação como dado validado  

2. Corrigir diagnóstico discordante 1>2>3  
   2.1 Clicar no botão "Corrigir Predição"  
   2.2 Inserir a classe correta real do paciente  
   2.3 O sistema prioriza a amostra para retreinamento futuro  

Plano 0: Selecionar entre fazer 1 ou 2, dependendo da avaliação clínica do profissional.  

---

```mermaid
flowchart TD

F0["0. Fornecer feedback sobre predição"]

F1["1. Confirmar diagnóstico"]
F11["1.1 Clicar 'Confirmar Predição'"]
F12["1.2 Sistema armazena dado validado"]

F2["2. Corrigir diagnóstico"]
F21["2.1 Clicar 'Corrigir Predição'"]
F22["2.2 Inserir classe correta"]
F23["2.3 Priorizar amostra para retreinamento"]

F0 -->|Escolha| F1
F0 -->|Escolha| F2

F1 --> F11 --> F12
F2 --> F21 --> F22 --> F23
```

## 5. GOMS  
### Funcionalidade: Análise da Contribuição Regional Anatômica

### Explicação da Funcionalidade
O usuário analisa gráficos de barras gerados a partir da malha facial do MediaPipe, que quantificam a importância percentual de regiões como olhos, boca e nariz para a predição final.

### Modelo CMN-GOMS

GOAL 0: quantificar biomarcadores faciais para embasar o laudo  

GOAL 1: ler gráfico de contribuição regional  

METHOD 1.A: examinar gráfico de barras na interface  
SEL. RULE: a interface já processou a segmentação e os gráficos estão renderizados  

OP 1.A.1: deslocar o olhar para a seção "Contribuição Regional"  
OP 1.A.2: identificar qual a região de maior percentual (ex: Boca: 35.9%)  
OP 1.A.3: registrar a métrica visualizada como evidência biométrica no prontuário  

---

```mermaid
flowchart TD

RG0["GOAL 0: Quantificar biomarcadores faciais"]
RG1["GOAL 1: Ler gráfico de contribuição"]

RM1["METHOD 1.A: Examinar gráfico de barras"]
RSR["Selection Rule: Segmentação processada"]

RO1["OP 1.A.1: Olhar seção Contribuição Regional"]
RO2["OP 1.A.2: Identificar maior percentual"]
RO3["OP 1.A.3: Registrar métrica no prontuário"]

RG0 --> RG1 --> RM1 --> RSR --> RO1 --> RO2 --> RO3
```

## 6. CTT (ConcurTaskTrees)  
### Funcionalidade: Exportação e Encerramento da Sessão

### Explicação da Funcionalidade
A última etapa consiste em gerar um laudo em PDF para anexação ao prontuário eletrônico do paciente, concluindo a triagem clínica.

Legenda:  
>>  → relação sequencial  

### Modelo CTT

Encerrar_Sessão_Diagnóstica (Tarefa Abstrata)  

Clicar_em_Exportar_Relatório_PDF (Tarefa Interativa)  
>>  
Gerar_e_Baixar_Documento_PDF (Tarefa do Sistema)  
>>  
Anexar_Laudo_ao_Prontuário_Eletrônico (Tarefa do Usuário)  
---

```mermaid
flowchart LR

E0["Encerrar Sessão Diagnóstica"]
E1["Clicar Exportar Relatório PDF"]
E2["Gerar e Baixar Documento PDF"]
E3["Anexar Laudo ao Prontuário Eletrônico"]

E0 --> E1 --> E2 --> E3
```