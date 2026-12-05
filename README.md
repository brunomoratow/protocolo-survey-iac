# Material Suplementar — Protocolo Experimental de Survey em IAC

Este repositório reúne os artefatos suplementares referentes ao artigo "Protocolo Experimental para Avaliação de um Modelo de Recomendação de Parcerias e Fomento em Engenharia de Software", desenvolvido no âmbito do Programa de Pós-Graduação em Engenharia da Computação (PPGEC) da Escola Politécnica de Pernambuco — Universidade de Pernambuco (UPE).

- **Autor:** Bruno Morato da Costa Ribeiro (`brunomc.ribeiro@upe.br`)
- **Orientador:** Prof. Dr. Wylliams Barbosa Santos
- **Disciplina:** Engenharia de Software Experimental (2026.2)


# Visão Geral do Estudo

O estudo apresenta um protocolo experimental de *survey* para investigar as práticas de prospecção de editais de fomento e mapear os fatores operacionais, burocráticos e conceituais que levam à não submissão ou desistência de propostas em Colaborações Indústria-Academia-Governo (IAC) na área de Engenharia de Software.

O protocolo busca responder a quatro Questões de Pesquisa (RQs):
- **RQ1 (Mecanismos de Prospecção):** Como pesquisadores, discentes e profissionais da indústria realizam a prospecção de editais e oportunidades de financiamento em P&D?
- **RQ2 (Barreiras de Submissão e Desistência):** Quais são os principais fatores operacionais, burocráticos e conceituais que levam à não submissão ou desistência de propostas de parcerias e editais de P&D?
- **RQ3 (Assimetria de Informação e Experiência):** De que forma o histórico prévio de submissões em agências de fomento (ex.: FACEPE, CNPq, FINEP, EMBRAPII) influencia a percepção de dificuldade na elaboração de propostas?
- **RQ4 (Requisitos para Recomendação Inteligente):** Quais funcionalidades e informações são percebidas como essenciais pelos atores do ecossistema para alimentar um recomendador inteligente de parceiros e editais?

# Estrutura do Repositório

> *(Ajuste os nomes abaixo conforme os arquivos enviados ao repositório)*

- `README.md` — Documentação geral do material suplementar.
- `LICENSE` — Licença de uso e compartilhamento do material.
- `instrumento/` — Cópia em PDF do formulário estruturado no Google Forms com as 3 respostas coletadas durante a etapa de avaliação piloto do instrumento (*"Práticas e Barreiras na Prospecção de Editais e Parcerias de P&D"*).

# Estrutura do Instrumento (*Survey*)

O questionário foi projetado para preenchimento em **3 a 4 minutos** e está organizado em **3 seções encadeadas**:
1. **Seção 1 – Perfil e Experiência do Respondente:** Caracterização da atuação profissional (Academia, Indústria e Governo/ICTs), tempo de experiência na área e histórico prévio de análise/submissão em chamadas de fomento (FACEPE, CNPq, FINEP, EMBRAPII, RNP).
2. **Seção 2 – Práticas de Prospecção e Barreiras de Desistência:** Mapeamento dos canais de descoberta de editais, frequência de busca, avaliação quantitativa em escala Likert (1 a 5) de 7 fatores de desistência e identificação do motivo principal de desistência no passado.
3. **Seção 3 – Fatores de Engajamento e Relato Qualitativo:** Fatores determinantes para adesão a propostas de P&D e relatos dissertativos sobre experiências reais de desistência em editais.

# Avaliação Piloto

Antes da aplicação em larga escala, o instrumento passou por uma avaliação piloto com um painel de **3 especialistas**:
1. 1 docente e pesquisador do Centro de Informática da UFPE (CIn-UFPE);
2. 1 pesquisadora Doutora em Engenharia de Computação especialista em IAC;
3. 1 pesquisador Doutorando em fase final de tese focado em IAC.

**Principais resultados:**
- Tempo médio de preenchimento aferido entre **3 e 5 minutos**;
- Validação de usabilidade técnica em desktop e dispositivos móveis;
- Refinamento e reestruturação de **2 itens da escala Likert na Seção 2**, eliminando ambiguidades entre prazos de editais e critérios formais de elegibilidade.

# Plano de Análise Prevista

Os dados da coleta principal serão analisados por abordagem mista (*quali-quanti*):
- **Análise Quantitativa:** Estatística descritiva (frequências absolutas/percentuais, modas e medianas) adequada a dados categóricos e ordinais, com estratificação por histórico de submissões para mitigar viés de inexperiência.
- **Análise Qualitativa:** Análise Temática de Conteúdo das respostas abertas da Seção 3 para elicitação de requisitos e regras de negócio do recomendador inteligente.
