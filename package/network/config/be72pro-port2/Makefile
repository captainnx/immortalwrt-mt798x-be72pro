include $(TOPDIR)/rules.mk

PKG_NAME:=be72pro-port2
PKG_VERSION:=1.0
PKG_RELEASE:=2

include $(INCLUDE_DIR)/package.mk

define Package/be72pro-port2
  SECTION:=net
  CATEGORY:=Network
  TITLE:=BE72PRO port 2 WAN/LAN selection
  DEPENDS:=@TARGET_mediatek_filogic +swconfig +tcpdump +pppoe-discovery +coreutils-timeout
endef

define Build/Compile
endef

define Package/be72pro-port2/conffiles
/etc/config/be72pro_port2
endef

define Package/be72pro-port2/install
	$(INSTALL_DIR) $(1)/etc/config $(1)/etc/init.d $(1)/etc/uci-defaults $(1)/usr/sbin
	$(INSTALL_CONF) ./files/be72pro_port2 $(1)/etc/config/be72pro_port2
	$(INSTALL_BIN) ./files/be72pro-port2.init $(1)/etc/init.d/be72pro-port2
	$(INSTALL_DATA) ./files/08-be72pro-port2 $(1)/etc/uci-defaults/08-be72pro-port2
	$(INSTALL_BIN) ./files/be72pro-port2 $(1)/usr/sbin/be72pro-port2
endef

$(eval $(call BuildPackage,be72pro-port2))
