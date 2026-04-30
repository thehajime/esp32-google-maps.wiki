Item

- [x] doesn't update after some BLE recv
  - after reroute ? => after `lv_img_set_zoom(imgTbtIcon, 256*4);` upon icon recieve
  - fixed by zooming only `*3`
- [x] battery operation
  - [x] battery status
- [x] power button (to reset (for debug))
- [x] color clean up
- [x] font clean up, size up to 64
  - [ ] 64 is memory greedy, getting hung w/ that.. 48 should be..
- [x] increase fonts
- [x] case fit
  - [x] case adapter mount, glue ?
  - [ ] switch button for PWR button
- [x] model detection: sh8601 or co5300 (or original st7789)
- [x] rotation_0 doesn't work
- [ ] unstable navi info display (other labels are updated)
- [x] invert display
  - [x] flash on events
- [ ] test OTA
- [x] ~~soft reset~~
- [ ] ~~power off~~=>deep sleep
- [ ] charge status icon
- [x] remove nextroaddesc 
- [x] simplify eta
- [ ] revert boot splash screen
- [ ] final stat
- [ ] lvgl hung issue (large memory?)

Android
- [x] remove pict for external display use
