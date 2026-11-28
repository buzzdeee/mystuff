COMMENT =		download Home Connect appliance profile archives

GH_ACCOUNT =		bruestel
GH_PROJECT =		homeconnect-profile-downloader
GH_TAGNAME =		2.0.0-beta.3

# OpenBSD packages prefer tilde before pre-release identifiers
PKGNAME =		${GH_PROJECT}-${GH_TAGNAME:S/-beta./~beta/}

CATEGORIES =		misc

# MIT
PERMIT_PACKAGE =	Yes

MODULES =		devel/cargo

# Add any C/GTK/WebKit libraries required by wry/reqwest/crates on OpenBSD
WANTLIB +=		${MODCARGO_WANTLIB} c m pthread
WANTLIB +=		gio-2.0 glib-2.0 gobject-2.0
WANTLIB +=		cairo dbus-1 gdk-3 gdk_pixbuf-2.0 gtk-3 javascriptcoregtk-4.1
WANTLIB +=		soup-3.0 webkit2gtk-4.1


# Populate LIB_DEPENDS / RUN_DEPENDS / BUILD_DEPENDS after inspecting
# Cargo.toml and running `make port-lib-depends-check`
LIB_DEPENDS += 		devel/glib2 \
			graphics/cairo \
			graphics/gdk-pixbuf2 \
			www/webkitgtk4

SEPARATE_BUILD =	Yes
CONFIGURE_STYLE =	cargo

MODCARGO_INSTALL_TARGET_PATHS =	app \
				login-helper

.include "crates.inc"

.include <bsd.port.mk>
