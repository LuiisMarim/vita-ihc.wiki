> **NOTA:** Esta entrega documenta o processo completo de prototipação do sistema VITA, cobrindo desde a identificação de tarefas críticas do usuário até os testes com colegas e os resultados obtidos.
 
---
 
## 1. Tarefas e Objetivos Mais Importantes para o Usuário
 
Com base na pesquisa de usuários e nos cenários de interação definidos anteriormente, as tarefas e objetivos prioritários do médico especialista (neuropediatra, psiquiatra ou psicólogo) no uso do VITA são:
 
| Prioridade | Tarefa | Objetivo do Usuário |
| :---: | :---- | :---- |
| 1 | Fazer upload de imagens/vídeos do paciente | Submeter o material biométrico da sessão clínica para análise |
| 2 | Visualizar o score de predição e nível de confiança | Obter rapidamente a classificação (Autista / Não-Autista) e seu grau de certeza |
| 3 | Auditar a decisão da IA via heatmap e contribuição regional | Entender quais regiões faciais motivaram a predição, sem precisar de conhecimento técnico em IA |
| 4 | Ler o relatório explicativo em linguagem natural | Confrontar a análise biométrica com a avaliação clínica própria |
| 5 | Registrar feedback de concordância | Validar ou contestar o resultado, contribuindo para o aprendizado contínuo do modelo |
 
---
 
## 2. Fluxos de Interação com Telas
 
O fluxo de interação do VITA foi estruturado em **4 etapas sequenciais**, representadas por abas de navegação na interface:
 
```
[Upload] → [Análise XAI] → [Relatórios] → [Feedback]
```
 
| Tela | Descrição da Etapa |
| :---- | :---- |
| **Tela 1 — Upload** | O especialista insere o nome do paciente, a data da sessão e faz o upload dos arquivos de imagem ou vídeo. |
| **Tela 2 — Análise XAI Completa** | O sistema exibe o resultado da predição (Autista / Não-Autista), o nível de confiança (Alta / Média / Baixa), o mapa de calor (Heatmap) Grad-CAM++ e o gráfico de contribuição regional por área anatômica. |
| **Tela 3 — Explicação Detalhada** | O especialista navega entre os níveis de explicação (Básica, Detalhada e Técnica) e lê o relatório em linguagem natural com os padrões identificados e a análise regional percentual. |
| **Tela 4 — Feedback** | O especialista registra sua concordância com a predição (Concordo Plenamente / Concordo Parcialmente / Discordo), retroalimentando o modelo. |
 
---
# 2.1 Rastreabilidade — Modelagem Conversacional vs. Interface Final

Para comprovar o alinhamento estrutural entre a modelagem de tarefas, a Engenharia Semiótica (MoLIC) e o protótipo final de alta fidelidade implementado em React com TypeScript, a tabela abaixo estabelece a rastreabilidade entre:
- as cenas conversacionais modeladas;
- os signos presentes na interface;
- e as tarefas cognitivas apoiadas pelo sistema VITA.

O objetivo é demonstrar que cada elemento visual da interface possui fundamentação direta nas análises de IHC, nos modelos HTA/GOMS/CTT e nos princípios de Inteligência Artificial Explicável (XAI).

---

