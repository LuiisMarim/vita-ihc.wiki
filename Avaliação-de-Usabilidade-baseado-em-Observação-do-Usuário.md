# Avaliação Empírica do Sistema VITA  

A avaliação foi aplicada a 3 usuários reais do público-alvo:

- Felipe Delgado — Psicólogo Clínico / Psicanalista  
- Ricardo Evaristo — Psicólogo Clínico / Psicanalista 
- Fabiana Ferrandini — Psicopedagoga (CBO 2394-25)

---

# 1) Fluxograma de Avaliação de Usabilidade por Observação do Usuário

Este fluxograma dita o processo padrão, respeitando os protocolos éticos e de segurança.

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

---

# 2) DESCRIÇÃO DO PROCEDIMENTO DE PREPARAÇÃO DO TESTE

## Passo 1 — Recrutamento e Cenário de Uso

### Recrutamento

Foram recrutados psicólogos clínicos que lidam diariamente com triagem de TEA, com o objetivo de testar o sistema no contexto de “Segunda Opinião Rápida”.

### Cenário passado ao usuário

> “Você está em sua clínica e acabou de atender uma criança que apresentou comportamento atípico, como falta de contato visual. Você possui uma foto frontal do rosto dela e decidiu usar o sistema VITA para obter métricas objetivas antes de fechar sua hipótese diagnóstica.”

---

## Passo 2 — Lista de tarefas que o usuário deve cumprir

### Tarefa 1
Acessar o sistema e realizar o upload da imagem facial do paciente teste.

### Tarefa 2
Localizar e inspecionar:
- Score de Predição
- Mapa de Calor

### Tarefa 3
Analisar o gráfico de:
- Contribuição Regional Anatômica
- Quantificação do foco no rosto (boca, olhos etc.)

### Tarefa 4
Rolar a página e realizar a leitura técnica do:
- Relatório em Linguagem Natural

### Tarefa 5
Utilizar o módulo de Feedback Loop no rodapé para:
- Confirmar
- Corrigir a predição da IA

---

## Passo 3 — Formulário de perfil do usuário (Pré-Teste)

- Nome e Registro Profissional (CRP)
- Anos de experiência com transtornos do neurodesenvolvimento
- Nível de familiaridade com tecnologias de IA médica:
  - Baixo
  - Médio
  - Alto

---

## Passo 4 — Termo de Consentimento Livre e Esclarecido (TCLE)

Documento garantindo:
- Confidencialidade do profissional
- Autorização para gravação de tela/áudio
- Proteção criptografada das imagens
- Mitigação de Information Disclosure

---

## Passo 5 — Planilha de Métricas

Tabela de observação focada em:
- Tempo (Eficiência)
- Grau de Sucesso (Eficácia)
- Satisfação

---

# 3) RESULTADOS DO TESTE

# Avaliação do Usuário 1 — Felipe Delgado  
### Psicólogo Clínico / Psicanalista

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
|---|---|---|---|---|---|
| 1 (Upload) | Sucesso Total | 0 | Nenhum | 12 segundos | Muito Satisfeito |
| 2 (Score/Mapa) | Sucesso Total | 0 | Nenhum | 25 segundos | Muito Satisfeito |
| 3 (Gráfico Regional) | Sucesso Parcial | 1 | Compreensão (Dúvida inicial sobre o significado do percentual em fotos estáticas) | 35 segundos | Satisfeito |
| 4 (Relatório) | Sucesso Total | 0 | Nenhum | 50 segundos | Satisfeito |
| 5 (Feedback Loop) | Sucesso Parcial | 1 | Operacional (Procurou o botão de confirmar antes de ler todo o laudo) | 15 segundos | Satisfeito |

---

# Avaliação do Usuário 2 — Ricardo Evaristo  
### Psicólogo Clínico

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
|---|---|---|---|---|---|
| 1 (Upload) | Sucesso Total | 0 | Nenhum | 10 segundos | Satisfeito |
| 2 (Score/Mapa) | Sucesso Total | 0 | Nenhum | 20 segundos | Muito Satisfeito |
| 3 (Gráfico Regional) | Sucesso Total | 0 | Nenhum | 25 segundos | Muito Satisfeito |
| 4 (Relatório) | Sucesso Parcial | 1 | Compreensão (Demorou a assimilar o jargão técnico gerado no primeiro parágrafo) | 55 segundos | Confusão Leve |
| 5 (Feedback Loop) | Sucesso Total | 0 | Nenhum | 12 segundos | Muito Satisfeito |

