FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/python.slim:3.12
LABEL description="python 官方镜像 3.12-slim"

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends \
    adb \
    curl \
    git \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir /build
ADD run-server.sh    /app/run-server.sh
CMD ["/app/run-server.sh"]

#  crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/python.slim:3.12.adb