| Cena MoLIC (Diálogo) | Tela / Protótipo Correspondente | Signos na Interface (Semiótica) | Tarefa Apoiada (HTA / GOMS / CTT) |
| :--- | :--- | :--- | :--- |
| **Cena 1 — Preparação e Entrada de Dados Clínicos** | **Tela 1 — Upload de Dados** | • Campo “Nome do Paciente”<br><br>• Campo “Data da Sessão”<br><br>• Área de Upload de Imagem<br><br>• Barra de Progresso / Status | **HTA 0 — Submeter imagem facial para análise.**<br><br>A interface materializa a entrada segura dos dados biométricos do paciente, reduzindo erros operacionais e fornecendo visibilidade contínua do estado do sistema. |
| **Caixa Preta — Processamento e Validação** | **Tela 1 — Estados de Carregamento e Erro** | • Indicador textual “Processando IA”<br><br>• Modal de Alerta de Qualidade da Imagem (*Breakdown*) | **Processamento em Background.**<br><br>Executa pré-processamento, validação da malha facial via MediaPipe e verificação de integridade antes da submissão à GPU, prevenindo falhas de inferência e fortalecendo a segurança da entrada biométrica. |
| **Cena 2 — Inspeção Diagnóstica e XAI** | **Tela 2 — Análise XAI Completa** | • Score de Predição (“Autista”)<br><br>• Indicador de Confiança (“Alta”)<br><br>• Heatmap Grad-CAM++<br><br>• Gráfico de Contribuição Regional | **GOMS — Goal 0: Validar Predição da IA.**<br><br>O usuário interpreta visualmente a Inteligência Artificial Explicável (XAI), auditando as regiões faciais ativadas pela rede neural (olhos, boca e nariz). |
| **Cena 2 — Continuação do Diálogo Explicativo** | **Tela 3 — Explicação Detalhada** | • Abas de Nível (“Básica”, “Detalhada”, “Técnica”)<br><br>• Relatório em Linguagem Natural | **CTT — Compreender Relatório Diagnóstico.**<br><br>A interface traduz a saída matemática da IA em justificativas clínicas interpretáveis, reduzindo a opacidade algorítmica e a carga cognitiva do especialista. |
| **Cena 3 — Ciclo de Feedback e Encerramento** | **Tela 4 — Feedback do Especialista** | • Botões de Concordância (“Sim, acertou” / “Não, errou”)<br><br>• Campo de Comentário Opcional<br><br>• Botão “Exportar Relatório” | **HTA 0 — Fornecer feedback sobre a predição.**<br><br>Implementa o paradigma *Human-in-the-loop*, exigindo validação humana explícita antes da gravação dos dados de feedback, mitigando riscos de *Data Poisoning* no retreinamento da IA. |

---

# Consolidação da Rastreabilidade

A rastreabilidade demonstra que:
- cada signo da interface possui origem em uma necessidade cognitiva identificada;
- os componentes visuais derivam diretamente das tarefas modeladas;
- e os mecanismos de segurança implementados na interface refletem decisões tomadas durante a modelagem de interação e análise semiótica.

Dessa forma, o VITA deixa de ser apenas um protótipo visual e passa a constituir um ecossistema coerente entre:
- modelagem de tarefas;
- engenharia semiótica;
- experiência do usuário;
- segurança da informação;
- e Inteligência Artificial Explicável aplicada ao contexto clínico.
 
## 3. Telas Desenhadas
 
> Cada tela foi numerada e os elementos interativos (botões, abas e indicadores de estado) estão devidamente sinalizados.
 
### Tela 1 — Upload de Dados do Paciente
 
```
┌───────────────────────────────────────────────────────────┐
│ VITA                       ● Online  efficientnet-b0   AV │ <- barra de status
│───────────────────────────────────────────────────────────│
│  (↑)Upload  ──  (✓)Qualidade  ──  (⊙)Análise  ──  (📄)Relatório │ <- stepper superior
│                                                           │
│           Análise de Inferência XAI                       │
│   Uma experiência completa de análise com IA explicável   │
│                                                           │
│  [ Upload ● ] [ Análise XAI ] [ Relatórios ] [ Feedback ] │ <- aba ativa: Upload
│───────────────────────────────────────────────────────────│
│              ↑  Upload da Imagem                          │
│         Faça upload de uma imagem para análise            │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                      (↑)                           │  │
│  │           Arraste e solte uma imagem               │  │ <- drag-and-drop
│  │              ou clique para selecionar             │  │
│  │            JPG, PNG ou WEBP até 10MB               │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│   ●  ────  ○  ────  ○  ────  ○    (indicador de etapa)    │
└───────────────────────────────────────────────────────────┘
```
 
### Tela 2 — Análise XAI Completa
 
```
┌─────────────────────────────────────────────────┐
│  VITA — Análise de Inferência XAI               │
│─────────────────────────────────────────────────│
│  [Upload ✓]  [Análise XAI ●]  [Relatórios]  [Feedback] │
│─────────────────────────────────────────────────│
│  Predição do Modelo          Confiança          │
│  ┌──────────────┐            ┌────────┐         │
│  │   Autista    │            │  Alta  │         │ ← destaque visual
│  └──────────────┘            └────────┘         │
│                                                 │
│  ┌──────────────────┐  ┌─────────────────────┐  │
│  │ Mapa de Calor    │  │ Contribuição Regional│  │
│  │ (Heatmap)        │  │                     │  │
│  │                  │  │ Boca        ████░░  │  │
│  │  [imagem facial  │  │ Olho Esq.   ███░░░  │  │ ← gráfico de barras
│  │   com gradiente  │  │ Sobrancelha ███░░░  │  │
│  │   de calor]      │  │ Nariz       ██░░░░  │  │
│  │                  │  │ Olho Dir.   ██░░░░  │  │
│  └──────────────────┘  └─────────────────────┘  │
│                                                 │
│  ▼ Explicação Detalhada  (seção expansível)     │ ← leva à Tela 3
│                                                 │
│  ● ─ ● ─ ○ ─ ○   (indicador de etapa)          │
└─────────────────────────────────────────────────┘
```
 
