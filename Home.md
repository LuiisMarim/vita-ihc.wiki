# 🧠 VITA — Visual Intelligence for Trait Analysis

Bem-vindo à documentação oficial do **VITA**, uma plataforma inteligente de **apoio à triagem precoce do Transtorno do Espectro Autista (TEA)** baseada em **Visão Computacional, Deep Learning e Inteligência Artificial Explicável (XAI)**.

Esta Wiki reúne **conceitos, decisões de projeto, fundamentos técnicos e aspectos de IHC** que orientaram o desenvolvimento do sistema.

---

## 📚 Navegação da Wiki

* 📖 [**Análise de concorrência**](https://github.com/LuiisMarim/vita-ihc/wiki/An%C3%A1lise-de-concorr%C3%AAncia)
* 👤 [**Persona**](https://github.com/LuiisMarim/vita-ihc/wiki/Personas)
* 🔍 [**Cenário de Análise/Problema**](https://github.com/LuiisMarim/vita-ihc/wiki/Cen%C3%A1rio-de-An%C3%A1lise-Problema)
* ✏️ [**Análise de Tarefas**](https://github.com/LuiisMarim/vita-ihc/wiki/Modelagem-de-Tarefas)
* 🖥️ [**Interface**](https://github.com/LuiisMarim/vita-ihc/wiki/Interface)
* 🛟 [**Coleta de dados**](https://github.com/LuiisMarim/vita-ihc/wiki/Coleta-de-Dados)
* ©️ [**Ciclo de vida da engenharia de usabilidade**](https://github.com/LuiisMarim/vita-ihc/wiki/Ciclo-de-Vida)
* ➰ [**Modelo Conceitual** ](https://github.com/LuiisMarim/vita-ihc/wiki//Modelo-conceitual)
* 💬 [**MoLic**](https://github.com/LuiisMarim/vita-ihc/wiki/MoLic)
* 📋 [**Planejamento de Atividades**](https://github.com/LuiisMarim/vita-ihc/wiki/Planejamento-de-Avalia%C3%A7%C3%A3o)
* 🔍 [**Avaliação de IHC através de Inspeção Heurística**](https://github.com/LuiisMarim/vita-ihc/wiki/Avalia%C3%A7%C3%A3o-de-IHC-atrav%C3%A9s-de-Inspe%C3%A7%C3%A3o-Heur%C3%ADstica)
* 🖱️ [**Avaliação de Usabilidade baseado em Observação do Usuário**](https://github.com/LuiisMarim/vita-ihc/wiki/Avalia%C3%A7%C3%A3o-de-Usabilidade-baseado-em-Observa%C3%A7%C3%A3o-do-Usu%C3%A1rio)

---

## 📌 Visão Geral

O **VITA** foi projetado para atuar como um **Sistema de Apoio à Decisão Clínica**, auxiliando especialistas por meio da **análise automatizada de microexpressões faciais**.

O sistema busca solucionar dois problemas centrais dos métodos tradicionais:

* **Alta subjetividade**
* **Longo tempo de triagem**

Por meio de modelos de aprendizado profundo aliados à **IA explicável**, o VITA entrega **predições transparentes, auditáveis e não intrusivas**, sempre mantendo o profissional como responsável pela decisão final.

---

## Título Original do TCC
**Instrumento analítico de microexpressões faciais para o diagnóstico de TEA**

---

## 🎯 Objetivo do Projeto

Engenheirar e entregar uma ferramenta computacional capaz de:

* Auxiliar na **detecção precoce do TEA**
* Automatizar a análise de expressões faciais sutis (Unidades de Ação Facial)
* Reduzir o tempo de triagem clínica
* Fornecer **explicações claras** sobre cada decisão da IA

> O VITA **não substitui o diagnóstico clínico**, atuando como uma **segunda opinião tecnológica**.

---

## 👥 Público-Alvo

O sistema é direcionado a:

* Psicólogos
* Psiquiatras
* Neuropediatras
* Profissionais envolvidos na triagem e diagnóstico do TEA

O VITA foi concebido para ser utilizado em **ambientes clínicos**, como consultórios e centros de triagem.

---

## Desenvolvimento de Interface
Sim. Está previsto o desenvolvimento de uma interface de usuário (*Frontend*) utilizando **React** com **TypeScript**, garantindo uma aplicação web acessível, modular e escalável para os profissionais da saúde.

---

## 💡 Interface - Benefícios Principais

Ao utilizar o VITA, o usuário obtém:

* **Objetividade:** quantificação de microexpressões faciais invisíveis à observação humana direta
* **Agilidade:** triagem mais rápida em comparação a protocolos tradicionais (ex.: ADOS, ADI-R)
* **Confiabilidade:** explicações visuais e textuais das decisões do modelo (XAI)
* **Não intrusividade:** análise baseada apenas em imagens faciais

---

## 🖥️ Funcionalidades do Sistema

O VITA disponibiliza uma interface analítica composta por:

1. **Upload e processamento de imagens faciais**
2. **Score de predição probabilístico** (TEA / Não-TEA)
3. **Mapas de calor (Heatmaps)** indicando regiões faciais relevantes
4. **Análise biométrica regional** (olhos, boca, nariz, etc.)
5. **Relatórios explicativos automáticos** em linguagem natural
6. **Feedback do especialista**, permitindo validação e aprendizado contínuo do modelo
7. **Análise temporal de imagens**, permitindo verificar o histórico em tempo das predições de seu paciente
---

## 🧠 Tecnologias Empregadas

O projeto utiliza uma stack alinhada ao estado da arte atual:

* **Frontend:** React + TypeScript
* **Backend:** API REST
* **Deep Learning:**

  * EfficientNet-B0
  * Transfer Learning e Fine-Tuning
  * AdamW, OneCycleLR, Focal Loss
  * MixUp, CutMix, Label Smoothing
* **Visão Computacional & XAI:**

  * MediaPipe
  * Grad-CAM++
* **Infraestrutura:** GPUs NVIDIA

---

## 🏥 Contexto de Uso (IHC)

* O sistema foi concebido para atuar em cenários de atendimento, nos quais fatores como carga cognitiva, tempo limitado, fadiga e subjetividade podem impactar a qualidade e a consistência da avaliação clínica.

* Nesse contexto, o VITA é utilizado em consultórios, clínicas especializadas ou centros de triagem como uma ferramenta complementar à prática profissional.

---

## Produto Final
O produto final consiste em um **Sistema de Apoio à Decisão Clínica (CDSS)** desenvolvido como aplicação web.

A plataforma integrará recursos de **Inteligência Artificial Explicável (XAI)** para oferecer aos especialistas:

- Upload e processamento de imagens faciais;
- Scores de predição;
- Mapas de calor (*Heatmaps*);
- Quantificação biométrica regional;
- Relatórios automáticos em linguagem natural.

O objetivo é auxiliar na triagem não intrusiva do Transtorno do Espectro Autista (TEA), promovendo maior apoio analítico ao processo clínico.

---

## 👨‍🎓 Autores

* **Luis Marim** — RA: 22.224.018-6
* **Stella Correia** — RA: 22.125.082-2

**Orientador:**
Prof. Dr. Isaac Jesus da Silva

---
