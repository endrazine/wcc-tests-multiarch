#
# Dockerfile  (debian-ports arches: ppc ppc64 riscv64 mips64le sh4 m68k sparc64 alpha hppa loong64)
#
FROM polyarch/debian-ports:latest
WORKDIR /root

RUN apt-get clean && apt-get update && apt-get upgrade -y
RUN apt-get install -y --no-install-recommends \
    build-essential git debootstrap file nano xxd ca-certificates curl \
    libbfd-dev uthash-dev libelf-dev libcapstone-dev libreadline-dev libiberty-dev libgsl-dev

# Build + install WCC via the installer, pinned to an exact commit for a
# reproducible benchmark matrix. WCC_NO_RUST=1: the Rust demangler is cosmetic
# and not needed for the SAL benchmark; skipping it avoids a crates.io /
# rustup bootstrap that is flaky under QEMU emulation.
ENV WCC_REF=38a57ea8b1d87c03de2faa0587d26d026ffb0bb7
ENV WCC_NO_RUST=1
RUN bash -c "$(curl -fsSL https://raw.githubusercontent.com/endrazine/wcc-installer/v1/install-wcc.sh)"
# The installer does not `make install`; it writes an rpath-correct wrapper at
# /root/wcc-env/wsh. Put it on PATH so wcc-tests and the test* targets find wsh.
RUN ln -sf /root/wcc-env/wsh /usr/local/bin/wsh && ln -sf /root/wcc-env/wcc/bin/wld /usr/local/bin/wld

RUN apt-get install -y libbpf1 libdbus-1-3 libdevmapper1.02.1 libestr0 libglib2.0-dev libkmod2 libmnl0 libnewt0.52 libpopt0 sudo libxtables12 libfastjson-dev
RUN git clone https://github.com/endrazine/wcc-tests.git && cd wcc-tests && make -i

WORKDIR /root
RUN apt-get install -y apache2 nginx openssh-server
COPY apache_relink.tgz /root/apache_relink.tgz
RUN tar -xvzf apache_relink.tgz && cd apache_relink && make -i
WORKDIR /root/wcc-tests