### Tela 3 — Explicação Detalhada (Relatório)
 
```
┌─────────────────────────────────────────────────┐
│  VITA — Explicação Detalhada                    │
│─────────────────────────────────────────────────│
│  [Upload ✓]  [Análise XAI ✓]  [Relatórios ●]  [Feedback] │
│─────────────────────────────────────────────────│
│  [ Básica ]  [ Detalhada ● ]  [ Técnica ]       │ ← abas de nível de detalhe
│─────────────────────────────────────────────────│
│  Explicação — Detalhada              [Copiar]   │
│                                                 │
│  O modelo apresenta boa confiança nesta         │
│  classificação. Os padrões identificados são    │
│  consistentes com a classe predita.             │
│                                                 │
│  Padrões Identificados:                         │
│  • Padrões atípicos de contato visual           │
│  • Microexpressões faciais com menor            │
│    variabilidade                                │
│  • Expressões emocionais sutis                  │
│                                                 │
│  Nota: Este é um sistema de apoio diagnóstico.  │ ← aviso clínico
│                                                 │
│  Análise Regional Detalhada:                    │
│  • Boca: 35,9% de contribuição                 │
│  • Olho Esquerdo: 23,6%                        │
│  • Sobrancelha Esquerda: 23,2%                 │
│                                                 │
│       [ Continuar para Relatórios → ]           │ ← botão de navegação
│                                                 │
│  ● ─ ● ─ ● ─ ○   (indicador de etapa)          │
└─────────────────────────────────────────────────┘
```
 
### Tela 4 — Feedback do Especialista
 
```
┌───────────────────────────────────────────────────────────┐
│  [ Upload ✓ ] [ Análise XAI ✓ ] [ Relatórios ] [Feedback ●] │ <- aba ativa: Feedback
│───────────────────────────────────────────────────────────│
│            💬 Feedback do Usuário                         │
│       Sua avaliação ajuda a melhorar o modelo             │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │               O modelo previu:                      │  │
│  │                  Autista                            │  │ <- predição exibida
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  O modelo acertou a classificação?                  │  │
│  │                                                     │  │
│  │  ┌───────────────────┐   ┌───────────────────┐     │  │
│  │  │  👍 Sim, acertou  │   │  👎 Não, errou    │     │  │ <- botões binários
│  │  └───────────────────┘   └───────────────────┘     │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Comentários adicionais (opcional)                  │  │
│  │                                                     │  │
│  │  Compartilhe suas observações sobre a análise...   │  │ <- campo de texto livre
│  │                                                     │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│           [ ✈ Enviar Feedback ]                           │ <- botão de confirmação
│                                                           │
│   ●  ────  ●  ────  ●  ────  ●    (indicador de etapa)    │
└───────────────────────────────────────────────────────────┘
```
 
---
 
## 4. Teste com Colega
 
O teste de prototipação foi conduzido seguindo o **modelo Mestre-Aprendiz**: um colega que não participou da construção das telas foi convidado a simular o fluxo completo de uso do VITA, desde o upload até o registro de feedback, enquanto o avaliador observava e anotava dificuldades e reações.
 
**Perfil do testador:** Colega de curso, familiarizado com sistemas web, mas sem experiência prévia com ferramentas clínicas de IA.
 
**Tarefa solicitada:** *"Imagine que você é um neuropediatra. Realize a triagem de um paciente chamado Lucas, carregue uma imagem de rosto e interprete o resultado do sistema."*
 
---
 
## 5. Críticas Documentadas
 
| # | Tela | Crítica Identificada | Severidade |
| :---: | :---- | :---- | :---- |
| 1 | Tela 2 — Análise XAI | O testador não entendeu imediatamente que o gráfico de barras representava contribuição percentual por região facial. Sentiu falta de um título mais descritivo. | Alta |
| 2 | Tela 3 — Relatório | A distinção entre os níveis "Básica", "Detalhada" e "Técnica" não estava clara. O testador clicou em "Técnica" esperando mais simplicidade, não mais complexidade. | Média |
| 3 | Tela 1 — Upload | O testador não percebeu que o campo "Nome do Paciente" era obrigatório antes de tentar avançar, pois o asterisco (*) era pequeno e pouco visível. | Média |
| 4 | Tela 4 — Feedback | O testador perguntou se o feedback era obrigatório. O aviso de "opcional" estava presente, mas com pouco destaque visual. | Baixa |
| 5 | Geral — Navegação | O testador tentou clicar diretamente na aba "Relatórios" sem passar pela "Análise XAI". Não ficou claro que o fluxo é sequencial. | Alta |
 
