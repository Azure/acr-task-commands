FROM mcr.microsoft.com/acr/acr-cli:0.22@sha256:2f052007ea79c346adbdff3e7e02f833f2dbee34e5e833cea76a9fbf92a44605 AS base
ARG TARGETARCH=amd64
RUN test "$TARGETARCH" = amd64

FROM base AS tools
RUN tdnf --refresh install -y curl tar gzip && tdnf clean all
WORKDIR /work
COPY tools.lock install-tools.sh ./
RUN bash install-tools.sh tools.lock /out

FROM base
LABEL maintainer=acr-feedback@microsoft.com
ENV EXPERIMENTAL_BUILDKIT_SOURCE_POLICY="/app/source-policy.json"
COPY source-policy.json /app/source-policy.json
RUN tdnf --refresh upgrade -y \
    && tdnf --refresh install -y \
        bash-5.2.15-3.azl3 \
        coreutils-9.4-7.azl3 \
        docker-cli \
        jq \
        skopeo \
        tar gzip \
    && tdnf clean all
COPY --from=tools /out/bin/ /usr/bin/
COPY --from=tools /out/licenses/ /usr/share/licenses/cssc/
COPY tools.lock /app/tools.lock
COPY docker-entrypoint.sh /usr/bin/docker-entrypoint.sh
COPY smoke-test.sh /usr/local/bin/cssc-smoke-test
RUN chmod 0755 /usr/bin/docker-entrypoint.sh /usr/local/bin/cssc-smoke-test \
    && rpm -qa > /app/rpm-packages.txt \
    && sort -o /app/rpm-packages.txt /app/rpm-packages.txt
ENTRYPOINT ["docker-entrypoint.sh"]
