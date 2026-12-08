FROM mysql:8.4.13-oracle@sha256:32e5836cf9530d670b55a27114f647c7d6bca27efacb87b47f83b41e7362c378

RUN microdnf install -y \
    procps-ng \
    curl \
    wget && \
    microdnf clean all

CMD ["/bin/bash"]
