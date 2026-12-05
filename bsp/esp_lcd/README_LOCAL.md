# Local copy of `esp_lcd` (ESP-IDF v6.1)

Copied from `$IDF_PATH/components/esp_lcd` of ESP-IDF v6.1 (without `test_apps`). The `esp32p4c5_bsp` BSP depends
on it by path, so it replaces the IDF one in every project that uses the BSP. One change, in
`dsi/esp_lcd_panel_dpi.c` and `dsi/include/esp_lcd_mipi_dsi.h`:

`esp_lcd_dpi_panel_suspend()` / `esp_lcd_dpi_panel_resume()` stop the DPI stream while the panel sleeps and start it
again. In the IDF driver the DMA carries one frame and the frame end interrupt (`mipi_dsi_dma_trans_done_cb`) starts it
again. Suspended, the interrupt does not restart it: it waits 200 us for the bridge FIFO to drain, then turns the DPI
output off in the vertical blanking (an underrun there would shift the picture after resume). Suspend then puts the
DSI host in command mode (commands still reach the panel), stops the DPI clock and releases the two power management
locks: `dsi_dpi` (CPU_FREQ_MAX) and `dsi_phy` (NO_LIGHT_SLEEP). Resume takes the locks back (the PHY one first),
restarts the clock and the DMA from the current frame buffer, and turns video mode and the DPI output on.

Why: with the stream running the chip never enters light sleep and the CPU frequency cannot drop below what the
stream needs (about 200 MHz), even with the panel asleep and the backlight off. The same change was made and measured
on the Metalio Claw4 BSP (screen off: about 160 mA -> 100 mA with light sleep).

When ESP-IDF is updated: copy the new component again and redo the change, or delete this folder.
