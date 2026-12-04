FROM quay.io/centos/centos:centos7

RUN sed -i 's/mirror\.centos\.org/vault.centos.org/g' /etc/yum.repos.d/CentOS-*.repo; \
    sed -i 's/^#.*baseurl=http/baseurl=http/g' /etc/yum.repos.d/CentOS-*.repo; \
    sed -i 's/^mirrorlist=http/#mirrorlist=http/g' /etc/yum.repos.d/CentOS-*.repo

RUN yum groupinstall -y "Development Tools"
RUN yum update -y \
    && yum clean all \
    && rm -rf /var/cache/yum
