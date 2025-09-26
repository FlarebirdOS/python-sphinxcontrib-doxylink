pkgname=python-sphinxcontrib-doxylink
pkgver=1.13.0
pkgrel=1
pkgdesc="A Sphinx extension to link to external Doxygen API documentation"
arch=('x86_64')
url="https://github.com/sphinx-contrib/doxylink"
license=('BSD-2-Clause')
depends=(
    'python'
    'python-dateutil'
    'python-docutils'
    'python-pyparsing'
    'python-requests'
    'python-sphinx'
)
makedepends=(
    'python-build'
    'python-installer'
    'python-poetry-core'
    'python-wheel'
)
source=(https://github.com/sphinx-contrib/doxylinkarchive/${pkgver}/doxylink-${pkgver}.tar.gz)
sha256sums=(047f8f4b9dbd104c004cfe24211af38b7a21fd707a103b214b6a5c5af3c4790c)

build() {
    cd doxylink-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd doxylink-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
