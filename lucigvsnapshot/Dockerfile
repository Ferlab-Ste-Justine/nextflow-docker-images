# lucigvsnapshot: IGV (https://igv.org) with a virtual display, for the Nextflow pipelines
# that take pictures of alignments without a screen.
#
# What is in it:
#   - the official Linux release of IGV, with the Java 11 it ships with, checked against its
#     sha256. Installed in /opt/igv; its launcher, igv.sh, is on the PATH.
#   - Xvfb and xvfb-run: the virtual display IGV needs, even to run a batch file.
#   - the MIT license file of IGV. Java's licenses are in /opt/igv/jdk-11/legal.
#
# It replaces the CQGC's image of the same name and IGV version. Unlike that one, any user can
# run it (its java was for root only), and it has no entrypoint, which Nextflow needs.
#
# Use:            xvfb-run --auto-servernum igv.sh -b batch.txt
#                 With docker run, add --init: xvfb-run can hang when it is the first process.
# Build:          docker build lucigvsnapshot -t ferlabcrsj/lucigvsnapshot:dev
# Another release: change the 3 ARG values below (the version and the 2 sha256), and check
#                 the download folder: it is named after the first two numbers of the version.
ARG VERSION=2.10.0

FROM debian:12-slim AS download
ARG VERSION
ARG IGV_SHA256=6081e05e76001d307f4c1ac46f113e8c32e753cb91318808f990cceec7cca4cb
ARG LICENSE_SHA256=eeb68dbfe754c480523bc85da48d42d3eac2e47e61a4d8fe6050827f2b17c717

RUN apt-get update \
    && apt-get install -y --no-install-recommends unzip \
    && rm -rf /var/lib/apt/lists/*

ADD --checksum=sha256:${IGV_SHA256} \
    https://data.broadinstitute.org/igv/projects/downloads/2.10/IGV_Linux_${VERSION}_WithJava.zip \
    /tmp/igv.zip
ADD --checksum=sha256:${LICENSE_SHA256} \
    https://raw.githubusercontent.com/igvteam/igv/v${VERSION}/license.txt \
    /tmp/license.txt

RUN unzip -q /tmp/igv.zip -d /tmp \
    && mv /tmp/IGV_Linux_${VERSION} /opt/igv \
    && mv /tmp/license.txt /opt/igv/LICENSE \
    && chmod -R a+rX /opt/igv

FROM debian:12-slim
ARG VERSION

LABEL org.opencontainers.image.title="lucigvsnapshot" \
      org.opencontainers.image.description="IGV with a virtual display, to take snapshots without a screen" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.source="https://github.com/igvteam/igv" \
      org.opencontainers.image.licenses="MIT"

# procps: Nextflow needs ps to measure the tasks. fontconfig also installs the DejaVu fonts.
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        fontconfig \
        libasound2 \
        libfreetype6 \
        libxext6 \
        libxi6 \
        libxrender1 \
        libxtst6 \
        procps \
        xauth \
        xvfb \
    && rm -rf /var/lib/apt/lists/*

COPY --from=download /opt/igv /opt/igv

# Xvfb can only create this folder itself when it runs as root.
# The last two commands stop the build if Java doesn't start or misses a system library.
RUN ln -s /opt/igv/igv.sh /usr/local/bin/igv.sh \
    && mkdir -p -m 1777 /tmp/.X11-unix \
    && /opt/igv/jdk-11/bin/java -version \
    && ! LD_LIBRARY_PATH=/opt/igv/jdk-11/lib:/opt/igv/jdk-11/lib/server \
        ldd /opt/igv/jdk-11/lib/*.so | grep "not found"
