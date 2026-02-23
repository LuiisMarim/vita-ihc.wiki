# Personas

## 1. Persona Primária

**Nome Fictício:** Dra. Helena  
**Função:** Neuropsicóloga ou Neuropediatra  

**Características Principais:**  
Profissional altamente qualificada, com pós-graduação ou especialização em desenvolvimento infantil. Possui experiência na aplicação de testes tradicionais (como ADOS e ADI-R), mas sente-se sobrecarregada pela demanda de pacientes e pela extensão temporal desses processos.

**Contexto Social e Econômico:**  
Pertence à classe média-alta/alta, com acesso a infraestrutura tecnológica (computadores, internet estável) em seu consultório ou clínica. Está inserida em um ambiente profissional que valoriza a medicina baseada em evidências.

**Contexto Cultural:**  
Atua em um meio acadêmico-clínico onde a precisão e a responsabilidade ética são fundamentais. É cética quanto a “caixas-pretas” tecnológicas; para adotar uma nova ferramenta, precisa compreender o raciocínio da máquina para conseguir explicar o diagnóstico aos pais da criança.

**Dores e Necessidades:**  
Busca reduzir a subjetividade de suas observações e necessita de uma triagem mais rápida para encaminhar crianças à intervenção precoce. Precisa de uma “segunda opinião” objetiva para validar sua intuição clínica.

---

## 2. Grupo Específico (Público-Alvo)

O produto é direcionado para **Profissionais da Saúde especializados em Neurodesenvolvimento** e **Instituições de Triagem Clínica**.

**Inclui:**

- Neuropediatras  
- Psiquiatras Infantis  
- Neuropsicólogos  
- Clínicas multidisciplinares de autismo  
- Centros de reabilitação infantil  

---

## 3. Características do Público-Alvo

Para garantir a usabilidade e utilidade do VITA, consideram-se as seguintes características:

### Demográficas
- Adultos (geralmente 30+ anos)  
- Alto nível de escolaridade (Mestrado, Doutorado ou Especialização médica)  

### Comportamentais
- Acostumados a protocolos rígidos  
- Buscam otimização de tempo no atendimento  
- Dispostos a utilizar tecnologia (tablets, web apps) se isso aumentar a eficiência  
- Valorizam relatórios automáticos para reduzir carga burocrática  

### Psicográficas
- Perfil analítico e detalhista  
- Forte necessidade de confiança e transparência (**Trustworthiness**)  
- Não aceitam respostas binárias simples (“Sim/Não”)  
- Interesse específico no recurso de **XAI (Inteligência Artificial Explicável)**, que permite visualizar mapas de calor e validar a decisão biológica  

### Geográficas
- Predominantemente em centros urbanos com alta densidade de clínicas especializadas  
- Potencial de expansão para regiões remotas via telemedicina  
- Ferramenta baseada em software e imagens, portanto altamente escalável  

---

## 4. Informações que o Sistema Deve Guardar

Para viabilizar a arquitetura de **Active Learning (Aprendizado Ativo)** e o **Feedback Loop**, o sistema deve armazenar:

### Dados de Entrada
- Imagens faciais do paciente (criança) submetidas à análise  
- Armazenamento conforme normas de privacidade médica  

### Metadados da Inferência
- Resultado da classificação (Autista / Não Autista)  
- Nível de confiança da IA (score de probabilidade)  
- Métricas de incerteza (ex.: entropia)  

### Dados Explicativos (XAI)
- Mapas de calor gerados  
- Quantificação percentual das regiões faciais  
  - Ex.: % de contribuição da boca ou dos olhos  
- Necessários para geração de relatórios e histórico clínico  

### Feedback do Especialista (Human-in-the-loop)
- Validação ou correção da predição feita pelo médico  
- Informação essencial para retreinamento e refinamento do modelo  
- Principal dado de interação para evolução contínua do sistema  


