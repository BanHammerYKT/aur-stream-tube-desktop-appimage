# Maintainer: BanHammer  <no@e.mail>

pkgname="stream-tube-desktop-appimage"
pkgver=1.0.4
pkgrel=1
pkgdesc="Native YouTube client for Windows in Rust, with SponsorBlock, DeArrow and Return YouTube Dislike built in"
arch=('x86_64')
url="https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop"
license=('MIT')
depends=('zlib' 'hicolor-icon-theme' 'fuse2')
options=(!strip !debug)
_appimage="${pkgname}-${pkgver}.AppImage"
source_x86_64=("${_appimage}::https://github.com/Avaneesh-Inamdar/Stream-Tube-Desktop/releases/download/v${pkgver}/StreamTube-${pkgver}-x86_64.AppImage")
noextract=("${_appimage}")
sha256sums_x86_64=('SKIP')
appname="Stream Tube"
_appname="streamtube"

prepare() {
    chmod +x "${_appimage}"
    ./"${_appimage}" --appimage-extract
}

build() {
    # Adjust .desktop so it will work outside of AppImage container
    sed -i -E "s|Exec=${_appname}|Exec=env DESKTOPINTEGRATION=false /usr/bin/${_appname}|"\
        "squashfs-root/io.github.avaneesh_inamdar.StreamTube.desktop"
    # Fix permissions; .AppImage permissions are 700 for all directories
    chmod -R a-x+rX squashfs-root/usr
}

package() {
    # AppImage
    install -Dm755 "${srcdir}/${_appimage}" "${pkgdir}/opt/${pkgname}/${pkgname}.AppImage"

    # Desktop file
    install -Dm644 "${srcdir}/squashfs-root/io.github.avaneesh_inamdar.StreamTube.desktop"\
            "${pkgdir}/usr/share/applications/io.github.avaneesh_inamdar.StreamTube.desktop"

    # Icon images
    install -dm755 "${pkgdir}/usr/share/"
    cp -a "${srcdir}/squashfs-root/usr/share/icons" "${pkgdir}/usr/share/"

    # Symlink executable
    install -dm755 "${pkgdir}/usr/bin"
    ln -s "/opt/${pkgname}/${pkgname}.AppImage" "${pkgdir}/usr/bin/${_appname}"
}
