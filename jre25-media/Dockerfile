# Image de base des backends Java qui traitent des vidéos : base-jre25 + ffmpeg / ffprobe (Ubuntu 24.04).
# Variante séparée pour que les autres backends ne portent pas ffmpeg (taille, surface CVE).
# Même amont épinglé que jre25 : Dependabot met les deux à jour ensemble.
# GTP : conversion des vidéos iPhone (.mov HEVC) en MP4 H.264 + AAC, image d'aperçu (VideoTranscodingService).
FROM eclipse-temurin:25-jre-noble@sha256:4d4dcd22a86e89648ddee73ca484ae307df38d26c33a7475fe0b0458d2da2c0e

ENV DEBIAN_FRONTEND=noninteractive TZ=UTC LANG=C.UTF-8
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get install -y --no-install-recommends ca-certificates tzdata ffmpeg \
 && apt-get clean && rm -rf /var/lib/apt/lists/* /var/log/apt /var/log/dpkg.log /tmp/*
