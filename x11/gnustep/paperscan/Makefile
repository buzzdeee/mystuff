COMMENT=	SANE scanner frontend based on GNUstep

GH_ACCOUNT =	poroussel
GH_PROJECT =	paperscan
GH_TAGNAME =	v0.6
#DISTNAME=	paperscan-${VERSION}
CATEGORIES+=	productivity

MODULES =	x11/gnustep

WANTLIB +=	Renaissance c++abi sane

LIB_DEPENDS +=	graphics/sane-backends \
		x11/gnustep/renaissance

RUN_DEPENDS +=	print/unpaper

.include <bsd.port.mk>
