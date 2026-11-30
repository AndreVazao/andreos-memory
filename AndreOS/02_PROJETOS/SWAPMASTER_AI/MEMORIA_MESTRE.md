# SwapMaster AI — memória mestre

**Última atualização:** 2026-11-13  
**Repositório de produto:** https://github.com/AndreVazao/SwapMaster-AI  
**Repositório:** público durante desenvolvimento, por decisão explícita do André. Reavaliar passagem a privado apenas quando o produto estiver pronto e após revisão de dados, segredos, dependências e histórico Git.  
**Memória persistente:** este documento vive no AndreOS Memory; o código e documentação técnica do produto vivem no repositório SwapMaster-AI.

## Objetivo

Aplicação desktop Windows, modular e extensível, para apoiar o planeamento de swaps de motores de combustão, elétricos e híbridos e conversões EV. Deve cruzar dimensões, interfaces, pontos de fixação, transmissão, requisitos auxiliares e dados com proveniência; apoiar medições e importação de digitalizações 3D; e produzir documentação e CAD preliminar com revisão humana.

Idioma inicial: Português (Portugal), com arquitetura preparada para localização.

## Regras de engenharia e segurança

- Nunca declarar compatibilidade física apenas por dimensões externas.
- Distinguir sempre dados confirmados, documentados, estimados e desconhecidos.
- Preservar fonte, método de medição, unidades, incerteza e revisão de cada dado.
- Bloquear conclusões positivas quando faltam dados críticos.
- Apoios, adaptadores, caixas de bateria e interfaces estruturais são safety-critical.
- CAD futuro deve estar marcado **PRELIMINAR — NÃO FABRICAR — REQUER VALIDAÇÃO DE ENGENHARIA** até existir revisão técnica independente.
- IA pode propor alterações, mas não pode aplicá-las sem diff legível e aprovação explícita do André.
- Não prometer homologação, segurança estrutural ou prontidão de fabrico sem evidência e validação profissional.

## Estado real verificado

### GitHub
- Repositório AndreVazao/SwapMaster-AI confirmado.
- Visibilidade observada: public, autorizada explicitamente pelo André em 2026-11-13 para facilitar Actions durante desenvolvimento.
- Branch main: README inicial.
- Branch develop: implementação de fundação.
- PR draft #1: https://github.com/AndreVazao/SwapMaster-AI/pull/1

### Implementado em develop (primeiro incremento)
- Projeto Python configurado em pyproject.toml (Python 3.11+).
- Modelo de proveniência Evidence com níveis confirmed/documented/estimated/unknown.
- Modelo Envelope3D com validação de dimensões e comparação com folga.
- Avaliação conservadora de envelope, sem confundir bounding-box pass com fitment real.
- Testes pytest para proveniência, dimensões e resultados preliminares.
- Workflow GitHub Actions .github/workflows/ci.yml: matriz Windows/Ubuntu e Python 3.11/3.12, com pytest, Ruff e mypy.
- Documentação: arquitetura, segurança de engenharia, roadmap e contribuição.

### CI
- Workflow foi acionado nos pushes para develop.
- Como cada ficheiro foi commitado separadamente, vários runs intermédios foram cancelados pela política concurrency (cancel-in-progress).
- O run final do incremento inicial: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43429400303 — concluído com success. Matriz Windows/Ubuntu e Python 3.11/3.12 aprovada.
- O incremento de catálogo e a correção da configuração Ruff passaram na matriz completa Windows/Ubuntu + Python 3.11/3.12 no run https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748398224.
- O incremento seguinte de proveniência por campo foi enviado no commit `500094773b54e4c691ec6a0711dc6b3c9e166643`; CI correspondente em execução na última verificação: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748502483. Não declarar este incremento aprovado até todos os jobs terminarem verdes.

## Próximas prioridades

1. Verificar e corrigir CI até todos os jobs Windows/Linux e Python 3.11/3.12 passarem.
2. Corrigir a cadência de commits (agrupar alterações em commits menores, evitar disparar workflow em cada ficheiro).
3. Expandir domínio: veículo, motor, caixa, interfaces, pontos de montagem, massa, centro de gravidade, requisitos auxiliares e unidades.
4. Base de dados local versionada, importação validada e catálogo com fontes verificáveis.
5. Motor de regras multidimensional com resultados explicáveis e bloqueios por dados em falta.
6. UI desktop e fluxos Simples/Técnico/Oficina.
7. Planeamento de conversão EV e checklist de alta tensão.
8. Importação de malhas 3D, calibração e pontos de referência.
9. CAD paramétrico preliminar e documentação de revisão.
10. ONER com aprovação humana obrigatória.
11. Empacotamento Windows, instalador e testes em máquina limpa.

## Governança Git

- main é a base estável.
- develop recebe desenvolvimento ativo.
- PRs focados, pequenos e revistos.
- Não fazer merge do PR #1 até CI ficar verde e conteúdo ser revisto.
- Não publicar segredos, credenciais, dados pessoais ou dados proprietários no repositório público.
- Reavaliar visibilidade pública/privada antes de qualquer release.

## Nota de continuidade

O projeto está em fundação técnica inicial; não está completo, não tem catálogo real de motores/veículos, UI desktop, scanner 3D funcional, CAD de fabrico, análise FEA, instalador nem validação de engenharia. Comunicar sempre o estado real.


## Checkpoint 2026-11-13 — catálogo de domínio

Commit em develop: `d9805d0fe711722e28c0065c36dd8a463c574638`

Implementado no incremento:
- `domain/catalog.py`: modelos imutáveis para `VehiclePlatform`, `PowerUnit`, `Transmission`, `MountingPoint` e `MechanicalInterface`.
- Tipos de propulsão: combustão, elétrico, híbrido e outros.
- Unidades explícitas: mm, kg, kW e Nm; pontos de montagem exigem referencial de coordenadas.
- Validação de campos essenciais, valores físicos finitos/positivos e unicidade de identificadores.
- Avaliação de interfaces por família e identificador. Mesmo uma correspondência confirmada é apenas preliminar; geometria, tolerâncias, fixadores, cargas e alinhamento continuam por validar.
- Testes em `tests/test_catalog.py`; exports públicos no pacote domain.
- Atualizados Architecture e Roadmap para declarar limites reais e estado.

Limitações conhecidas:
- Proveniência está ao nível do registo, ainda não ao nível de cada campo.
- Ainda não existem transformações de coordenadas, catálogo OEM, importação de dados, validação dimensional de padrões de interface ou análise de cargas.
- Não existe ainda UI, base de dados, CAD ou recomendação real de swaps.

