FROM mysql:9.7.4-oracle@sha256:c9a3824e69ce61f18b2573ec26639904bd83e772e922439523729983d0d12330

RUN microdnf install -y \
    procps-ng \
    curl \
    wget && \
    microdnf clean all

CMD ["/bin/bash"]
