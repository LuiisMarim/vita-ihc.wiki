# CICLO DE VIDA DE ENGENHARIA DE USABILIDADE
 
![Ciclo de vida](imagens/ciclo_de_vida.png)
 
## 1. Características da Plataforma
 
| Característica | Descrição |
| :---- | :---- |
| Descrição do Software | O sistema opera com um Frontend desenvolvido em React + TypeScript e comunica-se com o Backend através de uma API REST. A arquitetura inteligente é composta por algoritmos de Deep Learning (EfficientNet-B0), além de bibliotecas de Visão Computacional e IA Explicável (XAI), como MediaPipe e Grad-CAM++. |
| Descrição do Hardware | A infraestrutura do servidor (backend) exige a presença de GPUs da NVIDIA para processar o alto volume de cálculos das redes neurais. Do lado do cliente (nos consultórios), requer-se hardware padrão de computação, mas com câmeras ou capacidade para upload de mídias de vídeo/imagem. |
| LISTA DE Capacidades da Plataforma (com explicação) | 1. **Alta Capacidade de Processamento Analítico:** Por usar redes convolucionais e Visão Computacional, o sistema tem a capacidade de processar e quantificar microexpressões faciais (Unidades de Ação Facial) que são imperceptíveis ao olho humano, reduzindo a subjetividade. <br><br>2. **Explicabilidade Transparente (XAI):** A arquitetura é capaz de gerar Heatmaps e relatórios explicativos em linguagem natural, garantindo que os médicos e psicólogos compreendam as decisões biométricas. |
| LISTA DE Restrições da Plataforma (com explicação) | 1. **Dependência de Infraestrutura Robusta:** Como os modelos pesados (EfficientNet) dependem de GPUs NVIDIA para processar inferências, o sistema fica restrito à qualidade de conexão de internet do consultório (para comunicação com a API) e não pode ser rodado de forma nativa e integral em máquinas clínicas de baixo custo. <br><br>2. **Sensibilidade à Qualidade da Captura:** Como o sistema é estritamente baseado no upload de mídias para identificação de aspectos faciais síncronos, imagens borradas ou mal iluminadas no ambiente de triagem prejudicam severamente a qualidade da predição final. |
 
---
 
## 2. Princípios Gerais do Projeto (INCREMENTAR TABELA)
 