---

# Avaliação da Usuária 3 — Fabiana Ferrandini  
### Psicopedagoga (CBO 2394-25)

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
|---|---|---|---|---|---|
| 1 (Upload) | Sucesso Parcial | 1 | Cognitivo (Questionou a falta de restrições ambientais para a foto, como filtros ou iluminação) | 18 segundos | Neutro |
| 2 (Score/Mapa) | Sucesso Total | 0 | Nenhum (Validou clinicamente a atenção aos olhos e boca) | 22 segundos | Satisfeito |
| 3 (Gráfico Regional) | Sucesso Parcial | 1 | Compreensão (Achou a análise baseada apenas no rosto estático limitada, sentindo falta de análise de dentes ou voz) | 40 segundos | Confusão Leve |
| 4 (Relatório) | Sucesso Parcial | 1 | Compreensão (Considerou a explicação superficial por não considerar o histórico do paciente) | 65 segundos | Neutro |
| 5 (Feedback Loop) | Sucesso Total | 0 | Nenhum | 15 segundos | Satisfeito |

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
- Romantização do transtorno
- Banalização diagnóstica
- Diagnósticos fraudulentos em redes sociais

Também apontou vulnerabilidades técnicas relacionadas a:
- Spoofing
- Adulteração do input
- Influência de maquiagem
- Cílios postiços
- Perda de peso
- Mau humor do paciente
- Filtros e iluminação inadequada

---

# Conclusão da Avaliação por Observação do Usuário

Sob a ótica de IHC e Segurança da Informação, o teste consolidado com os três profissionais (Felipe, Ricardo e Fabiana) confirma a alta utilidade dos Mapas de Calor (XAI) para gerar explicabilidade clínica.

A interface cumpriu a heurística de “Compatibilidade com o mundo real”, visto que os profissionais identificaram que o mapeamento térmico (olhos, boca) traduz aquilo que observam na clínica presencial.

As tarefas de submissão e análise foram executadas com eficiência e baixa taxa de erros graves.

Entretanto, as entrevistas pós-teste levantaram alertas críticos de Segurança da Informação relacionados a:
- Uso indevido
- Elevação de privilégios
- Diagnósticos fraudulentos
- Autodiagnóstico por usuários leigos

A inserção da psicopedagoga revelou novas restrições arquiteturais para o sistema.

---

## Mitigação de Input Inválido

Em resposta às preocupações da Fabiana sobre qualidade de imagem, o VITA deve implementar uma etapa prévia de validação, incluindo:
- Biometria de padronização
- OCR
- Validação de iluminação
- Bloqueio de filtros
- Detecção de oclusões

O objetivo é impedir falsos positivos baseados em ruídos.

---

## Evolução da Interface

A interface atual atende à “Triagem Rápida”, mas falha em cobrir o diagnóstico holístico.

O planejamento de design deve prever:
- Dashboard longitudinal
- Cruzamento de imagens
- Histórico clínico
- Questionários interativos
- Análise multimodal
- Upload de vídeos

---

## Controle de Acesso

O temor unânime de diagnósticos banalizados reforça a necessidade de:
- Autenticação MFA
- Validação CRP/CRM
- Controle rígido de acesso

O objetivo é garantir que a plataforma seja utilizada exclusivamente como apoio à decisão clínica especializada, neutralizando ameaças relacionadas ao uso inadequado por usuários leigos.# Avaliação Empírica do Sistema VITA  
## Interação Humano-Computador (IHC) e Segurança da Informação

Como especialista em Interação Humano-Computador (IHC) e Segurança da Informação, estruturei a avaliação empírica do sistema VITA. O teste de usabilidade por observação é o método mais eficaz para capturar atritos cognitivos e falhas na interface que podem levar a erros de operação clínica ou vulnerabilidades no Feedback Loop (como o Data Poisoning).

