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

---

# Anexos de Coleta de Dados (Instrumentos Aplicáveis)

---

# 1. Roteiro Completo de Entrevista Semiestruturada

## Critérios de Recrutamento

Psicólogos, psiquiatras ou neuropediatras com registro ativo (CRP/CRM) e experiência mínima de 2 anos no acompanhamento de Transtorno do Espectro Autista (TEA).

---

## Instruções ao Aplicador

O entrevistador deve adotar postura neutra durante toda a condução da entrevista, realizando gravação de áudio apenas mediante aceite prévio do TCLE.

Evitar indução de respostas, interrupções desnecessárias ou direcionamento de opinião. Permitir momentos de silêncio para que o participante elabore livremente seu raciocínio.

---

## Abertura (Quebra-gelo e Alinhamento)

> “Olá, agradecemos sua disponibilidade. O objetivo desta entrevista é entender o seu processo de diagnóstico de TEA e colher suas impressões sobre uma nova ferramenta de IA. Não estamos avaliando sua capacidade profissional, mas sim como a tecnologia pode se adaptar à sua rotina. Fique à vontade para ser totalmente crítico.”

---

## FASE 1 — Entendimento do Contexto Atual

1. Antes de ver o VITA, como você descreveria o processo atual de triagem do TEA?

2. Em uma situação em que a tecnologia fosse implementada nesse processo, qual você acredita que seria o maior obstáculo?

---

## FASE 2 — Exposição ao VITA e Eixo de Utilidade Clínica

*(Apresentar os protótipos da interface, score, mapa de calor e relatório)*

3. Ao observar o resultado do VITA — classificação, mapa de calor e gráfico regional — você consegue associar esses resultados a algo que você já observou clinicamente? O quê?

4. Em relação ao seu fluxo de atendimento, em que momento você faria uso do VITA?

5. Se o VITA indicar “autista” e você, clinicamente, discordar, o que acontece? Você revisa sua hipótese, descarta a ferramenta ou abre uma terceira via?

---

## FASE 3 — Eixo de Interpretabilidade e Tensão Dialética

6. Olhando para o relatório gerado pelo sistema, o que ficou claro e o que ficou confuso?

7. Baseado nas saídas que o sistema oferece, você conseguiria utilizá-las para auxiliar na explicação do diagnóstico aos pais do paciente?

8. O mapa de calor destaca olhos, boca e nariz como regiões de decisão. Isso faz sentido clinicamente para você? Existe alguma região que você esperava ver destacada e não apareceu?

9. O sistema acertou 88,5% das classificações no dataset. Para você, o que representam os 11,5% de erro em um contexto clínico real: algo tolerável, grave ou dependente de fatores que a métrica não captura?

10. O VITA não substitui o diagnóstico humano, mas se utilizado de maneira irresponsável, qual seria o pior cenário que você consegue imaginar?

---

## FASE 4 — Síntese e Falsificação

11. Pensando no VITA como uma ferramenta em evolução, o que você modificaria para que ele fosse realmente útil em seus atendimentos?

12. Caso essa melhoria fosse implementada, você recomendaria o sistema para algum colega? Caso não, qual seria o mínimo necessário para que isso acontecesse?

13. O que o VITA teria que mostrar — ou errar — para que você concluísse que ele não deve ser utilizado clinicamente? Qual seria seu critério de descarte?

---

# 2. Questionário de Pesquisa em Larga Escala (Forms)

## Objetivo

Levantar dados quantitativos sobre:
- carga cognitiva;
- dificuldades da triagem tradicional;
- aceitação de Inteligência Artificial Explicável (XAI).

---

## Escala Principal

Escala Likert de 5 pontos:

- Discordo Totalmente
- Discordo Parcialmente
- Neutro
- Concordo Parcialmente
- Concordo Totalmente

---

## Seção A — Perfil Demográfico e Técnico

### 1. Qual sua especialidade?

- ( ) Neuropediatria
- ( ) Psiquiatria Infantil
- ( ) Neuropsicologia
- ( ) Outro

