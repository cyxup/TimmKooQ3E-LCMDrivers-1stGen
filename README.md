=====================================================================
 TIMMKOO Q3E / Q5 (MT6582, qHD 540x960) - LCM / LCD panel driver sources
 For a kernel dev (GPL, MediaTek LCM framework)
=====================================================================

## ★ CONFIRMED FOR THIS PLAYER (read this first)
The bootloader passes this in /proc/cmdline on THIS unit:
        lcm=0-otm9608_qhd_dsi_vdo
So the live panel is **OTM9608 qHD DSI-video-mode (540x960)**.
=> USE:  otm9608_qhd_dsi_vdo/otm9608_qhd_dsi_vdo.AOSP.c
   (exact panel; init begins 0xFF,{0x96,0x08,0x01} - same unlock as the
    stock 3.4.67 driver's init, which we verified in the kernel binary)

For OTHER units (NT35516 qHD variant):
=> nt35516_qhd_dsi_cmd_ipsfd400qh/nt35516_qhd_dsi_cmd_ipsfd400qh.FROM_STOCK.h
   EXACT init + suspend tables extracted directly from the stock Q3E-V1.71
   kernel (this "ipsfd400qh" variant isn't published anywhere else).
   Stock entry format there: 66-byte {u8 cmd,u8 count,u8 para[64]} and its
   push_table treats 0xFE = delay(ms), 0x00 = end.

Same-board reference (eastaeon82_wet_kk, MT6582) - a working mainline kernel
by SchulzCode that recovered its panels from the vendor LK the same way
(supports GC9503V/ST7701S, useful as a template):
   https://github.com/SchulzCode/Y2Linux   -> kernel/platform/panel.c

THIS DEVICE (verified from its stock kernel):
  - SoC: MediaTek MT6582, MIPI-DSI, 2 lanes, qHD 540x960
  - Stock kernel: Linux 3.4.67 (Android 4.4.2). Custom 5/7 ROMs use ~3.10.x
  - Panel drivers are compiled INTO the stock kernel (built-in, not .ko):
        nt35516_qhd_dsi_cmd_ipsfd400qh
        otm9608_qhd_dsi_vdo
    (the bootloader/kernel auto-detects which one the panel actually is)

WHAT'S IN HERE
   qHD (540x960) - the ones that matter for this screen:
     nt35516_qhd_dsi_cmd_ipsboe/       drv=nt35516_qhd_dsi_cmd_ipsboe_lcm_drv   540x960  (closest to ipsfd400qh)
     nt35516_qhd_dsi_cmd_ips9k1431/    drv=nt35516_qhd_dsi_cmd_ips9k1431_drv    540x960
     nt35516_qhd_dsi_cmd_tft9k1342/    drv=nt35516_qhd_dsi_cmd_tft9k1342_drv    540x960
     nt35516_qhd_dsi_vedio/            drv=nt35516_qhd_rav4_lcm_drv            540x960
     otm9608_qhd_dsi_cmd/              drv=otm9608_qhd_dsi_cmd_drv             540x960
     otm9608_qhd_dsi_vdo/              drv=otm9608_qhd_dsi_vdo_drv             540x960  <-- EXACT match (also .AOSP.c)
   other resolutions (for other devices / variants):
     nt35516_qhd_dsi_cmd_ipsboe_fwvga/ 480x854
     nt35516_qhd_dsi_cmd_ipsboe_wvga/  480x800
     otm9608_fwvga_dsi_cmd/            480x854
     otm9608_wvga_dsi_cmd/             480x800
   registration examples:
     mt65xx_lcm_list.c / mt65xx_lcm_list.h

IMPORTANT
  "nt35516_qhd_dsi_cmd_ipsfd400qh" is a panel-SPECIFIC init table (FD400QH qHD).
  The closest public variant is ipsboe (same NT35516 controller, 540x960). If it
  doesn't light up exactly right, the exact init/gamma/timing can be extracted from
  the stock 3.4.67 kernel binary (we have it) - ask and we will pull it.

HOW TO ADD (kernel 3.10 / 3.18 layout)
  1) copy driver folders -> drivers/misc/mediatek/lcm/<name>/
  2) in drivers/misc/mediatek/lcm/mt65xx_lcm_list.c add, e.g.:
        #if defined(NT35516_QHD_DSI_CMD_IPSBOE)
            &nt35516_qhd_dsi_cmd_ipsboe_lcm_drv,
        #endif
        #if defined(OTM9608_QHD_DSI_VDO)
            &otm9608_qhd_dsi_vdo_drv,
        #endif
  3) enable the #define in the project/board config, and add the folder to
     rules.mk / Makefile (obj-y += <name>/)
  4) (3.4 KitKat layout) same idea, but under mediatek/custom/common/kernel/lcm/<name>/
     and register in mediatek/custom/common/kernel/lcm/mt65xx_lcm_list.c

SOURCES (all GPL)
  - AOSP mediatek kernel LCM tree:
    https://android.googlesource.com/kernel/mediatek/+/android-mtk-3.18/drivers/misc/mediatek/lcm/
  - LinerSRT/LCM_mediatek:        https://github.com/LinerSRT/LCM_mediatek
  - jmpfbmx/MTK_LCM_Collection:  https://github.com/jmpfbmx/MTK_LCM_Collection
  - stock MT6582 KitKat kernel:   https://github.com/kashifmin/MT6582-KK-KERNEL