Próximo passo técnico:
1. Verificar CI do commit de catálogo nos quatro ambientes.
2. Adicionar proveniência por campo, incerteza, unidade tipada e revisão/versionamento.
3. Implementar requisitos auxiliares e matriz de verificações, mantendo bloqueio quando dados críticos faltam.


### Atualização de execução — 2026-11-13

- Commit de catálogo: `d9805d0fe711722e28c0065c36dd8a463c574638`.
- Correção de lint em dois commits incrementais; commit mais recente: `354fba61653e40aceb40bb2e0961b324679e38ed`.
- Run intermédio confirmou 20/20 testes; Ruff falhou apenas por ordenação de imports, já corrigida.
- Novo run de validação para o commit final: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43430980821 (queued no último check).
- PR #1 continua aberto e em draft; descrição atualizada para refletir catálogo e limites de segurança. Não fazer merge antes de CI verde e revisão.


## Checkpoint 2026-11-15 — medições com proveniência por campo

### Catálogo de domínio e qualidade
- Commit validado em develop: `62c90e27e05e3b73794059ee07f2c68ba6839264`.
- Corrigida a classificação de imports do Ruff em `pyproject.toml`, com `known-first-party = ["swapmaster"]` e `known-third-party = ["pytest"]`.
- Run CI https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748398224 terminou success nos quatro jobs: Windows/Python 3.11, Windows/Python 3.12, Ubuntu/Python 3.11 e Ubuntu/Python 3.12. Em todos passaram pytest, Ruff e mypy.

### Novo incremento em develop
Commit enviado: `500094773b54e4c691ec6a0711dc6b3c9e166643`

Implementação:
- `domain/measurement.py`: `EngineeringDatum` com caminho do campo, valor ou desconhecido explícito, unidade, evidência, incerteza absoluta, revisão, timestamp timezone-aware, autor e referência da fonte.
- Unidades explícitas: mm, kg, kW, Nm, V, A, rpm e °C. Não há conversão silenciosa.
- Intervalo de incerteza calculado como valor ± incerteza absoluta.
- `MeasurementHistory`: histórico imutável, revisions sequenciais desde 1, unidade constante e append que devolve novo histórico.
- `assess_required_measurements`: bloqueia se falta qualquer campo obrigatório; exige revisão quando evidência não é confirmada ou incerteza não está declarada; estado READY_FOR_ENGINEERING_REVIEW significa apenas dados prontos para revisão humana, nunca aprovação de fitment/segurança.
- Testes dedicados em `tests/test_measurement.py`; exports no pacote domain; arquitetura e roadmap atualizados.

Limites:
- Não existe ainda persistência real de histórico em base de dados.
- Não existe resolução de conflitos entre fontes, audit trail transacional, importação, UI, catálogo OEM, transformação de coordenadas ou análise estrutural.
- A incerteza é registada como valor absoluto na unidade do campo; a sua qualidade depende da fonte/método e deve ser validada pelo utilizador.

CI inicial do commit `500094773b54e4c691ec6a0711dc6b3c9e166643` falhou por um teste que esperava incorretamente um campo UNKNOWN como existente; a lógica de bloqueio identificou corretamente os dois campos em falta. O teste foi corrigido para usar um campo medido e deixar apenas o segundo ausente. Commit de correção: `92157e61f3df092c095cdc44352426c4c4e44ee7`. Depois da correção do cenário, os testes passaram e Ruff passou, mas mypy detetou inferência demasiado estreita do tipo da variável `reasons`; foi adicionada anotação explícita `tuple[str, ...]`. Commit de tipagem: `43bdec630400df94bda32e4bd098558e8213621b`. CI final do commit `43bdec630400df94bda32e4bd098558e8213621b`: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748644996 — concluído com success nos quatro jobs Windows/Ubuntu e Python 3.11/3.12; pytest, Ruff e mypy passaram.

Próximo passo: confirmar CI verde; depois desenhar persistência SQLite versionada e camada de repositórios/migrações, com testes de integridade e exportação/importação.


### Nota de validação — 2026-11-15
- O run de medições teve 32 testes passados e 1 falhado. A falha estava no cenário de teste, não na função: o teste marcava o campo length como UNKNOWN e esperava que não fosse reportado como ausente.
- Corrigido o cenário para medir length e deixar width em falta; agora a expectativa corresponde à regra de domínio.
- Commit: `92157e61f3df092c095cdc44352426c4c4e44ee7`.
- CI deste commit ainda em execução: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748582779.


- Segunda correção de validação: mypy exigiu tipo explícito `tuple[str, ...]` para as razões do gate de medições, porque os ramos devolvem tuplos com comprimentos diferentes. Corrigido no commit `43bdec630400df94bda32e4bd098558e8213621b`; CI: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748644996.


### Resultado final da validação — 2026-11-15
- Commit validado: `43bdec630400df94bda32e4bd098558e8213621b`.
- Run: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43748644996
- Resultado: success nos quatro jobs da matriz (Windows/Ubuntu × Python 3.11/3.12).
- Em todos os jobs passaram pytest, Ruff e mypy.
- A implementação de medições por campo está validada na matriz; 33 testes no total e 94% de cobertura global, segundo o relatório pytest-cov.


## Checkpoint 2026-11-15 — persistência SQLite

Commit em develop: `76010303e74b099cf3fc69e0ec698a10ecc86dee`

Implementado:
- `infrastructure/persistence/sqlite.py`: adaptador SQLite sem dependências externas.
- Migração v1 com `PRAGMA user_version`, tabela `schema_migrations`, tabela `measurement_revisions` e índice por field_path.
- Repositório append-only: gravação em transação `BEGIN IMMEDIATE`; rejeita sobrescrita, saltos de revisão, mudança silenciosa de unidade e timestamps fora de ordem.
- Restrições SQL para unidades suportadas, evidência UNKNOWN e dados CONFIRMED com fonte/método.
- Leitura de histórico completo, última revisão e lista determinística de campos.
- Testes de migração idempotente, round-trip, histórico, conflitos, desconhecidos e constraints SQL.
- Atualizados Architecture e Roadmap.

Limites:
- SQLite local de processo único; não existe sincronização multiutilizador.
- Não existe ainda interface de backup/restauro, encriptação em repouso, import/export validado, camada de serviços de aplicação ou audit trail completo.
- O adaptador expõe a ligação SQLite a repositórios no processo; a UI ainda não está ligada à persistência.

