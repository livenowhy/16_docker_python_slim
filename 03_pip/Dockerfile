FROM crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/python.slim:3.12.adb
LABEL description="python 3.12-slim + adb + Node.js 22 / npm"

ADD requirements.txt   /app/requirements.txt
RUN pip install -r /app/requirements.txt

# artemis @ file:///wheels/artemis-1.0-py3-none-any.whl#sha256=9b1cbfb903cabfd065bdeee9ccf0b5a8c63794e06b35a4a13f41b7
# 84a0b73a6c
# artemis-client @ file:///wheels/artemis_client-0.1.0-py3-none-any.whl#sha256=423a5f478e4c590d2b1fa305d496c2e35743d1
# a05f5d6b6559b5466c952d01c7
# crpi-8kvyt6flnal17nk5.cn-beijing.personal.cr.aliyuncs.com/liveno/python.slim:3.12.adb.pip