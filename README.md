## JH Kim

2015년부터 소프트웨어 개발을 해 왔습니다. 반도체 장비의 모션 제어, 비전 얼라인, SECS/GEM 통신 소프트웨어로 시작해 점차 하드웨어에 가까운 영역으로 옮겨 왔고, MCU 기반 센서 제품의 펌웨어부터 양산·검증에 쓰이는 C# GUI 툴까지 한 제품의 양 끝을 다뤄 왔습니다. 최근에는 이미징 레이더의 포인트클라우드를 받아 객체 트래킹과 후처리를 수행하고 상위 시스템과 연동하는 임베디드 리눅스 애플리케이션을 개발하고 있습니다.

### Focus

**Radar Tracking & Embedded Linux**
- TI AWR2243P 4칩 캐스케이드 + NXP S32R45 기반 이미징 레이더 플랫폼에서 애플리케이션 개발
- 레이더 포인트클라우드 기반 객체 트래킹 및 후처리
- 처리 결과를 상위 시스템으로 전달하는 인터페이스 설계와 연동
- S32R45 Linux 환경에서의 애플리케이션 구조 설계, 빌드 및 디버깅

**MCU Firmware**
- ARM Cortex-M (STM32F4/H7), Infineon PSoC 6, ESP32
- FreeRTOS 기반 멀티태스크 설계: 태스크 분할, 동기화, 주변장치 간 통신
- 부트로더 및 펌웨어 업데이트 경로 설계 (UART, OTA)
- JTAG/SWD, 로직 분석기, 오실로스코프를 이용한 하드웨어-소프트웨어 경계 디버깅

**Radar Sensor (MCU)**
- Infineon XENSIV(BGT24LTR24 등) 기반 레이더 센서 개발
- Python(NumPy, SciPy)과 C#으로 레이더 데이터 수집·분석·시각화 환경 구축

**PC Tools (C# / .NET)**
- MVVM 구조의 WPF 애플리케이션
- 펌웨어 다운로드 툴, 센서 디버깅 및 실시간 데이터 시각화 툴
- 장비-PC 간 통신 프로토콜 설계와 양측 구현

**Semiconductor Equipment Software**
- 장비 모션 제어 소프트웨어 개발
- 머신비전을 통한 Align, Measure SW개발
- SECS/GEM 기반 호스트(MES) 통신 연동

### Stack

| 분야 | 사용 기술 |
| --- | --- |
| Languages | C, C++, C#, Python |
| Embedded | NXP S32R45, STM32, PSoC 6, ESP32, FreeRTOS, Embedded Linux |
| Radar | TI AWR2243P (4-chip cascade), Infineon XENSIV, Point cloud tracking |
| Desktop | .NET, WPF, MVVM |
| Tooling | Git, GitLab, Doxygen |