CI inicial do commit `76010303e74b099cf3fc69e0ec698a10ecc86dee`: os 41 testes passaram com 95% de cobertura, mas Ruff detetou uso de `timezone.utc` em vez de `datetime.UTC`. Corrigido nos commits `60177486b4b5702e88c81df9a9628d8eeb168527` e `1046e2dc5c9341ef7fa55294942b50b2b11545e7`. CI do commit `1046e2dc5c9341ef7fa55294942b50b2b11545e7` revelou uma referência `timezone.utc` remanescente num teste, que causou NameError após o import ser removido. Corrigida no commit `a86d5e199c0e60e0cfdcb376b88e3c3d7968f9d2`. Run `43749077284` passou nos testes mas falhou no Ruff por ordem dos imports padrão; corrigido no commit `2a802d5cce6877d4e3bd8af1345ef4638dfdd57f`. CI atual: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43749119836 — pendente/em execução na última consulta.


- Correção Ruff no adaptador SQLite e testes: substituir `timezone.utc` por `datetime.UTC` (Python 3.11+). Commits: `60177486b4b5702e88c81df9a9628d8eeb168527`, `1046e2dc5c9341ef7fa55294942b50b2b11545e7`. Run atual: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43749013709.


- Correção adicional do teste SQLite: uma ocorrência residual de `timezone.utc` provocou NameError. Substituída por `UTC` no commit `a86d5e199c0e60e0cfdcb376b88e3c3d7968f9d2`. CI: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43749077284.


- Correção final de ordenação dos imports em `tests/test_sqlite_repository.py`: commit `2a802d5cce6877d4e3bd8af1345ef4638dfdd57f`. CI: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43749119836.


### Resultado final — persistência SQLite — 2026-11-15
- Commit final de CI: `2a802d5cce6877d4e3bd8af1345ef4638dfdd57f`.
- Run: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/43749119836 — success.
- Quatro jobs passaram: Windows 3.11, Windows 3.12, Ubuntu 3.11, Ubuntu 3.12.
- Em todos passaram pytest, Ruff e mypy.
- Relatório verificado em Ubuntu/Python 3.12: 41 testes passaram; 95% de cobertura global.
- PR #1 continua em draft, atualizado com o novo incremento. Sem merge automático.



## Checkpoint 2026-11-17 — backup e restauro SQLite

Commit em develop: `755024ef372e9b69897c88b614a4fa9aab5265b9`

Implementado:
- `SQLiteDatabase.backup_to(destination)`: backup consistente através da API online `Connection.backup`, incluindo bases em ficheiro e em memória.
- Validação `PRAGMA integrity_check`, versão `PRAGMA user_version` e sequência da tabela `schema_migrations`.
- Backup escrito num ficheiro temporário no diretório de destino e publicado por `os.replace`, evitando substituir um backup válido com uma operação incompleta.
- `SQLiteDatabase.restore_from(backup_path, destination)`: abre a origem em modo read-only, valida-a, restaura para staging temporário, volta a validar e só depois substitui atomicamente o destino.
- Bloqueio de backup/restauro sobre destinos com sidecars WAL (`-wal` ou `-shm`), que são tratados como sinal de que a base poderá estar em utilização. O chamador tem de fechar todos os utilizadores do destino antes de restaurar.
- Testes para round-trip de histórico com várias revisões, backup de base em memória, destino igual à origem, sidecars WAL, ficheiro corrompido, versão futura e preservação do destino em falhas.
- Architecture e Roadmap atualizados.

Limites:
- Isto não oferece encriptação em repouso, agendamento, retenção, cópia off-site ou objetivos garantidos de recuperação.
- A deteção de sidecars WAL não consegue detetar todos os casos de handles externos quando a base usa outro modo de journal; a aplicação tem de impor exclusão/encerramento de utilizadores durante o restauro.
- Ainda não existe import/export JSON versionado, camada de serviços de aplicação, UI nem sincronização multiutilizador.

CI do commit `755024ef372e9b69897c88b614a4fa9aab5265b9`: run PR https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44032001047 e run push https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44031995337. Ubuntu/Python 3.12 já passou: 47 testes, 94% cobertura global, Ruff e mypy sem erros. Os restantes três jobs estavam em execução na última verificação; não declarar matriz completa até todos terminarem success.

Próximo passo:
1. Fechar validação dos quatro ambientes.
2. Implementar formato JSON versionado para export/import de MeasurementHistory, com parsing estrito, validação de domínio, deteção de duplicados/conflitos e importação all-or-nothing.
3. Atualizar documentação e memória após validação.


Validação final confirmada em 2026-11-17: run PR https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44032001047 terminou success nos quatro jobs (Ubuntu/Windows × Python 3.11/3.12). Em Ubuntu/Python 3.12: 47 testes passaram, 94% de cobertura global, Ruff e mypy passaram. PR #1 permanece draft e sem merge.



## Checkpoint 2026-11-17 — import/export JSON versionado

Commits em develop:
- `7093c7d53e578a936fabaf0eedb3eac4427475d2`
- `56ee93eae458ee747c34c61b63f6e6bc9e9eafc8`
- `114b96b143efc1da5e88c3f1e27d724ef1408667`
- `08c4bab40b953873b7fa6e33864970f7b43420ca`
- `7d1658d9f16dcd77d545238718641cf3679d7071`
- `a38aa0d46b279de4dfd461cd76468ce7b3250aee`
- `f5f3781aadbda0590ed40a0a4cb33b5ca7747cfd`
- `663368bbb59f8eccf19fb6b0bb446393d66342c3`
- `f86194ddbe2f9a4157819986a7006a809ffec7a2`
- `9a2e6aa8bee110631b94dee6bbe154c08577c227`

Implementado:
- Novo módulo `infrastructure/persistence/measurement_json.py`.
- Formato `swapmaster.measurement-histories`, schema_version 1.
- Exportação determinística, ordenada por field_path, preservando revisões, unidades, evidência, fonte, método, notas, incerteza, timestamp, autor e referência.
- Parser estrito: rejeita chaves JSON repetidas, versões desconhecidas, chaves extra/em falta, valores não numéricos/não finitos, booleanos como números, unidades/evidências desconhecidas, timestamps inválidos ou sem timezone, revisões inválidas e field_paths duplicados.
- `SQLiteMeasurementRepository.import_histories`: importação completa numa transação `BEGIN IMMEDIATE`; rejeita campos existentes e duplicados; rollback integral em conflito.
- Exports públicos e testes de round-trip, ordenação, desconhecidos explícitos, corrupção semântica e atomicidade.
- Architecture e Roadmap atualizados.

