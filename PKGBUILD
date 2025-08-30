pkgname=libedit
pkgver=20250104_3.1
pkgrel=1
pkgdesc="Command line editor library providing generic line editing, history, and tokenization functions"
arch=('x86_64')
url="https://thrysoee.dk/editline"
license=('BSD-3-Clause')
depends=(
    'glibc'
    'ncurses'
)
source=(https://thrysoee.dk/editline/${pkgname}-${pkgver/_/-}.tar.gz)
sha256sums=(23792701694550a53720630cd1cd6167101b5773adddcb4104f7345b73a568ac)

build() {
    cd ${pkgname}-${pkgver/_/-}

    local configure_args=(
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make V=1
}

package() {
    cd ${pkgname}-${pkgver/_/-}

    make DESTDIR=${pkgdir} install
}

