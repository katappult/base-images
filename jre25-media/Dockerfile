# Image de base des backends Java qui traitent des vidéos : base-jre25 + ffmpeg / ffprobe (Ubuntu 24.04).
# Variante séparée pour que les autres backends ne portent pas ffmpeg (taille, surface CVE).
# Même amont épinglé que jre25 : Dependabot met les deux à jour ensemble.
# GTP : conversion des vidéos iPhone (.mov HEVC) en MP4 H.264 + AAC, image d'aperçu (VideoTranscodingService).
FROM eclipse-temurin:25-jre-noble@sha256:a98128a57de944a72bd31fbc79b898edd5a5864d3652071d5bbd2160ab7d7dce

ENV DEBIAN_FRONTEND=noninteractive TZ=UTC LANG=C.UTF-8
RUN apt-get update \
 && apt-get upgrade -y --no-install-recommends \
 && apt-get install -y --no-install-recommends ca-certificates tzdata ffmpeg \
 && apt-get clean && rm -rf /var/lib/apt/lists/* /var/log/apt /var/log/dpkg.log /tmp/*
