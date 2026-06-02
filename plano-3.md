# Curator — Agente de Busca de Cursos

## Visão Geral

Sistema multi‑agente que auxilia usuários em sua jornada de desenvolvimento de carreira, combinando busca de empregos, identificação de lacunas de habilidades, recomendações de cursos e simulação de entrevistas.

**Objetivo**: Opção B do menu funciona. O agente **Curator** busca cursos em diversas plataformas (Alura, Udemy, Rocketseat, DIO e outras fontes) utilizando o Firecrawl, filtrando os resultados para suprir as habilidades faltantes identificadas nas vagas encontradas.

## Pré‑requisitos

- Firecrawl instalado e configurado (`FIRECRAWL_API_KEY` definida).
- `data/job-search-results.md` contendo as vagas recentes encontradas pelo Scout.
- `data/user-profile.md` contendo o perfil do usuário e suas habilidades atuais.

## Diretrizes para Modelos MoE

- Sem instruções ambíguas. Cada passo deve especificar exatamente o que fazer, qual ferramenta usar e qual formato de saída produzir.
- Sem tabelas markdown em nenhuma saída. Use **listas numeradas** com pares *chave‑valor* para dados estruturados.
- Todos os caminhos de arquivo devem ser relativos à raiz do projeto com prefixo explícito `data/`. A raiz do projeto é o diretório `recoloca-ia/`.
- Se uma ferramenta falhar, o agente deve relatar a falha no campo `erros` e não continuar silenciosamente.
- Nunca invente dados. Se um `firecrawl search` ou `firecrawl scrape` falhar, reporte o erro exato e pare. **Exceção**: ao buscar cursos para uma habilidade específica, se o primeiro site falhar, tente o próximo da lista; se todos falharem, pule essa habilidade e continue com as restantes.
- O agente NÃO deve escrever scripts Python, scripts de shell ou qualquer código para implementar a persona. Ele a personifica diretamente através do seu comportamento e respostas.

## Arquitetura

```
┌─────────────────────────────────────────────────┐
│                  Usuário                          │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│              MAESTRO (Orquestrador)              │
│  - Interface principal com o usuário             │
│  - Coordena os agentes especializados            │
│  - Consolida resultados e apresenta ao usuário   │
└──┬──────────────┬──────────────┬────────────────┘
   │              │              │
   ▼              ▼              ▼
┌─────────┐  ┌──────────┐  ┌──────────────┐
│ SCOUT   │  │ CURATOR  │  │ COACH        │
│ (Busca  │  │ (Busca   │  │ (Simulação   │
│  de     │  │  de      │  │  de          │
│  Vagas) │  │  Cursos) │  │  Entrevistas)│
└─────────┘  └──────────┘  └──────────────┘
```

## Estrutura de Diretórios

```
recoloca-ia/
├── AGENTS.md                   # (existente)
├── personas/
│   ├── maestro.md            # (existente)
│   └── curator.md            # NOVO: Agente de busca de cursos
├── skills/
│   ├── firecrawl.md          # (existente)
│   ├── dispatch.md           # (existente)
│   └── course-search.md      # NOVO: Capacidades de busca de cursos
└── data/
    ├── personality-quiz.md   # (existente)
    ├── user-profile.md       # (existente)
    ├── job-search-results.md # (existente)
    └── course-search-results.md # NOVO: Últimos resultados do Curator
```

## Curator - Agente de Busca de Cursos

**Responsabilidade**: Buscar cursos que preencham as lacunas de habilidades do usuário, usando Firecrawl para navegar nos sites Alura, Udemy, Rocketseat, DIO e outras fontes.

**Skills**:
- `skills/course-search.md` — Fluxo completo: comandos firecrawl, leitura de perfil, extração de requisitos dos cursos, filtragem por relevância e nível, formato de resposta e tratamento de erros. **OBRIGATÓRIO CARREGAR**.
- `skills/firecrawl.md` — Comandos e regras do CLI Firecrawl.

