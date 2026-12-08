# DGM-MAT — Checkpoint de continuidade — 7 dezembro 2026

## Estado de repositório e PR

- Repositório: https://github.com/AndreVazao/DGM-MAT
- Main: `db7727d40dca5b48bc9a360826cbea32021b29d2`
- Única PR funcional aberta: [#407](https://github.com/AndreVazao/DGM-MAT/pull/407)
- Branch: `feat/post-update-runtime-start-2026-12-02`
- HEAD atual observado: `d589c6678d2be203f76fa7ac2cee419768ea7001`
- Comparação: 21 commits ahead, 0 behind; 6 ficheiros alterados.
- PR permanece aberta, Draft, mergeable, não merged.
- Nenhuma alteração à main, nenhum merge, force-push, rebase/reset ou eliminação de branches.

## Objetivo da PR #407

Após atualização Windows, iniciar o runtime full imediatamente e só reportar sucesso após readiness do service manager: loopback, identidade/instância, health, sessão autenticada, runtime running e worker da fila persistente.

O instalador preserva dados e credenciais; não agenda autostart, não abre automaticamente o cockpit e não faz desinstalação destrutiva.

## Revisão independente e correções

CodeRabbit reviu o HEAD anterior `c7552af7b5bb17f61063af0dda8934869e038349` e reportou quatro findings (dois Major, dois Minor), todos verificados diretamente:

1. Major — probe de Python sem psutil podia terminar Windows PowerShell 5.1 sob ErrorActionPreference Stop. Corrigido com Continue temporário, restore em finally e decisão pelo LASTEXITCODE.
2. Major — manifesto não existia se o arranque lançasse exceção. Corrigido gravando INSTALL-MANIFEST.json antes do probe/arranque, capturando exceções e atualizando o estado de runtime_start.
3. Minor — código de falha 3 não era propagado corretamente ao BAT. O instalador interno agora devolve 3 como saída e o wrapper captura e termina explicitamente com exit 3.
4. Minor — mensagem de sucesso assumia que o atalho de cockpit existia. Adicionado fallback de execução direta com --cockpit-only.

Commits:
- `77e39224f1646a1cdd96d7f3657705bcefb72391`
- `d9a42a6e76019b049bfc1bbb32aed6b136eaf22d`
- `8631e34141d2669edf5f71cca2fbe9b96d5ec08a`
- `182c7451feb3e5f5a62ea4fc73cca2b6f480f5b7`
- `2ed999db189c2e2f54c9d2ca263a12694bc9c98d`
- `d589c6678d2be203f76fa7ac2cee419768ea7001`

Documentação e testes atualizados para a sequência de recuperação, probe Python, propagação do código 3 e fallback do cockpit.

## CI — separar por SHA

No HEAD anterior `182c7451`:
- Focused PR Validation #1078 — SUCCESS.
- Windows Executable Build #729 — estava em execução na última consulta; não considerar resultado final.

No HEAD atual `d589c667`:
- Focused PR Validation #1079 — workflow SUCCESS; regressões afetadas e digest gate passaram.
- Windows Executable Build #730 — em execução, job build (3.12) na fase Build Executable na última consulta.
- Não existe ainda artefacto novo confirmado para o HEAD atual.
- CI verde no HEAD anterior não substitui CI no HEAD atual.

CodeRabbit review pós-correção ainda pendente; a revisão existente refere-se ao HEAD anterior.

## PC e aceitação operacional

PC-Vazao-Anjos permanece offline (última observação da supervisão 7/12: aproximadamente 485 horas). Não executar Desktop Commander enquanto offline.

Continuam sem prova local:
- API autenticada em 127.0.0.1:8181 e processos.
- Runtime, fila persistente, scheduler, auto-help e SAFE/approval.
- Missão read-only com mission_id e resultado terminal.
- Instalação, checksum independente do artefacto, backup e rollback.
- Vault e recuperação integral de conversas.
- Providers, Codex/Claude Code/FCC e DGM-HUB.

Quando o PC regressar: primeiro inspeção read-only do working tree, processos, API e segurança; confirmar ausência de missão concorrente; validar Python/psutil; descarregar artefacto e verificar ZIP e executável; backup-first; atualização autorizada; validar readiness; testar rollback. Não apagar Vault, credenciais, worktrees ou memória.

## Governação e inventário

- Issue #402 permanece aberta: proteção efetiva da main não confirmada; API de proteção não acessível à integração.
- Issue #406 permanece aberta: discrepância histórica de inventário de branches por explicar.
- A pesquisa de branches em 7/12 devolveu cinco refs visíveis: main, branch funcional #407, reports/daily-supervision-2026-12-03, reports/daily-supervision-2026-12-04 e reports/daily-supervision-2026-12-07.
- Nenhuma branch foi apagada/recriada nesta execução. A contagem atual não prova o que aconteceu historicamente aos 69 refs.

## Relatório diário

Relatório versionado: https://github.com/AndreVazao/DGM-MAT/blob/reports/daily-supervision-2026-12-07/reports/DAILY_SUPERVISION_2026-12-07.md

Foi acrescentado aditamento com os findings, correções, HEAD d589c667 e estado de CI.

## Regras permanentes de continuidade

- Manter uma única PR funcional aberta.
- Alterações pequenas, focadas e validadas no HEAD exato.
- Não fazer merge enquanto faltarem revisão independente pós-fix e aceitação Windows real.
- Não alterar main, proteção, permissões, secrets ou controlos sem autorização.
- Não declarar operacionalidade a partir de código/CI/build.
- Preservar dados, histórico, Vault, credenciais, worktrees e memória.
- Evidência acima de suposições; PC offline significa estado local não verificado.


---

## Aditamento de continuidade — 8 dezembro 2026

### Estado reconsultado no GitHub

- `main` mantém-se em `db7727d40dca5b48bc9a360826cbea32021b29d2`.
- PR #407 continua a ser a única PR funcional observada: aberta, Draft, não merged.
- Branch funcional: `feat/post-update-runtime-start-2026-12-02`.
- Após a sincronização do relatório e atualização da descrição da PR, HEAD atual: `5c11c066b3a2a9f85278c7b6f769713f2a5e9322`.
- PR: 23 commits, 7 ficheiros alterados, base main sem divergência observada no snapshot atual.
- O código funcional foi validado em `d589c6678d2be203f76fa7ac2cee419768ea7001`; commits seguintes são de documentação/supervisão. Não confundir o SHA funcional validado com o HEAD documental atual.

### CI por SHA

No commit documental `3407883afb66e355d7186c7168e780447e7f0400`:
- Focused PR Validation #1080 — SUCCESS, run `47976890963`.
- Windows Executable Build #731 — SUCCESS, run `47976890816`.

Artefacto publicado para o mesmo SHA:
- `DGM-MAT-Windows-3.12-528e049`
- Artifact ID `16130527194`
- 115528894 bytes
- Digest Actions `sha256:fd28cbeac162948d1268842a9241088fc7c145ae7e350a4c22f171483ac6d6f1`
- Criado 2026-12-08 03:16:19 UTC; expira 2027-03-08 03:11:53 UTC.
- Não descarregado nem verificado localmente; não instalado.

Depois da correção documental, foi criado HEAD `5c11c066b3a2a9f85278c7b6f769713f2a5e9322`. Os workflows correspondentes estão:
- Focused PR Validation #1081 — IN PROGRESS na última consulta; digest gate SUCCESS e job de regressões em instalação de dependências.
- Windows Executable Build #732 — IN PROGRESS na última consulta; job Python 3.12 em instalação de dependências.
- Não declarar 2/2 até conclusão no SHA exato `5c11c06`.

### Relatório e PR

- Relatório 8/12: `reports/DAILY_SUPERVISION_2026-12-08.md`, corrigido com aditamento de revalidação e artefacto.
- Commit que sincronizou o relatório: `5c11c066b3a2a9f85278c7b6f769713f2a5e9322`.
- Descrição da PR #407 atualizada para separar SHA funcional, resultados CI de `3407883`, artefacto correspondente e validação pendente do HEAD `5c11c06`.
- PR continua Draft e sem merge.

### CodeRabbit / revisão independente

A submissão CodeRabbit existente continua ancorada em `b0eff03526b9347f31e5f911f77fba6b520ee44e`, não no HEAD atual. Quatro threads antigas permanecem sem resolução formal: três outdated e uma não outdated. O código atual foi relido e os quatro fixes históricos estão presentes, mas não existe revisão independente pós-fix confirmada. A submissão anterior indicava zero revisões incluídas restantes nessa janela.

### Branches

A pesquisa paginada foi continuada usando o cursor devolvido na primeira página; a segunda página não devolveu branches adicionais. O inventário visível consultado continua a conter cinco branches:
- `main`
- `feat/post-update-runtime-start-2026-12-02`
- `reports/daily-supervision-2026-12-03`
- `reports/daily-supervision-2026-12-04`
- `reports/daily-supervision-2026-12-07`

Nenhuma branch foi apagada ou recriada. A discrepância histórica de 69 refs permanece sem explicação.

### PC e aceitação

PC-Vazao-Anjos continua offline; não foi possível fazer chamadas locais. Não foram executados comandos Desktop Commander, instalação, download/hash independente, backup, rollback, missão read-only, captura multi-IA, provider/agente ou comunicação DGM-HUB.

### Próximos passos

1. Aguardar e confirmar Focused #1081 e Windows #732 no SHA exato `5c11c06`.
2. Consultar artefacto correspondente ao HEAD atual apenas se build passar.
3. Obter revisão independente pós-fix quando quota/serviço permitir; manter comentários antigos sem resolução até revisão real.
4. Manter PR #407 Draft; não fazer merge.
5. Quando PC regressar, executar inspeção read-only antes de qualquer alteração e validar instalação, readiness, worker, backup/rollback e missão read-only.
6. Manter uma única PR funcional; sem alterações a main, permissões ou dados locais.

**Classificação:** VERIFICAÇÃO INCOMPLETA. CI no SHA anterior `3407883` passou 2/2; HEAD atual `5c11c06` ainda aguarda CI. Operacionalidade local não comprovada.


### Atualização de CI — 8 dezembro, 06:28 UTC

Após o registo anterior, a Focused PR Validation #1081 concluiu com **SUCCESS** no HEAD `5c11c066b3a2a9f85278c7b6f769713f2a5e9322` (run `48002322986`). O digest gate e as regressões afetadas passaram.

Windows Executable Build #732 (run `48002322690`) continua **IN PROGRESS** no job Build Executable. Não há ainda artefacto confirmado para `5c11c06`; o artefacto #731 continua associado apenas ao SHA anterior `3407883`.

A descrição da PR #407 foi novamente atualizada com este estado exato. PR permanece Draft, aberta e sem merge. Não criar novo commit funcional enquanto o build atual não terminar; não declarar 2/2 até sucesso do Windows #732.
