Luis Marim - 22.224.018-6
Stella Correia - 22.125.082-2


<strong>VITA</strong> <strong>V</strong>isual <strong>I</strong>ntelligence for <strong>T</strong>rait <strong>A</strong>nalysis

O uso de técnicas de visão computacional e aprendizado de máquina pode contribuir como ferramenta de apoio ao diagnóstico do Transtorno do Espectro Autista (TEA), por meio da análise de microexpressões faciais

Prof. Dr. Isaac Jesus da Silva

*4) Previsto desenvolver Interface?*
(*X*) Sim ( ) Não


O objetivo é engenheirar e entregar o *VITA, uma ferramenta computacional robusta para auxiliar na **detecção precoce do Transtorno do Espectro Autista (TEA). O sistema visa resolver o gargalo de subjetividade e demora dos métodos clínicos tradicionais através da análise automatizada de expressões faciais. A meta técnica é conectar a alta precisão do *Deep Learning com a transparência da Inteligência Artificial Explicável (XAI), provendo um diagnóstico assistido que é não intrusivo, escalável e auditável,


*6) Qual o produto final?*
O produto é o *VITA (Vision-based Intelligent Trace Analyzer). Trata-se de uma **plataforma de suporte à decisão clínica* ponta a ponta. O software recebe imagens faciais e entrega um pacote diagnóstico completo: classificação probabilística (autista/não-autista), mapas de calor visuais, gráficos quantitativos de relevância anatômica e relatórios textuais explicativos gerados automaticamente.


*7) Quem é o usuário final deste produto?*
O público-alvo primário são *especialistas envolvidos na triagem e diagnóstico do TEA*. O sistema é projetado para atuar como uma "segunda opinião" tecnológica objetiva para dar suporte a esses especialistas.

*8) O que o usuário recebe de benefício ao usar esse produto?*
Ao adotar o VITA, o usuário obtém *Eficiência Operacional e Segurança Clínica*:
*   *Objetividade:* Elimina a subjetividade inerente a questionários e observações humanas, quantificando expressões sutis (Unidades de Ação Facial) invisíveis a olho nu,.
*   *Agilidade:* Busca reduzir drasticamente o tempo de triagem comparado a métodos como ADOS ou ADI-R, permitindo intervenções mais rápidas.

*   *Confiabilidade (White-box AI):* Diferente de "caixas-pretas", o usuário recebe uma explicação visual e textual do porquê da decisão (ex: "o modelo focou 35.9% na boca"), aumentando a confiança na ferramenta,.
*   *Não Intrusividade:* Diagnóstico via imagem, sem necessidade de sensores físicos (eletrodos) ou exames caros (fMRI).


*9) Quais as funcionalidades da ferramenta (visão do usuário)?*
O VITA oferece um dashboard analítico com as seguintes features:
1.  *Upload e Análise:* Interface para envio de imagens para processamento imediato.
2.  *Score de Predição:* Visualização da probabilidade com métricas de confiança (Alta/Média/Baixa),.
3.  *Inspeção Visual (Heatmaps):* Visualização de mapas de calor sobre a face do paciente, indicando onde a IA "olhou" para tomar a decisão,.
4.  *Análise Biométrica Regional:* Gráficos de barras detalhando a contribuição percentual de cada área (olhos, boca, nariz) na inferência,.
5.  *Relatório Inteligente:* Geração automática de um laudo em linguagem natural explicando os achados técnicos,.
6.  *Feedback Loop:* Funcionalidade para o especialista corrigir ou validar a predição, o que retroalimenta o sistema para aprendizado contínuo (Active Learning).


*10) Quais tecnologias e ferramentas computacionais que pretendem usar neste projeto (TCC)?*
O projeto utiliza uma stack tecnológica moderna focada em performance e manutenibilidade:
*   *Frontend:* React com TypeScript (para robustez e modularidade),.
*   *Arquitetura de Backend/Orquestração:* API REST.
*   *Core de IA/Deep Learning:*
    *   *Modelo:* EfficientNet-B0 (pelo equilíbrio entre precisão e custo computacional).
    *   *Treinamento:* Transfer Learning (ImageNet) e Fine-Tuning.
    *   *Otimização:* AdamW, OneCycleLR e Focal Loss (para lidar com desbalanceamento de classes).
    *   *Regularização Avançada:* MixUp, CutMix, Label Smoothing e Stochastic Depth,.
*   *Computer Vision & XAI:*
    *   *MediaPipe:* Para extração de malha facial e segmentação anatômica.
    *   *Grad-CAM++:* Para geração de mapas de explicabilidade.
*   *Infraestrutura de Treinamento:* GPU's NVIDIA.

*11) Qual é o contexto de uso dessa aplicação?*
O contexto de uso é de *Triagem Assistida em Ambiente Clínico* (Sistema de Apoio à Decisão).
Segundo conceitos de IHC, a aplicação se insere em um cenário onde o *erro humano e a fadiga* podem prejudicar o diagnóstico. O VITA entra como uma ferramenta de suporte em consultórios ou centros de triagem, onde o profissional utiliza o sistema para obter uma pré-avaliação rápida e fundamentada antes de prosseguir com testes clínicos longos. O contexto exige alta *transparência* (por isso o XAI) para que o médico mantenha o controle da decisão final, usando o software para validar hipóteses e priorizar casos,,.