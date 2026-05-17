# Avaliação Empírica do Sistema VITA  

A avaliação foi aplicada a 3 usuários reais do público-alvo:

- Felipe Delgado — Psicólogo Clínico / Psicanalista  
- Ricardo Evaristo — Psicólogo Clínico / Psicanalista  
- Fabiana Ferrandini — Psicopedagoga (CBO 2394-25)

A avaliação empírica do sistema VITA foi conduzida com usuários reais pertencentes ao público-alvo da aplicação, visando validar a usabilidade, interpretabilidade da Inteligência Artificial Explicável (XAI), segurança da informação e adequação do fluxo clínico no contexto do diagnóstico assistido do Transtorno do Espectro Autista (TEA).

Para garantir validade ecológica, os participantes foram selecionados de acordo com as personas definidas na modelagem de usuários do projeto.

---

# Participantes da Avaliação

## Persona Primária — Especialistas Clínicos

### Felipe Delgado
Representa o especialista responsável pela análise aprofundada da hipótese diagnóstica utilizando os módulos XAI do VITA, incluindo:
- mapas de calor;
- score de predição;
- gráficos regionais;
- e relatórios clínicos.

### Ricardo Evaristo
Representa o profissional clínico especializado que utiliza o sistema como apoio à validação diagnóstica e tomada de decisão clínica.

---

## Persona Secundária — Linha de Frente / Triagem

### Fabiana Ferrandini
Representa o contexto de triagem multidisciplinar e observação inicial de marcos do desenvolvimento infantil.

Sua participação permitiu avaliar:
- escalabilidade do sistema;
- adequação ao rastreio em massa;
- e suporte ao encaminhamento clínico responsável.

---

# 1. Fluxograma de Avaliação de Usabilidade por Observação

O processo de avaliação seguiu:
- protocolos éticos;
- diretrizes de segurança da informação;
- e procedimentos formais de observação de usabilidade.

```text
[ INÍCIO DA AVALIAÇÃO ]
            │
            ▼

FASE 1 — PREPARAÇÃO

1.1 Definir objetivos e escopo
    • Explicabilidade e Upload

1.2 Criar lista de tarefas e cenário clínico

1.3 Preparar:
    • TCLE focado na privacidade biométrica
    • Formulários de perfil do usuário

            │
            ▼

FASE 2 — RECEPÇÃO E AMBIENTAÇÃO

2.1 Receber o usuário (remoto ou laboratório)
    • Estabelecer rapport ("quebra-gelo")

2.2 Apresentar o propósito do sistema
    • Apoio à decisão
    • Sem explicar como usar

2.3 Assinatura do TCLE
    • Preenchimento do perfil do usuário

            │
            ▼

FASE 3 — EXECUÇÃO E OBSERVAÇÃO (COLETA DE DADOS)

3.1 Iniciar gravação de tela e áudio

3.2 Entregar as tarefas enumeradas ao usuário

3.3 Observar silenciosamente
    • O avaliador NÃO deve ajudar

3.4 Preencher planilha de observação
    • Tempo
    • Sucesso
    • Erros cognitivos/operacionais

            │
            ▼

( LOOP até que todas as tarefas sejam concluídas )

            │
            ▼

FASE 4 — PÓS-TESTE (INVESTIGAÇÃO)

4.1 Aplicar questionário pós-teste / entrevista de grupo focal

4.2 Coletar feedbacks sobre:
    • Transparência (XAI)
    • Utilidade clínica

            │
            ▼

FASE 5 — CONSOLIDAÇÃO (RELATO)

5.1 Analisar vídeos e logs

5.2 Consolidar dados e gerar relatório apontando:
    • Melhorias de IHC
    • Melhorias de Segurança

            │
            ▼

[ FIM ]
```

O fluxo contemplou:
1. assinatura do TCLE;
2. contextualização do cenário clínico;
3. execução das tarefas;
4. observação comportamental;
5. aplicação de questionários pós-teste;
6. e consolidação das evidências empíricas.

---

# 2. Procedimento de Preparação do Teste

## Passo 1 — Recrutamento e Cenário de Uso

Os participantes foram recrutados com base na experiência prática em:
- diagnóstico;
- triagem;
- ou acompanhamento clínico de TEA.

### Cenário Simulado

