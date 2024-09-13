# hash:sha256:ea6d15e8974be9a9e75efaba7be14ca7b2c83fbf449fefbf2fbaf50a95e46f83
ARG REGISTRY_HOST
FROM $REGISTRY_HOST/codeocean/mambaforge:22.9.0-3

ARG DEBIAN_FRONTEND=noninteractive

ARG GIT_ASKPASS
ARG GIT_ACCESS_TOKEN
COPY git-askpass /

COPY postInstall /
RUN /postInstall
