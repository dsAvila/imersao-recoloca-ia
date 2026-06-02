# Job Search Skill

## Objetivo
Implementar o fluxo completo de busca de vagas de emprego usando **Firecrawl**, analisar as descrições e gerar um envelope de resposta compatível com o protocolo de despacho definido em `skills/dispatch.md`.

## Ferramentas Utilizadas
- **terminal** – para executar os comandos CLI do Firecrawl (`firecrawl search` e `firecrawl scrape`).
- **read_file** – para ler `data/user-profile.md` e obter os parâmetros de busca.
- **write_file** – opcional, caso seja necessário registrar logs ou depuração (não usado no fluxo padrão).

## Passo a Passo
1. **Carregar perfil do usuário**
   ```
   read_file(path="recoloca-ia/data/user-profile.md")
   ```
   Extrair os seguintes campos (case‑insensitive):
   - `Área de interesse`
   - `Localização`
   - `Nível de experiência`
   - `Habilidades atuais` (lista separada por vírgulas)
2. **Construir a query de busca**
   ```
   query = "vagas {area} {localizacao}"
   ```
   Substituir `{area}` e `{localizacao}` pelos valores do perfil.
3. **Executar busca agregada**
   ```
   terminal(cd="recoloca-ia", command="firecrawl search \"{query}\" --json", timeout_ms=30000)
   ```
   - O comando devolve JSON contendo, para cada resultado, ao menos `url`, `title` e `description`.
   - Se o comando falhar, capturar a saída de erro e retornar um envelope de resposta com `estado: erro` e campo `erros` contendo a mensagem.
4. **Selecionar até 5 resultados**
   - Ordenar os resultados conforme a ordem retornada pelo Firecrawl.
   - Limitar a lista a no máximo 5 itens.
5. **Obter detalhes da vaga**
   Para cada URL selecionada executar:
   ```
   terminal(cd="recoloca-ia", command="firecrawl scrape {url} --format markdown", timeout_ms=30000)
   ```
   - Se a extração falhar, usar o `title` e `description` já disponíveis e registrar a falha no campo `erros` da vaga.
6. **Extrair informações da vaga**
   - **Título**: usar `title` do resultado ou o primeiro cabeçalho do markdown obtido.
   - **Empresa**: tentar inferir a partir da URL (ex.: `linkedin.com/jobs/view/empresa‑nome-...`) ou do título. Se não for possível, deixar como `Desconhecida`.
   - **Localização**: procurar padrões de cidade/estado ou a palavra `Remoto` dentro da descrição.
   - **Habilidades requeridas**: identificar listas ou frases que contenham palavras‑chave de habilidades (ex.: "necessário conhecimento em Python, SQL"). Uma abordagem simples é buscar todas as palavras que aparecem nas `Habilidades atuais` do usuário e também quaisquer outras palavras em caixa‑alta ou seguidas de vírgulas. Para fins de protótipo, basta coletar todas as palavras separadas por vírgulas encontradas após termos como "requisitos", "necessário", "conhecimentos".
7. **Correspondência de habilidades**
   - Normalizar ambas as listas (minúsculas, trim).
   - `habilidades_correspondentes` = interseção entre habilidades requeridas e habilidades atuais.
   - `habilidades_faltantes` = diferença (requeridas – atuais).
   - `contagem_correspondencia` = "{X} de {Y} habilidades correspondem" onde X = tamanho da interseção e Y = tamanho da lista de requeridas.
8. **Filtragem por nível de experiência**
   - Se a descrição da vaga mencionar explicitamente "Júnior", "Pleno" ou "Sênior", comparar com o nível do usuário.
   - Manter vagas que coincidam; caso nenhuma coincidência exista, incluir vagas de nível adjacente e anotar a discrepância no campo `erros` da vaga.
9. **Montar o Envelope de Resposta**
   ```
   ## RESPOSTA: SCOUT
   ### estado
   sucesso

   ### resumo
   Foram encontradas {N} vagas que correspondem ao seu perfil.

   ### dados
   1. titulo: <título>
      empresa: <empresa>
      localizacao: <localização>
      link: <url>
      habilidades_correspondentes: <lista>
      habilidades_faltantes: <lista>
      contagem_correspondencia: <X de Y>
   2. ... (até 5)

   ### erros
   <lista de erros, se houver>
   ```
   - Se houver qualquer erro crítico (por exemplo, a busca inteira falhou), usar `estado: erro` e colocar a mensagem no campo `erros`.

## Tratamento de Erros
- **Falha no comando `firecrawl search`**: capturar a mensagem de erro e retornar envelope com `estado: erro`.
- **Falha no `firecrawl scrape` de uma URL**: registrar a falha na vaga individual, usar título/descrição da busca e continuar.
- **JSON inválido**: tentar analisar novamente; se continuar falhando, abortar com `estado: erro`.
- **Timeout**: definir `timeout_ms=30000` (30 s) para cada chamada; se exceder, tratar como falha.

## Saída Esperada
O agente que consome esta skill (Scout) deve receber o envelope acima e enviá‑lo ao Maestro via `spawn_agent`. O Maestro então armazenará o conteúdo em `data/job-search-results.md` e apresentará as vagas ao usuário.