---

### 2. Em média, quantas consultas são necessárias para fechar ou descartar uma hipótese diagnóstica de TEA?

- ( ) 1 a 2
- ( ) 3 a 5
- ( ) Mais de 5

---

### 3. Como você classifica seu nível de conforto com novas tecnologias no consultório?

- ( ) Baixo
- ( ) Médio
- ( ) Alto

---

## Seção B — Carga Cognitiva e Dores

### 4.

> “O processo de triagem tradicional (ex.: ADOS, ADI-R) consome muito do meu tempo de consulta.”

(Escala Likert)

---

### 5.

> “Sinto fadiga mental ao tentar avaliar microexpressões faciais e contato visual ao final de um dia longo de atendimentos.”

(Escala Likert)

---

## Seção C — Aceitação de IA Explicável (XAI)

### 6.

> “Eu utilizaria uma Inteligência Artificial para análise facial de pacientes se, e somente se, ela me mostrasse as áreas do rosto que motivaram sua decisão.”

(Escala Likert)

---

### 7. Qual o maior receio no uso de IA no consultório?

- ( ) Vazamento de imagens dos pacientes
- ( ) Erros graves da IA (Falsos Positivos)
- ( ) Perda da autoridade médica
- ( ) Interface confusa e pouco eficiente

---

# 3. Protocolo de Investigação Contextual e Observação

## Objetivo

Avaliar a inserção do VITA em ambientes reais de atendimento com alta carga cognitiva, utilizando abordagem mestre-aprendiz.

---

## Tabela de Registro de Campo (Checklist do Avaliador)

### Condições Físicas (Hardware/Ambiente)

- ( ) O profissional possui câmera/webcam posicionada adequadamente para captar a face do paciente sem causar intimidação?

- ( ) A iluminação do consultório gera sombras fortes ou ruídos na captura facial?

---

### Ergonomia e Carga Cognitiva

- ( ) O médico precisa desviar o olhar do paciente para o monitor com frequência?  
(Registrar quantidade de quebras de contato visual)

- ( ) Quantas interrupções ocorreram durante o atendimento?  
(Ex.: choro da criança, ruídos externos, interrupções administrativas)

---

### Segurança da Informação e Privacidade

- ( ) O médico mantém a tela desbloqueada ou visível para terceiros de forma insegura?

- ( ) Como ocorre o aceite formal dos pais para captura da imagem durante o fluxo clínico?

---

# 4. Termo de Consentimento Livre e Esclarecido (TCLE)

## Pesquisa

**Avaliação de Usabilidade do Sistema VITA (Apoio ao Diagnóstico de TEA)**

---

## Declaração aos Participantes

Você está sendo convidado(a) a participar de uma pesquisa de usabilidade da ferramenta VITA.

O objetivo deste estudo não é avaliar sua competência clínica ou profissional, mas identificar falhas na interface do sistema e avaliar a clareza das Inteligências Artificiais utilizadas na plataforma.

---

## Confidencialidade e Segurança de Dados

Garantimos sigilo absoluto sobre sua identidade e opiniões.

Caso as simulações envolvam submissão de imagens de teste, declaramos que o sistema utiliza protocolos de criptografia e que nenhuma imagem sensível será armazenada em bases públicas, reduzindo riscos de vazamento de dados em conformidade com diretrizes de privacidade e resoluções do Conselho Nacional de Saúde.

---

## Participação e Riscos

A pesquisa consiste em:
- execução de tarefas na interface;
- entrevistas;
- preenchimento de questionários.

Não existem riscos previsíveis de prejuízo profissional, pessoal ou clínico.

Sua participação é totalmente voluntária, podendo ser interrompida a qualquer momento sem penalidades.

---

## Declaração de Consentimento

Declaro que li as informações acima e consinto voluntariamente com minha participação.

<br><br>

**Local e Data:** ___________________________________________

<br><br>

**Assinatura do Participante:** _______________________________

<br><br>

**Assinatura do Pesquisador:** ________________________________