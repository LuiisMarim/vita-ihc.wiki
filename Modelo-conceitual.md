## 1. Cenários de Interação
 
> **NOTA:** O texto em negrito indica a intervenção do VITA em relação ao Cenário Problema original.
 
**Cenário de Interação: Triagem de TEA utilizando o VITA**
**Atores:** Dr. Silva (Neuropediatra), Lucas (Paciente infantil)
 
Dr. Silva atende o paciente Lucas para uma avaliação de TEA. **Em vez de depender exclusivamente da observação exaustiva e manual que gera alta carga cognitiva e pode durar horas, ele decide utilizar o VITA para obter uma segunda opinião tecnológica rápida e não intrusiva.** Após a sessão, **Dr. Silva insere as imagens faciais de Lucas no sistema. O sistema processa os dados usando seus modelos de visão computacional e apresenta um score probabilístico indicando a chance de TEA. Para garantir total transparência médica, o sistema também fornece mapas de calor (heatmaps) apontando exatamente quais microexpressões e regiões faciais motivaram a decisão da IA, acompanhados de um relatório textual explicativo.** Dr. Silva analisa essas justificativas e as compara com suas próprias anotações clínicas. **Ele concorda com a análise biométrica, registra seu feedback no sistema (para melhoria contínua do modelo) e conclui seu diagnóstico final com muito mais segurança e em menos tempo.**
 
---
 
## 2. Design Centrado na Comunicação
 
**Nome do Cenário: Análise Preditiva e Explicabilidade Clínica de TEA**
 
| tópico > subtópico (diálogo) | falas e signos |
| :---- | :---- |
| realizar triagem do paciente | U: Preciso processar os dados da sessão do meu paciente Lucas para obter um auxílio na triagem do TEA. |
| > inserir imagens faciais | D: Quais são as imagens ou vídeos capturados do rosto do paciente durante o atendimento? <br><br> U: Aqui estão os arquivos visuais da sessão. |
| > processar e visualizar predição | D: Analisei as expressões. Aqui está o score de predição do paciente indicando a probabilidade de TEA. |
| > auditar decisão da IA (XAI) | U: Quero entender o que motivou essa predição computacional para confrontá-la com minha avaliação clínica. <br><br> D: A decisão foi baseada em Unidades de Ação Facial específicas. Aqui estão os mapas de calor (heatmaps) detalhando as regiões do rosto e um relatório explicativo automático. |
| > fornecer feedback de especialista | U: Avaliei o relatório explicativo e concordo com a análise, ela bate com a suspeita clínica. Vou registrar a validação. <br><br> D: Feedback clínico registrado com sucesso. Agradeço, isso ajudará no aprendizado e refinamento do modelo biométrico. |
 
---
 
## 3. Mapa de Objetivos
 
```mermaid
flowchart TD
    A(["Realizar diagnóstico de TEA\nde forma ágil, objetiva e transparente"])
 
    A --> B(["Reduzir a subjetividade\nna triagem clínica"])
    A --> C(["Diminuir a carga cognitiva\ne o tempo de análise"])
    A --> D(["Auditar e confiar na decisão\ncomputacional — Evitar a Caixa Preta"])
    A --> E(["Acompanhar evolução\ndo paciente"])
 
    B --> B1["Quantificação de microexpressões\nfaciais invisíveis ao olho humano\nvia EfficientNet-B0"]
    C --> C1["Automação do upload de\nvídeos/imagens e retorno\ninstantâneo do score probabilístico"]
    D --> D1["IA Explicável (XAI) com\nheatmaps Grad-CAM++ e\nrelatórios em linguagem natural"]
    E --> E1["Análise temporal com\nhistórico de predições\npassadas do paciente"]
 
    style A fill:#2E4B7A,color:#fff,stroke:#1a2f4f
    style B fill:#3A6EA5,color:#fff,stroke:#2E4B7A
    style C fill:#3A6EA5,color:#fff,stroke:#2E4B7A
    style D fill:#3A6EA5,color:#fff,stroke:#2E4B7A
    style E fill:#3A6EA5,color:#fff,stroke:#2E4B7A
    style B1 fill:#EAF2FB,color:#1a2f4f,stroke:#3A6EA5
    style C1 fill:#EAF2FB,color:#1a2f4f,stroke:#3A6EA5
    style D1 fill:#EAF2FB,color:#1a2f4f,stroke:#3A6EA5
    style E1 fill:#EAF2FB,color:#1a2f4f,stroke:#3A6EA5
```
 
