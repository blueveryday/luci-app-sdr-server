include $(TOPDIR)/rules.mk

PKG_NAME:=libairspy
PKG_VERSION:=1.0.10
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/airspy/airspyone_host.git
PKG_SOURCE_VERSION:=229d5a5045b890621cd9cc200a19b1541c6021ae
PKG_MIRROR_HASH:=skip

PKG_LICENSE:=BSD-3-Clause
PKG_BUILD_PARALLEL:=1
PKG_INSTALL:=1

CMAKE_SOURCE_SUBDIR:=libairspy

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/cmake.mk

# 上游 CMakeLists 写的是 cmake_minimum_required(VERSION 2.8)，CMake 4.x 已不接受
CMAKE_OPTIONS += -DCMAKE_POLICY_VERSION_MINIMUM=3.5

define Package/libairspy
  SECTION:=libs
  CATEGORY:=Libraries
  TITLE:=Airspy R2/Mini host library
  URL:=https://github.com/airspy/airspyone_host
  DEPENDS:=+libusb-1.0 +libpthread
endef

define Package/libairspy/description
  Host library for Airspy R2 / Airspy Mini SDR receivers.
endef

# sdr-server 用 #include <airspy.h>，所以头文件同时放一份到 /usr/include 根目录
define Build/InstallDev
	$(INSTALL_DIR) $(1)/usr/include/libairspy $(1)/usr/lib/pkgconfig
	$(CP) $(PKG_INSTALL_DIR)/usr/include/libairspy/*.h $(1)/usr/include/libairspy/
	$(CP) $(PKG_INSTALL_DIR)/usr/include/libairspy/*.h $(1)/usr/include/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libairspy.so* $(1)/usr/lib/
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/pkgconfig/libairspy.pc $(1)/usr/lib/pkgconfig/
endef

# sdr-server 运行时 dlopen("libairspy.so")，必须带上无版本号的 .so 链接
define Package/libairspy/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(CP) $(PKG_INSTALL_DIR)/usr/lib/libairspy.so* $(1)/usr/lib/
endef

$(eval $(call BuildPackage,libairspy))