Validação final do commit `9a2e6aa8bee110631b94dee6bbe154c08577c227`: run PR https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44033275006 terminou success nos quatro jobs (Ubuntu/Windows × Python 3.11/3.12). No relatório Ubuntu/Python 3.11: 60 testes passaram, 92% cobertura global, Ruff e mypy sem erros.
- Houve falhas intermédias no desenvolvimento (tipagem mypy, fixtures JSON e formatação Ruff); corrigidas e cobertas pelo run final verde.
- PR #1 continua aberto em draft; sem merge automático.

Estado atual da persistência:
- SQLite local com migração v1, repositório append-only, backup online e restauro validado/atómico.
- Import/export JSON v1 para históricos de medições.
- Ainda não existe encriptação at-rest, agendamento/retenção de backups, sincronização multiutilizador, audit trail completo ou resolução de conflitos por origem.

Próximo incremento recomendado:
1. Camada de serviços de aplicação para encapsular repositórios, casos de uso, validação e eventos.
2. Serviços de criação/edição versionada de medições e gestão de backup/import/export.
3. Fluxos de criação de veículo e powertrain, com aprovação humana para alterações propostas pela IA.
4. Depois, começar shell desktop Windows com UI a chamar serviços sem expor consola.



## Checkpoint 2026-11-17 — camada de serviços de aplicação

Commit em develop: `7c75a92c49f0367a88cb9eb96cd74e992baa4801`

Implementado:
- Novo pacote `application` com `MeasurementRepository` Protocol, desacoplando os casos de uso do adaptador SQLite.
- `MeasurementService.record`: valida a sequência através do histórico de domínio antes de pedir ao repositório que grave a revisão; exige revisão 1 no primeiro registo.
- `get_history`: consulta validada por field_path.
- `export_json` e `import_json`: delegam no formato versionado v1 e preservam a regra de não sobrescrever; importação vazia é inócua.
- `assess_readiness`: aplica o gate de completude/evidência sem o apresentar como aprovação de fitment ou segurança.
- Testes dedicados para append imutável, rejeição de saltos de revisão, import/export, conflito e readiness.
- Architecture e Roadmap atualizados: a UI deverá falar com serviços de aplicação e não diretamente com SQLite.

Validação final do commit `7c75a92c49f0367a88cb9eb96cd74e992baa4801`: run PR https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44033672734 terminou success nos quatro jobs Windows/Ubuntu × Python 3.11/3.12. Em Ubuntu/Python 3.11: 66 testes passaram, 93% cobertura global, Ruff e mypy sem erros.

Estado atualizado:
- Backup/restauro SQLite local e validado.
- JSON versionado v1 com importação transacional sem sobrescrita.
- Primeira camada de serviços de aplicação pronta para ser consumida pela futura UI.
- Ainda sem shell desktop, catálogo OEM real, scanner 3D, CAD, FEA, encriptação, sync multiutilizador, audit trail completo ou validação/homologação de engenharia.

Próximo incremento:
1. Criar serviços/casos de uso para veículos e powertrains, com IDs e proveniência por campo.
2. Definir repositórios e persistência para catálogo local.
3. Introduzir eventos/audit trail e fluxo explícito de aprovação humana para alterações propostas pela IA.
4. Só depois ligar o shell desktop Windows aos serviços de aplicação.


## Checkpoint 2026-11-18 — medição e geometria de interfaces

Repositório de produto: https://github.com/AndreVazao/SwapMaster-AI

Estado verificado:
- O último CI da base anterior passou integralmente em Windows/Ubuntu e Python 3.11/3.12: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44393289540
- PR #1 continua aberto como Draft; não fazer merge sem rever os checks e o conteúdo.
- Foram removidos ficheiros duplicados de modelos de powertrain/interfaces que tinham sido introduzidos em paralelo; a fonte canónica de catálogo continua a ser domain/catalog.py.
- Novo módulo domain/interface_geometry.py compara centros e diâmetros de furos e diâmetro piloto, apenas quando ambos os conjuntos usam o mesmo referencial declarado.
- A comparação não calcula transformações 3D, concentricidade, comprimento de veio, embraiagem, volante do motor, motor de arranque, resistência ou cargas. Resultado positivo é apenas correspondência geométrica preliminar.
- Adicionados testes para padrão de furos, referenciais incompatíveis, piloto ausente, dados estimados e tolerância inválida.
- Documentação nova: docs/INTERFACE_GEOMETRY.md; docs/DATA_MODEL.md atualizado.
- Commits recentes em develop incluem 8c9da518, 16d678c0, 23a1c9b1 e d45f8810.

CI do último commit:
- Run: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44393681569
- Estado na última consulta: pending; não declarar aprovado até conclusão verde de todos os jobs.

Próximo passo imediato:
1. Verificar conclusão do run 44393681569.
2. Corrigir qualquer falha de lint, tipos ou testes.
3. Consolidar commits e atualizar PR #1 com resumo do catálogo, medições, persistência e geometria.
4. Prosseguir para motor de compatibilidade multi-critério, com critérios bloqueantes para envelope, interfaces, pontos de fixação, massa e limite de binário.
5. Não introduzir dados reais de veículos/motores sem fontes públicas verificáveis e metadados de proveniência.


## Checkpoint 2026-11-18 — correções de CI e estado do catálogo

- Commit atual em develop: `947ef037dbaf811b9fa1fb30d1ea3bca800a1e04`.
- O run anterior `44393700563` falhou em Ruff, não nos testes: 72 testes passaram (92% cobertura no job Ubuntu/Python 3.11); erros identificados foram linhas >100 caracteres e ordenação de imports.
- Corrigidas as linhas longas em `domain/interface_geometry.py` e o import order em `tests/test_interface_geometry.py`.
- Novo run para o commit atual: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44394446451; estado na última consulta: in_progress. Não declarar verde até os quatro jobs concluírem.
- PR #1 continua Draft e sem merge.
- Próxima tarefa após CI: motor multi-critério com bloqueios explícitos para envelope, interfaces, pontos de fixação, massa e binário; separar correspondência de identificadores de validação geométrica e estrutural.


## Checkpoint 2026-11-20 — primeiro motor multi-critério

Repositório produto: https://github.com/AndreVazao/SwapMaster-AI

Commit atual em develop: `a873982510148f16c118532dcae6d700439700ce`.

