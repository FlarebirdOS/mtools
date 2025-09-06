pkgname=mtools
pkgver=4.0.49
pkgrel=1
pkgdesc="A collection of utilities to access MS-DOS disks"
arch=('x86_64')
url="https://www.gnu.org/software/mtools/"
license=('GPL-3.0-or-later')
depends=(
    'bash'
    'glibc'
)
makedepends=(
    'libx11'
    'texinfo'
)
backup=(etc/mtools.conf)
source=(https://ftp.gnu.org/gnu/mtools/${pkgname}-${pkgver}.tar.bz2)
sha256sums=(6fe5193583d6e7c59da75e63d7234f76c0b07caf33b103894f46f66a871ffc9f)

prepare() {
    cd ${pkgname}-${pkgver}

     sed -e '/^SAMPLE FILE$/s:^:# :' -i mtools.conf
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        --infodir=/usr/share/info
        --mandir=/usr/share/man
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install

    install -vDm 644 mtools.conf -t ${pkgdir}/etc/
}
