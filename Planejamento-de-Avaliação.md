<html>
<body>
<h3>1) Planejamento de Usabilidade (Método DECIDE)</h3>

Etapa | Descrição aplicada ao Projeto VITA
-- | --
D | Determinar os objetivos: O objetivo principal é avaliar a usabilidade e a utilidade clínica da interface web do VITA como Sistema de Apoio à Decisão Clínica (CDSS). Queremos verificar se os profissionais de saúde (neuropsicólogos e pediatras) conseguem operar o sistema com eficiência, se compreendem os mapas de calor (XAI) e os gráficos de contribuição regional anatômica, e se essas saídas geram confiança para apoiar o diagnóstico do TEA.
E | Explorar perguntas: 1. O profissional consegue realizar o upload da imagem e localizar a predição sem cometer erros operacionais? 2. O design do mapa de calor (Grad-CAM++) e do "Relatório em Linguagem Natural" estão adequados ao modelo mental e jargão do médico? 3. O usuário compreende como usar o Feedback Loop (confirmar ou corrigir predição) para retroalimentar o aprendizado ativo da IA?
C | Escolher os métodos: Serão utilizados três métodos principais: - Avaliação Heurística (Inspeção): Realizada previamente por especialistas em IHC para varrer a interface em busca de falhas estruturais.- Teste de Usabilidade (Observação): Sessões moderadas (de 20 a 30 minutos) observando psicólogos interagindo com a plataforma.- Entrevistas/Questionários (Investigação): Para coletar percepções qualitativas sobre a utilidade clínica e a aceitação da ferramenta.
I | Identificar questões práticas: Recrutamento de 3 a 4 psicólogos experientes no acompanhamento de TEA. As sessões podem ser remotas via videoconferência (com compartilhamento de tela) ou em laboratório físico. É necessário preparar protótipos funcionais com o modelo EfficientNet-B0 e o XAI integrados, além de garantir um banco de imagens de teste (já anonimizadas) para simular o diagnóstico.
D | Decidir sobre questões éticas: O sistema lida com dados sensíveis (imagens faciais de crianças e laudos preditivos). O planejamento deve garantir que as imagens de teste respeitem a privacidade médica. Todos os participantes devem assinar o Termo de Consentimento, sendo esclarecidos de que quem está sendo testado é a interface do software (sua segurança e usabilidade), e não a capacidade profissional do médico.
E | Avaliar, interpretar e apresentar os dados: A análise e produção dos resultados precisam considerar vários aspectos... No contexto do VITA, devemos triangular os dados de performance (ex: tempo para executar o upload e analisar o laudo) com os dados qualitativos de aceitação clínica. Deve-se verificar a validade ecológica do estudo — o quanto o relatório em linguagem natural da IA realmente auxiliou a tomada de decisão. Os resultados devem apontar correções de interface e mitigações de riscos de Data Poisoning através de entradas erradas no Feedback Loop.


# Instrumentos de Avaliação (Prontos para Aplicação)

---

# 1. Termo de Consentimento Livre e Esclarecido (TCLE) Completo

> Este documento deve ser impresso e assinado pelo participante antes de qualquer interação com o sistema, garantindo ética, privacidade e conformidade com as diretrizes de pesquisa envolvendo seres humanos.

---

## Pesquisa
### Avaliação de Usabilidade do Sistema VITA (Apoio ao Diagnóstico de TEA)

**Pesquisadores:**  
Luis Augusto M Marim  
Stella de Oliveira Correia

---

## 1) Procedimento

Você está sendo convidado(a) a participar de um teste de usabilidade do sistema web VITA.

Durante a pesquisa, você utilizará a ferramenta para:
- submeter imagens faciais de teste fornecidas pelos pesquisadores;
- interpretar resultados de Inteligência Artificial Explicável (XAI);
- analisar mapas de calor (Heatmaps);
- e avaliar relatórios clínicos automáticos.

Solicitamos autorização para:
- gravação de tela;
- gravação de áudio;
- observação das interações;
- e aplicação de questionários pré e pós-teste.

---

## 2) Riscos e Segurança da Informação

Esta pesquisa não possui o objetivo de avaliar sua capacidade clínica ou profissional.

Serão adotadas medidas técnicas e organizacionais para garantir:
- anonimização dos dados;
- confidencialidade das respostas;
- proteção das imagens utilizadas;
- e segurança das informações processadas.

Os dados utilizados no protótipo:
- não serão armazenados em bancos públicos;
- não serão compartilhados externamente;
- e serão utilizados exclusivamente para fins acadêmicos e científicos.

---

## 3) Benefícios e Confidencialidade

Sua participação contribuirá para:
- aprimorar a usabilidade do sistema VITA;
- melhorar mecanismos de Inteligência Artificial Explicável;
- e fortalecer a segurança de ferramentas de apoio ao diagnóstico precoce do TEA.

Toda informação coletada será tratada de forma estritamente confidencial.

Nenhuma publicação acadêmica identificará:
- seu nome;
- sua clínica;
- ou qualquer dado pessoal sensível.

---

## 4) Declaração de Consentimento

