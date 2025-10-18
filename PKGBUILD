pkgname=kdegraphics-mobipocket
pkgver=25.08.2
pkgrel=1
pkgdesc="A library to handle mobipocket files"
arch=('x86_64')
url="https://invent.kde.org/graphics/kdegraphics-mobipocket"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
)
depends=(
    'gcc-libs'
    'glibc'
    'qt6-qtbase'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
)
source=(https://github.com/KDE/kdegraphics-mobipocket/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(f3ec2d954082d319e7ec885692572217acc44a0f0c66abf6020da421f4bda4d9)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D QT_MAJOR_VERSION=6
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
