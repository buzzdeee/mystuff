COMMENT=	SANE scanner frontend based on GNUstep

GH_ACCOUNT =	poroussel
GH_PROJECT =	paperscan
GH_TAGNAME =	v0.4
#DISTNAME=	paperscan-${VERSION}
CATEGORIES+=	productivity

MODULES =	x11/gnustep

WANTLIB +=	Renaissance c++abi sane

LIB_DEPENDS +=	graphics/sane-backends \
		x11/gnustep/renaissance

.include <bsd.port.mk>
