# Cadeia de dependências (supply chain)

Dependências, licenças, SBOM e exceções (spec 2.3, 17.1 e 21.2; fontes D-CI-01, D-CI-02 e D-CI-03). Atualize este
arquivo quando entrar pacote ou ferramenta nova, quando mudar uma versão fixada ou quando uma exceção for aceita.

## Controles ativos

| Controle | Onde | Bloqueia quando |
|---|---|---|
| Lockfiles e fontes | `dotnet restore --locked-mode`, `pnpm install --frozen-lockfile`, `pip install --require-hashes --only-binary=:all:` no job `ops` (`scripts/deploy/requirements.txt` e `tools/visual/requirements.txt`), `nuget.config` só com nuget.org | lockfile diverge, hash de pacote Python diverge ou aparece fonte não mapeada |
| Auditoria do NuGet | `NuGetAudit` em `Directory.Build.props` (modo `all`, nível `low`) | o build encontra pacote com vulnerabilidade conhecida |
| Vulnerabilidades de dependências | job `supply-chain`, Trivy `fs` sobre o repositório (`packages.lock.json`, `Directory.Packages.props`, `pnpm-lock.yaml`, incluindo devDependencies, e os lockfiles pip `scripts/deploy/requirements.txt` e `tools/visual/requirements.txt`) | achado HIGH ou CRITICAL ativo no relatório final, ou divergência entre o relatório bruto, o artefato verificado e o relatório final |
| Misconfiguration | mesmo passo do Trivy (`--scanners vuln,misconfig`) | achado HIGH ou CRITICAL em Dockerfile e demais formatos de IaC que o Trivy reconhece |
| SBOM | job `supply-chain`, Trivy `--format cyclonedx` para `backend/` e `frontend/` | falha ao gerar; os arquivos saem no artifact `sbom-cyclonedx` (30 dias) |
| Licenças | `scripts/supply-chain/check_licenses.py` sobre os SBOMs | licença fora da allowlist, ou componente sem licença, sem exceção escrita |
| Segredos | job `secret-scan` (Gitleaks, histórico inteiro alcançável do commit testado, `--log-opts=HEAD`; branches de outros PRs ficam fora) | qualquer segredo, inclusive um removido em commit posterior; o Trivy roda com o scanner de segredos desligado para não duplicar |
| Actions | `.github/workflows/ci.yml` | action de terceiros sem SHA completo (revisão); o Dependabot atualiza SHA e comentário |
| Liveness da selfie | `frontend/config/liveness-supply-chain.test.ts` e `frontend/src/features/account/SelfieCapture.test.tsx`; inventário em [liveness-supply-chain.md](liveness-supply-chain.md) | muda a versão do pacote, o lockfile, as URLs do WASM e do modelo ou as origens `https://` e `wss://` explícitas da CSP da selfie; o conteúdo servido pelo CDN não é verificado |
| Atualizações | `.github/dependabot.yml`: NuGet, npm, Actions, Compose e pip (`/scripts/deploy`, `/tools/visual`). Cooldown de 7 dias em `nuget`, `npm` e `pip`; `github-actions` e `docker-compose` não têm cooldown | não bloqueia; abre PRs semanais revisados por humano |

Os relatórios bruto e de política do Trivy ficam no artefato `supply-chain-scan-evidence`.
O log mostra o código de saída da varredura de política auditada. O inventário de licenças e o
changelog do contrato vão para o resumo do job.

## Backport do Picomatch 4.0.7

