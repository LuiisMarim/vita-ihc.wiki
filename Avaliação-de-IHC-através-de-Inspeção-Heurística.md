<html>
<body>

<h3>Avaliação de IHC através de inspeção HEURÍSTICA (Violações)</h3>
<p>Para esta inspeção, a equipe adotou uma tabela de declaração padronizada para documentar as violações, incorporando os critérios de risco técnico, carga cognitiva e impacto clínico.</p>
<p><strong>Tabela de Declaração de Violação Padrão da Equipe (VITA)</strong></p>
# Avaliação de IHC através de Inspeção Heurística (Violações)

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
| 01 | **5. Prevenção de Erros** | O sistema permite enviar o formulário de feedback sem que nenhuma classe seja selecionada. | Tela 4 — Feedback | **4 (Catastrófico)** | **Justificativa:** Viola a segurança lógica do modelo. O envio vazio causa *Data Poisoning* no módulo de Aprendizado Ativo, degradando o retreinamento da IA.<br><br>**Solução:** O botão “Enviar” deve permanecer desabilitado e visualmente inativo até que uma classe seja explicitamente selecionada. | `![Print Tela 4 - Botão de Envio Habilitado Vazio](imagens/tela4-erro-feedback.png)` |
| 02 | **5. Prevenção de Erros** | O campo obrigatório “Nome do Paciente” possui baixa visibilidade, utilizando apenas um pequeno asterisco. | Tela 1 — Upload | **3 (Grave)** | **Justificativa:** O usuário tenta avançar sem preencher o campo obrigatório, gerando interrupções no fluxo e frustração operacional. Falhas na identificação do paciente comprometem rastreabilidade clínica.<br><br>**Solução:** Adicionar badge textual vermelho “Obrigatório” próximo ao campo e reforçar feedback visual. | `![Print Tela 1 - Asterisco Pequeno](imagens/tela1-erro-obrig.png)` |
| 03 | **10. Ajuda e Documentação** | O gráfico de barras não informa claramente que representa contribuição percentual anatômica. | Tela 2 — Análise XAI | **2 (Simples)** | **Justificativa:** O profissional demora para compreender a semântica do gráfico, aumentando a carga cognitiva durante a interpretação clínica.<br><br>**Solução:** Inserir subtítulo descritivo e ícone de ajuda (“?”) com tooltip explicativo sobre leitura do gráfico regional. | `![Print Tela 2 - Gráfico Sem Título](imagens/tela2-erro-grafico.png)` |

---

# Avaliadora 2 — Stella de Oliveira Correia

| ID | Heurística Violada | Erro Encontrado | Localização | Severidade | Justificativa e Recomendação de Solução | Print da Tela |
| :--- | :--- | :--- | :--- | :---: | :--- | :--- |
| 04 | **5. Prevenção de Erros** | O menu permite acessar a aba “Relatórios” sem que o upload e a análise tenham sido executados. | Navegação Geral | **3 (Grave)** | **Justificativa:** Quebra o fluxo linear da triagem clínica e permite acesso a estados vazios do sistema, prejudicando a compreensão operacional.<br><br>**Solução:** As etapas futuras devem permanecer visualmente bloqueadas até que as anteriores sejam concluídas. | `![Print Menu - Abas Ativas Incorretamente](imagens/nav-erro-abas.png)` |
| 05 | **2. Compatibilidade entre Sistema e Mundo Real** | Uso de nomenclaturas ambíguas (“Básica”, “Detalhada”, “Técnica”) no relatório. | Tela 3 — Relatório | **2 (Simples)** | **Justificativa:** O termo “Técnica” não corresponde ao modelo mental médico e gera interpretação equivocada sobre o conteúdo da aba.<br><br>**Solução:** Alterar os rótulos para “Resumida”, “Completa” e “Técnica (Engenharia de IA)”. | `![Print Tela 3 - Rótulos Ambíguos](imagens/tela3-erro-rotulo.png)` |
| 06 | **6. Reconhecimento em vez de Memorização** | O aviso de feedback opcional possui baixo contraste visual. | Tela 4 — Feedback | **1 (Cosmético)** | **Justificativa:** O usuário pode não perceber imediatamente que a ação é opcional, aumentando dúvida cognitiva durante a interação.<br><br>**Solução:** Utilizar ícone informativo (“i”) e aumentar contraste e saturação visual do texto “Opcional”. | `![Print Tela 4 - Aviso Opcional Sem Destaque](imagens/tela4-erro-opcional.png)` |

---

# Consolidação da Avaliação Heurística

A inspeção evidenciou que os principais riscos de usabilidade concentram-se em:
- prevenção de erros críticos;
- clareza da Inteligência Artificial Explicável (XAI);
- rastreabilidade clínica;
- e coerência do fluxo conversacional.

As violações classificadas como graves ou catastróficas estão diretamente associadas:
- à segurança do Aprendizado Ativo;
- ao risco de *Data Poisoning*;
- e à possibilidade de interpretações clínicas equivocadas.

As recomendações propostas priorizam:
- redução da carga cognitiva;
- reforço semiótico dos signos;
- prevenção de estados inválidos;
- e fortalecimento da confiança do profissional na interação com a IA.

