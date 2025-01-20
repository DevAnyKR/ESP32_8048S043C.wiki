Q: Serial 통신 수신이 되지 않아요.

A: ESP32 보드 정보에서 `-D ARDUINO_USB_CDC_ON_BOOT=1` 로 정의되어 있는 경우 부팅 시 USB로 연결이 됩니다.

 `platformio.ini`파일의 `build_flags` 항목에서 `-D ARDUINO_USB_CDC_ON_BOOT=0`로 설정하세요.
```
build_flags = 
  -D ARDUINO_USB_CDC_ON_BOOT=0
```
***
Q: 화면이 점점 밀려요.

A: 주파수와 버퍼 설정 문제입니다. 기본값은
- 주파수: 15MHz
- 버퍼 크기: 1/10
- heap_caps_malloc: MALLOC_CAP_SPIRAM
- LVGL 렌더링 모드: LV_DISPLAY_RENDER_MODE_PARTIAL