> **_NOTE:_**: Cada persona deve ter uma foto de rosto que a represente. Vocês podem utilizar esse [site](https://thispersondoesnotexist.com/) para gerar as fotos.

# Mapa de empatia

![Mapa de empatia](imagens/empatia.png)

# Persona Primária: O Especialista (Neuropsicóloga/Neuropediatra)

**Perfil:**  
Especialista focado no diagnóstico definitivo e intervenção, que utiliza o VITA como suporte à decisão clínica complexa.

---

## 🧠 Mapa de Empatia

### 👁️ O que o usuário VÊ
- **Ambiente:** Consultórios com listas de espera e pilhas de formulários de testes tradicionais (ADOS/ADI-R).
- **Interface VITA:** Mapas de Calor (Heatmaps) sobrepostos à face da criança e gráficos de barras quantificando as regiões dos olhos e da boca.
- **O Paciente:** Microexpressões sutis difíceis de quantificar objetivamente a olho nu.

---

### 👂 O que o usuário OUVE
- **Dos Pais:** Perguntas ansiosas sobre a certeza do diagnóstico e pedidos de explicações claras  
  > “Por que você acha que é autismo?”
- **Dos Colegas/Academia:** Debates sobre a falta de confiabilidade de IAs “caixa-preta” e a necessidade de validação científica baseada em evidências.
- **Da Gestão:** Pressão para atender mais pacientes em menos tempo devido à alta demanda.

---

### 🗣️ O que o usuário DIZ e FAZ
- **Ação:** Realiza o upload da imagem na plataforma e analisa o relatório em linguagem natural gerado.
- **Ação Crítica:** Usa o recurso de *Feedback Loop (Human-in-the-loop)* para corrigir a IA quando discorda da predição, atuando como tutor do sistema.
- **Discurso:** Explica aos pais o resultado usando mapas visuais  
  > “O sistema identificou padrões atípicos nesta região facial.”

---

### 💭 O que o usuário PENSA e SENTE
- **Sentimento:** Ceticismo inicial em relação à tecnologia; necessita de transparência (XAI) para confiar.
- **Pensamento:**  
  > “Não quero que a máquina me substitua, mas que me dê uma segunda opinião objetiva.”
- **Expectativa:** Que a ferramenta confirme sua intuição clínica com dados quantitativos impossíveis de medir manualmente (Unidades de Ação Facial).

---

## ⚠️ Dores (Pains)
- **Subjetividade:** Variabilidade entre avaliações humanas e fadiga mental após longos períodos de observação.
- **Tempo:** Processo tradicional demorado e burocrático, atrasando o início do tratamento.
- **Incerteza:** Medo de erros diagnósticos (falsos positivos/negativos), especialmente em casos limítrofes.

---

## ✨ Ganhos (Gains)
- **Objetividade:** Métricas percentuais claras  
  > Ex.: 35,9% de contribuição da região da boca
- **Confiança:** Capacidade de visualizar o raciocínio da IA (explicabilidade).
- **Eficiência:** Redução significativa do tempo de análise inicial, permitindo foco na intervenção terapêutica.

# Contexto de uso

# Ambiente de Uso do VITA

## 1. Descrição do Ambiente de Uso

O VITA é projetado como uma ferramenta de suporte à decisão clínica  
(**CDSS — Clinical Decision Support System**). Portanto, seu ambiente primário é híbrido, combinando o espaço físico de atendimento com o espaço digital de análise.

### 🏥 Ambiente Físico

O cenário principal inclui:

- Consultórios médicos  
- Clínicas multidisciplinares de neurodesenvolvimento  
- Unidades Básicas de Saúde (UBS)  

Devido à natureza não intrusiva e à portabilidade da solução (baseada em software e imagens), o uso pode se estender para:

- Ambientes educacionais  
- Cenários domiciliares (triagem remota)  

**Requisito Ambiental:**  
Como o sistema utiliza Visão Computacional, é necessária iluminação adequada para captura de imagens faciais nítidas, minimizando ruídos que possam interferir na detecção de expressões.

---

### 💻 Ambiente Digital (Interface)

O usuário interage por meio de uma aplicação web (desenvolvida em React), acessível via:

- Desktop  
- Tablet  

A interface é focada na visualização simplificada de dados complexos, incluindo:

- Dashboards  
- Mapas de calor (heatmaps)  
- Relatórios automatizados  

---

## 2. Contextos Sociais, Econômicos e Culturais

A inserção do VITA é influenciada por três camadas contextuais críticas:

### ⏱️ Contexto Social — A Necessidade de Urgência

- O TEA é geralmente diagnosticado entre 2 e 5 anos  
- A intervenção precoce é essencial para o desenvolvimento da criança  
- Ambiente de alta ansiedade familiar  
- Elevada responsabilidade médica para evitar:
  - Subdiagnóstico  
  - Falsos positivos  

O contexto social é caracterizado por uma verdadeira “corrida contra o tempo”.

---

### 💰 Contexto Econômico — Escalabilidade e Custo

Existe forte pressão por eficiência e redução de custos:

- Métodos tradicionais (fMRI, eletrodos, testes longos) são caros e demorados  
- O VITA busca reduzir custos operacionais  
- Possibilita escalabilidade do diagnóstico  
- Democratiza o acesso em locais com menos recursos  
- Elimina necessidade de hardware proprietário caro  

Especialmente relevante para sistemas públicos de saúde.

---

### 🧠 Contexto Cultural — Confiança na IA

Há uma barreira cultural significativa: a desconfiança médica em relação a algoritmos “caixa-preta”.

O ambiente clínico exige:

- Medicina Baseada em Evidências  
- Transparência decisória  
- Justificativa interpretável  

Por isso, o VITA incorpora **XAI (Inteligência Artificial Explicável)**.

O profissional não aceita apenas o resultado — precisa entender o motivo, por exemplo:

- Ativação na região dos olhos  
- Ativação na região da boca  

---

## 3. Informações Pré-Interação  
### (Estado Inicial do Sistema)

Antes do primeiro uso pelo médico, o sistema já contém informações críticas provenientes do treinamento do modelo.

### 🧬 Conhecimento Pré-Treinado (Pesos do Modelo)

- Transfer Learning baseado na ImageNet  
- Fine-Tuning específico para TEA  
- Padrões matemáticos de faces autistas vs. neurotípicas  
- Baseados nas Unidades de Ação Facial (FAUs)

---

### 📊 Protocolos de Normalização

O sistema armazena:

- Média dos dados (ImageNet)  
- Desvio padrão  

Esses parâmetros garantem consistência ao normalizar qualquer nova imagem recebida.

---

### ⚖️ Limiares de Incerteza

Parâmetros definidos para cálculo de confiança, incluindo:

- Entropia  
- BALD (Bayesian Active Learning by Disagreement)  

O sistema precisa saber previamente “o que é dúvida” para acionar o mecanismo de Active Learning.

---

## 4. O que acontece no ambiente durante a interação?

Durante o uso do VITA, o ambiente clínico passa de observação subjetiva para análise objetiva.

### 📸 Triagem e Captura

- Pausa na entrevista ou observação lúdica  
- Captura da imagem facial da criança  
- Atenção física voltada à criança  
- Atenção cognitiva do médico deslocada para a tela  

---

### 🔎 Validação de Hipótese

O médico geralmente já possui uma suspeita clínica baseada em:

- Comportamento observado  
- Relatos dos pais  

O software é usado para verificar essa hipótese com dados objetivos.

**Exemplo:**

- Suspeita clínica: pouco contato visual  
- Evidência do sistema: mapa de calor indicando 23,6% de atenção na região dos olhos  

---

### 🤝 Mediação Técnica

O ambiente torna-se um espaço de mediação entre médico e tecnologia:

- O computador atua como “segunda opinião”  
- O profissional analisa o relatório em linguagem natural  
- Tradução da saída técnica para termos compreensíveis  
- Comunicação final à família  

O VITA, portanto, não substitui o médico — ele potencializa sua capacidade diagnóstica com evidências objetivas.

# Jornada do usuário

# Narrativa da Jornada do Usuário: Do Upload ao Diagnóstico Assistido

**Cenário:**  
Consultório de Neuropsicologia. A Dra. Helena acabou de realizar uma observação lúdica com um paciente de 3 anos, Lucas, e notou comportamentos sutis de evitação de contato visual. Ela precisa de uma validação objetiva antes de finalizar o relatório.

---

## 1. O Início: Aquisição e Entrada (O Gatilho)

**Ação do Usuário:**  
A Dra. Helena acessa a aplicação web do VITA em seu tablet ou computador. A interface é limpa e focada na tarefa principal.

**Interação:**  
Seleciona a opção **“Nova Análise”** e realiza o upload de uma imagem frontal do rosto de Lucas (capturada previamente ou no momento, com consentimento).

**O que o Sistema Faz (Bastidores):**  
- Recebe a imagem  
- Executa pré-processamento automático:
  - Redimensionamento para 224 × 224 pixels  
  - Normalização de cores baseada nas estatísticas do ImageNet  
- Garante que o modelo interprete corretamente a imagem  

**Feedback de Interface:**  
Uma barra de progresso discreta indica que a análise está em andamento, assegurando visibilidade do status do sistema.

---

## 2. O Desenvolvimento: A Revelação da “Caixa Branca” (O Clímax)

**Ação do Usuário:**  
A tela de resultados é exibida, organizando as informações em três níveis hierárquicos.

### 2.1 Decisão Rápida

No topo:

- **Score de Predição:** “Probabilidade de TEA: Alta”  
- Pontuação numérica associada  
- Indicador visual por cor  

---

### 2.2 Investigação Visual (XAI)

A Dra. Helena observa a imagem do rosto de Lucas com um **Mapa de Calor (Heatmap)** gerado por Grad-CAM++.

**Observação clínica assistida:**

- Regiões quentes (vermelho/amarelo) concentradas:
  - Na boca  
  - Nos cantos dos olhos  

---

### 2.3 Quantificação

Um gráfico de barras apresenta a contribuição regional:

- Boca: **35,9% de contribuição**  
- Olho esquerdo: **23,6% de contribuição**

---

**Pensamento da Usuária:**  
> “Interessante. O algoritmo detectou o mesmo padrão de sorriso atípico e falta de engajamento ocular que eu suspeitei durante a brincadeira.”

Neste momento, a confiança na ferramenta é estabelecida.

---

## 3. A Consolidação: Interpretação e Documentação

**Ação do Usuário:**  
A Dra. Helena rola a página para acessar o relatório textual.

**O que o Sistema Entrega:**  
Um relatório em linguagem natural, evitando termos técnicos excessivos.

**Exemplo de conteúdo:**

> “O modelo identificou padrões atípicos de contato visual...  
> A região da boca apresentou alta relevância, indicando padrões de expressão oral determinantes na classificação.”

**Utilidade prática:**

- Base para comunicação com os pais  
- Tradução da análise técnica para linguagem acessível  
- Apoio à documentação clínica  

---

## 4. O Encerramento: O Ciclo de Feedback (Human-in-the-loop)

**Ação do Usuário:**  
Antes de finalizar, a Dra. Helena valida o resultado.

Como a predição concorda com sua avaliação clínica, ela seleciona:

➡️ **“Confirmar Predição”**

---

**O que o Sistema Faz:**

- Registra a validação do especialista  
- Atualiza o módulo de Aprendizado Ativo  

Caso houvesse discordância:

- A imagem seria marcada como exemplo prioritário  
- Metadados de incerteza (Entropia/BALD) seriam armazenados  
- Utilização futura para re-treinamento do modelo  

---

**Desfecho:**

A Dra. Helena exporta o relatório em PDF para o prontuário eletrônico do paciente, sentindo-se respaldada por uma segunda opinião objetiva e quantitativa.

---

# Resumo do Fluxo de Tarefa

1. **Input:** Upload da imagem facial (Interface Web)  
2. **Processamento:**  
   - Normalização  
   - Inferência (EfficientNet-B0)  
   - Geração de XAI (Grad-CAM++ e MediaPipe)  
3. **Output Visual:**  
   - Score de predição  
   - Mapa de calor  
   - Gráficos regionais anatômicos  
4. **Output Textual:** Relatório em linguagem natural  
5. **Ação Final:** Validação do especialista (Feedback Loop) e encerramento  



[1] Fonte: Adaptado de <https://hazeshift.com.br/mapa-de-empatia/>