> “Você está em sua clínica e acabou de atender uma criança que apresentou comportamento atípico, como ausência de contato visual. Você possui uma foto frontal dela e decidiu utilizar o VITA para obter métricas objetivas antes de consolidar sua hipótese diagnóstica.”

---

## Passo 2 — Lista de Tarefas (HTA / GOMS)

### Tarefa 1
Acessar o sistema e realizar o upload seguro da imagem facial.

### Tarefa 2
Inspecionar o Score de Predição e o Mapa de Calor.

### Tarefa 3
Analisar a Contribuição Regional Anatômica quantificada.

### Tarefa 4
Interpretar o Relatório em Linguagem Natural.

### Tarefa 5
Utilizar o Feedback Loop para confirmar ou corrigir a predição da IA.

---

## Passos 3, 4 e 5 — Instrumentos de Apoio

Foram utilizados:
- Formulário de Perfil do Usuário;
- TCLE;
- gravação observacional;
- planilha de métricas;
- e questionários pós-teste.

A arquitetura experimental contemplou:
- confidencialidade;
- criptografia;
- e mitigação de vazamento de dados biométricos.

---

# 3. Resultados do Teste

# Avaliação do Usuário 1 — Felipe Delgado

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
| :--- | :--- | :---: | :--- | :--- | :--- |
| 1 — Upload | Sucesso Total | 0 | Nenhum | 12 segundos | Muito Satisfeito |
| 2 — Score/Mapa | Sucesso Total | 0 | Nenhum | 25 segundos | Muito Satisfeito |
| 3 — Gráfico Regional | Sucesso Parcial | 1 | Compreensão (dúvida sobre significado percentual) | 35 segundos | Satisfeito |
| 4 — Relatório | Sucesso Total | 0 | Nenhum | 50 segundos | Satisfeito |
| 5 — Feedback Loop | Sucesso Parcial | 1 | Operacional (buscou confirmação prematuramente) | 15 segundos | Satisfeito |

---

# Avaliação do Usuário 2 — Ricardo Evaristo

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
| :--- | :--- | :---: | :--- | :--- | :--- |
| 1 — Upload | Sucesso Total | 0 | Nenhum | 10 segundos | Satisfeito |
| 2 — Score/Mapa | Sucesso Total | 0 | Nenhum | 20 segundos | Muito Satisfeito |
| 3 — Gráfico Regional | Sucesso Total | 0 | Nenhum | 25 segundos | Muito Satisfeito |
| 4 — Relatório | Sucesso Parcial | 1 | Compreensão (jargão técnico) | 55 segundos | Confusão Leve |
| 5 — Feedback Loop | Sucesso Total | 0 | Nenhum | 12 segundos | Muito Satisfeito |

---

# Avaliação da Usuária 3 — Fabiana Ferrandini

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
| :--- | :--- | :---: | :--- | :--- | :--- |
| 1 — Upload | Sucesso Parcial | 1 | Cognitivo (questionou iluminação/filtros) | 18 segundos | Neutro |
| 2 — Score/Mapa | Sucesso Total | 0 | Nenhum | 22 segundos | Satisfeito |
| 3 — Gráfico Regional | Sucesso Parcial | 1 | Compreensão (limitação de foto estática) | 40 segundos | Confusão Leve |
| 4 — Relatório | Sucesso Parcial | 1 | Compreensão (falta de contexto longitudinal) | 65 segundos | Neutro |
| 5 — Feedback Loop | Sucesso Total | 0 | Nenhum | 15 segundos | Satisfeito |

---

## Links dos vídeos (Gravações de Observação)

