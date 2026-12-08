# SPDX-License-Identifier: MIT

include $(TOPDIR)/rules.mk

PKG_NAME:=traefik
PKG_VERSION:=3.8.1
PKG_RELEASE:=1

PKG_SOURCE:=$(PKG_NAME)-v$(PKG_VERSION).src.tar.gz
PKG_SOURCE_URL:=https://github.com/traefik/traefik/releases/download/v$(PKG_VERSION)/
PKG_HASH:=1643f6e1443c72b920b2e1860d7d07d811a80cddd3a2c9b5789e40753fe98478

PKG_LICENSE:=MIT
PKG_LICENSE_FILES:=LICENSE.md
PKG_MAINTAINER:=Bruce Chen <a805899926@gmail.com>

PKG_BUILD_DEPENDS:=golang1.27/host
PKG_BUILD_PARALLEL:=1
PKG_BUILD_FLAGS:=no-mips16

TRAEFIK_BUILD_CODENAME:=langres
TRAEFIK_BUILD_DATE:=$(shell date -d @$(SOURCE_DATE_EPOCH) +%FT%TZ)

GO_PKG:=github.com/traefik/traefik/v3
GO_PKG_LDFLAGS:=-w -s
GO_PKG_LDFLAGS_X:=$(GO_PKG)/pkg/version.Version=$(PKG_VERSION) \
		$(GO_PKG)/pkg/version.Codename=$(TRAEFIK_BUILD_CODENAME) \
		$(GO_PKG)/pkg/version.BuildDate=$(TRAEFIK_BUILD_DATE)

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/feeds/packages/lang/golang/golang-package.mk

TAR_CMD=$(HOST_TAR) -C $(1) $(TAR_OPTIONS)

define Package/traefik
  SECTION:=net
  CATEGORY:=Network
  TITLE:=Traefik web server
  URL:=https://github.com/traefik/traefik
  DEPENDS:=$(GO_ARCH_DEPENDS) +ca-bundle
endef

define Package/traefik/conffiles
/etc/traefik/
endef

define Package/traefik/description
  Traefik is a modern HTTP reverse proxy and load balancer made to deploy microservices with ease.
endef

define Package/traefik/install
	$(INSTALL_DIR) $(1)/usr/bin/
	$(INSTALL_BIN) $(GO_PKG_BUILD_BIN_DIR)/traefik $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/traefik
	$(INSTALL_DIR) $(1)/etc/traefik/conf.d
	$(INSTALL_CONF) ./files/traefik.yml $(1)/etc/traefik/traefik.yml
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/traefik.init $(1)/etc/init.d/traefik
endef

$(eval $(call GoBinPackage,traefik))
$(eval $(call BuildPackage,traefik))