Implementado nesta fase:
- Novo módulo `domain/compatibility.py` com resultado por critério e estado agregado.
- Verifica envelope retangular do motor face ao compartimento declarado, identidade/evidência da interface bellhousing e binário declarado face ao limite de entrada da transmissão.
- Rejeita clearance negativo ou não finito.
- Uma incompatibilidade conhecida prevalece sobre dados em falta; dados críticos em falta bloqueiam resultado positivo.
- Geometria dos apoios e embalagem da transmissão são explicitamente `NOT_ASSESSED`, forçando revisão de engenharia. Portanto o motor ainda não aprova um swap.
- Testes adicionados para envelope excedido, interface divergente/ausente, binário acima do limite/ausente, evidência estimada e clearance inválido.
- Documentação nova: `docs/COMPATIBILITY_ENGINE.md`; Architecture/Roadmap e exports do pacote atualizados.
- Corrigida linha em branco extra no teste de geometria de interfaces, identificada pelo Ruff.

Validação:
- Run para o commit atual: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44824116720
- Estado na última consulta: pending/queued; ainda sem conclusão. Não declarar CI aprovada até Windows/Ubuntu × Python 3.11/3.12 terminarem verdes.
- Falhas anteriores em 44394446451 eram Ruff I001 devido a linha em branco extra no teste; correção incluída antes do commit atual.

PR #1 continua Draft e sem merge. Repositório permanece público por decisão do utilizador.

Próximo passo: verificar CI; corrigir erros encontrados. Depois implementar comparação de pontos de fixação com referenciais explícitos e transformação de coordenadas validada, sem assumir que IDs coincidentes provam compatibilidade. Seguir com envelope/posicionamento da transmissão e modelo de pacote instalado.


Correção de validação 2026-11-20:
- Run 44824116720 encontrou 82 testes aprovados e 1 falha em `test_estimated_torque_data_requires_review`: a fixture omitia o envelope/baía, logo o resultado correto era insuficiência de dados antes de avaliar a evidência do binário.
- Corrigida a fixture para fornecer envelopes confirmados e isolar o cenário de evidência estimada; sem alterar o comportamento de produção.
- Novo run para commit `3a6d4b63830b742e44b07f26fd61be5d344fc84c`: https://github.com/AndreVazao/SwapMaster-AI/actions/runs/44824225638; estava queued na última consulta.

Atualização CI 2026-11-20 21:53 UTC:
- No run `44824225638`, Ubuntu/Python 3.11 e Ubuntu/Python 3.12 concluíram success; ambos executaram 83 testes aprovados, Ruff e mypy sem erros (confirmado nos logs Ubuntu/Python 3.11).
- Windows/Python 3.11 e Windows/Python 3.12 permanecem in_progress na última consulta. Estado global ainda não deve ser declarado verde.


## Checkpoint 2026-11-21 — CI verde e requisito CAD/fabrico multi-formato

### CI e código
- Commit de implementação anterior: `3a6d4b63830b742e44b07f26fd61be5d344fc84c`.
- Run CI `44824225638`: **success** nos quatro jobs Windows/Ubuntu × Python 3.11/3.12; em todos os jobs passaram testes, Ruff e mypy.
- O incremento de compatibilidade continua conservador: envelope, identidade/evidência da interface e limite declarado de binário; mounting geometry e packaging da transmissão são `NOT_ASSESSED`, impedindo aprovação positiva.
- Documentação de produto atualizada em commit develop `8f0b396044156fd21b3c526b550b02ef7afda054` (Roadmap, Architecture e Engineering Safety).
- PR #1 permanece Draft, sem merge; repositório público durante desenvolvimento, conforme autorização.

### Requisito funcional CAD — acordado com André
O SwapMaster AI deverá evoluir de screening de swaps para ajudar a conceber apoios de motor, cloches de adaptação/bellhousing, placas, adaptadores e espaçadores, com visualização prévia, documentação e exportação técnica. É requisito futuro; não está implementado.

### Pacote de saída pretendido
- PDF: desenho cotado/documentação técnica, vistas/sections, tolerâncias, materiais, notas, revision e evidência.
- SVG: vector output/profile visualization, where applicable.
- DXF: 2D CAD/CAM interchange for compatible fabrication workflows, subject to units/scale/layers/kerf/tool/process validation.
- STEP: interoperable solid model for CAD review/editing.
- STL/3MF: mesh for visualization/prototyping; no implication of structural suitability.
- Project JSON: parametric values, geometry, references, evidence/provenance, units, uncertainty, revisions and approvals.

### Workflow alvo
1. Dados reais e traceáveis do veículo, motor, caixa e interfaces; solicitar medições críticas em falta.
2. Referenciais de coordenadas e transformação validada; calibração e registo de scans 3D.
3. CAD paramétrico para mounts, cloches/adapters, plates e spacers.
4. Assembly/viewer 3D para posição, alinhamento, clearances e colisões/interferências.
5. Verificações geométricas e regras de desenho, mantendo resistência estrutural, cargas, fasteners, welds, fatigue, material/process, vibração e safety como validações separadas.
6. Exportar todos os formatos a partir do mesmo modelo paramétrico versionado, com revision consistente.
7. Pacote técnico e revisão/aprovação humana explícita antes de manufacturing release.

### Próximos passos ordenados
1. Implementar mount-point geometry com referencial identificado e transformação validada (sem presumir IDs iguais como compatibilidade).
2. Installed powertrain placement e packaging/transmission tunnel, com verificações de interferência conservadoras.
3. Importação de scans/meshes, calibração de escala e datum registration.
4. Escolher/abstrair CAD kernel e modelação paramétrica.
5. Criar templates parametrizados de mounts, adapter plates/cloches e spacers.
6. Viewer 3D interativo e checks de colisão/clearance.
7. Drawing engine PDF; exports SVG/DXF; STEP e STL/3MF; pacote revisionado e aprovação.
8. Desktop shell/UI, workflows Simple/Technical/Workshop, ONER approvals, installer Windows.

### Gates de segurança e release
- Todos os outputs preliminares: **PRELIMINARY — NOT FOR MANUFACTURE — ENGINEERING REVIEW REQUIRED**.
- Geometria correta não prova resistência, fadiga, alinhamento, segurança rodoviária, homologação ou adequação de fabricação.
- Cada output deve estar ligado à revisão exata do modelo e incluir proveniência, unidades, tolerâncias, validações e approval record.
- Só revisão humana qualificada, documentada e traceável poderá autorizar retirar o label preliminar.

