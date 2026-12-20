COMMENT =		daemon for communication with eBUS heating systems

GH_ACCOUNT =		john30
GH_PROJECT =		ebusd
GH_TAGNAME =		26.1

CATEGORIES =		comms

# GPLv3
PERMIT_PACKAGE =	Yes

WANTLIB += 		${COMPILER_LIBCXX} c m mosquitto
WANTLIB +=      	lib/eopenssl35/crypto lib/eopenssl35/ssl

COMPILER =		base-clang ports-gcc
COMPILER_LANGS =	c++

MODULES =		devel/cmake

LIB_DEPENDS +=		net/mosquitto \
			security/openssl/3.5

CONFIGURE_ARGS +=	-DHAVE_MQTT=ON
CONFIGURE_ARGS +=	-DOPENSSL_ROOT_DIR=${LOCALBASE}/lib/eopenssl35 \
			-DOPENSSL_INCLUDE_DIR=${LOCALBASE}/include/eopenssl35 \
			-DOPENSSL_CRYPTO_LIBRARY=${LOCALBASE}/lib/eopenssl35/libcrypto.so \
			-DOPENSSL_SSL_LIBRARY=${LOCALBASE}/lib/eopenssl35/libssl.so

CONFIGURE_ARGS +=	-DHAVE_SSL=${LOCALBASE}/lib/eopenssl35/libssl.so \
			-DLIB_CRYPTO=${LOCALBASE}/lib/eopenssl35/libcrypto.so \
			-DCMAKE_CXX_FLAGS="-I${LOCALBASE}/include/eopenssl35"

CONFIGURE_ARGS +=	-DCMAKE_CXX_FLAGS="-I${LOCALBASE}/include/eopenssl35 -I${LOCALBASE}/include" \
			-DCMAKE_C_FLAGS="-I${LOCALBASE}/include/eopenssl35 -I${LOCALBASE}/include" \
			-DCMAKE_EXE_LINKER_FLAGS="-L${LOCALBASE}/lib/eopenssl35 -L${LOCALBASE}/lib -Wl,-rpath,${LOCALBASE}/lib/eopenssl35 -Wl,-rpath,${LOCALBASE}/lib"

#CONFIGURE_ARGS +=	-DCMAKE_EXE_LINKER_FLAGS="-L${LOCALBASE}/lib/eopenssl35 -Wl,-rpath,${LOCALBASE}/lib/eopenssl35" \
#			-DCMAKE_SHARED_LINKER_FLAGS="-L${LOCALBASE}/lib/eopenssl35 -Wl,-rpath,${LOCALBASE}/lib/eopenssl35"

CONFIGURE_ARGS +=	-DCMAKE_INSTALL_PREFIX=${PREFIX} \
			-DCMAKE_INSTALL_BINDIR=bin \
			-DCMAKE_INSTALL_SYSCONFDIR=share/examples/ebusd



# OpenBSD hat kein glibc; ggf. Patches in patches/ noetig (z. B. getopt/ppoll)
NO_TEST =		Yes

.include <bsd.port.mk>

