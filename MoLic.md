# MoLIC – Linguagem de Modelagem para Interação como Conversa

Para modelar a interação do sistema VITA de forma alinhada aos princípios de Interação Humano-Computador (IHC), utilizou-se a linguagem MoLIC (Modeling Language for Interaction as Conversation), representando a aplicação como um preposto conversacional entre o designer do sistema e o profissional da saúde.

O fluxo abaixo consolida toda a jornada de diagnóstico assistido em uma única estrutura comunicativa, incorporando:
- cenas de interação;
- processamento interno invisível ao usuário;
- mecanismos de recuperação de erro (*breakdowns*);
- validações de segurança biométrica;
- e o ciclo de feedback humano (*Human-in-the-loop*).

---

# MoLIC — Fluxo Principal do VITA

```mermaid
---
config:
  layout: elk
---
flowchart LR

    %% ===== PONTO DE ACESSO =====

    Inicio(("Início")):::access

    %% ===== CENA 1 =====

    Inicio --> Cena1

    Cena1(["Cena 1<br/><br/>
    Preparação e Entrada de Dados Clínicos<br/><br/>
    + Imagem do Rosto (Upload)<br/>
    - Nome/ID do Paciente<br/>
    [ Analisar Paciente ]"]):::scene

    %% ===== FALA DO USUÁRIO =====

    Cena1 -->|"U: processar imagem"| Processamento

    %% ===== CAIXA PRETA =====

    Processamento["Processamento Interno<br/><br/>
    • Pré-processamento<br/>
    • Validação Facial (MediaPipe)<br/>
    • Inferência EfficientNet-B0"]:::blackbox

    %% ===== BREAKDOWN =====

    Processamento -.->|"D: erro qualidade da imagem"| Breakdown

    Breakdown(["Breakdown<br/><br/>
    Face não detectada<br/>
    ou formato inválido"]):::breakdown

    Breakdown -.->|"U: reenviar imagem"| Cena1

    %% ===== SUCESSO =====

    Processamento -->|"D: exibir resultados XAI"| Cena2

    %% ===== CENA 2 =====

    Cena2(["Cena 2<br/><br/>
    Inspeção Diagnóstica e XAI<br/><br/>
    Score de Confiança<br/>
    Heatmap Grad-CAM++<br/>
    Gráfico Regional<br/>
    Relatório Explicativo<br/>
    [ Ir para Validação ]"]):::scene

    %% ===== TRANSIÇÃO =====

    Cena2 -->|"U: avaliar predição"| Cena3

    %% ===== CENA 3 =====

    Cena3(["Cena 3<br/><br/>
    Ciclo de Feedback e Encerramento<br/><br/>
    + Confirmar Predição<br/>
    + Corrigir Predição<br/>
    - Comentário Clínico<br/>
    [ Exportar Laudo e Encerrar ]"]):::scene

    %% ===== PONTO FINAL =====

    Cena3 -->|"U: finalizar sessão"| Fim

    Fim((("Fim"))):::access

    %% ===== ESTILOS =====

    classDef scene fill:#eef2ff,stroke:#6366f1,color:#111827,rx:25,ry:25
    classDef blackbox fill:#111827,stroke:#000000,color:#ffffff
    classDef breakdown fill:#fef2f2,stroke:#ef4444,color:#111827
    classDef access fill:#dcfce7,stroke:#22c55e,color:#111827
```

---

# MoLIC — Breakdown e Recuperação

```mermaid
---
config:
  layout: elk
---
flowchart LR

    %% ===== PONTO DE ACESSO =====

    Inicio(("Início")):::access

    %% ===== CENA 1 =====

    Inicio --> Cena1

    Cena1(["Cena 1<br/><br/>
    Entrada de Dados Clínicos<br/><br/>
    + Imagem do Rosto<br/>
    - Nome/ID do Paciente<br/>
    [ Analisar Paciente ]"]):::scene

    %% ===== FALA DO USUÁRIO =====

    Cena1 -->|"U: processar imagem"| Blackbox

    %% ===== PROCESSAMENTO =====

    Blackbox["Processamento Interno<br/><br/>
    • Validação Facial<br/>
    • MediaPipe<br/>
    • Pré-processamento"]:::blackbox

    %% ===== BREAKDOWN =====

    Blackbox -.->|"D: erro qualidade da imagem"| Breakdown

    %% ===== CENA DE RECUPERAÇÃO =====

    Breakdown(["Cena de Recuperação<br/><br/>
    Face não detectada<br/>
    ou formato inválido<br/><br/>
    [ Reenviar Imagem ]"]):::breakdown

    %% ===== RETORNO =====

    Breakdown -.->|"U: reenviar imagem"| Cena1

    %% ===== CAMINHO FELIZ =====

    Blackbox -->|"D: imagem válida"| Cena2

    %% ===== CENA 2 =====

    Cena2(["Cena 2<br/><br/>
    Resultados XAI<br/><br/>
    Score de Confiança<br/>
    Heatmap Grad-CAM++<br/>
    Gráfico Regional<br/>
    Relatório Explicativo"]):::scene

    %% ===== PONTO FINAL =====

    Cena2 -->|"U: continuar análise"| Fim

    Fim((("Fim"))):::access

    %% ===== ESTILOS =====

    classDef scene fill:#eef2ff,stroke:#6366f1,color:#111827,rx:25,ry:25
    classDef blackbox fill:#111827,stroke:#000000,color:#ffffff
    classDef breakdown fill:#fef2f2,stroke:#ef4444,color:#111827
    classDef access fill:#dcfce7,stroke:#22c55e,color:#111827
```
---

# Justificativa Semiótica e de Segurança

## Cenas e Signos

Os retângulos arredondados representam cenas conversacionais em que o médico interage diretamente com os signos do sistema.

Na Cena 2, o VITA traduz resultados matemáticos da Inteligência Artificial em elementos interpretáveis clinicamente:
- Heatmaps;
- Scores de confiança;
- gráficos anatômicos;
- e relatórios em linguagem natural.

Essa abordagem reduz a opacidade da IA e fortalece a interpretabilidade clínica (XAI).

---

## Caixa Preta de Processamento

O bloco de processamento interno representa o momento em que:
- ocorre validação biométrica da imagem;
- o MediaPipe verifica integridade facial;
- a inferência é executada na EfficientNet-B0;
- e mecanismos de segurança atuam isoladamente.

O usuário não possui interação direta nesse estágio, preservando abstração e segurança operacional.

---

## Breakdowns e Recuperação

Os caminhos tracejados representam rupturas comunicacionais (*breakdowns*).

Caso:
- a imagem esteja corrompida;
- a face não seja detectada;
- ou existam falhas estruturais no upload,

o sistema interrompe o fluxo principal e comunica explicitamente o problema ao usuário, oferecendo recuperação segura por meio do reenvio da imagem.

---

## Encerramento e Feedback Humano

Antes do encerramento da sessão, o sistema exige manifestação explícita do especialista:
- confirmação;
- correção;
- ou comentário clínico.

Esse mecanismo implementa o paradigma *Human-in-the-loop*, garantindo:
- rastreabilidade;
- auditoria;
- validação clínica humana;
- e mitigação de *Data Poisoning* em retreinamentos futuros da IA.