### Estado real
Implementados: fundação Python, modelos/evidência, envelope screening, catálogo de domínio, medição por campo/histórico, SQLite local, backup/restauro, JSON v1, application measurement service, interface geometry e compatibility screening; CI completo verde.
Ainda por construir: coordinate transforms, mount geometry screening, installed placement, scan import, UI, CAD kernel/parametric design, 3D viewer, manufacturing exports, structural validation workflows, ONER approvals and installer. Não existe ainda CAD de fabricação nem catálogo OEM real validado.


## Checkpoint 2026-11-22 — mounting geometry screening implemented; CI pending

- Documentation-only CI run for commit `8f0b396044156fd21b3c526b550b02ef7afda054`, run `44876419982`, completed **success** across Windows/Ubuntu × Python 3.11/3.12.
- Mounting geometry increment implemented on `develop`: feature commit `999b3b917b05b9d2b0b826f99d1bb66d79e9cd2d`, guard fix commit `59a54632c6bb6925a53f25e1e695c2ff56e5eeae`.
- New `domain/mounting_geometry.py`: compares named 3D MountingPoint sets in mm only when both are already registered to the same explicitly declared common datum. Axis-wise coordinate tolerance; identifiers are used for correspondence but coordinates must also pass.
- Outcomes include insufficient data, datum mismatch, point-count mismatch, ID mismatch, geometry mismatch, evidence-review-required and preliminary geometry match. Missing frames/sets block. Non-confirmed evidence forces review. Confirmed positional match is preliminary only; mount strength, load paths, fasteners, welds, fatigue, vibration, dynamic clearances and vehicle safety are not assessed.
- No coordinate transforms, scan registration, mount CAD or structural checks are implemented. This increment does not integrate the comparison into the full compatibility screening result; it is a reusable standalone domain service.
- Added 11 focused tests, public domain exports, and updated Roadmap, Architecture and Engineering Safety docs. No real OEM catalog data introduced.
- CI runs for commit `59a54632c6bb6925a53f25e1e695c2ff56e5eeae`: run `45048122338` pending at checkpoint; older run `45048099161` corresponds to pre-guard-fix commit. Do not call CI green until latest commit run finishes all matrix jobs.
- PR #1 remains Draft/no merge; public repo as authorized.

Next: confirm CI on latest commit; fix failures if any. Then implement explicit validated coordinate-frame transformations/registration (translation + rotation with convention, transform provenance and validation), test transform composition/inversion and transformed point comparison. Do not use best-fit transform without documented residuals/quality gates; no automatic compatibility approvals. Follow with installed powertrain placement/packaging and later scan import/CAD.


## CI checkpoint update — 2026-11-22 17:25 UTC

- The earlier run 45048122338 completed **failure** because the mounting-geometry export block in domain/__init__.py contained literal \\n characters; all four jobs failed test collection. Fixed in commit fa0e0f2ac96d402515d6d2107c39fa6e366fffe7.
- On that corrected commit, tests passed on Linux/Python 3.11 and 3.12, but Ruff lint found import ordering plus two B008 test-helper defaults. Fixed in commit 39b48e5c3d7e3afd4351f45e4967f8e66249d796.
- Latest CI for 39b48e5c3d7e3afd4351f45e4967f8e66249d796: push run 45049289369 and PR run 45049295170 both **in progress** at checkpoint. Latest CI is NOT green yet. Verify all 4 OS/Python matrix jobs, test, Ruff and mypy before moving into coordinate transforms or claiming completion.
- PR #1 remains Draft and unmerged; repository remains public as authorized.


## CI correction follow-up — 2026-11-22

- Run 45049289369 for commit 39b48e5c3d7e3afd4351f45e4967f8e66249d796 passed 93/94 tests on Ubuntu Python 3.12; one test helper incorrectly treated explicit None as default data. Fix: default immutable module-level point tuple and explicit None preserved in test helper.
- The follow-up commit 959d4dcb620ec383052feef3dd54cfc01a043dd6 corrected that test helper. During tree-based commit construction, the previous Ruff import-order fix was unintentionally not retained in the commit tree; corrected immediately in commit bf559c031e5a8aa6b5d202bc2aed546b7f88ac92, restoring sorted imports while preserving the test fix.
- CI for the latest HEAD bf559c031e5a8aa6b5d202bc2aed546b7f88ac92 is freshly triggered and not verified. Continue checking jobs and logs. No transform work or PR merge until CI green.


## Checkpoint 2026-11-23 — CI green and coordinate transform increment submitted

- CI for `bf559c031e5a8aa6b5d202bc2aed546b7f88ac92` completed **success** in both push run `45049392568` and PR run `45049397769`; this confirms all matrix jobs for the mounting-geometry fix are green.
- Implemented explicit rigid coordinate transforms on develop: `src/swapmaster/domain/coordinate_transform.py`; public export added in `domain/__init__.py`; 10 focused tests in `tests/test_coordinate_transform.py`; architecture and roadmap updated.
- Transform convention: active right-handed 3x3 rotation applied to column vectors; `p_target = R * p_source + t`; translations/coordinates in mm; rotation orthonormality and determinant +1 validated; inverse and frame-connected composition implemented; no inferred transforms or automatic scan registration.
- Commits: `134aa6db11b4a84cd1f043beae3c8894bb2c329e` (implementation/tests/docs), `e8949fdd187e7d659a2c02ead00ca0f042528fe8` (public export). Latest CI push run `45129640247` and PR run `45129646948` were queued/in progress at checkpoint. Do not mark transform increment complete until latest CI is green.
- PR #1 remains Draft/unmerged. Repo remains public as authorized.
- Next: verify CI, fix any test/lint/type failures. Then implement measured coordinate registration with explicit correspondences, residuals and quality gates; no automatic best-fit without traceable acceptance criteria.


## Checkpoint 2026-11-30 — transformações de coordenadas CI verde

- HEAD develop do SwapMaster-AI: `2e7a555938f96a376e9ec03c3d58e39c85cd5637`.
- CoordinateTransform implementado: transformação rígida entre referenciais nomeados, convenção `p_target = R * p_source + t`, mm, rotação ortonormal de mão direita, aplicação, inversão e composição.
- 10 testes específicos adicionados; commits da implementação e export público culminaram em `2e7a555938f96a376e9ec03c3d58e39c85cd5637` após correção de tipos.
- CI push run `46287698263` e PR run `46287702835` concluíram success em todos os quatro jobs Windows/Ubuntu × Python 3.11/3.12. Tests, Ruff e mypy aprovados.
- PR #1 permanece Draft e não foi merged; repositório continua público conforme decisão explícita.
- Próxima prioridade técnica: registo/alinhamento de pontos medidos, com correspondências explícitas, validação de degenerescência, resíduos individuais, RMS/max residual, limites de aceitação e revisão humana. Não inferir transformações sem evidência; nunca tratar ajuste geométrico como certificação de alinhamento.
- Ainda sem scan registration, viewer 3D, CAD paramétrico, outputs de fabrico, UI desktop, catálogo OEM real, análise estrutural ou instalador.

