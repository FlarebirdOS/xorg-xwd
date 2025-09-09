pkgname=xorg-xwd
pkgver=1.0.9
pkgrel=1
pkgdesc="X Window System image dumping utility"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('MIT-open-group AND HPND-sell-variant')
groups=('xorg-apps' 'xorg')
depends=(
    'glibc'
    'libx11'
    'libxkbfile'
)
makedepends=(
    'libxt'
    'xorg-util-macros'
)
source=(https://www.x.org/pub/individual/app/${pkgname#*-}-${pkgver}.tar.xz)
sha256sums=(dc121b84947eb4a3d1131bff1e9844cfa2124d95b47b35f9932340fa931fbd3f)

build() {
    cd ${pkgname#*-}-${pkgver}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname#*-}-${pkgver}

    make DESTDIR=${pkgdir} install
}
