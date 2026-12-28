<p align="center">
  <img src="assets/repo-logo.svg" alt="OptimusOneKernel-KandroidCommunity logo" width="100%">
</p>

# OptimusOneKernel-KandroidCommunity

Customized Optimus One (LG-P500) Linux kernel by Kandroid Community

## 개요

Kandroid Community가 커스터마이즈한 **LG Optimus One (LG-P500)** 용 Linux **2.6.32.9**
(`NAME = Man-Eating Seals of Antiquity`) 커널 소스입니다. Qualcomm MSM7x27 계열(`mach-msm`) LG 보드 코드와
Android 커널 드라이버(binder, logger, lowmemorykiller, ram_console 등)를 포함합니다.
기존 커널 릴리스 노트는 `README` 파일에 그대로 보관되어 있습니다.

- **주요 언어**: C
- **주제**: `android`, `custom-kernel`, `lg-optimus`, `linux-kernel`
- **참고**: <https://blog.naver.com/invain>

## 디렉터리 구조 (주요 항목)

```
optimusonekernel-kandroidcommunity/
├── Makefile, Kbuild                  # 커널 최상위 빌드 파일 (2.6.32.9)
├── arch/arm/
│   ├── Kconfig.KANDROID              # Kandroid Community 커스텀 Kconfig
│   ├── configs/
│   │   ├── thundera-perf_defconfig   # LG thunder 계열 보드 defconfig
│   │   ├── thunderc-perf_defconfig
│   │   ├── thunderg-perf_defconfig
│   │   └── msm7627_defconfig, msm7627-perf_defconfig, msm7630*_defconfig, ...
│   └── mach-msm/lge/                 # LG 보드 코드 (thundera/thunderc/thunderg, ku3700, lu3100, lu3700, su310, su370)
├── drivers/staging/android/          # Android 드라이버 (binder, logger, lowmemorykiller, ram_console, timed_gpio ...)
├── drivers/usb/gadget/android.c      # Android USB gadget
├── drivers/misc/lge_ats_at*.c        # LGE AT 명령 관련 드라이버
├── Documentation/, include/, fs/, mm/, net/, ...  # 표준 커널 서브시스템
└── README                            # 업스트림 커널 README
```

## 요구 사항

- Linux 빌드 호스트, `make`, Perl
- ARM 크로스 컴파일러 (예: Android NDK/prebuilt `arm-eabi-` 또는 `arm-linux-gnueabi-` 툴체인).
  2.6.32 커널이므로 최신 GCC보다 당시 버전의 툴체인이 필요할 수 있습니다.

## 빌드

최상위 `Makefile` 은 `CROSS_COMPILE ?= arm-eabi-` 를 기본값으로 두며, `ARCH` 는 호스트 아키텍처가 기본값이므로 `ARCH=arm` 을 지정합니다.

```bash
make ARCH=arm CROSS_COMPILE=arm-eabi- thunderg-perf_defconfig   # 또는 thundera-/thunderc-perf_defconfig
make ARCH=arm CROSS_COMPILE=arm-eabi- -j"$(nproc)" zImage modules
```

- 커널 이미지: `arch/arm/boot/zImage`
- 모듈: `drivers/**/*.ko` 등 (`make modules_install INSTALL_MOD_PATH=<dir>` 로 수집)
- 설정 변경: `make ARCH=arm menuconfig`
- 정리: `make clean` / `make mrproper`

## 설정

- make 변수: `ARCH`, `CROSS_COMPILE`, `INSTALL_MOD_PATH`
- 보드 선택은 `arch/arm/mach-msm/lge/Kconfig.board` 와 defconfig 로 결정되며, Kandroid 커스텀 옵션은
  `arch/arm/Kconfig.KANDROID` 에 있습니다.

## 테스트

별도의 테스트는 없습니다. 빌드한 `zImage` 를 부트 이미지로 묶어 기기에서 부팅을 확인합니다.

## 라이선스

GPL-2.0 (`COPYING`).
