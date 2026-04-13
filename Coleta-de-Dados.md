## 1. Identificação de Necessidades dos Usuários e Requisitos de IHC
 
### Que dados coletar?
 
Para projetar o VITA de forma assertiva, devem ser mapeadas 5 dimensões principais de dados:
 
- **O próprio usuário:** Dados demográficos, formação médica/psicológica e o jargão técnico que eles utilizam (termos clínicos sobre TEA).
- **Sua relação com a tecnologia:** Qual é o nível de alfabetismo computacional desses médicos e psicólogos? Que hardware eles têm nos consultórios (o que é vital para o upload e processamento das imagens faciais)?
- **Seu conhecimento do domínio:** Como estamos lidando com especialistas (psiquiatras, psicólogos, neuropediatras), é essencial entender a profundidade do conhecimento deles sobre os protocolos tradicionais de triagem (como ADOS, ADI-R).
- **Suas tarefas:** Quais são os objetivos primários ao realizar a triagem? Precisamos mapear as tarefas principais (upload de imagens, leitura dos heatmaps e relatórios) e a gravidade dos erros (ex: as consequências de um falso positivo ou negativo na decisão de suporte).
- **Suas motivações e valores:** Descobrir as motivações frente ao uso da IA. Eles estão dispostos a adotar novas tecnologias não intrusivas? Como o sistema ajuda a reduzir a alta carga cognitiva e a fadiga desses profissionais no dia a dia?
 
### De quem coletar?
 
Devem ser coletados dados de todos os stakeholders interessados e afetados pelo sistema. No contexto do VITA, os usuários finais são:
 
- Psicólogos, Psiquiatras e Neuropediatras.
- Outros profissionais envolvidos na triagem e diagnóstico do Transtorno do Espectro Autista (TEA) em ambientes clínicos e centros de triagem.
 
---
 
## 2. Aspectos Éticos
 
**Seu projeto deverá considerar aspectos éticos? Justifique.**
 
Sim, indiscutivelmente. Qualquer pesquisa envolvendo pessoas direta ou indiretamente precisa cuidar dos aspectos éticos, seguindo as diretrizes da **Resolução n.º 196/96 do Conselho Nacional de Saúde**.
 
**Justificativa teórica e prática:** O VITA processa imagens faciais de pacientes (dados sensíveis) e atua no contexto médico/clínico. Pelo princípio da **não maleficência**, deve-se evitar danos aos participantes, garantindo que a IA atue apenas como uma segunda opinião (evitando vieses diagnósticos). Pelo princípio da **autonomia**, é vital proteger grupos vulneráveis (como crianças com suspeita de TEA submetidas às filmagens).
 
**Na prática:** é necessário garantir o anonimato e a confidencialidade dos dados das imagens, solicitar permissão para gravar ou usar os dados, e realizar o estudo apenas mediante a assinatura de um **Termo de Consentimento Livre e Esclarecido (TCLE)**.
 
---
 
## 3. Ferramentas de Coleta de Dados
 
### Técnica 1: Entrevista
 
**Nome do instrumento e objetivo de aplicação**
 
Entrevista Semiestruturada. O objetivo é obter informações detalhadas e profundas de usuários individuais (psiquiatras/psicólogos) sobre suas dores atuais com os métodos tradicionais (subjetividade e longo tempo de triagem) e sua aceitação de ferramentas de Inteligência Artificial Explicável (XAI).
 
**Como aplicar**
 
A entrevista deve ser uma conversa guiada conduzida por um entrevistador treinado. Marque entre 30 e 40 minutos com o profissional de saúde. Inicie explicando os objetivos, garantindo a ética e pedindo para gravar. O entrevistador deve focar em fazer perguntas abertas de natureza exploratória, sem induzir respostas, estimulando o médico a falar livremente.
 
**Instrumento — Roteiro de Entrevista**
 
1. **Experiência:** Há quanto tempo trabalha com diagnóstico de TEA? Quais ferramentas tradicionais (ex: ADOS) mais utiliza?
2. **Função/Tarefas:** O que você acha mais desafiador na identificação de microexpressões faciais em pacientes?
3. **Uso de Tecnologia:** Utiliza algum sistema computacional de apoio hoje? O que falta para ele ser ideal?
4. **Sistema Ideal (VITA):** Se um sistema te desse "mapas de calor" faciais, como isso impactaria sua confiança no diagnóstico?
 
---
 
### Técnica 2: Questionário
 
**Nome do instrumento e objetivo de aplicação**
 
Questionário online (aplicado via Google Forms). O objetivo é coletar dados mais quantitativos e rápidos de uma escala maior de profissionais de saúde, visando entender padrões de comportamento, infraestrutura das clínicas e níveis de fadiga mental.
 
**Como aplicar**
 
Quem elaborar deve garantir que não haja perguntas ambíguas. Distribua o link do formulário em grupos profissionais de neuropediatria ou clínicas especializadas, mantendo-o curto (5 a 10 minutos para resposta).
 
**Instrumento — Perguntas sugeridas no Google Forms**
 
1. **Escolha única:** "Qual sua especialidade? ( ) Psicologia ( ) Psiquiatria ( ) Neuropediatria"
2. **Faixa de valores:** "Quanto tempo, em média, leva o processo tradicional de triagem de TEA de um paciente? ( ) Menos de 1h ( ) 1h a 3h ( ) Mais de 3h"
3. **Escala de Likert:** "Classifique a afirmação: 'A fadiga clínica afeta minha capacidade de perceber microexpressões faciais no final do expediente'. ( ) Concordo plenamente ( ) Concordo parcialmente ( ) Não concordo nem discordo ( ) Discordo"
 
---
 
### Técnica 3: Investigação Contextual
 
**Nome do instrumento e objetivo de aplicação**
 
Investigação Contextual. O objetivo é entender o comportamento do profissional no contexto natural do seu ambiente de trabalho (a clínica), observando fatores invisíveis que não saem em questionários, como distrações, carga cognitiva, interrupções e manuseio de prontuários.
 
**Como aplicar**
 
Utiliza-se o **Modelo Mestre-Aprendiz**. O pesquisador (aprendiz) visita a clínica ou o centro de triagem e acompanha um atendimento ou simulação com o especialista (mestre). À medida que o especialista trabalha, o observador faz anotações e tira dúvidas pontuais visando entender a estrutura da tarefa real e como o upload de imagens ou o uso do VITA se encaixaria nesse fluxo sem gerar atrito.
 
**Instrumento — Protocolo de Execução e Observação em Campo**
 
Documento de anotações com check-list focado nos quatro princípios (contexto, parceria, interpretação e foco), com os seguintes itens a observar:
 
- Hardware disponível na mesa do médico (tem webcam? usa celular?).
- Quantas interrupções ocorreram durante a análise do paciente?
- Nível de fadiga visível do profissional.
- Onde o uso de um relatório explicativo (XAI) caberia organicamente na consulta?