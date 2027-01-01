#
# Copyright (c) 2018-2026 Nick Peng (pymumu@gmail.com)
# This is free software, licensed under the GNU General Public License v3.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=smartdns
PKG_VERSION:=48.5.20261230
PKG_RELEASE:=1

PKG_SOURCE_VERSION:=f63f22d8d9c534455e49e6317c3c98667ee770a0
ifeq ($(BUILD_VARIANT),ui)
PKG_SOURCE:=$(PKG_NAME)-$(PKG_SOURCE_VERSION)-vendor.tar.zst
PKG_SOURCE_URL:=@OPENWRT
PKG_SOURCE_PROTO:=cargo-vendor-archive
PKG_VENDOR_FILE:=$(PKG_NAME)-$(PKG_SOURCE_VERSION).tar.gz
PKG_VENDOR_URL:=https://codeload.github.com/smartdns/smartdns/tar.gz/$(PKG_SOURCE_VERSION)?
PKG_VENDOR_HASH:=20696b359ca2b71f768a746d12e008489baeaa50d7e5b3118d4c20b88a537c98
PKG_VENDOR_SUBDIR:=plugin/smartdns-ui
PATCH_DIR:=$(CURDIR)/ui-patches
PKG_VENDOR_MANIFEST_PATCH:=$(PATCH_DIR)/100-smartdns-ui-cargo-lock.patch
PKG_HASH:=daa1bbac82fa30917e4eec097b010c0f0272f5b2d253b08b873b9716fa07fb7e
else
PKG_SOURCE:=$(PKG_NAME)-$(PKG_SOURCE_VERSION).tar.gz
PKG_SOURCE_URL:=https://codeload.github.com/smartdns/smartdns/tar.gz
PKG_SOURCE_URL_FILE:=$(PKG_SOURCE_VERSION)
PKG_HASH:=20696b359ca2b71f768a746d12e008489baeaa50d7e5b3118d4c20b88a537c98
endif
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(BUILD_VARIANT)/$(PKG_NAME)-$(PKG_SOURCE_VERSION)

SMARTDNS_WEBUI_SOURCE_VERSION:=67605469753e20aec4aab355e69e8b8d9398c9b9
SMARTDNS_WEBUI_SOURCE:=$(PKG_NAME)-webui-$(SMARTDNS_WEBUI_SOURCE_VERSION).tar.gz
SMARTDNS_WEBUI_SOURCE_URL:=https://codeload.github.com/smartdns/smartdns-webui/tar.gz
SMARTDNS_WEBUI_SOURCE_URL_FILE:=$(SMARTDNS_WEBUI_SOURCE_VERSION)
SMARTDNS_WEBUI_HASH:=53b822ed28182bcbd95fd287087d7309d7866439574648cffd2c844152ed2ca7

PKG_MAINTAINER:=Nick Peng <pymumu@gmail.com>
PKG_LICENSE:=GPL-3.0-or-later
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1

NATIVE_DEV_DEPENDS:=libopenssl-dev zlib-dev
NATIVE_TOOL_DEPENDS/ui:=libclang clang rust cargo rust-std RUST_SCCACHE:sccache node

include $(INCLUDE_DIR)/package.mk
include $(INCLUDE_DIR)/rust-values.mk

NATIVE_MAKE_FLAGS+=VER=$(PKG_VERSION)

define Package/smartdns/default
  SECTION:=net
  CATEGORY:=Network
  SUBMENU:=IP Addresses and Names
  URL:=https://www.github.com/smartdns/smartdns/
endef

define Package/smartdns
  $(Package/smartdns/default)
  VARIANT:=server
  DEFAULT_VARIANT:=1
  TITLE:=smartdns server
  DEPENDS:=+libpthread +libopenssl +libatomic +zlib
endef

define Package/smartdns/description
SmartDNS is a local DNS server which accepts DNS query requests from local network clients,
gets DNS query results from multiple upstream DNS servers concurrently, and returns the fastest IP to clients.
Unlike dnsmasq's all-servers, smartdns returns the fastest IP, and encrypt DNS queries with DoT or DoH. 
endef