---
 
# 4. Esquema Conceitual de Signos (Ampliado e Consolidado)

## Avaliação de Paciente (A)

Envio de dados clínicos para predição da Inteligência Artificial e retorno dos mecanismos de explicabilidade (XAI).

---

| Signo | Origem / Observações | Tipo de Conteúdo | Restrição sobre o Conteúdo | Valor Default | Prevenção (PP/PA/AL) e Recuperação (RA/CE) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Nome do Paciente** | Domínio / Identifica a criança triada | Texto | Não pode ser nulo | — | **PP:** Asterisco indicando campo obrigatório.<br><br>**RA:** Sistema destaca o campo em vermelho e descreve o erro ao usuário. |
| **Arquivos de Imagem** | Domínio / Material biométrico utilizado pela rede neural | Upload de arquivo | Apenas formatos `.jpg` e `.png`; campo obrigatório | — | **PA:** Sistema impede seleção de formatos incompatíveis no sistema operacional.<br><br>**CE:** Caso o arquivo esteja corrompido, exibir mensagem: *“Arquivo danificado. Envie novamente.”* |
| **Data da Sessão Clínica** | Domínio / Controle temporal da análise | Data | Deve ser menor ou igual à data atual | Data atual | **PA:** Calendário bloqueia seleção de datas futuras. |
| **Status de Processamento** | Sistema / Visibilidade do estado da inferência via GPU | Visual / Texto dinâmico | Estados permitidos: `{Enviando, Detectando Face, Processando IA}` | “Aguardando imagem” | **PP/AL:** Barra de progresso dinâmica evita que o usuário interprete o sistema como travado durante processamento pesado. |
| **Alerta de Qualidade da Imagem** | Sistema / Validação do motor de Visão Computacional | Texto / Modal | Exibido apenas quando o MediaPipe não detecta malha facial frontal | — | **PA:** Sistema impede processamento em GPU caso a face seja inválida.<br><br>**RA:** Exibir mensagem: *“Face não detectada. Envie imagem com melhor iluminação e rosto frontal.”* |
| **Score de Predição e Confiança** | Sistema (IA) / Resultado principal do EfficientNet-B0 | Visual / Texto | Classes possíveis: `{Autista, Não-Autista}`.<br>Confiança: `{Alta, Média, Baixa}` | — | **AL:** Uso de cores semafóricas (Verde, Amarelo e Vermelho) para percepção clínica rápida. |
| **Mapa de Calor (Heatmap)** | Sistema (XAI) / Grad-CAM++ destacando regiões faciais relevantes | Imagem sobreposta | Renderizado apenas após inferência bem-sucedida | — | **PP:** Tooltip (“?”) explicando significado clínico das cores quentes e frias. |
| **Gráfico de Contribuição Regional** | Sistema (XAI) / Quantificação anatômica das ativações | Gráfico de barras | Soma dos percentuais deve ser ≤ 100% | — | **AL:** Ordenação hierárquica do maior percentual para o menor, agilizando leitura clínica. |
| **Relatório Explicativo** | Sistema (XAI) / Tradução da lógica algorítmica para linguagem clínica | Texto gerado automaticamente | Não pode conter códigos técnicos ou jargões computacionais | — | **AL:** Inclusão de aviso de isenção de responsabilidade médica no rodapé do relatório. |
| **Feedback de Concordância** | Aplicação / Validação clínica para Aprendizado Ativo | Seleção simples | Conjunto fixo: `{Confirmar Predição, Corrigir Predição}` | — | **PA:** Botão permanece inativo até que o relatório XAI seja completamente renderizado, garantindo leitura mínima antes do envio do feedback e reduzindo risco de *Data Poisoning*. |

---

## Legenda das Estratégias de Prevenção e Recuperação

| Sigla | Significado |
| :--- | :--- |
| **PP** | Prevenção Primária |
| **PA** | Prevenção por Ação do Sistema |
| **AL** | Alerta ao Usuário |
| **RA** | Recuperação Assistida |
| **CE** | Correção de Erro |