O frontend aplica um patch de segurança ao parser do Picomatch para
CVE-2026-112366/GHSA-fc5q-39xc-vjpf. O pacote mantém nome, versão e licença MIT
do upstream. O lockfile fixa o hash do patch. A implementação deriva do
[PR upstream #264](https://github.com/micromatch/picomatch/pull/264), commit
`8144a1a22a8fa1766951411f220cc8c6228cb041`, com correções locais para propagar
a informação de repetição nas reescritas e conferir o consumo completo de
caracteres na análise de padrões com a flag multiline.

`frontend/security/backports/picomatch.json` registra a origem, a integridade
do tarball, os arquivos instalados e os hashes do patch, do lockfile e da
regressão. O gate confere esses bytes e a resolução dos consumidores antes de
gerar um OpenVEX temporário com estado `fixed` para esse aviso. O relatório
bruto do Trivy, a declaração e o relatório final são publicados juntos.
A reconciliação exige que todos os achados brutos continuem representados.
Outros avisos e alterações inesperadas do artefato continuam bloqueantes.

Nos PRs em que as etapas anteriores do job `supply-chain` passam, o Trivy fixado recebe respostas estáticas
de um servidor de teste no loopback. A fixture fornece metadados. O Trivy aplica o OpenVEX e o filtro de severidade,
e a auditoria do repositório confere os relatórios. Sem VEX, os dois achados bloqueiam. Com VEX, o achado
CRITICAL independente é o único bloqueio e a saída é 1. No controle que contém só o alvo do VEX, a saída
é 0. O ensaio independe do banco corrente de avisos. Os relatórios e o recibo do checkout saem no artefato
`supply-chain-openvex-regression`.

A revisão independente cobre o commit que contém o patch, o manifesto,
os testes e o workflow. Cada mudança de lockfile exige atualizar e revisar
o digest correspondente. A qualificação do backport inclui os 1.983 testes
da release upstream, os 15 testes adicionais do PR e regressões para as
duas correções locais, além dos checks integrais do projeto. Quando uma
release oficial corrigida estiver disponível, a substituição deve remover
o patch e o tratamento VEX após a mesma validação. Os avisos baseados apenas
na versão publicada do pacote podem continuar aparecendo em outros scanners.

## Atualizações de segurança do PR #612

O frontend atualiza a transitiva `cross-spawn` de **7.0.6 para 7.1.0** com um override
restrito a `cross-spawn@7.0.6` em `frontend/pnpm-workspace.yaml` e a resolução correspondente
no lockfile. O [aviso do mantenedor GHSA-ghv9-86vm-4v8m](https://github.com/moxystudio/node-cross-spawn/security/advisories/GHSA-ghv9-86vm-4v8m)
(CVE-2026-137199) descreve injeção de comandos ao iniciar arquivos batch no Windows e
indica 7.1.0 como correção da série 7. Os [metadados publicados da 7.1.0](https://registry.npmjs.org/cross-spawn/7.1.0)
declaram **MIT**, Node `>=8` e a integridade do tarball. É atualização de dependência
existente de tooling, sem dependência direta nova; o lockfile e a prova do backport
Picomatch devem acompanhar a resolução, mantendo os controles existentes.

Na imagem edge, o Trivy do CI anterior identificou três achados HIGH de
CVE-2026-140044 em `busybox`, `busybox-binsh` e `ssl_client` **1.37.0-r30**,
na base Alpine 3.23.6. O [banco de segurança Alpine v3.23/main](https://secdb.alpinelinux.org/v3.23/main.json)
registra a correção em **1.37.0-r31**, também documentada no
[APKBUILD do pacote](https://github.com/alpinelinux/aports/blob/8c52e01869b07e2731a88b5744d52829974d0fe9/main/busybox/APKBUILD#L110-L112).
Os três pacotes já presentes na base são fixados nessa revisão no `apk add --upgrade`
dirigido de [infra/images/edge/Dockerfile](../../infra/images/edge/Dockerfile).
As publicações oficiais confirmam a versão e a licença **GPL-2.0-only** preservada:

| Pacote | AMD64 (`x86_64`) | ARM64 (`aarch64`) |
|---|---|---|
| `busybox` | [1.37.0-r31](https://pkgs.alpinelinux.org/package/v3.23/main/x86_64/busybox) | [1.37.0-r31](https://pkgs.alpinelinux.org/package/v3.23/main/aarch64/busybox) |
| `busybox-binsh` | [1.37.0-r31](https://pkgs.alpinelinux.org/package/v3.23/main/x86_64/busybox-binsh) | [1.37.0-r31](https://pkgs.alpinelinux.org/package/v3.23/main/aarch64/busybox-binsh) |
| `ssl_client` | [1.37.0-r31](https://pkgs.alpinelinux.org/package/v3.23/main/x86_64/ssl_client) | [1.37.0-r31](https://pkgs.alpinelinux.org/package/v3.23/main/aarch64/ssl_client) |

Estas correções não acrescentam exceções, filtros ou mudanças à política de licenças.
A aprovação depende de novos builds, validação nativa, drill de restore e scans de
todas as imagens em AMD64 e ARM64, além dos demais gates do head integrado. A consulta
aos metadados não comprova a instalação nem a aprovação das imagens. Para reversão,
reverta os commits de atualização e reconstrua os artefatos; isso restaura as versões
anteriores vulneráveis, que precisam novamente cumprir os gates antes de integração.

### Componente PostgreSQL 18.6

O [scan da CI 47085301173](https://github.com/BipoXDXD/duora/actions/runs/47085301173)
identificou 58 achados HIGH corrigíveis nos pacotes Kerberos e zstd já instalados.
A receita mantém a base imutável PostgreSQL
**18.6**, pgBackRest **2.59.3-1.pgdg13+1** e os demais insumos revisados, atualizando
somente estes seis pacotes de distribuição:

| Pacotes existentes | Versão instalada nos SBOMs AMD64 e ARM64 |
|---|---|
| `libgssapi-krb5-2`, `libk5crypto3`, `libkrb5-3`, `libkrb5support0` | `1.21.3-5+deb13u2` |
| `libzstd1`, `zstd` | `1.5.7+dfsg-1+deb13u1` |

As revisões são publicadas em trixie-security para os sources
[krb5](https://security-tracker.debian.org/tracker/source-package/krb5) e
[libzstd](https://security-tracker.debian.org/tracker/source-package/libzstd).
São atualizações de pacotes existentes, sem exceção nova de vulnerabilidade ou
licença. Os copyrights das revisões de
[krb5](https://metadata.ftp-master.debian.org/changelogs/main/k/krb5/krb5_1.21.3-5+deb13u2_copyright) e
[libzstd](https://metadata.ftp-master.debian.org/changelogs/main/libz/libzstd/libzstd_1.5.7+dfsg-1+deb13u1_copyright)
registram os termos de seus componentes; não se atribui uma licença única a todo
o source Kerberos.

O candidato `ddd6c2b7dc957823eb1d748dc923953cc2102781` foi qualificado em ambos os
runners nativos na [execução 47090524954, tentativa 1](https://github.com/BipoXDXD/duora/actions/runs/47090524954/attempts/1),
com código do workflow da main `428be17a0839b14ea060b8d510b85e6926cdd2ba`, em modo
`qualify`. Os jobs aprovaram pgBackRest, quatro testes de observer por arquitetura,
restore/PITR e o Trivy HIGH/CRITICAL corrigível sem ignorefile, além da geração dos
SBOMs. Os ZIPs autenticados, fingerprints e digests nativos conferem com o lock;
as identidades e a validade estão registradas em
[POSTGRES_COMPONENT.md](../../scripts/release/POSTGRES_COMPONENT.md#qualification-record--2026-12-03).
O workflow de qualificação não faz avaliação de licença separada do SBOM da imagem.

Essa prova qualifica o componente; os gates integrais das imagens da aplicação e
os demais checks ainda precisam passar no head integrado. O candidato deve
permanecer ancestral da main por **merge commit**, sem squash ou rebase. Este PR
não instala nem ativa os novos digests: a troca do runtime vivo e do lock
operacional exige a manutenção administrativa coordenada prevista no protocolo.

## Ferramentas fixadas

| Ferramenta | Versão | Fixação | Verificação |
|---|---|---|---|
| Trivy | 0.75.0 | `ghcr.io/aquasecurity/trivy@sha256:af6acf9a6b85dfe389a1941505c0ce9efef52a4719635e1a962f022a3d855daa` (índice multi-arquitetura; mesmo digest em `aquasec/trivy:0.75.0`) | assinatura cosign keyless conferida em 2026-10-15 contra os workflows de `aquasecurity/trivy` (comando abaixo) |
| oasdiff | v1.33.0 | `tufin/oasdiff@sha256:6263a96dd2ef0726c54e21fea9b8e1607eac4841add0079324b424c1f52b819c` (índice multi-arquitetura) | a imagem não é assinada; o digest foi lido da tag `v1.33.0` em 2026-10-15 e só muda por PR |
| Gitleaks | v8.30.1 | `ghcr.io/gitleaks/gitleaks@sha256:c00b6bd0…` (ver `ci.yml`) | digest fixado |
| Go do Caddy | 1.26.11 | tag e digest do índice em [infra/images/edge/Dockerfile](../../infra/images/edge/Dockerfile) | corrige [CVE-2026-97054](https://pkg.go.dev/vuln/GO-2026-6859). O Trivy confere o binário recompilado em AMD64 e ARM64 |
| openapi-typescript | 7.13.0 | versão exata em `frontend/package.json` + `pnpm-lock.yaml` | lockfile com integridade; versão exata porque um bump muda a saída gerada |
| Microsoft.Extensions.ApiDescription.Server | 10.0.13 | `Directory.Packages.props` + `packages.lock.json` | lockfile com content hash |
| pyright, ansible-core, ansible-lint | 1.1.408, 2.21.5, 26.10.1 | `scripts/deploy/requirements.in` + `scripts/deploy/requirements.txt` com hashes (`uv pip compile --generate-hashes`) | `pip install --require-hashes` no job `ops`; o mesmo pyright checa `scripts/` e `tools/visual` |
| Pillow | 13.0.0 | `tools/visual/requirements.in` + `tools/visual/requirements.txt` com hashes (`uv pip compile --generate-hashes`) | `pip install --require-hashes`; só no tooling de ilustrações, nunca no app |
| Verificadores próprios | — | `scripts/supply-chain/*.py` (licenças, `.trivyignore`, segredo em imagem), só biblioteca padrão do Python do runner | testes unitários rodam no início do job |

As ferramentas em container rodam por `docker run` com o repositório montado somente leitura, no mesmo padrão do
Gitleaks: nenhuma action JavaScript de terceiros no job e nenhum token exposto. O job tem só `contents: read`.

## QR Code do MFA (#276)

- `qrcode.react` **4.2.0**, licença **ISC**: dependência de runtime para gerar QR Code em SVG localmente,
  sem transmitir a URI TOTP. Encoder incorporado (Project Nayuki, MIT), sem dependência transitiva nova;
  peer React compatível com React 19. Evita implementar o padrão QR no Duora. Versão exata e integridade no lockfile.
  Fonte/licenças: [qrcode.react](https://github.com/zpao/qrcode.react/tree/v4.2.0).
- `jsqr` **1.4.0**, licença **Apache-2.0**: apenas desenvolvimento/E2E para decodificar a imagem produzida
  pelo navegador e verificar o conteúdo completo com um decoder independente. Não entra no bundle de produção.
  Sem dependências transitivas. Fonte/licença: [jsQR](https://github.com/cozmo/jsQR).
- ISC, MIT e Apache-2.0 já pertencem à allowlist; nenhuma exceção ou gate foi alterado. Ambos entram no
  inventário existente de SBOM e na varredura de dependências, incluindo as de teste.

## Política de exceções

Exceção é decisão de risco, não atalho para deixar o CI verde (AGENTS.md proíbe reduzir gate). Toda exceção passa
por revisão humana no PR que a cria.

### Vulnerabilidade ou misconfig: `.trivyignore`

- Uma entrada por ID, com comentário de justificativa na linha imediatamente acima: por que não se aplica ou qual
  mitigação existe, e quem aceitou o risco.
- Validade obrigatória `exp:AAAA-MM-DD`. Vencida, o Trivy volta a reportar e o achado é triado de novo.
- `scripts/supply-chain/check_trivyignore.py` reprova o job se alguma entrada não seguir a regra.
- Prefira corrigir: atualizar o pacote, fixar a transitiva em `Directory.Packages.props` ou usar `overrides` do
  pnpm, nessa ordem.

### Licenças: `scripts/supply-chain/license-policy.json`

- `allowed`: licenças permissivas aceitas sem discussão (MIT, MIT-0, Apache-2.0, BSD-2-Clause, BSD-3-Clause,
  0BSD, ISC, BlueOak-1.0.0, CC0-1.0, Unlicense, PostgreSQL, Python-2.0). Expressões SPDX são avaliadas: `OR`
  passa se uma alternativa está na lista, `AND` exige todas, `X WITH Y` só passa se estiver inteiro na lista.
- `exceptions`: pacote (aceita glob) + licença exata + justificativa. Cobre só aquela licença daquele pacote; se o
  pacote mudar de licença, o job volta a reprovar.
- `missingLicenseAllowed`: padrões de pacote que podem aparecer sem licença, com justificativa. Hoje são só os
  binários nativos opcionais por plataforma (rolldown, Tailwind oxide, lightningcss, fsevents): o lockfile lista
  todos. O pnpm instala os da plataforma do runner e admite também a CPU `wasm32` para materializar o fallback
  WASI do Rolldown e suas dependências. O Trivy lê as licenças dos manifestos instalados junto ao lockfile.
- `missingLicenseAllowed` aceita `version` (exata) quando a licença foi lida à mão daquela versão, porque o
  pacote a declara só como arquivo, que o Trivy não lê. Outra versão volta a reprovar: quem atualiza (inclusive o
  PR do Dependabot) relê o `LICENSE` da versão nova e troca o campo, no mesmo PR.
- Exceção que não casa com nenhum componente gera aviso no resumo; remova-a quando a dependência sair.

O gate completa o CycloneDX do frontend com as dependências que o tarball de
`@tailwindcss/oxide-wasm32-wasi` empacota. O inventário versionado
`scripts/supply-chain/npm-bundled-inventory.json` liga as versões e licenças aos hashes dos manifestos instalados e
à integridade do tarball em `pnpm-lock.yaml`. Componentes já presentes conservam seus registros e o grafo passa
a vincular as seis dependências ao `bom-ref` do Oxide WASI.

Antes do upload, o CI relê o mesmo CycloneDX e reprova a ausência de componente, vínculo ou licença esperada.
A allowlist avalia esse arquivo. A política de licenças selada pelo runtime de suporte mantém os bytes aprovados.
Ao atualizar o Oxide WASI, extraia os manifestos do tarball com integridade conferida e revise o inventário.

Exceções aceitas em 2026-10-15:

| Pacote | Licença | Motivo |
|---|---|---|
| `axe-core`, `@axe-core/playwright` | MPL-2.0 | só nos testes E2E de acessibilidade; não vai para o bundle; copyleft por arquivo sem modificação nossa |
| `lightningcss` e binários `lightningcss-*` | MPL-2.0 | ferramenta de build do CSS; não vai para o bundle e o CSS gerado não é obra derivada |
| `caniuse-lite` | CC-BY-4.0 | dados do Browserslist no build; licença permissiva que só exige atribuição |

Exceção aceita em 2026-10-16 para o pipeline de ilustrações (aprovada pelo responsável por delegação, issue #9):

| Pacote | Licença | Motivo |
|---|---|---|
| `pillow` 12.3.0 | MIT-CMU | só no tooling offline `tools/visual`; não vai para o bundle nem para as imagens. Enquanto o SBOM não cobrir `tools/visual`, a exceção não casa com componente e aparece como aviso |

Exceção aprovada em 2026-10-21 pelo responsável, na decisão da issue #78:

| Componente de inventário reservado | Licença | Escopo |
|---|---|---|
| `duora-location-catalog-cldr-48.2` | Unicode-3.0 | Futuro snapshot de localização da release CLDR 48.2, com origem, hashes e obrigações em [catalog-licenses.md](catalog-licenses.md). Não importado; nenhum país habilitado por esta aprovação |

A licença permanece fora da allowlist geral. A exceção casa somente com esse nome e licença exatos; a versão faz parte do nome porque o mecanismo atual não verifica `version` nas exceções de licença declarada. Outra versão deve receber nova revisão e identidade, sem reaproveitar esta aprovação. O aviso de exceção sem uso é esperado enquanto o dataset não for incorporado. O SBOM atual de pacotes não inventaria automaticamente dados vendorizados: a futura incorporação precisa de inventário verificável, hashes e avisos distribuídos, conforme o registro de aprovação.

Exceção aceita para o pipeline de fotos ([ADR-0025](../architecture/adr/0025-pipeline-de-fotos-imagesharp-s3-outbox.md)):

| Pacote | Licença | Motivo |
|---|---|---|
| `SixLabors.ImageSharp` 4.1.3 (`missingLicenseAllowed` com `version`) | Six Labors Split License 1.0, lida no `LICENSE` do nupkg | Apache-2.0 para dependência direta de quem tem receita bruta anual abaixo de US$ 1 milhão, que é o caso hoje; reavaliar (licença comercial ou outra biblioteca) se a receita passar disso. Só o `Duora.Worker` a referencia. Presa à versão: cada atualização relê a licença |

### Licença de build: Six Labors

O `SixLabors.ImageSharp` 4 traz um target MSBuild (`SixLabors_ValidateLicense`, roda a `SixLabors.Licensing.dll` do
pacote antes do `CoreCompile`) que falha o build Release sem licença. A licença é segredo de build: secret
`SIXLABORS_LICENSE_KEY` do Actions (e do Dependabot), passado ao `docker build` como secret do BuildKit, custodiado
pelo responsável técnico. Onde fica, como entra e como rotacionar: [deploy.md](../operations/deploy.md#licença-da-six-labors-no-build-do-worker-adr-0025).
A imagem do Worker é conferida por `scripts/supply-chain/check_image_secret.py` para a chave não ficar em camada,
histórico nem arquivo. Riscos aceitos: uma DLL de terceiro roda dentro do MSBuild no build Release, e a regra de
licença pode mudar a cada versão (por isso a dispensa do SBOM é presa à versão).

## Escopo do SBOM

### Validação de contrato nos testes (#153)

`Duora.IntegrationTests` referencia `JsonSchema.Net` 7.4.0, MIT, com `PrivateAssets=all`, para validar
respostas reais contra JSON Schema 2020-12. As transitivas travadas JsonPointer.Net 5.3.1, Json.More.Net
2.1.1 e Humanizer.Core 2.14.1 também declaram MIT nos nuspecs restaurados. São dependências de teste,
incluídas no SBOM e nos gates existentes, sem exceção nova; não entram no produto. A versão MIT foi
escolhida explicitamente, portanto atualizações precisam de nova conferência de licença e compatibilidade.
[Justificativa, escopo e verificações](../testing/reports/2026-10-21-issue-153-fix.md).

Os SBOMs descrevem as dependências declaradas no repositório, com as de desenvolvimento e teste incluídas,
porque elas rodam no CI e entram no inventário de licenças. O SBOM da release, por imagem e por digest, entra
com o gate de Release (spec 17.2), quando houver imagens.

## Ferramentas do host

Instaladas pelo Ansible na VPS, fora dos SBOMs do repositório (não são dependência declarada no código nem entram em
imagem). A licença é conferida contra a mesma allowlist de `scripts/supply-chain/license-policy.json` quando a
ferramenta entra.

| Ferramenta | Licença | Origem e fixação | Uso |
|---|---|---|---|
| restic | BSD-2-Clause (na allowlist; sem exceção) | pacote `restic` do componente universe do Ubuntu 24.04 (assinado pelo apt, série 0.16 da distribuição). Correções de segurança do universe chegam pelo ESM (Ubuntu Pro), não pelo `noble-security` comum: conferir a versão contra os avisos do restic a cada trimestre | backup dos derivados das fotos para o B2 (adendo do ADR-0010; role `backup`, só com `duora_media_backup_enabled`) |

## Lacunas conhecidas

- O Trivy não tem checks de misconfig para Docker Compose; `infra/compose/compose.dev.yml` não é coberto por
  ele (há `ComposeFileTests` no backend). Dockerfiles ainda não existem; quando entrarem, o mesmo passo os varre.
- Varredura de imagens (`trivy image`) entra com o gate de Release.
- O Dependabot não atualiza as imagens fixadas em `ci.yml` (`TRIVY_IMAGE`, `OASDIFF_IMAGE`, Gitleaks). A
  atualização é manual, pelo procedimento abaixo, ao menos uma vez por mês ou quando sair correção de segurança.
- As ferramentas Python (`tools/visual` e `scripts/deploy`) ficam fora do SBOM e do gate de licenças, que só
  leem `backend/` e `frontend/`. A licença do Pillow foi conferida à mão (exceção acima). ansible-core e
  ansible-lint são GPL-3.0-or-later (fora da allowlist): só rodam no CI e na máquina de quem opera, nunca
  entram no app nem nas imagens; incluí-los no SBOM exige antes uma exceção escrita.
- O analisador pip do Trivy v0.75.0 só lê arquivos chamados exatamente `requirements.txt`
  (`pkg/fanal/analyzer/language/python/pip/pip.go`, conferido em 2026-10-16). Por isso os lockfiles Python se
  chamam `requirements.txt`, com o `requirements.in` ao lado. Lockfile pip com outro nome fica fora da
  varredura de vulnerabilidades sem aviso.
- O pyright vem do wrapper PyPI: o wheel 1.1.408 traz o pacote npm embutido (`pyright/dist`, coberto pelo hash
  do lockfile), e no CI nada é baixado do npm (conferido no log do job `ops` em 2026-10-16). O Node.js que o
  executa é o global do runner, sem versão nem hash fixados por nós. Sem node no PATH, o wrapper baixa um com
  o nodeenv, também sem hash fixado. Com outra versão de pyright (`PYRIGHT_PYTHON_FORCE_VERSION`), o wrapper
  roda `npm install pyright@<versão>`, sem lockfile nem hash.
- O lockfile é gerado por `uv pip compile --no-header`. O PR do Dependabot pip pode regenerá-lo com outra
  ferramenta ou formatação; quem revisa confere o diff e, se preciso, regenera com o comando do `requirements.in`.
- `openapi-typescript` 7.13.0 declara peer `typescript ^5`; o projeto usa TypeScript 6 e a geração foi
  conferida. O `pnpm install` mostra o aviso de peer.

## Como atualizar

Escolha uma release publicada há pelo menos duas semanas, salvo correção de segurança.

Trivy:

```sh
docker buildx imagetools inspect ghcr.io/aquasecurity/trivy:<versão>        # anote o Digest do índice
docker run --rm gcr.io/projectsigstore/cosign:v2.6.1 verify aquasec/trivy:<versão> \
  --new-bundle-format \
  --certificate-identity-regexp 'https://github\.com/aquasecurity/trivy/\.github/workflows/.+' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com    # o digest verificado tem de ser o anotado
```

oasdiff:

```sh
docker buildx imagetools inspect tufin/oasdiff:v<versão>                    # anote o Digest do índice
```

Depois, troque a variável em `.github/workflows/ci.yml`, atualize a tabela de ferramentas acima e abra um PR só
com isso. Gitleaks segue o mesmo procedimento.

## Rodar localmente

Da raiz do repositório, depois de `dotnet restore` e `pnpm install`:

```sh
trivy_image=ghcr.io/aquasecurity/trivy:0.75.0@sha256:af6acf9a6b85dfe389a1941505c0ce9efef52a4719635e1a962f022a3d855daa
docker run --rm -v "$PWD:/repo:ro" -w /repo "$trivy_image" fs . \
  --scanners vuln,misconfig --severity HIGH,CRITICAL --include-dev-deps --ignorefile .trivyignore \
  --skip-dirs '**/bin' --skip-dirs '**/obj' --exit-code 1

mkdir -p sbom
for part in backend frontend; do
  docker run --rm -e NUGET_PACKAGES=/nuget -v "$HOME/.nuget/packages:/nuget:ro" -v "$PWD:/repo:ro" \
    -v "$PWD/sbom:/sbom" -w /repo "$trivy_image" fs "$part" --format cyclonedx --include-dev-deps --quiet \
    --skip-dirs '**/bin' --skip-dirs '**/obj' --output "/sbom/sbom-$part.cdx.json"
done
python3 scripts/supply-chain/check_bundled_npm.py complete frontend \
  scripts/supply-chain/npm-bundled-inventory.json sbom/sbom-frontend.cdx.json
python3 scripts/supply-chain/check_bundled_npm.py check frontend \
  scripts/supply-chain/npm-bundled-inventory.json sbom/sbom-frontend.cdx.json
python3 scripts/supply-chain/check_licenses.py scripts/supply-chain/license-policy.json sbom/*.cdx.json
python3 -m unittest discover -s scripts/supply-chain
```

`sbom/` é saída local; não versione. No macOS a lista de binários opcionais sem licença muda (são os de Linux e
Windows), o que a política já prevê.
