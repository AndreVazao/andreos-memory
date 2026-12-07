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
- Focused PR Validation #1079 — os dois jobs (regressões afetadas e digest gate) concluídos com sucesso na última consulta; o workflow estava em finalização.
- Windows Executable Build #730 — em execução, fase de instalação de dependências na última consulta.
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
