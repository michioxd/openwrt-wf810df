include $(TOPDIR)/rules.mk

PKG_NAME:=qca-nss-clients
PKG_RELEASE:=1
PKG_VERSION:=12.5.2024.09.11~51be82d
PKG_SOURCE:=$(PKG_NAME)-$(subst ~,.,$(PKG_VERSION)).tar.zst
PKG_SOURCE_URL:=https://github.com/kuncy7/nss-packages/releases/download/nss-source-tarballs
PKG_HASH:=876c3898cb4723fccd4a1c870324724dd7c4061ac89ec88db2226fd749c18b38
PKG_LICENSE:=ISC
PKG_BUILD_PARALLEL:=1
PKG_CONFIG_DEPENDS:=CONFIG_PACKAGE_kmod-qca-nss-drv-pppoe CONFIG_PACKAGE_kmod-qca-nss-drv-vlan-mgr

include $(INCLUDE_DIR)/kernel.mk
include $(INCLUDE_DIR)/package.mk

define KernelPackage/qca-nss-drv-pppoe
  SUBMENU:=Network Devices
  TITLE:=NSS PPPoE session manager
  DEPENDS:=@TARGET_qualcommax_ipq50xx +kmod-qca-nss-drv +kmod-pppoe +@NSS_DRV_PPPOE_ENABLE
  FILES:=$(PKG_BUILD_DIR)/pppoe/qca-nss-pppoe.ko
endef

define KernelPackage/qca-nss-drv-vlan-mgr
  SUBMENU:=Network Devices
  TITLE:=NSS 802.1Q interface manager
  DEPENDS:=@TARGET_qualcommax_ipq50xx +kmod-qca-nss-drv +@NSS_DRV_VLAN_ENABLE
  FILES:=$(PKG_BUILD_DIR)/vlan/qca-nss-vlan.ko
endef

define Build/Compile
	+$(MAKE) -C "$(LINUX_DIR)" \
	  CROSS_COMPILE="$(TARGET_CROSS)" \
	  ARCH="$(LINUX_KARCH)" \
	  M="$(PKG_BUILD_DIR)" \
	  NOSTDINC_FLAGS="$(KERNEL_NOSTDINC_FLAGS) -I$(STAGING_DIR)/usr/include/qca-nss-drv" \
	  CFLAGS_MODULE="-Wno-error" \
	  SoC=ipq50xx_64 \
	  $(if $(CONFIG_PACKAGE_kmod-qca-nss-drv-pppoe),pppoe=y) \
	  $(if $(CONFIG_PACKAGE_kmod-qca-nss-drv-vlan-mgr),vlan-mgr=y) \
	  $(KERNEL_MAKE_FLAGS) $(PKG_JOBS) modules
endef

$(eval $(call KernelPackage,qca-nss-drv-pppoe))
$(eval $(call KernelPackage,qca-nss-drv-vlan-mgr))