## Checkpoint 2026-11-30 — registo rígido de pontos medidos implementado

- SwapMaster-AI develop HEAD: 5055c24eadc8253175445c49ef1854d36fefc9ad.
- Novo domain/point_registration.py: correspondências explícitas com IDs únicos, coordenadas finitas em mm e evidência; mínimo 3 pontos; rejeita source collinear/coincident; rigid no-scale registration com Davenport quaternion e Jacobi eigen solver em Python puro (sem dependências externas).
- Calcula transformação rígida, resíduo por ponto, RMS e resíduo máximo. Limites RMS/max configuráveis avaliam apenas qualidade geométrica; resultado mantém review_required=True, sem aprovação de engenharia, sem outlier rejection automático.
- 6 testes novos (a suite passou 108 testes no CI PR), exports de domínio, Architecture/Roadmap documentados.
- Corrigidos covariance convention, Ruff import order/line length e redundant mypy casts em commits subsequentes. Final HEAD: 5055c24eadc8253175445c49ef1854d36fefc9ad.
- PR CI run 46470019255 success, 4/4 jobs (Windows/Linux × Python 3.11/3.12; tests, Ruff, mypy). Push CI 46470001963 tinha os quatro checks individuais aprovados; conclusão global ainda in progress no checkpoint.
- PR #1 permanece Draft, aberto e unmerged; branch develop ativo; repo público conforme autorização.
- Próxima prioridade: CI push final; em seguida avançar para quality controls em medições/registro (incerteza, datum provenance, observabilidade/outliers sem rejeição automática) e depois posicionamento/packaging powertrain. Ainda não existe scan import/calibration, viewer 3D, CAD paramétrico, exportações de fabrico, UI desktop, catálogo OEM, structural validation ou instalador.

## Checkpoint 2026-11-30 — comparação de mounts com transform explícita

- SwapMaster-AI develop HEAD: 46af4ed3724d44f45f834525165cd7a21fcdfe8c.
- Implementado assess_transformed_mounting_geometry: aplica CoordinateTransform fornecida explicitamente (sem calcular/inferir), verifica nomes de frame source/target, IDs, contagem, tolerância axis-wise e discrepâncias geométricas.
- Evidência não confirmada no transform ou pontos bloqueia status positivo e devolve MATCH_REQUIRES_REVIEW. Resultado PRELIMINARY_GEOMETRY_MATCH não significa aprovação estrutural/fitment. Corrigida também condição de dados insuficientes no serviço anterior.
- 5 testes novos para transform, frame mismatch, review evidence, geometry mismatch e missing transform. Exports e docs Roadmap/Architecture atualizados.
- Push CI run 46470916466 SUCCESS; PR CI run 46470932894 SUCCESS. Quatro jobs Windows/Linux × Python 3.11/3.12 passaram tests, Ruff e mypy.
- PR #1 permanece Draft, aberta e unmerged; repo público; develop ativo.
- Próximo: modelar instalação/posicionamento do powertrain no compartimento (envelopes + transform explicitamente fornecida, clearance/collision screening preliminar), antes de scan import e CAD kernel. Ainda não há UI, viewer, CAD, exports, catálogo OEM real, análise estrutural ou instalador.

## Checkpoint 2026-11-30 — screening de placement e clearance de volumes 3D

- SwapMaster-AI develop HEAD: eb669c690fbd00d24493526a5286bd83b82562cb.
- Novo domain/placement.py: PackagingVolume com bounds min/max e frame explícitos; transform supplied into volume frame; centered Envelope3D; calcula conservative AABB com abs(R) × half dimensions; reporta bounds e seis clearances.
- Estados distintos: insufficient data, frame mismatch, outside volume, clearance insufficient, match_requires_review, preliminary_fit. Evidência confirmada em envelope/transform/volume necessária para preliminary fit; otherwise review required. Não infer placement, não valida colisões entre componentes, acessibilidade, dinâmica, structural/safety.
- 6 testes, exports, docs. Ruff import ordering corrigido; package exports agora ordenados.
- Push CI run 46471794712 SUCCESS; PR CI run 46471802958 SUCCESS, 4/4 jobs Windows/Linux × Python 3.11/3.12; tests, Ruff, mypy passed.
- Earlier increment: assess_transformed_mounting_geometry applies explicit rigid transform, verifies frames/IDs/tolerance and evidence; push 46470916466 and PR 46470932894 both green, 4/4.
- PR #1 permanece Draft, aberta e unmerged; repo público e develop ativo.
- Next: build multi-component placement/collision screening (engine+gearbox+auxiliaries) with explicitly supplied transforms and separate evidence/review gates; then vehicle installation model, scan calibration/import, CAD kernel, viewer, exports and UI. Current product still lacks UI, OEM catalogue, CAD, viewer, manufacturing outputs, structural analysis and installer.

## Checkpoint 2026-11-30 — screening pairwise de interferência de componentes

- SwapMaster-AI develop HEAD: c4c39ea98d26f9cd9ed2ee4c7374052130d5cdf4.
- Novo domain/collision.py: PlacedComponent com envelope e transform explícita; calcula transformed AABB e distância euclidiana entre caixas no frame comum. Distinguishes interference, insufficient clearance, frame mismatch, missing data, review required e preliminary clear.
- AABB é conservador e pode dar falsos positivos; não é mesh collision, dinâmica, thermal growth, service access, structural analysis ou safety. Confirmed envelope+transform evidence required for preliminary clear.
- 6 testes e exports/docs. Ruff import ordering corrigido.
- CI push 46472577304 e PR 46472589615 SUCCESS, 4/4 jobs Windows/Linux × Python 3.11/3.12; tests, Ruff, mypy aprovados.
- PR #1 continua Draft, aberta e unmerged; repo público e develop ativo.
- Next: consolidar o placement de engine+gearbox+auxiliaries com volume do veículo e checks de colisão/clearance; depois datum/scan import e calibration, CAD kernel, viewer, exports e UI. Não há OEM data catalogue, UI, CAD, viewer, manufacturing outputs, structural validation ou installer.

## Checkpoint 2026-11-30 — packaging agregado de powertrain

