# PostgreSQL do Duora: imagem oficial fixada + pgBackRest instalado no mesmo ambiente do servidor (spec 18.2).
#   docker buildx build -f infra/images/postgres/Dockerfile --platform linux/arm64 .
# O archive_command do pgBackRest precisa enxergar o PGDATA e o socket; por isso ele mora nesta imagem. A mesma
# imagem roda o container backup (repository host, PGBACKREST_CONFIG=/etc/pgbackrest/pgbackrest-repo.conf): os dois
# lados precisam da mesma versão do pgBackRest. Configuração versionada aqui; destino S3, chaves e certificados
# chegam por segredo (docs/operations/backup-restore.md).
#
# Mesma versão de PostgresFixture.cs e de compose.dev.yml (garantido por ComposeFileTests). Major nova não é troca
# de tag: é procedimento de upgrade de dados (spec 15.4).
FROM postgres:18.6-trixie@sha256:74935e72241653ca55e0414067e6d8763aceb8a810eb51b452253ec3dcfc4336

# Versão exata do pacote do repositório PGDG (já configurado na imagem oficial). Se o PGDG retirar essa versão, o
# build falha de propósito: subir a versão é uma decisão revisada, não efeito colateral de rebuild.
ARG PGBACKREST_VERSION=2.59.3-1.pgdg13+1

# ca-certificates: o repositório é S3 por HTTPS com verificação de certificado (repo1-storage-verify-tls, padrão y).
# apt/libapt-pkg7.0 3.0.4 (trixie-security): o FROM fixado traz 3.0.3, com CVE-2026-109518 (HIGH, corrigível). Versão
# exata pelo mesmo motivo do pgBackRest; sai quando o digest do FROM já trouxer 3.0.4 ou mais nova.
# zlib1g +deb13u1 (trixie-security): o FROM traz 1:1.3.dfsg+really1.3.1-1+b1, com CVE-2026-76844 e CVE-2026-85091
# (HIGH, corrigíveis). Mesma regra do apt; sai quando o digest do FROM já trouxer +deb13u1 ou mais nova.
# krb5 +deb13u2 e libzstd +deb13u1 (trixie-security): corrigem os HIGH dos pacotes existentes nas duas arquiteturas.
# Fixar só os seis pacotes afetados conserva a base PostgreSQL 18.6 e os demais insumos revisados.
RUN apt-get update \
 && apt-get install -y --no-install-recommends "pgbackrest=${PGBACKREST_VERSION}" ca-certificates \
    apt=3.0.4 libapt-pkg7.0=3.0.4 zlib1g=1:1.3.dfsg+really1.3.1-1+deb13u1 \
    libgssapi-krb5-2=1.21.3-5+deb13u2 libk5crypto3=1.21.3-5+deb13u2 \
    libkrb5-3=1.21.3-5+deb13u2 libkrb5support0=1.21.3-5+deb13u2 \
    libzstd1=1.5.7+dfsg-1+deb13u1 zstd=1.5.7+dfsg-1+deb13u1 \
 && rm -rf /var/lib/apt/lists/* \
 && pgbackrest version \
 && install -d -m 0755 /usr/local/share/duora \
 # O exemplo do pacote em /etc/pgbackrest.conf seria lido se /etc/pgbackrest/pgbackrest.conf faltasse; sai para
 # nunca haver um repositório local implícito.
 && rm -f /etc/pgbackrest.conf \
 && install -d -m 0755 /etc/pgbackrest/conf.d \
 # gosu só serve para o entrypoint descer de root para postgres; a imagem roda como 999 (USER abaixo), então ele
 # nunca é chamado. Fica fora: o binário da imagem oficial traz um Go antigo com 25 CVEs HIGH/CRITICAL.
 && rm -f /usr/local/bin/gosu

LABEL org.opencontainers.image.title="duora-postgres" \
      org.opencontainers.image.source="https://github.com/BipoXDXD/duora" \
      io.duora.postgres.version="18.6" \
      io.duora.pgbackrest.version="${PGBACKREST_VERSION}"

# Roda só na primeira inicialização do volume (PGDATA vazio): cria os papéis do migrador e da aplicação.
COPY --chmod=755 infra/images/postgres/initdb/10-duora-roles.sh /docker-entrypoint-initdb.d/
# Idem: inclui postgresql.duora.conf (arquivamento de WAL) no postgresql.conf do PGDATA.
COPY --chmod=755 infra/images/postgres/initdb/20-duora-config.sh /docker-entrypoint-initdb.d/
COPY --chmod=644 infra/images/postgres/postgresql.duora.conf /etc/postgresql/postgresql.duora.conf
COPY --chmod=644 infra/images/postgres/pg_hba.duora.conf /etc/postgresql/pg_hba.duora.conf
# Nem o pg_hba.conf gerado pelo initdb (usado só pelo servidor temporário da 1a inicialização) tem trust: socket por
# peer, rede por senha.
ENV POSTGRES_INITDB_ARGS="--auth-local=peer --auth-host=scram-sha-256"
COPY --chmod=644 infra/images/postgres/pgbackrest.conf /etc/pgbackrest/pgbackrest.conf
COPY --chmod=644 infra/images/postgres/pgbackrest-repo.conf /etc/pgbackrest/pgbackrest-repo.conf
# Rodado pelo duora-deploy depois de cada migração (versionado junto com a imagem da release).
COPY --chmod=644 infra/images/postgres/reconcile-privileges.sql /usr/local/share/duora/reconcile-privileges.sql

# Roda como o usuário postgres da imagem (999), como no compose.prod.yml: o volume em /var/lib/postgresql já é
# dele, então o entrypoint não precisa de root para preparar o PGDATA.
USER 999:999