- Vídeo Usuário 1: [YouTube - "Coleta de dados - Felipe"](https://www.youtube.com/watch?v=tDIANQmb4D0)
- Vídeo Usuário 2: [YouTube - "Coleta de dados - Ricardo"](https://www.youtube.com/watch?v=st4KNgvTuA4)
- Vídeo Usuária 3: [Áudio/Transcrição - "Vita - Fabiana"](https://drive.google.com/drive/folders/157X9FChMRV2VByc2gz6xv_3CTyyb2hbc?usp=sharing)

---

# Respostas do Formulário do Usuário (Entrevista Pós-Teste)

## Felipe Delgado

Considerou a acurácia de 88,5% um nível de confiança excelente, destacando que:

> “Nenhum teste dá 100%.”

Validou clinicamente o Mapa de Calor, concordando que a atenção da IA na região dos olhos faz sentido biológico com o TEA.

Do ponto de vista de segurança, apontou forte preocupação com a banalização, alertando que a interface se tornaria perigosa caso caísse nas mãos do público leigo para autodiagnóstico.

---

## Ricardo Evaristo

Achou o sistema “fantástico” e apontou os olhos como principal região facial atípica que o sistema corretamente detectou.

Afirmou que utilizaria a plataforma para embasar e encaminhar o paciente.

Do ponto de vista técnico, indicou como limitação (Erro de Validade Ecológica) a necessidade urgente de a base de dados abranger adultos para o sistema ser útil em sua rotina completa.

Também reforçou que um uso por profissionais não gabaritados causaria um “show de diagnósticos errados”.

---

## Fabiana Ferrandini

### Interpretabilidade e Eficácia (IHC)

Fabiana concordou que as regiões destacadas pelo mapa de calor (olhos, boca e nariz) refletem perfeitamente os indicadores fisiológicos observados na clínica.

Contudo, apontou que o uso exclusivo de fotos estáticas é “superficial”.

Ela sugeriu:
- Jornada do paciente multissensorial
- Integração de gamificação
- Formulários de desenvolvimento
- Análise de vídeo ao longo de várias sessões

Também ressaltou que meninas frequentemente mascaram sintomas copiando comportamentos, o que exige ferramentas mais dinâmicas.

---

### Segurança e Confiança (Trustworthiness)

Para estabelecer confiança inicial, Fabiana afirmou que precisaria aplicar uma política de “teste interno”:

> “Testaria primeiro nela mesma e em seus filhos antes de externalizar para os pacientes.”

---

### Riscos e Ameaças (SegInfo/Uso Indevido)

Fabiana trouxe o alerta mais severo relacionado ao uso irresponsável.

Ela advertiu que a ferramenta, se disponibilizada publicamente, poderia levar à:
- romantização do transtorno;
- banalização diagnóstica;
- diagnósticos fraudulentos em redes sociais.

Também apontou vulnerabilidades técnicas relacionadas a:
- spoofing;
- adulteração do input;
- influência de maquiagem;
- cílios postiços;
- perda de peso;
- mau humor do paciente;
- filtros;
- e iluminação inadequada.

---

# Conclusão da Avaliação por Observação do Usuário

Sob a ótica de IHC e Segurança da Informação, o teste consolidado com os três profissionais (Felipe, Ricardo e Fabiana) confirma a alta utilidade dos Mapas de Calor (XAI) para gerar explicabilidade clínica.

A interface cumpriu a heurística de “Compatibilidade com o mundo real”, visto que os profissionais identificaram que o mapeamento térmico (olhos, boca) traduz aquilo que observam na clínica presencial.

As tarefas de submissão e análise foram executadas com eficiência e baixa taxa de erros graves.

Entretanto, as entrevistas pós-teste levantaram alertas críticos de Segurança da Informação relacionados a:
- uso indevido;
- elevação de privilégios;
- diagnósticos fraudulentos;
- e autodiagnóstico por usuários leigos.

A inserção da psicopedagoga revelou novas restrições arquiteturais para o sistema.

---

## Mitigação de Input Inválido

Em resposta às preocupações da Fabiana sobre qualidade de imagem, o VITA deve implementar uma etapa prévia de validação, incluindo:
- biometria de padronização;
- OCR;
- validação de iluminação;
- bloqueio de filtros;
- e detecção de oclusões.

O objetivo é impedir falsos positivos baseados em ruídos.

---

## Evolução da Interface

A interface atual atende à “Triagem Rápida”, mas falha em cobrir o diagnóstico holístico.

O planejamento de design deve prever:
- dashboard longitudinal;
- cruzamento de imagens;
- histórico clínico;
- questionários interativos;
- análise multimodal;
- e upload de vídeos.

---

## Controle de Acesso

O temor unânime de diagnósticos banalizados reforça a necessidade de:
- autenticação MFA;
- validação CRP/CRM;
- e controle rígido de acesso.

O objetivo é garantir que a plataforma seja utilizada exclusivamente como apoio à decisão clínica especializada, neutralizando ameaças relacionadas ao uso inadequado por usuários leigos.