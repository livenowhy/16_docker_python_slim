FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/python.slim:3.12
LABEL description="python 3.12-slim + adb + Node.js 22 / npm"

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    adb \
    curl \
    git \
    ca-certificates \
    gnupg \
    vim \
    libgl1 \
    libglib2.0-0 \
    libxcb1 \
    libx11-xcb1 \
    libxext6 \
    libsm6 \
    libxrender1 \
    libfontconfig1 
# && rm -rf /var/lib/apt/lists/*


# Node.js 22 + npm (NodeSource)
RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash - \
    && apt-get install -y --no-install-recommends nodejs \
    && rm -rf /var/lib/apt/lists/* \
    && node -v \
    && npm -v

EXPOSE 8080
RUN mkdir /build-frontend
RUN mkdir /build-wheel
ADD run-server.sh    /app/run-server.sh
CMD ["/app/run-server.sh"]

#  crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/python.slim:3.12.adb
