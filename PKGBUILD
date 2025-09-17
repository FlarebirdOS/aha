pkgname=aha
pkgver=0.5.1
pkgrel=1
pkgdesc="Ansi HTML Adapter: convert ANSI escape sequences to HTML"
arch=('x86_64')
url="https://github.com/theZiz/aha"
license=(
    'MPL-1.1'
    'LGPL-2.0-or-later'
)
depends=(
    'glibc'
)
source=(https://github.com/theZiz/aha/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=()

build() {
    cd ${pkgname}-${pkgver}

    make "CC=${CHOST}-gcc" CXX="${CHOST}-g++"
}

package() {
    cd ${pkgname}-${pkgver}

    make PREFIX=${pkgdir}/usr install
}
