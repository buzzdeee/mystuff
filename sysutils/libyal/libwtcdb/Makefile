COMMENT =	access the Windows Explorer thumbnail cache database

VERSION =	20260527
BASENAME =	libwtcdb
DISTNAME =	${BASENAME}-experimental-${VERSION}
PKGNAME =	${DISTNAME:S/-experimental//}

SHARED_LIBS +=  wtcdb		0.0 # 1.0

WANTLIB += c bfio iconv intl pthread
WANTLIB += ${MODPY_WANTLIB}

MODULES =		lang/python

LIB_DEPENDS +=	devel/libbfio

# Tests use autoconf
AUTOCONF_VERSION =	2.72
TEST_DEPENDS +=		devel/autoconf/${AUTOCONF_VERSION}

CONFIGURE_ARGS =	--enable-verbose-output \
			--enable-debug-output

.include <bsd.port.mk>