---
 
## 6. Relatório e Sumarização dos Resultados
 
### Pontos Positivos
 
- O fluxo em 4 etapas (Upload → Análise XAI → Relatórios → Feedback) foi considerado **intuitivo e linear**, facilitando a compreensão do processo.
- O **mapa de calor** foi imediatamente reconhecido como algo relacionado ao rosto do paciente, sem necessidade de explicação prévia.
- O **indicador de etapas** (pontos na parte inferior) ajudou o testador a saber em qual fase estava.
- A exibição do resultado "Autista / Alta confiança" em destaque foi considerada **clara e objetiva**.
 
### Pontos a Melhorar (Priorizados pelas Críticas)
 
1. **Navegação sequencial bloqueada:** Implementar bloqueio visual nas abas futuras (cinza/desabilitado) até que a etapa anterior seja concluída, deixando explícito o caráter sequencial do fluxo.
2. **Legenda do gráfico de contribuição regional:** Adicionar subtítulo explicativo — *"Intensidade das contribuições por região anatômica (%)"* — e incluir a porcentagem diretamente nas barras.
3. **Rótulos dos níveis de explicação:** Renomear as abas para deixar a hierarquia mais clara, por exemplo: "Resumida", "Completa" e "Técnica (especialistas em IA)".
4. **Destaque de campos obrigatórios:** Substituir o asterisco isolado por um badge vermelho "*obrigatório*" ao lado do label do campo.
5. **Visibilidade do caráter opcional do feedback:** Usar um ícone de informação (ℹ) com tooltip explicando que o feedback contribui para a evolução do modelo, mas não é exigido.
 
### Conclusão
 
O protótipo em papel demonstrou que a arquitetura de navegação do VITA é coerente com o fluxo de trabalho clínico, mas requer ajustes de hierarquia visual e comunicação de estado antes de avançar para a prototipagem de alta fidelidade. As críticas levantadas são pontuais e corrigíveis sem reestruturação do fluxo principal.
 
---
 
## 7. Telas Documentadas com Imagens
 
As imagens abaixo registram as telas implementadas na interface VITA Web, validando a correspondência entre o protótipo em papel e o sistema desenvolvido.
 
### Tela 1 — Upload da Imagem (Implementada)
 
![Tela de Upload](https://github.com/LuiisMarim/vita-ihc/blob/main/WhatsApp%20Image%202026-04-13%20at%2020.15.38.jpeg)
 
> Tela inicial com stepper de progresso no topo (Upload da Imagem → Qualidade da Imagem → Análise do Modelo → Relatório), área de drag-and-drop central para envio de imagens JPG, PNG ou WEBP até 10MB, e barra de status exibindo modelo ativo (efficientnet-b0) e usuário logado.
 
### Tela 2 — Análise XAI Completa (Implementada)
 
![Tela de Análise XAI](https://github.com/LuiisMarim/vita-ihc/blob/main/Vita_Charts.png)
 
> Exibição do score de predição "Autista" com confiança "Alta", mapa de calor Grad-CAM++ e gráfico de contribuição regional por 9 regiões anatômicas da face.
 
### Tela 3 — Explicação Detalhada com Relatório (Implementada)
 
![Tela de Explicação Detalhada](https://github.com/LuiisMarim/vita-ihc/blob/main/Vita_Report.png)
 
> Relatório em linguagem natural com padrões identificados, análise regional percentual (Boca 35,9%, Olho Esquerdo 23,6%, Sobrancelha Esquerda 23,2%) e aviso de que o sistema é um instrumento de apoio diagnóstico, não substituto da avaliação clínica.
 
### Tela 4 — Feedback do Usuário (Implementada)
 
![Tela de Feedback](https://github.com/LuiisMarim/vita-ihc/blob/main/WhatsApp%20Image%202026-04-13%20at%2020.15.16.jpeg)
 
> Tela de feedback com a predição do modelo exibida em destaque ("Autista"), botões binários de confirmação ("👍 Sim, acertou" / "👎 Não, errou") e campo opcional de comentários adicionais, finalizando o ciclo de Human-in-the-loop do sistema.