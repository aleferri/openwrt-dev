include $(TOPDIR)/rules.mk

PKG_NAME:=b43-next
PKG_RELEASE:=1

PKG_SOURCE_PROTO:=git
PKG_SOURCE_URL:=https://github.com/aleferri/b43-next.git
PKG_SOURCE_DATE:=2026-12-10
PKG_SOURCE_VERSION:=98058939281a20be3e11b4e06f50a412eb1a8842
PKG_MIRROR_HASH:=a217cea7d12ad3dcac8427ed3f262b9997118a8ca711cf905a1514532cc06d46

PKG_LICENSE:=GPL-2.0-only
PKG_LICENSE_FILES:=LICENSE
PKG_MAINTAINER:=Ville Takio <ville+git@takio.fi>
PKG_BUILD_PARALLEL:=1

B43_NEXT_PHYS_ALL:=g n lp ht lcn lcn40 ac
PKG_CONFIG_DEPENDS:=CONFIG_B43_NEXT_DFS CONFIG_B43_NEXT_CALSTAT \
	$(foreach phy,$(B43_NEXT_PHYS_ALL),CONFIG_B43_NEXT_PHY_$(call toupper,$(phy)))

STAMP_CONFIGURED_DEPENDS := $(STAGING_DIR)/usr/include/mac80211-backport/backport/autoconf.h

include $(INCLUDE_DIR)/kernel.mk
include $(INCLUDE_DIR)/package.mk

define KernelPackage/b43-next
  SUBMENU:=Wireless Drivers
  TITLE:=Broadcom 43xx wireless support, out of tree (b43-next)
  URL:=https://github.com/aleferri/b43-next
  KCONFIG:=CONFIG_HW_RANDOM=y
  DEPENDS:=@PCI_SUPPORT +kmod-mac80211 +kmod-lib-cordic \
	+@KERNEL_PAGE_POOL +B43_NEXT_PHY_AC:b43-firmware-784-ac @!TARGET_uml \
	$(if $(CONFIG_B43_NEXT_USE_SSB),+kmod-ssb) \
	$(if $(CONFIG_B43_NEXT_USE_BCMA),+kmod-bcma)
  CONFLICTS:=kmod-b43
  FILES:=$(PKG_BUILD_DIR)/b43-next.ko
  AUTOLOAD:=$(call AutoProbe,b43-next)
  MODPARAMS.b43-next:=fwpostfix=-784
  MENU:=1
endef

define KernelPackage/b43-next/description
 b43 out of tree, on the kernel's bcma and ssb: the AC-PHY of the BCM4352
 and BCM4360, the LCN-PHY of the BCM4313 and the 802.11n work of b43-next,
 for the PCIe cards and SoC cores b43 drives.

 It loads firmware 784.2 from /lib/firmware/b43-784. The AC-PHY files
 (b43-firmware-784-ac) come with the AC-PHY; add the b43-firmware-784
 package of each other PHY type on the device (-n, -ht, -lp, -g, -lcn).
 A device that lists its b43-firmware-784 packages gets only their PHY
 families built by default.
endef

