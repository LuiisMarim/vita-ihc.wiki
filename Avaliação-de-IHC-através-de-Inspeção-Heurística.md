<html>
<body>

<h3>Avaliação de IHC através de inspeção HEURÍSTICA (Violações)</h3>
<p>Para esta inspeção, a equipe adotou uma tabela de declaração padronizada para documentar as violações, incorporando os critérios de risco técnico, carga cognitiva e impacto clínico.</p>
<p><strong>Tabela de Declaração de Violação Padrão da Equipe (VITA)</strong></p>
#Avaliação de IHC através de Inspeção Heurística (Violações)

A avaliação heurística do sistema VITA foi conduzida com base nas heurísticas clássicas de usabilidade de Nielsen, considerando o contexto crítico de uso médico, os princípios de Engenharia Semiótica e os riscos associados à Inteligência Artificial aplicada à saúde.

As inspeções focaram:
- prevenção de erros;
- redução da carga cognitiva;
- interpretabilidade da IA (XAI);
- segurança da informação;
- e coerência do fluxo clínico.

---

# Avaliador 1 — Luis Augusto M Marim

| ID | Heurística Violada | Erro Encontrado | Localização | Severidade | Justificativa e Recomendação de Solução | Print da Tela |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| 01 | **10. Ajuda e Documentação** | O gráfico de barras não informa claramente que representa contribuição percentual anatômica. | Tela 2 — Análise XAI | **2 (Simples)** | **Justificativa:** O profissional demora para compreender a semântica do gráfico, aumentando a carga cognitiva durante a interpretação clínica.<br><br>**Solução:** Inserir subtítulo descritivo e ícone de ajuda (“?”) com tooltip explicativo sobre leitura do gráfico regional. | ![grafico_contri_regional](https://github.com/LuiisMarim/vita-ihc/blob/main/contribuicao_regional.png) |

---

# Avaliadora 2 — Stella de Oliveira Correia

| ID | Heurística Violada | Erro Encontrado | Localização | Severidade | Justificativa e Recomendação de Solução | Print da Tela |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| 02 | **2. Compatibilidade entre Sistema e Mundo Real** | Uso de nomenclaturas ambíguas (“Básica”, “Detalhada”, “Técnica”) no relatório. | Tela 3 — Relatório | **2 (Simples)** | **Justificativa:** O termo “Técnica” não corresponde ao modelo mental médico e gera interpretação equivocada sobre o conteúdo da aba.<br><br>**Solução:** Alterar os rótulos para “Resumida”, “Completa” e “Técnica (Engenharia de IA)”. | ![explicacao_vita](https://github.com/LuiisMarim/vita-ihc/blob/main/explicacao_vita.png) |


---

# Consolidação da Avaliação Heurística

A inspeção evidenciou que os principais riscos de usabilidade concentram-se em:
- clareza da Inteligência Artificial Explicável (XAI);
- e coerência do fluxo conversacional.


As recomendações propostas priorizam:
- redução da carga cognitiva;
- reforço semiótico dos signos;
- e fortalecimento da confiança do profissional na interação com a IA.

<hr>
<h3>INDICAÇÃO DE BOAS PRÁTICAS DE HEURÍSTICA - HEURÍSTICAS NÃO VIOLADAS</h3>
---

Certifique-se também de atualizar a seção de "Boas Práticas" no seu repositório, incluindo recortes da interface real que atestem o cumprimento daquelas diretrizes
. Substituir declarações puramente textuais por avaliações baseadas em prints de tela é o que converte um ensaio metodológico em uma documentação verdadeira de engenharia de software.

---
> *(Exercício Didático: Conforme orientação metodológica, a avaliação heurística no mercado foca apenas em violações. A seção a seguir serve para fins de aprendizado, ilustrando 10 exemplos concretos no sistema VITA onde a equipe [Luis e Stella] aplicou corretamente os princípios de IHC).*

### 1. Visibilidade do status do sistema
Quando o médico seleciona **"Nova Análise"** e realiza o *upload* da imagem de uma criança, o sistema exibe imediatamente uma barra de progresso sutil, garantindo ao usuário a resposta de que o envio e o redimensionamento estão sendo executados sem congelar a aplicação.

![Visibilidade do status](https://github.com/LuiisMarim/vita-ihc/blob/main/1_heuristica.png?raw=true)

---

### 2. Compatibilidade entre sistema e mundo real
No lugar de mostrar códigos de saída da Rede Neural Convolucional, o VITA gera o **Relatório em Linguagem Natural**. Ele utiliza o jargão médico familiar aos neuropsicólogos, como *"padrões atípicos de contato visual"* e detalha contribuições anatômicas, traduzindo as ativações algorítmicas do XAI diretamente para a linguagem clínica.

![Compatibilidade](https://github.com/LuiisMarim/vita-ihc/blob/main/2_heuristica.png?raw=true)

---

### 3. Controle e liberdade para o usuário
Ao final da análise, a Dra. Helena não é obrigada a salvar um resultado equivocado. O módulo *Human-in-the-loop* garante a ela liberdade para usar o botão **"Não, errou"**, atuando como saída de emergência para casos em que ela discorda da IA.

![Controle e liberdade](https://github.com/LuiisMarim/vita-ihc/blob/main/3_heuristica.png?raw=true)

---

### 4. Consistência e padrões
O sistema emprega consistência visual baseada em convenções do mundo real na geração dos Mapas de Calor (*Heatmaps*), utilizando as cores universais vermelho e amarelo ("quentes") para representar as áreas de maior atenção do modelo, em harmonia com padrões visuais térmicos comuns em aplicações de saúde e visão computacional.

![Consistência e padrões](https://github.com/LuiisMarim/vita-ihc/blob/main/4_heuristica.png?raw=true)

---

### 5. Prevenção de erros
O algoritmo de pré-processamento previne erros na camada de entrada do EfficientNet-B0 ao atuar passivamente nos bastidores: quando a imagem é enviada, o sistema automaticamente redimensiona a foto para **224x224 pixels** e normaliza as cores (estatísticas ImageNet), impedindo que fotos em tamanhos variados quebrem a rede neural.

---

### 6. Reconhecimento em lugar de lembrança
A interface do *dashboard* é hierárquica e unificada. O Score de Predição, a imagem com o Mapa de Calor (Grad-CAM++) sobreposto à face e o gráfico quantitativo de Contribuição Regional da malha facial (MediaPipe) aparecem na mesma tela. Isso evita que o médico tenha que memorizar resultados técnicos ou navegar entre múltiplas abas para cruzar dados anatômicos.

![Reconhecimento em vez de lembrança](https://github.com/LuiisMarim/vita-ihc/blob/main/6_heuristica.png?raw=true)

---

### 7. Ajuda e documentação
A seção de *Relatório em Linguagem Natural* age como documentação **in loco**. Sem que o médico precise sair da tela e ler manuais técnicos complexos sobre o MediaPipe ou EfficientNet, a própria ferramenta explica de forma clara *o porquê* do resultado:

> "A alta atenção na região dos olhos sugere que o modelo identificou padrões relevantes no contato visual (...). A região da boca apresentou alta relevância, indicando que padrões de expressão oral e sorriso foram determinantes".