# Diagramas MoLIC

## 🎯 Cenário 1 — Triagem de TEA

```mermaid
flowchart LR

    I((Início))
    S1((Aguardando solicitação))
    S2((Aguardando arquivos))
    S3((Processando dados))
    S4((Exibindo resultado))
    F((Fim))

    U1[U: Solicitar triagem]
    D1[D: Solicitar imagens]
    U2[U: Enviar arquivos]
    D2[D: Validar arquivos]
    D3[D: Processar dados]
    D4[D: Exibir score de TEA]

    I --> S1 --> U1 --> D1 --> S2 --> U2 --> D2 --> S3 --> D3 --> S4 --> D4 --> F

    E1{{Breakdown: Arquivo inválido}}
    E2{{Breakdown: Arquivo não enviado}}

    U2 --> E1
    E1 --> D1

    U1 --> E2
    E2 --> S1
```

---

## 🎯 Cenário 2 — Explicabilidade e Feedback

```mermaid
flowchart LR

    I((Início - Resultado disponível))
    S1((Aguardando explicação))
    S2((Gerando explicação))
    S3((Exibindo explicação))
    S4((Aguardando avaliação))
    S5((Registrando feedback))
    F((Fim))

    U1[U: Solicitar explicação]
    D1[D: Gerar explicações]
    D2[D: Exibir heatmaps]
    D3[D: Exibir relatório]

    U2[U: Comparar com avaliação]
    U3[U: Registrar feedback]

    D4[D: Armazenar feedback]

    I --> S1 --> U1 --> S2 --> D1 --> S3 --> D2 --> D3 --> S4 --> U2 --> U3 --> S5 --> D4 --> F

    E1{{Breakdown: Falha na explicação}}

    D1 --> E1
    E1 --> S2
```

---

O sistema foi modelado em dois MoLIC distintos pois representa duas conversas diferentes: uma orientada à execução (predição) e outra à negociação de significado (explicabilidade)