define KernelPackage/b43-next/config
	config B43_NEXT_USE_SSB
		tristate
		select PACKAGE_kmod-ssb
		depends on !TARGET_bcm47xx && !TARGET_bcm53xx
		default PACKAGE_kmod-b43-next if B43_NEXT_PHY_G || B43_NEXT_PHY_LP || \
			B43_NEXT_PHY_N

	config B43_NEXT_USE_BCMA
		tristate
		select PACKAGE_kmod-bcma
		depends on !TARGET_bcm47xx && !TARGET_bcm53xx
		default PACKAGE_kmod-b43-next if B43_NEXT_PHY_N || B43_NEXT_PHY_HT || \
			B43_NEXT_PHY_LCN || B43_NEXT_PHY_LCN40 || B43_NEXT_PHY_AC

	# 784.2 has no LCN40-PHY files, b43-firmware-784-lcn carries empty ones
	config B43_NEXT_PHYS_FROM_DEVICE
		bool
		default y if DEFAULT_b43-firmware-784-g || DEFAULT_b43-firmware-784-lp || \
			DEFAULT_b43-firmware-784-n || DEFAULT_b43-firmware-784-dsl3580l || \
			DEFAULT_b43-firmware-784-ht || DEFAULT_b43-firmware-784-lcn || \
			DEFAULT_b43-firmware-784-ac

  if PACKAGE_kmod-b43-next

	comment "PHY families: g and lp are on SSB, ht, lcn, lcn40 and ac on BCMA, n on both"

	config B43_NEXT_PHY_G
		bool "G-PHY (BCM4306, BCM4311, BCM4318)"
		default y if DEFAULT_b43-firmware-784-g || !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_PHY_LP
		bool "LP-PHY (BCM4312)"
		default y if DEFAULT_b43-firmware-784-lp || !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_PHY_N
		bool "N-PHY (BCM4321, BCM4322, BCM43224, BCM43225, BCM6362)"
		default y if DEFAULT_b43-firmware-784-n || \
			DEFAULT_b43-firmware-784-dsl3580l || !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_PHY_HT
		bool "HT-PHY (BCM4331)"
		default y if DEFAULT_b43-firmware-784-ht || !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_PHY_LCN
		bool "LCN-PHY (BCM4313)"
		default y if DEFAULT_b43-firmware-784-lcn || !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_PHY_LCN40
		bool "LCN40-PHY (BCM43142)"
		default y if !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_PHY_AC
		bool "AC-PHY (BCM4352, BCM4360)"
		select DRIVER_11AC_SUPPORT
		default y if DEFAULT_b43-firmware-784-ac || !B43_NEXT_PHYS_FROM_DEVICE

	config B43_NEXT_DFS
		bool "Radar channels in AP mode on the AC-PHY (not a certified detector)"
		depends on B43_NEXT_PHY_AC
		default y
		help
		  Lets an AP on the BCM4352/BCM4360 run on DFS channels, with the
		  short-pulse radar detection of b43-next. Tested on the RT-AC66U
		  B1 and the RT-AC68U V3; not a certified radar detector. Without
		  it, the AC-PHY stays off the radar channels.

	config B43_NEXT_CALSTAT
		bool "Calibration statistics in debugfs, started at boot"
		select KERNEL_DEBUG_FS
		default y
		help
		  Builds the driver with debugfs and the calibration statistics,
		  and starts them at boot, before the radios come up. They are in
		  /sys/kernel/debug/b43_next/phyN/cal/; writing 0 to cal/enable
		  stops them and frees their storage, 1 starts them anew.

  endif
endef

NOSTDINC_FLAGS := \
	$(KERNEL_NOSTDINC_FLAGS) \
	-I$(STAGING_DIR)/usr/include/mac80211-backport/uapi \
	-I$(STAGING_DIR)/usr/include/mac80211-backport \
	-I$(STAGING_DIR)/usr/include/mac80211/uapi \
	-I$(STAGING_DIR)/usr/include/mac80211 \
	-include backport/autoconf.h \
	-include backport/backport.h

# mac80211 comes from the backports, not from the kernel's .config. No SDIO
# host, as in kmod-b43: on a kernel with MMC it would need kmod-mmc.
PKG_MAKE_FLAGS := CONFIG_MAC80211=m CONFIG_MMC= B43_NEXT_KERNEL_BUS=y
ifdef CONFIG_LEDS_TRIGGERS
  PKG_MAKE_FLAGS += CONFIG_MAC80211_LEDS=y
endif
ifdef CONFIG_B43_NEXT_DFS
  PKG_MAKE_FLAGS += B43_NEXT_DFS=y CONFIG_CFG80211_CERTIFICATION_ONUS=y
endif
ifdef CONFIG_B43_NEXT_CALSTAT
  PKG_MAKE_FLAGS += B43_NEXT_DEBUG=y B43_NEXT_CALSTAT=y
endif

# Without B43_NEXT_PHYS the driver builds every family whose bus the kernel
# has; a list given has to be built whole.
B43_NEXT_PHYS:=$(strip $(foreach phy,$(B43_NEXT_PHYS_ALL),$(if $(CONFIG_B43_NEXT_PHY_$(call toupper,$(phy))),$(phy))))
ifneq ($(B43_NEXT_PHYS),$(B43_NEXT_PHYS_ALL))
  PKG_MAKE_FLAGS += B43_NEXT_PHYS="$(B43_NEXT_PHYS)"
endif

define Build/Compile
	+$(KERNEL_MAKE) $(PKG_JOBS) \
		$(PKG_MAKE_FLAGS) \
		M="$(PKG_BUILD_DIR)" \
		NOSTDINC_FLAGS="$(NOSTDINC_FLAGS)" \
		modules
endef

ifdef CONFIG_B43_NEXT_CALSTAT
define KernelPackage/b43-next/install
	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) ./files/b43-next-calstat.init $(1)/etc/init.d/b43-next-calstat
endef
endif

$(eval $(call KernelPackage,b43-next))
