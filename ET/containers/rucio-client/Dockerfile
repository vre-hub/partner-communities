ARG BASEIMAGE=rucio/rucio-clients
ARG BASETAG=release-41.5.1

FROM ${BASEIMAGE}:${BASETAG}

USER root

# EGI trust anchors
RUN curl -Lo /etc/yum.repos.d/egi-trustanchors.repo https://repository.egi.eu/sw/production/cas/1/current/repo-files/egi-trustanchors.repo \
    && yum update -y \
    && dnf -y install ca-certificates ca-policy-egi-core

USER user

WORKDIR /home/user

# ET Rucio client default configuration
ADD --chown=user:user rucio.default.cfg.et /opt/user/rucio.default.cfg

# CE Rucio client configuration
ADD rucio_CE.cfg /opt/rucio/etc/rucio_CE.cfg

# ET-CE MRI Rucio client configuration
ADD rucio-mri.cfg /opt/rucio/etc/rucio-mri.cfg

ENTRYPOINT ["/bin/bash"]
