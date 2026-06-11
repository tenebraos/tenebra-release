pkgname=tenebra-release
pkgver=2
pkgrel=1
pkgdesc="TenebraOS system identity (os-release / lsb-release branding)"
arch=('any')
url="https://tenebraos.org"
license=('GPL3')
install="tenebra-release.install"
source=('os-release' 'lsb-release' 'tenebra-apply-release' '95-tenebra-os-release.hook')
sha256sums=('SKIP' 'SKIP' 'SKIP' 'SKIP')
options=('!debug' '!strip')

package() {
    install -Dm644 "$srcdir/os-release"  "$pkgdir/usr/share/tenebra/os-release"
    install -Dm644 "$srcdir/lsb-release" "$pkgdir/usr/share/tenebra/lsb-release"
    install -Dm755 "$srcdir/tenebra-apply-release" "$pkgdir/usr/bin/tenebra-apply-release"
    install -Dm644 "$srcdir/95-tenebra-os-release.hook" \
        "$pkgdir/usr/share/libalpm/hooks/95-tenebra-os-release.hook"
}
