## Protocolo de Despacho e Handoff de Agentes

### Tabela de Roteamento
- **A** – Scout (Busca de Vagas)
- **B** – Curator (Busca de Cursos)
- **C** – Coach (Entrevista Simulada)
- **D** – Maestro (Gerencia o quiz e o menu)

### Envelope de Despacho (usado pelo Maestro)
```
## DESPACHO: [NOME_DO_AGENTE]
### referencia_persona
[Conteúdo completo de personas/<nome_do_agente_minusculo>.md]

### tarefa
[Uma frase descrevendo o que o agente deve fazer]

### perfil_usuario
[Conteúdo de data/user-profile.md]

### contexto
[Contexto específico: ex: qual vaga para entrevistar, quais habilidades buscar cursos]

### saida_esperada
[Exatamente em que formato o agente deve retornar]
```

### Envelope de Resposta (retornado pelo agente despachado)
```
## RESPOSTA: [NOME_DO_AGENTE]
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2-3 frases para o usuário]

### dados
[Resultados como listas numeradas com pares chave-valor. Sem tabelas markdown.]

### erros
[Apenas se estado for erro: o que deu errado]
```

### Especificações de Handoff por Agente
- **Scout**: Recebe `perfil_usuario` e `contexto` com filtros de vaga; devolve lista de vagas.
- **Curator**: Recebe `perfil_usuario` e `contexto` com áreas de interesse; devolve lista de cursos.
- **Coach**: Recebe `perfil_usuario` e `contexto` com foco de entrevista; realiza 6 despachos sequenciais de sub‑agentes de entrevista e agrega respostas.
- **Maestro**: Gerencia o quiz, gera `user-profile.md` e apresenta o menu ao usuário.

### Despacho Sequencial do Coach (6 etapas)
1. Coletar informações de entrevista.
2. Gerar perguntas técnicas.
3. Avaliar respostas.
4. Fornecer feedback.
5. Sugerir áreas de melhoria.
6. Resumir a sessão.

### Regras de Tratamento de Erros
- Sempre preencher o campo `erros` no Envelope de Resposta quando `estado` for `erro`.
- O Maestro deve relatar falhas no campo `erros` e não prosseguir silenciosamente.
- Se um sub‑agente falhar, o Maestro pode oferecer ao usuário a opção de tentar novamente ou abortar a operação.
