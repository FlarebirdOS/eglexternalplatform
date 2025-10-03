pkgname=eglexternalplatform
pkgver=1.2.1
pkgrel=1
pkgdesc="EGL External Platform interface"
arch=('x86_64')
url="https://github.com/NVIDIA/eglexternalplatform"
license=('MIT')
depends=('libglvnd')
makedepends=(
    'git'
    'meson'
)
source=(git+ssh://git@github.com/NVIDIA/eglexternalplatform#tag=${pkgver})
sha256sums=(d584502eaa1431155c5c309e5cd37ad1d39cd64068dda51738eec59cf5e7e2e1)

build() {
    cd ${pkgname}

    local meson_args=(
        --includedir /usr/include/EGL
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}
}
