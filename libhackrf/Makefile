include $(TOPDIR)/rules.mk

PKG_NAME:=libhackrf
PKG_VERSION:=2026.01.3
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/greatscottgadgets/hackrf.git
PKG_SOURCE_VERSION:=1cfe7dfe98d333450217d50e3f3a1ad0702e000f
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=GPL-2.0-or-later
PKG_BUILD_PARALLEL:=1
PKG_INSTALL:=1

CMAKE_SOURCE_SUBDIR:=host/libhackrf

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

CMAKE_OPTIONS += \
	-DINSTALL_UDEV_RULES=OFF \
	-DRELEASE=$(PKG_VERSION)

define Package/libhackrf
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=HackRF host library
  URL:=https://github.com/greatscottgadgets/hackrf
  DEPENDS:=+libusb-1.0 +libpthread
endef

define Package/libhackrf/description
  Host library for HackRF One SDR transceivers.
endef

# sdr-server 用 #include <hackrf.h>，所以头文件同时放一份到 /usr/include 根目录
define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/libhackrf $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/include/libhackrf/*.h $(1)/usr/include/libhackrf/
	$(CP) $(PKG_INSTALL_DIR)/usr/include/libhackrf/*.h $(1)/usr/include/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libhackrf.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libhackrf.pc $(1)/usr/lib/pkgconfig/
endef

# sdr-server 运行时 dlopen("libhackrf.so")，必须带上无版本号的 .so 链接
define Package/libhackrf/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libhackrf.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libhackrf))