<hr>
<h3>INDICAÇÃO DE BOAS PRÁTICAS DE HEURÍSTICA - HEURÍSTICAS NÃO VIOLADAS</h3>
---

Certifique-se também de atualizar a seção de "Boas Práticas" no seu repositório, incluindo recortes da interface real que atestem o cumprimento daquelas diretrizes
. Substituir declarações puramente textuais por avaliações baseadas em prints de tela é o que converte um ensaio metodológico em uma documentação verdadeira de engenharia de software.

---
<p><em>(Exercício Didático: Conforme orientação metodológica, a avaliação heurística no mercado foca apenas em violações. A seção a seguir serve para fins de aprendizado, ilustrando 10 exemplos concretos no sistema VITA onde a equipe [Luis e Stella] aplicou corretamente os princípios de IHC)</em>.</p>
<p><strong>1. Visibilidade do status do sistema:</strong>
Quando o médico seleciona "Nova Análise" e realiza o <em>upload</em> da imagem de uma criança, o sistema exibe imediatamente uma barra de progresso sutil, garantindo ao usuário a resposta de que o envio e o redimensionamento estão sendo executados sem congelar a aplicação.</p>
<p><strong>2. Compatibilidade entre sistema e mundo real:</strong>
No lugar de mostrar códigos de saída da Rede Neural Convolucional, o VITA gera o "Relatório em Linguagem Natural". Ele utiliza o jargão médico familiar aos neuropsicólogos, como <em>"padrões atípicos de contato visual"</em> e detalha contribuições anatômicas, traduzindo as ativações algorítmicas do XAI diretamente para a linguagem clínica.</p>
<p><strong>3. Controle e liberdade para o usuário:</strong>
Ao final da análise, a Dra. Helena não é obrigada a salvar um resultado equivocado. O módulo <em>Human-in-the-loop</em> garante a ela liberdade para usar o botão "Corrigir Predição", atuando como saída de emergência para casos em que ela discorda da IA.</p>
<p><strong>4. Consistência e padrões:</strong>
O sistema emprega consistência visual baseada em convenções do mundo real na geração dos Mapas de Calor (<em>Heatmaps</em>), utilizando as cores universais vermelho e amarelo ("quentes") para representar as áreas de maior atenção do modelo, em harmonia com padrões visuais térmicos comuns em aplicações de saúde e visão computacional.</p>
<p><strong>5. Prevenção de erros:</strong>
O algoritmo de pré-processamento previne erros na camada de entrada do EfficientNet-B0 ao atuar passivamente nos bastidores: quando a imagem é enviada, o sistema automaticamente redimensiona a foto para 224x224 pixels e normaliza as cores (estatísticas ImageNet), impedindo que fotos em tamanhos variados quebrem a rede neural.</p>
<p><strong>6. Reconhecimento em lugar de lembrança:</strong>
A interface do <em>dashboard</em> é hierárquica e unificada. O Score de Predição, a imagem com o Mapa de Calor (Grad-CAM++) sobreposto à face e o gráfico quantitativo de Contribuição Regional da malha facial (MediaPipe) aparecem na mesma tela. Isso evita que o médico tenha que memorizar resultados técnicos ou navegar entre múltiplas abas para cruzar dados anatômicos.</p>
<p><strong>7. Flexibilidade e eficiência de uso (Aceleradores):</strong>
O sistema atende eficientemente a usuários distintos (flexibilidade). Para o Pediatra de linha de frente atuando em consultas de 15 minutos, a interface fornece rapidamente o <em>Score de Predição</em> simples (Alta/Baixa confiança) como um acelerador de triagem. Para o especialista (Neuropsicólogo), oferece detalhes profundos da quantificação percentual de cada Unidade de Ação Facial (FAU).</p>
<p><strong>8. Projeto minimalista e estético:</strong>
O <em>dashboard</em> de leitura do exame mantém um design minimalista contendo apenas unidades extra de informação vitais. Não há elementos irrelevantes na tela de resultados competindo pela atenção; tudo se resume a três pilares limpos: Decisão Rápida, XAI Visual e Quantificação em barras.</p>
<p><strong>9. Auxiliar usuários a reconhecer, diagnosticar e recuperar erros:</strong>
Ao incorporar o sistema <em>Human-in-the-loop</em>, o próprio ecossistema VITA ajuda a corrigir erros de diagnóstico algorítmico da IA. Se o sistema erra (falso positivo), o usuário diagnostica clinicamente a falha visual no mapa de calor e recupera o processo usando o botão de <em>Feedback</em> para corrigir o modelo retreinando-o.</p>
<p><strong>10. Ajuda e documentação:</strong>
A seção de <em>Relatório em Linguagem Natural</em> age como documentação in-loco. Sem que o médico precise sair da tela e ler manuais técnicos complexos sobre o MediaPipe ou EfficientNet, a própria ferramenta explica de forma clara <em>o porquê</em> do resultado: <em>"A alta atenção na região dos olhos sugere que o modelo identificou padrões relevantes no contato visual (...). A região da boca apresentou alta relevância, indicando que padrões de expressão oral e sorriso foram determinantes"</em>.</p></body></html><!--EndFragment-->
</body>
</html>