- SwapMaster-AI develop HEAD: 2a20755f01e19f200eca49b2297be5219b525b2b.
- Novo domain/assembly_packaging.py agrega assess_envelope_placement e assess_component_pair para uma lista de PlacedComponent (engine, gearbox, auxiliares) contra um PackagingVolume explícito. Reporta placement por componente e collision por par, status aggregate: insufficient, frame mismatch, outside volume, interference, clearance insufficient, review-required, preliminary packaged.
- Transforms continuam explícitas, sem inferência/optimização; clearance é verificação geométrica conservadora AABB. Não prova fitment completo, serviço, dinâmica, structural, thermal, electrical, safety ou legal compliance.
- 7 testes agregados (test boundary clearance corrigido para x=45 mm), public exports e docs. CI push 46473667657 SUCCESS e PR 46473679964 SUCCESS; 4/4 jobs Windows/Linux × Python 3.11/3.12, tests, Ruff e mypy.
- PR #1 permanece Draft, aberta e unmerged; repo público e develop ativo.
- Next: vehicle-specific packaging/datum models and explicit placement workflows; follow with uncertainty-aware geometry, scan import/calibration and CAD. Still no desktop UI, viewer, OEM catalogue, CAD generation, manufacturing exports, structural analysis or installer.

## Checkpoint 2026-11-30 — clearances uncertainty-aware

- SwapMaster-AI develop HEAD: 4a2901d4d94af3e97dc440ea911ea668d49476b8.
- PackagingVolume accepts axis-wise boundary uncertainty; PlacedComponent accepts combined axis-wise envelope/placement uncertainty budget.
- assess_envelope_placement conservatively reduces each boundary clearance by component+volume uncertainty. Missing budget keeps nominal clearances and review-required; when budgets exist, negative adjusted boundary margin reports outside volume, and insufficient adjusted clearance blocks preliminary fit.
- Pairwise collision bounds are expanded by component uncertainty budgets; missing component budgets keep otherwise-clear pairs review-required. Angular uncertainty, correlation/statistical confidence, thermal/dynamic movement and flexible geometry remain unmodelled.
- Updated aggregate powertrain assessment to pass per-component uncertainty budget; tests cover uncertainty reduction, missing budgets, collision gap expansion and aggregate boundary uncertainty.
- Push CI 46475104649 and PR CI 46475116403 SUCCESS, 4/4 jobs Linux/Windows × Python 3.11/3.12; tests, Ruff, mypy passed.
- PR #1 remains Draft, open and unmerged; repo public; develop active.
- Next: vehicle-specific datum/package models, multi-component workflows, then scan import/calibration and CAD. Still no desktop UI, viewer, OEM data catalogue, CAD generation, manufacturing exports, structural analysis or installer.

## Checkpoint 2026-11-30 — screening integrado de candidato swap

- SwapMaster-AI develop HEAD: 8300171330a5dd7f553890e4ffc8a2333832165b.
- Novo domain/swap_candidate.py combina assess_powertrain_candidate, assess_powertrain_assembly e assess_transformed_mounting_geometry num SwapCandidateAssessment agregado.
- Exige IDs explicitamente colocados para motor e transmissão, verifica que os envelopes colocados correspondem exatamente aos envelopes do catálogo, integra mounting points do veículo + pontos do motor + transform explícita, com tolerância própria (não confunde clearance e tolerância geométrica). Duplicados/missing/envelope mismatch bloqueiam positiva.
- Status: incompatible, insufficient-data, engineering-review-required, preliminary-candidate. Compatibility ainda mantém mount/transmission checks NOT_ASSESSED, portanto final positive candidate é gated.
- 5 testes, exports/docs. Corrigido mypy tuple length para reasons: tuple[str,...].
- Push CI 46476420825 e PR CI 46476435078 SUCCESS; 4/4 jobs Windows/Linux × Python 3.11/3.12; tests, Ruff, mypy.
- PR #1 permanece Draft, aberta e unmerged; repo público e develop ativo.
- Next: vehicle-specific mounting datum models and installation records; then scan registration/calibration/import, CAD kernel, viewer, technical exports, desktop UI and installer. Product still not complete; no structural verification or manufacturing approval.

## Checkpoint 2026-11-30 — scan CSV point-cloud import

- SwapMaster-AI develop HEAD: fe44021fd005ed19411395c4d5ad176e5c67e4a4.
- Novo domain/scan_import.py importa XYZ CSV com frame nomeado, IDs opcionais, mm/cm/m/in e valida consistência entre header unit e unidade explícita; uncertainty scalar ou axis-wise, max_points 500k, IDs duplicados, finite coords e missing cells rejeitados.
- Dataset sem uncertainty mantém REVIEW_REQUIRED; uncertainty importada permite READY_FOR_ENGINEERING_REVIEW. Evidence DOCUMENTED. Parser não calibra, regista, filtra ou rejeita outliers. PLY/OBJ/STL ainda não implementados.
- 8 testes scan import, public exports e docs. Fixes: header names, float conversions tests use approx, isort/mypy tuple typing.
- Push CI 46478728522 e PR CI 46478742236 SUCCESS; 4/4 jobs Linux/Windows × Python 3.11/3.12; tests, Ruff, mypy.
- PR #1 continua Draft, aberta e unmerged; repo público e develop ativo.
- Next: streaming CSV importer for large scans, then measured scan registration/calibration, vehicle datum integration, CAD kernel, viewer, technical exports, desktop UI and installer. Product remains incomplete; no structural analysis or manufacturing approval.

## Checkpoint 2026-11-30 — scan CSV incremental streaming

- SwapMaster-AI develop HEAD: 8aef1f2d0719770056bf79dd529b1c57b37f2898.
- scan_import.py now parses rows incrementally from csv.reader instead of materializing a full row list; preserves line numbers, blank-row handling, point limit and header detection. Still receives text; file-backed streaming/progress/cancel remain future UI/service concerns.
- Header unit validation now checks coordinate and uncertainty column suffixes against explicit unit. Duplicate header names and missing uncertainty cells rejected. Added tests for blank rows, unit consistency and streaming point cap.
- CI push 46479897524 and PR 46479908051 SUCCESS; 4/4 jobs Windows/Linux × Python 3.11/3.12; tests, Ruff, mypy.
- PR #1 remains Draft, open and unmerged; repo public; develop active.
- Next: scan calibration/registration workflow from measured correspondences and uncertainty-aware residuals; then vehicle installation datum integration, CAD kernel, viewer, technical exports, UI and installer. Product remains incomplete; no structural analysis/manufacturing approval.
