include $(TOPDIR)/rules.mk

PKG_NAME:=Xray-core
PKG_VERSION:=26.12.31
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-$(PKG_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/XTLS/Xray-core/tar.gz/v$(PKG_VERSION)?
PKG_HASH:=f6f3d5d896a5f7bd393b7ef6883232d16b44cc3a52fbc4432809c5952119d3a9

PKG_MAINTAINER:=Tianling Shen <cnsztl@immortalwrt.org>
PKG_LICENSE:=MPL-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1
PKG_USE_MIPS16:=0
PKG_BUILD_FLAGS:=no-mips16

GO_PKG:=github.com/xtls/xray-core
GO_PKG_BUILD_PKG:=$(GO_PKG)/main
GO_PKG_LDFLAGS_X:= \
	$(GO_PKG)/core.build=OpenWrt \
	$(GO_PKG)/core.version=$(PKG_VERSION)

XRAY_FILES:=$(TOPDIR)/feeds/packages/net/xray-core/files
PKG_FILE_DEPENDS+=$(XRAY_FILES)/xray.init $(XRAY_FILES)/xray.conf $(XRAY_FILES)/config.json.example \
	$(XRAY_FILES)/vpoint_socks_vmess.json $(XRAY_FILES)/vpoint_vmess_freedom.json

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

define Package/xray/template
  TITLE:=A platform for building proxies to bypass network restrictions
  SECTION:=net
  CATEGORY:=Network
  URL:=https://xtls.github.io
endef

define Package/xray-core
  $(call Package/xray/template)
  DEPENDS:=$(GO_ARCH_DEPENDS) +ca-bundle
endef

define Package/xray-example
  $(call Package/xray/template)
  TITLE+= (example configs)
  DEPENDS:=xray-core
  PKGARCH:=all
endef

define Package/xray/description
  Xray, Penetrates Everything. It helps you to build your own computer network.
  It secures your network connections and thus protects your privacy.
endef

define Package/xray-core/description
  $(call Package/xray/description)
endef

define Package/xray-example/description
  $(call Package/xray/description)

  This includes example configuration files for xray-core.
endef

define Package/xray-core/conffiles
/etc/xray/
/etc/config/xray
endef

define Package/xray-core/install
	$(call GoPackage/Package/Install/Bin,$(PKG_INSTALL_DIR))
	$(INSTALL_DIR) $(1)/usr/bin/
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/usr/bin/main $(1)/usr/bin/xray
	$(INSTALL_DIR) $(1)/etc/xray $(1)/etc/config $(1)/etc/init.d
	$(INSTALL_DATA) $(XRAY_FILES)/config.json.example $(1)/etc/xray/
	$(INSTALL_CONF) $(XRAY_FILES)/xray.conf $(1)/etc/config/xray
	$(INSTALL_BIN) $(XRAY_FILES)/xray.init $(1)/etc/init.d/xray
endef

define Package/xray-example/conffiles
/etc/xray/vpoint_socks_vmess.json
/etc/xray/vpoint_vmess_freedom.json
endef

define Package/xray-example/install
	$(INSTALL_DIR) $(1)/etc/xray/
	$(INSTALL_DATA) $(XRAY_FILES)/vpoint_socks_vmess.json $(1)/etc/xray/
	$(INSTALL_DATA) $(XRAY_FILES)/vpoint_vmess_freedom.json $(1)/etc/xray/
endef

$(eval $(call BuildPackage,xray-core))
$(eval $(call BuildPackage,xray-example))
