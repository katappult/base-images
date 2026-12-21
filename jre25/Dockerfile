# Image de base des backends Java (Jib) : JRE 25 Temurin sur Ubuntu 24.04 (noble).
# Amont épinglé par digest, mis à jour par Dependabot (PR). Correctifs OS appliqués à chaque build (lundi + manuel).
# Pas de USER ici : chaque produit choisit le sien (OpenShift impose de toute façon un UID aléatoire, groupe 0).
FROM eclipse-temurin:25-jre-noble@sha256:4d4dcd22a86e89648ddee73ca484ae307df38d26c33a7475fe0b0458d2da2c0e

ENV DEBIAN_FRONTEND=noninteractive TZ=UTC LANG=C.UTF-8
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get install -y --no-install-recommends ca-certificates tzdata \
 && apt-get clean && rm -rf /var/lib/apt/lists/* /var/log/apt /var/log/dpkg.log /tmp/*