Como a equipe é composta por 2 membros (Luis e Stella), a avaliação foi aplicada a 3 usuários reais do público-alvo:

- Felipe Delgado — Psicólogo Clínico / Psicanalista  
- Ricardo Evaristo — Psicólogo Clínico  
- Fabiana Ferrandini — Psicopedagoga (CBO 2394-25)

---

# 1) Fluxograma de Avaliação de Usabilidade por Observação do Usuário

Este fluxograma dita o processo padrão, respeitando os protocolos éticos e de segurança.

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

---

# 2) DESCRIÇÃO DO PROCEDIMENTO DE PREPARAÇÃO DO TESTE

## Passo 1 — Recrutamento e Cenário de Uso

### Recrutamento

Foram recrutados psicólogos clínicos que lidam diariamente com triagem de TEA, com o objetivo de testar o sistema no contexto de “Segunda Opinião Rápida”.

### Cenário passado ao usuário

> “Você está em sua clínica e acabou de atender uma criança que apresentou comportamento atípico, como falta de contato visual. Você possui uma foto frontal do rosto dela e decidiu usar o sistema VITA para obter métricas objetivas antes de fechar sua hipótese diagnóstica.”

---

## Passo 2 — Lista de tarefas que o usuário deve cumprir

### Tarefa 1
Acessar o sistema e realizar o upload da imagem facial do paciente teste.

### Tarefa 2
Localizar e inspecionar:
- Score de Predição
- Mapa de Calor

### Tarefa 3
Analisar o gráfico de:
- Contribuição Regional Anatômica
- Quantificação do foco no rosto (boca, olhos etc.)

### Tarefa 4
Rolar a página e realizar a leitura técnica do:
- Relatório em Linguagem Natural

### Tarefa 5
Utilizar o módulo de Feedback Loop no rodapé para:
- Confirmar
- Corrigir a predição da IA

---

## Passo 3 — Formulário de perfil do usuário (Pré-Teste)

- Nome e Registro Profissional (CRP)
- Anos de experiência com transtornos do neurodesenvolvimento
- Nível de familiaridade com tecnologias de IA médica:
  - Baixo
  - Médio
  - Alto

---

## Passo 4 — Termo de Consentimento Livre e Esclarecido (TCLE)

Documento garantindo:
- Confidencialidade do profissional
- Autorização para gravação de tela/áudio
- Proteção criptografada das imagens
- Mitigação de Information Disclosure

---

## Passo 5 — Planilha de Métricas

Tabela de observação focada em:
- Tempo (Eficiência)
- Grau de Sucesso (Eficácia)
- Satisfação

---

# 3) RESULTADOS DO TESTE

# Avaliação do Usuário 1 — Felipe Delgado  
### Psicólogo Clínico / Psicanalista

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
|---|---|---|---|---|---|
| 1 (Upload) | Sucesso Total | 0 | Nenhum | 12 segundos | Muito Satisfeito |
| 2 (Score/Mapa) | Sucesso Total | 0 | Nenhum | 25 segundos | Muito Satisfeito |
| 3 (Gráfico Regional) | Sucesso Parcial | 1 | Compreensão (Dúvida inicial sobre o significado do percentual em fotos estáticas) | 35 segundos | Satisfeito |
| 4 (Relatório) | Sucesso Total | 0 | Nenhum | 50 segundos | Satisfeito |
| 5 (Feedback Loop) | Sucesso Parcial | 1 | Operacional (Procurou o botão de confirmar antes de ler todo o laudo) | 15 segundos | Satisfeito |

---

# Avaliação do Usuário 2 — Ricardo Evaristo  
### Psicólogo Clínico

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
|---|---|---|---|---|---|
| 1 (Upload) | Sucesso Total | 0 | Nenhum | 10 segundos | Satisfeito |
| 2 (Score/Mapa) | Sucesso Total | 0 | Nenhum | 20 segundos | Muito Satisfeito |
| 3 (Gráfico Regional) | Sucesso Total | 0 | Nenhum | 25 segundos | Muito Satisfeito |
| 4 (Relatório) | Sucesso Parcial | 1 | Compreensão (Demorou a assimilar o jargão técnico gerado no primeiro parágrafo) | 55 segundos | Confusão Leve |
| 5 (Feedback Loop) | Sucesso Total | 0 | Nenhum | 12 segundos | Muito Satisfeito |