| Nome | Descrição | Link |
| :---- | :---- | :---- |
| Descrição do Contexto | O sistema VITA é uma ferramenta clínica complementar, projetada para ser usada em ambientes como consultórios e centros de triagem por neuropediatras, psiquiatras e psicólogos. Ele opera em um cenário crítico onde esses usuários frequentemente lidam com fatores como fadiga, escassez de tempo, carga cognitiva pesada e a alta subjetividade associada aos protocolos diagnósticos tradicionais. | — |
| Lei Geral de Proteção de Dados (LGPD) — Lei n.º 13.709/2018 | A LGPD é a legislação brasileira que regulamenta o tratamento de dados pessoais no Brasil. É importante para o projeto porque estabelece regras sobre como os dados dos usuários devem ser coletados, armazenados, processados e protegidos, garantindo sua privacidade e segurança. | [https://www.planalto.gov.br/ccivil\_03/\_ato2015-2018/2018/lei/l13709.htm](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm) |
| Lei n.º 10.098/2000 — Lei da Acessibilidade | Esta lei brasileira estabelece normas gerais e critérios básicos para a promoção da acessibilidade das pessoas com deficiência ou com mobilidade reduzida. É importante para o projeto porque define diretrizes para tornar produtos e serviços, incluindo interfaces de usuário, acessíveis a todos os usuários, independentemente de suas habilidades físicas ou cognitivas. | [https://www.planalto.gov.br/ccivil\_03/leis/l10098.htm](https://www.planalto.gov.br/ccivil_03/leis/l10098.htm) |
| ABNT NBR ISO 9241 — Ergonomia da interação humano-sistema | Esta série de normas brasileiras, baseadas nas normas ISO 9241, fornece diretrizes e orientações para o design centrado no usuário de sistemas interativos, incluindo a concepção de interfaces de usuário. A parte 210 aborda o processo de design centrado no humano, enquanto a parte 11 fornece orientações específicas sobre usabilidade. Essas normas são importantes para o projeto porque estabelecem princípios e métodos para garantir que a interface do usuário atenda às necessidades e expectativas dos usuários. | [https://www.inf.ufsc.br/\~edla.ramos/ine5624/\_Walter/Normas/Parte%2011/iso9241-11F2.pdf](https://www.inf.ufsc.br/~edla.ramos/ine5624/_Walter/Normas/Parte%2011/iso9241-11F2.pdf) |
| Resolução n.º 196/96 — Conselho Nacional de Saúde | Dispõe sobre as diretrizes e normas regulamentadoras de pesquisas envolvendo seres humanos. É crucial para o VITA pois lida com os princípios da não maleficência, autonomia e beneficência. O projeto captura e processa mídias e dados clínicos de pacientes visando uma triagem médica de TEA, o que demanda rígido sigilo, confidencialidade dos dados biométricos processados e atestado via Termo de Consentimento Livre e Esclarecido. | [http://conselho.saude.gov.br/resolucoes/1996/Reso196.doc](http://conselho.saude.gov.br/resolucoes/1996/Reso196.doc) |
 
---
 
## 3. Metas de Usabilidade
 
### 3.1 Qualitativo
 
As exigências qualitativas determinam que a interface do VITA atue estritamente como um Sistema de Apoio à Decisão Clínica não intrusivo e voltado ao ganho de agilidade. Para apoiar psicólogos e médicos que possuem elevado desgaste mental e limite de tempo, a interface deve prezar por:
 
- **Apoio, não substituição:** A linguagem e arquitetura do software devem evidenciar que a predição é apenas uma segunda opinião tecnológica, mantendo a responsabilidade do especialista sobre o paciente.
 
- **Máxima Transparência (Auditabilidade):** O usuário deve ser capaz de interpretar visualmente os motivos da decisão da IA sem precisar entender de programação, exigindo o uso exaustivo de IA Explicável (XAI), mapas de calor focados no rosto da criança e relatórios automatizados textuais de leitura fluida.
 
- **Fluxo de Trabalho Desimpedido:** O design deve prover um ambiente no qual o upload e a análise exijam intervenções (cliques) mínimas, focando o tempo útil apenas na checagem biométrica final e do histórico temporal do paciente.
 
# 3.2 Metas Quantitativas de Usabilidade

Utilizando os cinco fatores clássicos de usabilidade e considerando o VITA como um Sistema de Apoio à Decisão Clínica (CDSS) de alto risco, as metas quantitativas foram estruturadas com foco em reduzir a carga cognitiva dos profissionais da saúde, aumentar a confiabilidade da Inteligência Artificial Explicável (XAI) e garantir segurança operacional no tratamento de dados biométricos sensíveis.

---

| Fator de Usabilidade | Peso | Métrica Observável de Interação | Justificativa Clínica e de Segurança |
| :--- | :---: | :--- | :--- |
| **Segurança no Uso (Safety / Prevenção de Erros)** | **30%** | **1.** 100% dos usuários são bloqueados ao tentar enviar um Feedback Loop vazio.<br><br>**2.** 0% de submissões de autodiagnóstico, exigindo autenticação médica validada. | **Foco em Segurança da Informação:** Prevenir erros operacionais é crítico em sistemas clínicos com Aprendizado Ativo. Um feedback incorreto ou vazio poderia comprometer o banco de dados de retreinamento (*Data Poisoning*), degradando a precisão da IA em futuras inferências clínicas. |
| **Eficiência (Efficiency)** | **25%** | **1.** 90% dos usuários conseguem concluir o upload da imagem e visualizar a dashboard em menos de 30 segundos.<br><br>**2.** O tempo médio de leitura do Score de Predição não ultrapassa 10 segundos. | **Foco no Contexto Clínico:** O sistema deve funcionar como acelerador de triagem dentro de consultas médicas curtas (15 a 20 minutos), reduzindo cliques desnecessários e minimizando interrupções cognitivas durante o atendimento. |
| **Facilidade de Aprendizado (Learnability)** | **15%** | **1.** 80% dos usuários conseguem localizar e interpretar o Gráfico de Contribuição Regional na primeira tentativa, sem solicitar ajuda.<br><br>**2.** 90% compreendem imediatamente o Relatório em Linguagem Natural. | **Foco na Redução da Carga Cognitiva:** Profissionais de saúde trabalham sob elevada fadiga mental. O primeiro contato com recursos de IA Explicável (Heatmaps, gráficos anatômicos e relatórios automáticos) deve ocorrer de forma intuitiva, sem dependência de treinamento extensivo. |
| **Facilidade de Recordação (Memorability)** | **15%** | **1.** 95% dos profissionais que retornam ao sistema após 15 dias sem utilização conseguem exportar o laudo em PDF sem cometer erros de navegação. | **Foco na Rotina Médica:** O profissional utiliza múltiplos sistemas hospitalares diariamente. A arquitetura da informação do VITA deve seguir convenções visuais familiares, garantindo reconhecimento rápido mesmo após períodos de não utilização. |
| **Satisfação e Confiança (Satisfaction / Trustworthiness)** | **15%** | **1.** Obter média superior a 4.0 (Escala Likert de 5 pontos) quanto à utilidade do Heatmap.<br><br>**2.** 85% dos usuários afirmam sentir segurança em utilizar o relatório textual como suporte para comunicação com os pais. | **Foco na Adoção Tecnológica:** A resistência a sistemas de IA “caixa-preta” é elevada no contexto médico. As métricas de satisfação medem o nível de confiança construído pela Inteligência Artificial Explicável (XAI) enquanto ferramenta de segunda opinião clínica. |

---

## Total de Distribuição dos Pesos

| Critério | Peso |
| :--- | :---: |
| Segurança no Uso | 30% |
| Eficiência | 25% |
| Facilidade de Aprendizado | 15% |
| Facilidade de Recordação | 15% |
| Satisfação e Confiança | 15% |
| **Total** | **100%** |