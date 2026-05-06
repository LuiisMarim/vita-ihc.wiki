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


<hr>
<h3>2) Lista de Instrumentos e sua modelagem para o VITA</h3>
<p>Para a execução deste planejamento, os instrumentos citados deverão ser modelados com especificidades do ecossistema médico e de engenharia do VITA:</p>
<p><strong>1) Termo de Consentimento Livre e Esclarecido (TCLE)</strong></p>
<ul>
<li><strong>Foco VITA:</strong> Além das cláusulas padrão de desistência e gravação de áudio/tela, o TCLE deve garantir ao profissional de saúde a confidencialidade de sua participação e assegurar que as imagens biométricas faciais exibidas no teste possuem consentimento prévio para uso em pesquisa acadêmica, mitigando ameaças de <em>Information Disclosure</em> (Vazamento de Dados).</li>
</ul>
<p><strong>2) Questionários (Pré e Pós-teste)</strong></p>
<ul>
<li><strong>Questionário de Perfil (Pré-teste):</strong> Mapear a familiaridade do médico com o uso de IA e ferramentas digitais de diagnóstico (para separar usuários novatos dos experientes).</li>
<li><strong>Questionário/Entrevista (Pós-teste):</strong> Focado na percepção de "Transparência" (<em>Trustworthiness</em>). Perguntas como: <em>"As áreas destacadas no mapa de calor fazem sentido biológico para você?"</em> ou <em>"A ferramenta poderia gerar um viés no seu laudo tradicional?"</em>.</li>
</ul>
<p><strong>3) Tabela de Observação</strong></p>
<ul>
<li><strong>Foco VITA:</strong> Uma planilha para o moderador anotar atritos nas tarefas críticas modeladas (HTA/GOMS). A tabela deve conter colunas para: <em>Número da Tarefa, Sucesso/Falha, Tempo Gasto e Observações Cognitivas</em>.</li>
<li><strong>Tarefas a observar:</strong> (1) Submeter imagem facial para análise; (2) Inspecionar o gráfico de contribuição regional anatômica (olhos, boca, nariz); (3) Utilizar os botões de <em>Confirmar/Corrigir Predição</em>.</li>
</ul>
<p><strong>4) Formulário de Avaliação Heurística</strong></p>
<ul>
<li><strong>Foco VITA:</strong> Uma matriz padronizada contendo: <em>Heurística Violada, Descrição do Erro, Local na Interface, Nível de Gravidade (0 a 4) e Recomendação de Solução</em>.</li>
<li><em>Exemplo de uso:</em> Caso o sistema não exiba uma barra de progresso durante a extração de características faciais pelo MediaPipe, o especialista registrará a violação da heurística de <strong>"Visibilidade do estado do sistema"</strong>, com gravidade alta, pois no ambiente clínico, demoras sem <em>feedback</em> podem fazer o usuário abandonar a ferramenta imaginando que ela travou.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>