Declaro que:
- compreendi os objetivos da pesquisa;
- tive oportunidade de esclarecer dúvidas;
- compreendo que minha participação é voluntária;
- posso desistir a qualquer momento sem penalidades;
- possuo mais de 18 anos;
- e concordo livremente em participar deste estudo.

---

**Local e Data:**  
_________________________________________________

**Nome do Participante:**  
_________________________________________________

**Assinatura do Participante:**  
_________________________________________________

**Assinatura dos Pesquisadores:**  
_________________________________________________

---

# 2. Questionários Pré e Pós-Teste (Formulários Finais)

> Instrumentos destinados à aplicação via Google Forms ou formulário impresso.

---

# A) Questionário Pré-Teste (Perfil e Contexto)

## Objetivo
Mapear:
- familiaridade tecnológica;
- experiência clínica;
- e carga cognitiva do profissional.

---

### 1. Qual sua especialidade principal?

- ( ) Neuropediatria
- ( ) Psiquiatria
- ( ) Psicologia / Neuropsicologia
- ( ) Outro

---

### 2. Há quantos anos você atua no diagnóstico ou acompanhamento do TEA?

- ( ) 0–2 anos
- ( ) 3–5 anos
- ( ) Mais de 5 anos

---

### 3. Em uma escala de 1 a 5, qual seu nível de conforto com o uso de novas tecnologias (softwares clínicos ou IA)?

| Escala | Significado |
| :--- | :--- |
| 1 | Muito baixo |
| 2 | Baixo |
| 3 | Médio |
| 4 | Alto |
| 5 | Muito alto |

---

### 4. Com que frequência você sente fadiga mental ao observar microexpressões faciais após um longo dia de consultas?

- ( ) Quase nunca
- ( ) Às vezes
- ( ) Frequentemente
- ( ) Sempre

---

# B) Questionário Pós-Teste (Satisfação, Explicabilidade e Segurança)

## Objetivo
Avaliar:
- utilidade clínica;
- interpretabilidade da IA;
- confiança;
- e percepção de segurança.

### Escala Likert:
1 = Discordo Totalmente  
5 = Concordo Totalmente

---

| Afirmação | 1 | 2 | 3 | 4 | 5 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Achei o sistema VITA fácil de usar e as telas seguiram uma ordem lógica. | ☐ | ☐ | ☐ | ☐ | ☐ |
| O Heatmap me ajudou a compreender visualmente a decisão da IA. | ☐ | ☐ | ☐ | ☐ | ☐ |
| A quantificação regional (olhos, boca, nariz) faz sentido clínico para mim. | ☐ | ☐ | ☐ | ☐ | ☐ |
| O relatório em linguagem natural foi claro e útil para comunicação clínica. | ☐ | ☐ | ☐ | ☐ | ☐ |
| O Feedback Loop representa um controle de segurança importante. | ☐ | ☐ | ☐ | ☐ | ☐ |

---

## Pergunta Aberta

**Quais os maiores riscos, falhas ou limitações que você identificou ao utilizar o sistema VITA em um cenário clínico real?**

____________________________________________________________________

____________________________________________________________________

____________________________________________________________________

---

# 3. Tabela de Observação do Usuário (Preenchível)

> Instrumento utilizado silenciosamente pelo avaliador durante a execução prática das tarefas.

---

| Nº | Tarefa Solicitada | Sucesso? (Sim / Não / Parcial) | Tempo Gasto (Segundos) | Observações (Erros, dúvidas, atritos cognitivos) |
| :--- | :--- | :---: | :---: | :--- |
| 1 | Acessar o sistema e realizar upload seguro da imagem do paciente. | [ ] | [ ] | |
| 2 | Localizar o Score de Predição e interpretar o Heatmap. | [ ] | [ ] | |
| 3 | Interpretar o Gráfico de Contribuição Regional. | [ ] | [ ] | |
| 4 | Ler o relatório explicativo e exportar o laudo em PDF. | [ ] | [ ] | |
| 5 | Utilizar o Feedback Loop para confirmar a predição da IA. | [ ] | [ ] | |

---

# 4. Formulário de Avaliação Heurística (Inspeção)

> Instrumento destinado a especialistas em IHC para identificação de violações heurísticas no protótipo.

---

| Heurística Violada | Erro / Problema Identificado | Localização (Tela/Componente) | Gravidade (0–4) | Recomendação de Solução |
| :--- | :--- | :--- | :---: | :--- |
| Ex: Prevenção de Erros | O sistema permite envio de feedback sem selecionar classe correta, gerando risco de *Data Poisoning*. | Tela de Feedback | 4 | Desabilitar botão até preenchimento obrigatório. |
| [Preencher] | [Preencher] | [Preencher] | [ ] | [Preencher] |
| [Preencher] | [Preencher] | [Preencher] | [ ] | [Preencher] |
| [Preencher] | [Preencher] | [Preencher] | [ ] | [Preencher] |

---

## Legenda de Gravidade

| Nível | Significado |
| :---: | :--- |
| 0 | Sem importância |
| 1 | Problema cosmético |
| 2 | Problema simples |
| 3 | Problema grave |
| 4 | Problema catastrófico (impede uso ou compromete segurança) |