# Maintainer: Achmad Fathoni<fathoni.id(at)gmail.com>
# Contributor: Tong Chunli<t.cunly at 163 dot com>
pkgname=python-colcon-devtools
_name=${pkgname:7}
pkgver=0.3.0
pkgrel=1
pkgdesc="An extension for colcon-core to provide information about the plugin system."
arch=(any)
url="https://pypi.org/project/colcon-devtools/"
license=('Apache')
depends=('python-colcon-core')
makedepends=('python-setuptools' 'flake8')
source=(
    https://github.com/colcon/colcon-devtools/archive/refs/tags/${pkgver}.tar.gz 
    colcon-devtools-0.3.0.patch
    https://github.com/myint/scspell/archive/refs/tags/v2.3.tar.gz
)
sha256sums=('8363080c03e41c1fe4c884955e32a5dbc2be34269d838a97146042b3af91a53d'
            '7d9545becf8f7055ce1c676a15144934f2d00db10132a31a396c9a8da18987a4'
            '76e783a70d61d0cac4edf953471902a85a9ca9f8991c2b52a08af10810d7e195')

prepare() {
    cd colcon-devtools-0.3.0
    patch -Np1 -i ../colcon-devtools-0.3.0.patch
}

build() {
    cd ${srcdir}/${_name}-${pkgver}
    python -m build --wheel --no-isolation
}

check() {
    cd ${srcdir}/${_name}-${pkgver}/test
    pytest test_flake8.py
    pytest test_copyright_license.py
    PYTHONPATH=${srcdir}/scspell-2.3 pytest test_spell_check.py
}

package() {
    cd ${srcdir}/${_name}-${pkgver}
    python -m installer --destdir="${pkgdir}" dist/*.whl
    install -D -m644 README.rst -t "${pkgdir}/usr/share/doc/${pkgname}"
}
