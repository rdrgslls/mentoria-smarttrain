# MentorIA SmartTrain

**Plataforma de onboarding e capacitação de colaboradores de instituições de ensino: protótipo navegável, versão 0.1**

🔗 **Acesse o protótipo:** https://rdrgslls.github.io/mentoria-smarttrain/

Funciona direto no navegador, no computador ou no celular. Não precisa instalar nada nem fazer cadastro.

---

## Sobre o projeto

Novos colaboradores de secretarias, coordenações pedagógicas e setores financeiros escolares costumam aprender o sistema de gestão por meio de um treinamento igual para todos e da ajuda de colegas. Isso prolonga a adaptação e gera chamados de suporte sobre procedimentos que já estão documentados.

O **MentorIA SmartTrain** propõe outro caminho:

1. **Diagnóstico inicial:** o colaborador informa setor, experiência e domínio de cada processo.
2. **Trilha com motivo explícito:** os módulos aparecem na ordem do que a pessoa ainda não domina, e cada um mostra por que foi indicado.
3. **Assistente sobre a base oficial:** responde a partir do conteúdo das trilhas e indica a fonte.
4. **Reforço e alerta:** quem erra a avaliação recebe um reforço na hora. Depois de duas tentativas sem sucesso, o gestor recebe um alerta, sem acesso às notas individuais.

Este repositório reúne o produto tecnológico do Trabalho de Conclusão de Curso da **Especialização em Projetos em Inteligência Artificial da Universidade Federal do Amapá (UNIFAP)**.

| | |
|---|---|
| **Autor** | Rodrigo Souza Sales |
| **Orientador** | Prof. Dr. Adolfo Francesco de Oliveira Colares |
| **Nível de maturidade** | TRL 3 (prova de conceito) |
| **Ano** | 2026 |

---

## O que o protótipo faz (versão 0.1)

| Funcionalidade | Como funciona nesta versão |
|---|---|
| Diagnóstico | Questionário sobre setor, experiência com sistemas de gestão e domínio de cada processo (nunca fiz, já fiz com ajuda, faço sozinho) |
| Trilha personalizada | Tabela de decisão: o que a pessoa nunca fez vem primeiro, o que fez com ajuda vem em seguida e o que já faz sozinha vira revisão opcional |
| Conteúdo | 13 módulos de exemplo para secretaria, coordenação pedagógica e financeiro |
| Avaliação e reforço | 3 questões por módulo. Com menos de 2 acertos, aparece um bloco de reforço |
| Alerta ao gestor | Depois de 2 tentativas sem sucesso no mesmo módulo, o painel do gestor mostra o alerta com o módulo e o motivo |
| Assistente | Busca lexical (TF-IDF com similaridade de cosseno) no conteúdo das trilhas, com indicação da fonte |
| Painel do gestor | Progresso da equipe, alertas, módulos com mais dificuldade e perguntas que o assistente não respondeu |

### Roteiro sugerido para conhecer o protótipo

1. Em **Minha trilha**, preencha o diagnóstico e gere a trilha. Veja o motivo de cada módulo.
2. Abra um módulo e faça a avaliação errando de propósito: o **reforço** aparece.
3. Erre de novo e abra o **Painel do gestor**: seu nome aparece com o **alerta**.
4. Clique em **Tirar uma dúvida** e pergunte, por exemplo, "Como faço a rematrícula dos alunos?".
5. Use **Recomeçar** para testar outro perfil.

---

## Limitações conhecidas

Esta é uma prova de conceito. Os componentes de IA mais avançados fazem parte da arquitetura-alvo e ainda **não** estão implementados.

- **O assistente busca por palavras, não por significado.** Na verificação funcional, com 20 perguntas, ele encontrou o módulo certo em 10 das 17 perguntas sobre temas presentes na base e **não recusou nenhuma** das 3 perguntas fora dela. Exemplo: uma pergunta sobre "nota fiscal" é respondida com o módulo de lançamento de notas.
- **A trilha e o reforço seguem regras fixas**, não um modelo treinado.
- **Os colegas e números do painel do gestor são dados de exemplo.**
- **O conteúdo dos módulos é genérico** e não corresponde a um sistema de gestão específico.

---

## Privacidade

- O protótipo **não envia dados para nenhum servidor**. Tudo o que você digita fica salvo apenas no seu navegador (`localStorage`).
- Não há cadastro, login, cookies de rastreamento nem coleta de dados.
- Para começar de novo, use o botão **Recomeçar**. Para apagar tudo, limpe os dados do site nas configurações do navegador.
- Não digite dados reais de alunos ou responsáveis nas perguntas ao assistente.

---

## Arquitetura-alvo (próximas versões)

| Componente | Versão 0.1 (este repositório) | Arquitetura-alvo |
|---|---|---|
| Interface | HTML, CSS e JavaScript em página única | Aplicação web responsiva (React) |
| Trilha | Tabela de decisão | Filtragem baseada em conteúdo e, com histórico, colaborativa |
| Assistente | Busca lexical TF-IDF | Geração aumentada por recuperação (RAG) com embeddings multilíngues e pgvector, com limiar de recusa calibrado |
| Acompanhamento | Regras fixas de reforço e alerta | Regras explicáveis e, com dados suficientes, modelo preditivo |
| Dados | Navegador (`localStorage`) | PostgreSQL com pseudonimização e filtro que mascara dados pessoais antes de qualquer envio a um serviço externo |

### Próximos passos

1. **Versão 0.2:** recuperação semântica com limiar de recusa e filtro de dados pessoais.
2. **Avaliação formativa** com 6 a 10 profissionais de secretaria e financeiro (tarefas observadas e escala SUS).
3. **Piloto** em escolas parceiras, após aprovação em Comitê de Ética em Pesquisa.

---

## Como rodar localmente

O protótipo é um único arquivo, sem dependências:

1. Baixe o repositório (**Code → Download ZIP**) ou clone:
   ```bash
   git clone https://github.com/rdrgslls/mentoria-smarttrain.git
   ```
2. Abra o arquivo `index.html` no navegador.

---

## Uso de IA generativa no desenvolvimento

O código do protótipo foi gerado com apoio de ferramenta de IA generativa (Claude, da Anthropic), a partir das especificações e regras de negócio definidas pelo autor, que revisou todo o conteúdo.

---

## Como citar

SALES, R. S.; COLARES, A. F. O. **Inteligência artificial no onboarding de colaboradores de instituições de ensino**: protótipo e protocolo de avaliação da plataforma MentorIA SmartTrain. 2026. Artigo científico integrante do Trabalho de Conclusão de Curso (Especialização em Projetos em Inteligência Artificial) – Universidade Federal do Amapá, Macapá, 2026.

---

## Contato

Dúvidas e sugestões: abra uma [issue](https://github.com/rdrgslls/mentoria-smarttrain/issues) neste repositório.
