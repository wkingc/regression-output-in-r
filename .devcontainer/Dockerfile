FROM rocker/r-ver:4.6.2

RUN apt-get update && apt-get install -y --no-install-recommends \
    git openssh-client ripgrep nodejs npm \
    libcurl4-openssl-dev libssl-dev libxml2-dev libicu-dev \
    libfontconfig1-dev libfreetype6-dev libharfbuzz-dev libfribidi-dev \
    libpng-dev libtiff-dev libjpeg-dev fonts-dejavu-core \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g @openai/codex && codex --version
RUN /rocker_scripts/install_quarto.sh 1.5.57

RUN useradd --create-home --shell /bin/bash vscode
USER vscode
