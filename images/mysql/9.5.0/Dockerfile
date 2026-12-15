FROM mysql:9.7.4-oracle@sha256:2649e23cc0ddb47550b1d4159662390e43a2326a190ae40365479ef94bded9c0

RUN microdnf install -y \
    procps-ng \
    curl \
    wget && \
    microdnf clean all

CMD ["/bin/bash"]
