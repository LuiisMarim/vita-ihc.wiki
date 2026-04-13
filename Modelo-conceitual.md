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
 
## 4. Esquema Conceitual de Signos
 
**Avaliação de Paciente (A)** — envio de dados clínicos para predição da IA
 
| signo | origem / observações | tipo de conteúdo | restrição sobre o conteúdo | valor default | prevenção (PP/PA/AL) e recuperação (RA/CE) |
| :---- | :---- | :---- | :---- | :---- | :---- |
| + Nome do Paciente | domínio / Identifica a criança triada | texto | não pode ser nulo | — | PP: asterisco indicando campo obrigatório. <br> RA: preposto destaca o campo em vermelho descrevendo o erro. |
| + Arquivos de Imagem/Vídeo | domínio / Material biométrico para a rede neural | upload de arquivo | formatos permitidos (jpg, png, mp4) e não nulo | — | PA: sistema impede a seleção de formatos incompatíveis na janela do SO. <br> CE: se o arquivo estiver corrompido, sugere "Arquivo danificado. Faça upload da imagem novamente". |
| Data da Sessão Clínica | domínio / Para controle da análise temporal | data | deve ser menor ou igual à data atual | data atual | PA: não permite selecionar dias no futuro no calendário. |
| Feedback de Concordância | aplicação / Validação do especialista para refinar o modelo | seleção simples | conjunto fixo: {Concordo Plenamente, Concordo Parcialmente, Discordo} | — | PP: dica textual de que o preenchimento auxilia na evolução do sistema, mas é opcional. |
 