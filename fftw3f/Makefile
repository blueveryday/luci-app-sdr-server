include $(TOPDIR)/rules.mk

PKG_NAME:=fftw3f
PKG_VERSION:=3.3.10
PKG_RELEASE:=1

PKG_SOURCE:=fftw-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://www.fftw.org/ \
	http://www.fftw.org/
PKG_HASH:=56c932549852cddcfafdab3820b0200c7742675be92179e59e6215b340e26467
PKG_BUILD_DIR:=$(BUILD_DIR)/fftw-$(PKG_VERSION)

PKG_LICENSE:=GPL-2.0-or-later
PKG_LICENSE_FILES:=COPYING

PKG_INSTALL:=1
PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk

define Package/libfftw3f
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=FFTW single precision (float) library
  URL:=https://www.fftw.org/
  DEPENDS:=+libpthread
endef

define Package/libfftw3f/description
  FFTW is a C library for computing the discrete Fourier transform.
  This package contains the single precision (fftw3f) build.
endef

CONFIGURE_ARGS += \
	--enable-float \
	--enable-shared \
	--disable-static \
	--enable-threads \
	--disable-fortran

ifeq ($(ARCH),x86_64)
  CONFIGURE_ARGS += --enable-sse2
endif

define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/include/fftw3.h $(1)/usr/include/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libfftw3f*.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/fftw3f.pc $(1)/usr/lib/pkgconfig/
	if [ -d $(PKG_INSTALL_DIR)/usr/lib/cmake ]; then \
		$(INSTALL_DIR) $(1)/usr/lib/cmake; \
		$(CP) $(PKG_INSTALL_DIR)/usr/lib/cmake/* $(1)/usr/lib/cmake/; \
	fi
endef

define Package/libfftw3f/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libfftw3f*.so.* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libfftw3f))
