FROM mysql:9.7.4-oracle@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb

RUN microdnf install -y \
    procps-ng \
    curl \
    wget && \
    microdnf clean all

CMD ["/bin/bash"]