---

# Avaliação da Usuária 3 — Fabiana Ferrandini  
### Psicopedagoga (CBO 2394-25)

| Tarefa | Grau de Sucesso | Total de Erros | Tipos de Erros | Tempo Necessário | Grau de Satisfação |
|---|---|---|---|---|---|
| 1 (Upload) | Sucesso Parcial | 1 | Cognitivo (Questionou a falta de restrições ambientais para a foto, como filtros ou iluminação) | 18 segundos | Neutro |
| 2 (Score/Mapa) | Sucesso Total | 0 | Nenhum (Validou clinicamente a atenção aos olhos e boca) | 22 segundos | Satisfeito |
| 3 (Gráfico Regional) | Sucesso Parcial | 1 | Compreensão (Achou a análise baseada apenas no rosto estático limitada, sentindo falta de análise de dentes ou voz) | 40 segundos | Confusão Leve |
| 4 (Relatório) | Sucesso Parcial | 1 | Compreensão (Considerou a explicação superficial por não considerar o histórico do paciente) | 65 segundos | Neutro |
| 5 (Feedback Loop) | Sucesso Total | 0 | Nenhum | 15 segundos | Satisfeito |

---

## Links dos vídeos (Gravações de Observação)

- Vídeo Usuário 1: 
- Vídeo Usuário 2: [YouTube - "Coleta de dados - Ricardo"]
- Vídeo Usuária 3: [Áudio/Transcrição - "Vita - Fabiana"]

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
- Romantização do transtorno
- Banalização diagnóstica
- Diagnósticos fraudulentos em redes sociais

Também apontou vulnerabilidades técnicas relacionadas a:
- Spoofing
- Adulteração do input
- Influência de maquiagem
- Cílios postiços
- Perda de peso
- Mau humor do paciente
- Filtros e iluminação inadequada

---

# Conclusão da Avaliação por Observação do Usuário

Sob a ótica de IHC e Segurança da Informação, o teste consolidado com os três profissionais (Felipe, Ricardo e Fabiana) confirma a alta utilidade dos Mapas de Calor (XAI) para gerar explicabilidade clínica.

A interface cumpriu a heurística de “Compatibilidade com o mundo real”, visto que os profissionais identificaram que o mapeamento térmico (olhos, boca) traduz aquilo que observam na clínica presencial.

As tarefas de submissão e análise foram executadas com eficiência e baixa taxa de erros graves.

Entretanto, as entrevistas pós-teste levantaram alertas críticos de Segurança da Informação relacionados a:
- Uso indevido
- Elevação de privilégios
- Diagnósticos fraudulentos
- Autodiagnóstico por usuários leigos

A inserção da psicopedagoga revelou novas restrições arquiteturais para o sistema.

---

## Mitigação de Input Inválido

Em resposta às preocupações da Fabiana sobre qualidade de imagem, o VITA deve implementar uma etapa prévia de validação, incluindo:
- Biometria de padronização
- OCR
- Validação de iluminação
- Bloqueio de filtros
- Detecção de oclusões

O objetivo é impedir falsos positivos baseados em ruídos.

---

## Evolução da Interface

A interface atual atende à “Triagem Rápida”, mas falha em cobrir o diagnóstico holístico.

O planejamento de design deve prever:
- Dashboard longitudinal
- Cruzamento de imagens
- Histórico clínico
- Questionários interativos
- Análise multimodal
- Upload de vídeos

---

## Controle de Acesso

O temor unânime de diagnósticos banalizados reforça a necessidade de:
- Autenticação MFA
- Validação CRP/CRM
- Controle rígido de acesso

O objetivo é garantir que a plataforma seja utilizada exclusivamente como apoio à decisão clínica especializada, neutralizando ameaças relacionadas ao uso inadequado por usuários leigos.