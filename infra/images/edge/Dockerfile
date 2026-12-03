# Borda do Duora: Caddy com o build estático da SPA e o Caddyfile embutidos (a imagem é a release do frontend).
#   docker buildx build -f infra/images/edge/Dockerfile --platform linux/arm64 .
# Contexto = raiz do repositório. Detalhes: infra/README.md.

# --- SPA: Node só no build; a saída é estática e igual para qualquer arquitetura -----------------------------------
FROM --platform=$BUILDPLATFORM node:24.22.0-alpine@sha256:44fce696f38ba8c987c4db89954051000bbd05ffd8d8659ba15ed4a8602e937f AS spa
WORKDIR /src/frontend
# pnpm na versão do packageManager do package.json, via Corepack (como no CI). Retries e timeouts de rede do
# npm/pnpm (as variáveis npm_config_* valem para os dois) para os pacotes do lockfile.
ENV COREPACK_ENABLE_DOWNLOAD_PROMPT=0 \
    npm_config_fetch_retries=5 \
    npm_config_fetch_retry_mintimeout=10000 \
    npm_config_fetch_retry_maxtimeout=60000 \
    npm_config_fetch_timeout=60000
RUN corepack enable
COPY frontend/package.json ./
# No primeiro uso, o pnpm 12 via Corepack baixa o próprio executável nativo (@pnpm/linuxmusl-<arch>, com assinatura
# do npm conferida) sem timeout nem retry: no runner arm64 a conexão travou e só caiu 11 min depois. Aqui o
# download roda num passo próprio, com prazo por tentativa e até 3 tentativas; a falha continua quebrando o build.
RUN for attempt in 1 2 3; do \
      timeout 120 pnpm --version && exit 0; \
      echo "pnpm: download do executável falhou (tentativa $attempt de 3)" >&2; \
      sleep $((attempt * 10)); \
    done; \
    exit 1
COPY frontend/pnpm-lock.yaml ./
# patchedDependencies (pnpm-workspace.yaml) aponta para patches/; sem os dois, o install congelado falha.
COPY frontend/pnpm-workspace.yaml ./
COPY frontend/patches/ ./patches/
RUN --mount=type=cache,id=duora-pnpm,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile
COPY frontend/ ./
RUN pnpm build

# --- Caddy recompilado: mesma versão da imagem oficial, com Go e x/net corrigidos --------------------------------
# O binário da imagem oficial 2.11.7 foi compilado com Go 1.26.8 e golang.org/x/net 0.59.0, com CVEs HIGH de DoS em
# HTTP/2 e TLS (CVE-2026-78667, CVE-2026-78669, CVE-2026-97031), justamente na borda pública.
# Go 1.26.11 corrige CVE-2026-97054 em net/http e inclui a correção de CVE-2026-111943 em crypto/x509.
# go-jose 4.1.6 corrige o DoS ao ler JWK com chave RSA (CVE-2026-116587) no módulo ACME da 2.11.7.
# x/net 0.62.0 corrige o DoS em x/net/html (CVE-2026-78661).
# Aplicar os patches resolve sem exceção no .trivyignore. Quando a imagem oficial trouxer o Go corrigido, volte a usar
# o binário dela e remova este estágio. Compilação cruzada (CGO desligado), sem emulação.
FROM --platform=$BUILDPLATFORM golang:1.26.11-alpine@sha256:ecb67f987aa1a57794c91d19ade7ae0209f2f0f5496aaef9e6ae85ddf92d02ab AS caddy-build
ARG TARGETOS
ARG TARGETARCH
ENV CGO_ENABLED=0
# Os módulos baixam do Go proxy, que já falhou no meio do build (#549). O cache mount guarda o que uma tentativa
# já baixou (o go.sum de cada módulo continua conferido), e o build tem até 3 tentativas com prazo cada; a falha
# persistente continua quebrando o build. As 3 tentativas de 300 s cabem no timeout-minutes: 30 do job
# images (ci.yml). Versões e replaces são os mesmos em todas as tentativas.
RUN --mount=type=cache,id=duora-go-mod,target=/go/pkg/mod \
    go install github.com/caddyserver/xcaddy/cmd/xcaddy@v0.4.7
RUN --mount=type=cache,id=duora-go-mod,target=/go/pkg/mod \
    --mount=type=cache,id=duora-go-build,target=/root/.cache/go-build \
    for attempt in 1 2 3; do \
      GOOS="$TARGETOS" GOARCH="$TARGETARCH" XCADDY_GO_BUILD_FLAGS="-trimpath -ldflags=-s" \
        timeout 300 xcaddy build v2.11.7 --replace golang.org/x/net=golang.org/x/net@v0.62.0 \
        --replace github.com/go-jose/go-jose/v4=github.com/go-jose/go-jose/v4@v4.1.6 --output /out/caddy \
        && exit 0; \
      echo "xcaddy build falhou (tentativa $attempt de 3)" >&2; \
      if [ "$attempt" -lt 3 ]; then sleep $((attempt * 15)); fi; \
    done; \
    exit 1

# --- Caddy: usuário sem privilégio; as portas 80/443 vêm do sysctl do Compose, não de capability ------------------
FROM caddy:2.11.7-alpine@sha256:d8542f48d34a9cf4e4c11a478865229840e87e4c96ea3f439101f31a5d35f75f AS edge
ARG GIT_COMMIT=unknown
LABEL org.opencontainers.image.title="duora-edge" \
      org.opencontainers.image.source="https://github.com/BipoXDXD/duora" \
      org.opencontainers.image.revision="${GIT_COMMIT}"

# CVE-2026-111497: atualizar só a biblioteca da base Alpine; pacote assinado disponível em ambas as arquiteturas.
# CVE-2026-92392: curl e libcurl corrigidos, disponíveis nas duas arquiteturas.
# CVE-2026-107891: o upgrade acima já leva musl à r24 como dependência, mas musl-utils precisa ser nomeado.
# CVE-2026-140044: BusyBox e seus subpacotes corrigidos na r31 em Alpine 3.23, nas duas arquiteturas.
RUN apk add --no-cache --upgrade 'brotli-libs=1.2.1-r0' 'curl=8.23.0-r0' 'libcurl=8.23.0-r0' 'musl-utils=1.2.5-r24' \
    'busybox=1.37.0-r31' 'busybox-binsh=1.37.0-r31' 'ssl_client=1.37.0-r31'

# /data guarda certificados e chaves do ACME e /config o autosave; os volumes nomeados herdam dono e modo 0700.
RUN addgroup -S -g 10001 caddy \
 && adduser -S -D -H -u 10001 -G caddy -s /sbin/nologin caddy \
 && chown -R caddy:caddy /data /config \
 && chmod 0700 /data /config

# Substitui o binário oficial. O arquivo novo não carrega a capability de arquivo (cap_net_bind_service) da imagem
# oficial, que com cap_drop ALL faria o exec falhar ("operation not permitted").
COPY --from=caddy-build /out/caddy /usr/bin/caddy
COPY infra/caddy/Caddyfile /etc/caddy/Caddyfile
COPY --from=spa /src/frontend/dist/ /srv/

USER 10001:10001
EXPOSE 80 443 443/udp
ENTRYPOINT ["caddy", "run", "--config", "/etc/caddy/Caddyfile", "--adapter", "caddyfile"]
