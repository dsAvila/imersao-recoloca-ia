# Skill: course-search.md

## Objetivo
Descrever passo‑a‑passo para que o Curator:
1. Leia `data/job-search-results.md` e identifique as **habilidades faltantes**.
2. Para cada habilidade, executar buscas específicas nos sites de cursos usando `firecrawl search "[habilidade] curso"`.
3. Para cada resultado, usar `firecrawl scrape <url> --format markdown` para obter título, descrição, nível e lista de habilidades abordadas.
4. Filtrar cursos que **cobrem** a habilidade faltante e que estejam dentro do nível de experiência do usuário (ex.: Júnior → cursos iniciantes; Pleno → intermediário; Sênior → avançado ou completo).
5. Consolidar até 5 cursos distintos (preferindo diversidade de plataformas).
6. Formatar a resposta no **Envelope de Resposta** (ver abaixo).
7. Persistir os dados em `data/course-search-results.md` seguindo o esquema descrito.

## Ferramentas
- `terminal` para executar `firecrawl search` e `firecrawl scrape`.
- `read_file`/`edit_file` para manipular arquivos Markdown.
- `write_file` para criar/atualizar `data/course-search-results.md`.

## Tratamento de Erros
- Se a busca em um site falhar, registrar o erro em `erros` e tentar o próximo site.
- Se **todas** as buscas para uma habilidade falharem, pular a habilidade e registrar `"Nenhum curso encontrado para a habilidade X"`.
- Se o `firecrawl scrape` falhar para um URL, usar apenas o título e a URL obtidos na busca, marcando `extração_falhou: true`.

## Formato de Resposta (Envelope de Resposta)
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

## Detalhes Técnicos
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
   - Manter apenas resultados cujo `url` contenha um dos domínios permitidos (alura.com.br, udemy.com, rocketseat.com.br, dio.me).
5. **Scrape detalhado**
   ```
   terminal(cd="recoloca-ia", command="firecrawl scrape {url} --format markdown", timeout_ms=20000)
   ```
   - Extrair título (primeira linha `# `), nível (palavras‑chave como `iniciante`, `intermediário`, `avançado`) e lista de habilidades (buscando padrões como `## O que você vai aprender` ou bullet lists).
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