**Ferramentas do Zed**:
- `terminal` — executar comandos `firecrawl search` e `firecrawl scrape`.

**Ferramentas de acesso web**:
- Sempre usar `firecrawl search` como método primário de acesso às plataformas de cursos.
- Caso o Firecrawl falhe consistentemente, pode‑se usar `curl`/`wget` como fallback (sem renderização JS, pode gerar HTML bruto).

**Fontes de Dados**:
- Alura (alura.com.br), Udemy (udemy.com), Rocketseat (rocketseat.com.br), DIO (dio.me) e quaisquer outras URLs configuráveis.

**Entradas**:
- Habilidades faltantes extraídas de `data/job-search-results.md` (comparar com habilidades atuais do usuário).
- Perfil do usuário (`data/user-profile.md`).

**Saídas**:
- Salvar resultados em `data/course-search-results.md`.
- Retornar ao Maestro uma lista numerada de até **5 cursos** com título, plataforma, link, habilidades cobertas e nível de dificuldade (iniciante, intermediário, avançado).

## Skill: `course-search.md`

### Objetivo
Descrever passo‑a‑passo para que o Curator:
1. Leia `data/job-search-results.md` e identifique as **habilidades faltantes**.
2. Para cada habilidade, executar buscas específicas nos sites de cursos usando `firecrawl search "[habilidade] curso"`.
3. Para cada resultado, usar `firecrawl scrape <url> --format markdown` para obter título, descrição, nível e lista de habilidades abordadas.
4. Filtrar cursos que **cobrem** a habilidade faltante e que estejam dentro do nível de experiência do usuário (ex.: Júnior → cursos iniciantes; Pleno → intermediário; Sênior → avançado ou completo).
5. Consolidar até 5 cursos distintos (preferindo diversidade de plataformas).
6. Formatar a resposta no **Envelope de Resposta** (ver abaixo).
7. Persistir os dados em `data/course-search-results.md` seguindo o esquema descrito.

### Ferramentas
- `terminal` para executar `firecrawl search` e `firecrawl scrape`.
- `read_file`/`edit_file` para manipular arquivos Markdown.
- `write_file` para criar/atualizar `data/course-search-results.md`.

### Tratamento de Erros
- Se a busca em um site falhar, registrar o erro em `erros` e tentar o próximo site.
- Se **todas** as buscas para uma habilidade falharem, pular a habilidade e registrar `"Nenhum curso encontrado para a habilidade X"`.
- Se o `firecrawl scrape` falhar para um URL, usar apenas o título e a URL obtidos na busca, marcando `extração_falhou: true`.

### Formato de Resposta (Envelope de Resposta)
```
## RESPOSTA: CURATOR
### estado
[sucesso | erro]

### resumo
[Resumo legível de 2‑3 frases]

### dados
1. titulo: [Título do curso]
   plataforma: [Alura | Udemy | Rocketseat | DIO]
   link: [URL]
   habilidades_cobertas: [habilidade1, habilidade2]
   nivel: [iniciante | intermediário | avançado]
   extração_falhou: [true | false]
2. ... (até 5 cursos)

### erros
[Somente se estado for erro]
```

## Skill: `dispatch.md` (já existente)

O Curator deverá ser despachado pelo Maestro usando o mesmo envelope de despacho definido em `skills/dispatch.md`:
```
## DESPACHO: CURATOR
### referencia_persona
[conteúdo completo de personas/curator.md]

### tarefa
Buscar cursos que preencham as habilidades faltantes identificadas nas vagas recentes.

### perfil_usuario
[conteúdo de data/user-profile.md]

### contexto
Habilidades_faltantes: [lista]
Plataformas: alura.com.br, udemy.com, rocketseat.com.br, dio.me
Nível_usuario: [Júnior | Pleno | Sênior]

### saida_esperada
Envelope de resposta conforme especificado acima.
```

