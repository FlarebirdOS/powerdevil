pkgname=powerdevil
pkgver=6.5.0
pkgrel=1
pkgdesc="Manages the power consumption settings of a Plasma Shell"
arch=('x86_64')
url="https://kde.org/plasma-desktop"
license=('LGPL-2.0-or-later')
groups=('plasma')
depends=(
    'ddcutil'
    'gcc-libs'
    'glibc'
    'plasma-activities'
    'kauth'
    'kcmutils'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kglobalaccel'
    'ki18n'
    'kidletime'
    'kirigami'
    'kitemmodels'
    'knotifications'
    'kservice'
    'kxmlgui'
    'libkscreen'
    'libplasma'
    'libxcb'
    'plasma-workspace'
    'qcoro'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'solid'
    'systemd-libs'
    'wayland'
)
makedepends=(
    'cmake'
    'extra-cmake-modules'
    'kdoctools'
    'plasma-wayland-protocols'
)
source=(https://download.kde.org/stable/plasma/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(f7e7dbea64afc15c5de18100e3392bdde5ccdc735f6f516973208159931fc187)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -W no-dev
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
