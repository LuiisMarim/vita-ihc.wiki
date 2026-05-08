<html>
<body>

<h3>Avaliação de IHC através de inspeção HEURÍSTICA (Violações)</h3>
<p>Para esta inspeção, a equipe adotou uma tabela de declaração padronizada para documentar as violações, incorporando os critérios de risco técnico, carga cognitiva e impacto clínico.</p>
<p><strong>Tabela de Declaração de Violação Padrão da Equipe (VITA)</strong></p>

ID | Heurística Violada | Erro Encontrado | Localização | Severidade | Justificativa e Recomendação de Solução | Print
-- | -- | -- | -- | -- | -- | --
01 | 5. Prevenção de erros | O sistema permite que o usuário (médico) clique nas opções de feedback e envie o formulário em branco para o módulo de Aprendizado Ativo (Active Learning). | Painel de Feedback Loop (Rodapé da Tela de Resultados) | 4 (Catastrófico) | Do ponto de vista de Segurança e Engenharia, isso gera risco altíssimo de Data Poisoning (envenenamento de dados), degradando a acurácia do modelo EfficientNet-B0 nos retreinamentos futuros. Solução: Implementar validação forçada; o botão de envio só deve ser habilitado após a seleção explícita da classe real do paciente. |[[PRINT DA TELA DE FEEDBACK]](https://github.com/LuiisMarim/vita-ihc/wiki/Avalia%C3%A7%C3%A3o-de-IHC-atrav%C3%A9s-de-Inspe%C3%A7%C3%A3o-Heur%C3%ADstica/_edit)
02 | 1. Visibilidade do status do sistema | Ausência de uma estimativa de tempo ou barra de progresso detalhada e textual durante a etapa de extração de features e geração do Grad-CAM++. | Tela de Processamento de Imagem (Inferência) | 3 (Grave) | O processamento via GPU pode levar alguns segundos. Sem feedback contínuo ("Detectando face...", "Gerando mapa..."), o usuário pode achar que a aplicação travou. Solução: Implementar barra de progresso responsiva refletindo os passos do backend. | [[PRINT DA TELA: Ícone de carregamento estático ("spinner") sem indicativo textual de progresso]](https://github.com/LuiisMarim/vita-ihc/blob/main/upload.png)
<hr>
<h3>INDICAÇÃO DE BOAS PRÁTICAS DE HEURÍSTICA - HEURÍSTICAS NÃO VIOLADAS</h3>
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