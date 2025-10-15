pkgname=libupnp
pkgver=1.14.25
pkgrel=1
pkgdesc="Portable Open Source UPnP Development Kit"
arch=('x86_64')
url="https://pupnp.sourceforge.io/"
license=('BSD-3-Clause')
depends=('glibc')
makedepends=('cmake')
source=(https://github.com/pupnp/pupnp/archive/release-${pkgver}/pupnp-release-${pkgver}.tar.gz)
sha256sums=(30efaabf25b753f2c5baa3a6242869ffb81f47b9898004cac22a0f39057a36ac)

build() {
    cd pupnp-release-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D UPNP_BUILD_STATIC=OFF
        -D blocking_tcp_connections=OFF
        -D reuseaddr=ON
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd pupnp-release-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build

    # Fix broken cmake files
    sed -e 's|/COMPONENT||g' -e 's|/UPNP_Development||g' -i ${pkgdir}/usr/lib64/cmake/*/*.cmake
}
