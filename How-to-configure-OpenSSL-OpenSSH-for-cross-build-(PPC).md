Recently I need to compile the latest OpenSSL/OpenSSL on PPC target to fix some security vulnerabilities.

## OpenSSL ##
1. Download latest OpenSSL 1.0.2j from www.openssl.org
1. Uncompress tar package in one directory.
1. Set cross-build tool chain.  I need share library.  

   ./Configure shared linux-ppc no-asm no-ec_nistp_64_gcc_128 no-gmp no-jpake no-krb5 no-md2 no-rc5 no-rfc3779 no-sctp no-store no-unit-test no-zl CC=/opt/hardhat/devkit/ppc/8xx/bin/ppc_8xx-gcc AR=/opt/hardhat/devkit/ppc/8xx/bin/ppc_8xx-ar
1. Then 'make'

## OpenSSH ##
1. Download zlib-1.2.7
1. ./configure CC=/opt/hardhat/devkit/ppc/8xx/bin/ppc_8xx-gcc
1. Download OpenSSH 7.3p1 from www.openssh.org
1. ./configure --host=ppc-linux --with-libs --with-ssl-dir=/home/ericm/codes/cpmr/tools-upgrade/openssl-1.0.2j --disable-etc-default-login --with-zlib=/home/ericm/codes/cpmr/tools-upgrade/zlib-1.2.8 CC=/opt/hardhat/devkit/ppc/8xx/bin/ppc_8xx-gcc AR=/opt/hardhat/devkit/ppc/8xx/bin/ppc_8xx-ar --with-endianness=big







