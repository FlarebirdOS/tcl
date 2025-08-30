pkgname=tcl
pkgver=8.6.16
pkgrel=1
pkgdesc="Powerful, easy-to-learn dynamic programming language"
arch=('x86_64')
url="http://tcl.sourceforge.net/"
license=('TCL')
depends=('zlib')
options=('!lto')
source=(https://downloads.sourceforge.net/${pkgname}/${pkgname}${pkgver}-src.tar.gz
    https://downloads.sourceforge.net/${pkgname}/${pkgname}${pkgver}-html.tar.gz)
sha256sums=(91cb8fa61771c63c262efb553059b7c7ad6757afa5857af6265e4b0bdc2a14a5
    87e66909c00a7f6f827502f63e44740141a6ce960a321945bb113d7ecd899282)

prepare() {
    cd ${pkgname}${pkgver}

    # we build the tcl sqlite interface in sqlite-tcl package
    rm -rf pkgs/sqlite3*
}

build() {
    cd ${pkgname}${pkgver}/unix

    local configure_args=(
        --disable-rpath
        --mandir=/usr/share/man
        TCL_LIBRARY=/usr/lib64/${pkgname}${pkgver%.*}
        --enable-threads
        --enable-64bit
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make

    sed -e "s|${srcdir}/${pkgname}${pkgver}/unix|/usr/lib64|" \
        -e "s|${srcdir}/${pkgname}${pkgver}|/usr/include|"    \
        -i tclConfig.sh

    sed -e "s|${srcdir}/${pkgname}${pkgver}/unix/pkgs/tdbc1.1.10|/usr/lib64/tdbc1.1.10|" \
        -e "s|${srcdir}/${pkgname}${pkgver}/pkgs/tdbc1.1.10/generic|/usr/include|"      \
        -e "s|${srcdir}/${pkgname}${pkgver}/pkgs/tdbc1.1.10/library|/usr/lib64/tcl8.6|" \
        -e "s|${srcdir}/${pkgname}${pkgver}/pkgs/tdbc1.1.10|/usr/include|"              \
        -i pkgs/tdbc1.1.10/tdbcConfig.sh

    sed -e "s|${srcdir}/${pkgname}${pkgver}/unix/pkgs/itcl4.3.2|/usr/lib64/itcl4.3.2|" \
        -e "s|${srcdir}/${pkgname}${pkgver}/pkgs/itcl4.3.2/generic|/usr/include|"      \
        -e "s|${srcdir}/${pkgname}${pkgver}/pkgs/itcl4.3.2|/usr/include|"              \
        -i pkgs/itcl4.3.2/itclConfig.sh

}

package() {
    cd ${pkgname}${pkgver}/unix

    make DESTDIR=${pkgdir} install

    chmod -v u+w ${pkgdir}/usr/lib64/libtcl${pkgver%.*}.so

    make DESTDIR=${pkgdir} install-private-headers

    ln -sfv tclsh${pkgver%.*} ${pkgdir}/usr/bin/tclsh

    mv ${pkgdir}/usr/share/man/man3/{Thread,Tcl_Thread}.3

    install -vdm755 ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
    cp -v -r  ../html/* ${pkgdir}/usr/share/doc/${pkgname}-${pkgver}
}