define Package/smartdns/conffiles
/etc/config/smartdns
/etc/smartdns/address.conf
/etc/smartdns/blacklist-ip.conf
/etc/smartdns/custom.conf
/etc/smartdns/domain-block.list
/etc/smartdns/domain-forwarding.list
endef

define Package/smartdns/install
	$(INSTALL_DIR) $(1)/usr/sbin $(1)/etc/config $(1)/etc/init.d
	$(INSTALL_DIR) $(1)/etc/smartdns $(1)/etc/smartdns/domain-set $(1)/etc/smartdns/conf.d/
	$(INSTALL_DIR) $(1)/etc/smartdns/ip-set $(1)/etc/smartdns/download
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/src/smartdns $(1)/usr/sbin/smartdns
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/package/openwrt/files/etc/init.d/smartdns $(1)/etc/init.d/smartdns
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/package/openwrt/address.conf $(1)/etc/smartdns/address.conf
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/package/openwrt/blacklist-ip.conf $(1)/etc/smartdns/blacklist-ip.conf
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/package/openwrt/custom.conf $(1)/etc/smartdns/custom.conf
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/package/openwrt/domain-block.list $(1)/etc/smartdns/domain-block.list
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/package/openwrt/domain-forwarding.list $(1)/etc/smartdns/domain-forwarding.list
	$(INSTALL_CONF) $(PKG_BUILD_DIR)/package/openwrt/files/etc/config/smartdns $(1)/etc/config/smartdns
endef

define Package/smartdns-ui
  $(Package/smartdns/default)
  VARIANT:=ui
  TITLE:=smartdns dashboard
  DEPENDS:=+smartdns $(RUST_PKG_DEPENDS)
endef

define Package/smartdns-ui/description
A dashboard ui for smartdns server.
endef

define Package/smartdns-ui/install
	$(INSTALL_DIR) $(1)/usr/lib
	$(INSTALL_DIR) $(1)/etc/smartdns/conf.d/
	$(INSTALL_DIR) $(1)/usr/share/smartdns/wwwroot
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/plugin/smartdns-ui/target/$(RUSTC_TARGET_ARCH)/$(CARGO_PKG_PROFILE)/libsmartdns_ui.so $(1)/usr/lib/smartdns_ui.so
	$(CP) $(PKG_BUILD_DIR)/smartdns-webui/out/* $(1)/usr/share/smartdns/wwwroot
endef

ifeq ($(BUILD_VARIANT),ui)
include $(INCLUDE_DIR)/rust-package.mk
NPM_LOCK_SOURCE:=$(DL_DIR)/$(SMARTDNS_WEBUI_SOURCE)
NPM_ARCHIVE_HASH:=$(SMARTDNS_WEBUI_HASH)
include $(TOPDIR)/feeds/packages/lang/node/npm-lock.mk

define Download/smartdns-webui
	FILE:=$(SMARTDNS_WEBUI_SOURCE)
	URL:=$(SMARTDNS_WEBUI_SOURCE_URL)
	URL_FILE:=$(SMARTDNS_WEBUI_SOURCE_URL_FILE)
	HASH:=$(SMARTDNS_WEBUI_HASH)
endef
$(eval $(call Download,smartdns-webui))

define Build/Prepare
	$(call Build/Prepare/Default)
	$(INSTALL_DIR) $(PKG_BUILD_DIR)/smartdns-webui
	$(TAR) -C $(PKG_BUILD_DIR)/smartdns-webui --strip-components=1 -xf $(DL_DIR)/$(SMARTDNS_WEBUI_SOURCE)
	$(call Npm/Prepare,$(PKG_BUILD_DIR)/smartdns-webui)
endef

define Build/Compile
	$(call Build/Compile/Cargo/Build,plugin/smartdns-ui,--lib --features build-release)
	$(call Npm/Install,smartdns-webui)
	$(NATIVE_PKG_RUN) --chdir /work/src/smartdns-webui --env NEXT_TELEMETRY_DISABLED=1 \
		--env npm_config_offline=true -- /usr/bin/npm run build
endef
else
define Build/Compile
	$(call Build/Compile/Default,-C src smartdns)
endef
endif

$(eval $(call BuildPackage,smartdns))
$(eval $(call BuildPackage,smartdns-ui))
