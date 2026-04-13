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
 
### 3.2 Quantitativo
 
Utilizando os principais fatores básicos quantitativos definidos por Mayhew (eficácia, eficiência e satisfação) e as características do projeto, podemos distribuir os pesos baseados na importância do fator de aceitação clínica do sistema (Total de 100%):
 
| Metas | Porcentagem | Justificativa |
| :---- | :---- | :---- |
| Eficácia (Effectiveness) | 40% | Sendo um sistema focado na saúde e num transtorno (TEA), o acerto das predições, o funcionamento dos scores probabilísticos e as análises biométricas não devem induzir o médico a um falso positivo ou negativo. A precisão de uso na interface é o critério clínico mais vital. |
| Eficiência (Efficiency) | 30% | Um dos principais motivadores do projeto é reduzir o "longo tempo de triagem" dos processos tradicionais, como o ADOS. Portanto, a velocidade de retorno com predições explicativas da IA deve otimizar radicalmente o tempo da consulta em um ambiente sobrecarregado. |
| Satisfação e Confiança (Satisfaction) | 20% | Médicos tendem a hesitar na adoção da IA que funcione como "caixa preta". Uma taxa alta desse peso reflete a necessidade de o especialista sentir-se completamente confortável de que as predições de XAI e os Heatmaps fazem sentido anatômico e clínico em seu fluxo natural de trabalho. |
| Facilidade de Aprendizado (Learnability) | 10% | Como os especialistas em saúde já atuam sob altos níveis de fadiga mental e têm o tempo extremamente escasso, o sistema não pode demandar longos treinamentos. O upload de arquivos e leitura do relatório explicativo devem ser instintivos no primeiro uso. |
| **Total** | **100%** | |