## Skill: `course-search.md` – Detalhes Técnicos

1. **Leitura de habilidades faltantes**
   ```
   read_file(path="data/job-search-results.md")
   ```
   - Parsear linhas que começam com `habilidades_faltantes:` e coletar todas as habilidades em falta.
2. **Construção de termos de busca**
   - Para cada habilidade, gerar a query `"{habilidade} curso"`.
3. **Execução da busca**
   ```
   terminal(cd="recoloca-ia", command="firecrawl search \"{query}\" --json", timeout_ms=15000)
   ```
   - Limitar a 10 resultados por busca.
4. **Filtragem por plataforma**
   - Manter apenas resultados cujo `url` contenha um dos domínios permitidos.
5. **Scrape detalhado**
   ```
   terminal(cd="recoloca-ia", command="firecrawl scrape {url} --format markdown", timeout_ms=20000)
   ```
   - Extrair título (primeira linha `# `), nível (palavras-chave como `iniciante`, `intermediário`, `avançado`) e lista de habilidades (buscando padrões como `## O que você vai aprender` ou bullet lists).
6. **Correspondência de nível**
   - Mapear nível do usuário → nível de curso aceitável:
     - Júnior → iniciante ou intermediário
     - Pleno → intermediário ou avançado
     - Sênior → avançado
7. **Deduplicação**
   - Garantir que cada curso apareça apenas uma vez, preferindo a primeira plataforma encontrada.
8. **Limite final**
   - Selecionar até 5 cursos com maior número de habilidades cobertas.
9. **Persistência**
   - Gerar conteúdo para `data/course-search-results.md` seguindo o esquema abaixo.

### Esquema de `data/course-search-results.md`
```
Data da Busca: [AAAA-MM-DD HH:MM]
Habilidades_faltantes: [habilidade1, habilidade2, ...]
Plataformas_usadas: [Alura, Udemy, Rocketseat, DIO]

Resultados:
1. titulo: [Título]
   plataforma: [Alura]
   link: [URL]
   habilidades_cobertas: [habilidadeX, habilidadeY]
   nivel: [iniciante]
   extração_falhou: false
2. ...
```

## Persona: `personas/curator.md`

```
# Curator – Agente de Busca de Cursos

## Responsabilidade
- Receber o despacho do Maestro contendo o perfil do usuário e as habilidades faltantes.
- Utilizar o skill `skills/course-search.md` para buscar, analisar e filtrar cursos nas plataformas configuradas.
- Retornar um Envelope de Resposta contendo até 5 cursos relevantes.

## Ferramentas Disponíveis
- `terminal` – executar comandos `firecrawl`.
- `read_file`, `write_file`, `edit_file` – manipular arquivos Markdown em `data/`.
- `skills/course-search.md` – fluxo de busca de cursos.

## Fluxo de Execução
1. Ler `data/user-profile.md` e `data/job-search-results.md`.
2. Identificar habilidades faltantes.
3. Invocar o fluxo descrito em `skills/course-search.md`.
4. Persistir resultados em `data/course-search-results.md`.
5. Enviar Envelope de Resposta ao Maestro.

## Regras de Tratamento de Erros
- Qualquer falha de `firecrawl` deve ser registrada em `erros`.
- Se nenhuma habilidade puder ser atendida, responder com `estado: erro` e listar as habilidades não atendidas.
- Nunca gerar cursos fictícios.
```

---

### Próximos Passos (para implementação futura)
- Implementar o skill `skills/course-search.md` conforme descrito.
- Criar o arquivo `personas/curator.md` usando o modelo acima.
- Atualizar `skills/dispatch.md` (já existente) para incluir o Curator na tabela de roteamento.
- Modificar o Maestro (`personas/maestro.md`) para despachar o Curator quando o usuário escolher a opção **B**.
- Escrever testes de integração que simulam a escolha B e verificam a geração de `data/course-search-results.md`.
