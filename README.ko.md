# OpenWrt for ipTIME BE7200M / BE7208M

**ipTIME BE7200M**과 **ipTIME BE7208M** Wi-Fi 7 공유기(MediaTek MT7988D)를 위한 비공식 OpenWrt 빌드입니다.

English: [README.md](README.md)

> [!WARNING]
> 이것은 커뮤니티 빌드이며 공식 OpenWrt 릴리스가 아닙니다. OpenWrt와 ipTIME(EFM네트웍스)의 지원 대상이 아닙니다. 서드파티 펌웨어를 올리면 보증을 받지 못할 수 있고, 기기가 부팅되지 않게 될 수도 있습니다. 모든 책임은 사용자에게 있습니다.

## 하드웨어

| | BE7200M | BE7208M |
|---|---|---|
| SoC | MediaTek MT7988D (Cortex-A73 3코어) | 동일 |
| RAM / 플래시 | 512MB DDR4 / 128MB SPI-NAND | 동일 |
| Wi-Fi | MediaTek MT7992, 2.4GHz 4x4 + 5GHz 5x5 | 동일 |
| WAN | 2.5G 1포트 (SoC 내장 PHY) | 동일 |
| LAN | 2.5G 4포트 (Realtek RTL8372N) | 1G 4포트 (1 ~ 4번, MT7988 내장 스위치) + 2.5G 4포트 (5 ~ 8번, Realtek RTL8372N) |
| USB | USB 3.0 1포트 | 동일 |

두 모델은 같은 기판을 씁니다. LAN 포트 이름은 케이스에 인쇄된 번호를 따릅니다(BE7200M은 `lan1` ~ `lan4`, BE7208M은 `lan1` ~ `lan8`).

## 지원 상태

| 기능 | 상태 |
|---|---|
| WAN (2.5G) | 동작 |
| LAN 전 포트 | 동작 (2.5G 링크는 BE7200M에서 확인) |
| Wi-Fi 2.4GHz / 5GHz (AP) | 동작 |
| LED (상태, 2.4G, 5G, 포트) | 동작 |
| 리셋 버튼 | 동작 (짧게: 재부팅, 길게: 공장 초기화) |
| 하드웨어 플로우 오프로딩 (IPv4 NAT) | 동작, 기본으로 켜져 있음 |
| 듀얼 부트 (두 슬롯 모두 기록) | 동작 |
| LuCI | 포함 |
| failsafe 모드 | 동작, `lan1`에서만 |
| WPS | 지원 안 함 (버튼은 리셋 전용) |
| USB 3.0 저장장치 (exFAT, ext4, NTFS, FAT) | 동작 |
| 160MHz, DFS 채널 | 시험 안 함 |
| IPv6 플로우 오프로딩 | 시험 안 함 |

> [!IMPORTANT]
> Realtek RTL8372N 스위치는 메인라인 Linux와 OpenWrt에 드라이버가 없습니다. 이 빌드는 [airjinkela/rtl837x-dsa-driver](https://github.com/airjinkela/rtl837x-dsa-driver)의 트리 밖 드라이버를 패키지로 넣었습니다. BE7200M을 아직 공식 OpenWrt에 제출할 수 없는 이유가 이것입니다. 이 드라이버는 정펌 부트로더가 해 둔 스위치 초기화에 의존합니다.

## 파일

릴리스마다 모델별로 이미지가 두 개 있습니다.

| 파일 | 용도 |
|---|---|
| `openwrt-iptime_<모델>-squashfs-factory-rNN.bin` | 설치용. 부트로더 복구 페이지에 올립니다. LuCI는 있지만 **Wi-Fi가 없습니다**. |
| `openwrt-iptime_<모델>-squashfs-sysupgrade-rNN.bin` | 실제 시스템. 설치용 이미지에서 이것을 올리고, 이후 업그레이드에도 씁니다. |

반드시 자기 모델용 파일을 쓰세요. 복구 페이지는 다른 모델용 이미지를 거부합니다.

올리기 전에 내려받은 파일의 SHA256을 `SHA256SUMS`와 대조하세요.

## 설치

유선 랜 포트가 있는 PC와 랜 케이블이 필요합니다. 기기를 열거나 납땜할 필요는 없습니다.

> [!CAUTION]
> OpenWrt를 설치하면 정펌과 모든 설정이 지워집니다. 업로드나 기록이 진행되는 동안 전원을 끊지 마세요.

1. 자기 모델의 `factory`와 `sysupgrade` 이미지를 내려받습니다.
2. PC를 고정 주소로 설정합니다: IP `192.168.0.100`, 서브넷 마스크 `255.255.255.0`.
3. PC를 공유기의 **2.5G LAN 포트**에 연결합니다(BE7200M은 아무 LAN 포트, BE7208M은 5~8번).
4. 부트로더 복구 모드로 들어갑니다.
   1. 전원을 뽑습니다.
   2. 리셋 버튼을 누른 채 전원을 꽂습니다.
   3. 상태 LED가 켜졌다가 깜빡입니다. 계속 누르고 있습니다.
   4. 깜빡임이 멈추고 LED가 계속 켜지면 버튼을 뗍니다.
5. 브라우저에서 `http://192.168.0.1`을 열고 **factory** 이미지를 올립니다. 성공 화면이 나오고 공유기가 재부팅될 때까지 기다립니다. 몇 분 걸릴 수 있습니다.
6. PC를 자동 주소(DHCP)로 되돌립니다. 설치용 시스템이 `http://192.168.1.1`에서 열립니다(사용자 `root`, 암호 없음). 이 단계에서는 Wi-Fi를 쓸 수 없습니다.
7. 권장: 지금 플래시를 백업합니다([백업](#백업) 참고).
8. LuCI의 **System → Backup / Flash Firmware → Flash new firmware image**에서 **sysupgrade** 이미지를 고르고, **Keep settings**를 끈 뒤 올립니다.
9. 재부팅 뒤 OpenWrt가 `http://192.168.1.1`에서 열립니다. 암호를 정하고 Wi-Fi를 설정하세요. Wi-Fi는 기본으로 꺼져 있습니다.

정펌 웹 화면을 통한 설치는 지원하지 않습니다.

복구 페이지에 "업그레이드 실패"가 나오면 리셋을 누르지 않고 전원을 다시 넣으세요. 다른 슬롯의 정펌은 그대로라서 정상 부팅됩니다.

### 백업

설치용 이미지에는 `nanddump`가 들어 있습니다. `Factory` 파티션에는 그 기기의 Wi-Fi 보정값과 MAC 주소가 들어 있으니 백업해 둘 가치가 있습니다.

공유기에서 (`root@192.168.1.1`에 SSH 접속):

```sh
cd /tmp
for n in 0:BL2 1:u-boot-env 2:Factory 3:FIP 4:ubi; do nanddump --bb=dumpbad -f mtd${n%%:*}-${n#*:}.bin /dev/mtd${n%%:*}; done
sha256sum mtd*.bin
```

PC에서:

```sh
scp -O root@192.168.1.1:/tmp/mtd*.bin .
```

양쪽의 체크섬을 대조하세요. `/tmp`는 RAM이므로 재부팅이나 플래시 전에 파일을 옮겨야 합니다.

> [!CAUTION]
> 이 파일들은 비공개로 보관하세요. 기기 고유의 데이터가 들어 있습니다. 공개된 곳에 올리지 마세요.

## 업그레이드

LuCI(**System → Backup / Flash Firmware**)나 명령줄의 `sysupgrade`로 새 `sysupgrade` 이미지를 올립니다. `sysupgrade -F`는 쓰지 마세요.

## 정펌으로 되돌리기

OpenWrt는 `rootfs_data` 볼륨을 플래시의 남은 공간 전부로 키우기 때문에 정펌 이미지가 들어갈 자리가 없습니다. 이 볼륨을 먼저 지워야 합니다.

1. ipTIME 웹사이트에서 자기 모델의 정펌을 내려받습니다.
2. OpenWrt failsafe 모드로 들어갑니다.
   1. PC를 **LAN 1번 포트**에 연결하고 IP `192.168.1.2`, 서브넷 마스크 `255.255.255.0`으로 설정합니다.
   2. 리셋 버튼을 **누르지 않고** 공유기 전원을 넣습니다.
   3. 상태 LED가 깜빡이기 시작하면 리셋 버튼을 몇 번 누릅니다. failsafe에 들어가면 LED가 아주 빠르게 깜빡입니다.
3. `ssh root@192.168.1.1`로 접속해 실행합니다.

   ```sh
   ubirmvol /dev/ubi0 -N rootfs_data
   ```

   OpenWrt 설정이 모두 지워집니다.
4. 전원을 뽑습니다. 그 사이에 OpenWrt를 정상 부팅하지 마세요.
5. [설치](#설치)의 2~4단계대로 부트로더 복구 모드로 들어갑니다.
6. `http://192.168.0.1`에 **정펌**을 올리고 재부팅을 기다립니다. 정펌 관리 화면은 `http://192.168.0.1`입니다.

이미 OpenWrt가 깔린 공유기에서 복구 페이지를 다시 쓰려는 경우에도 같은 `rootfs_data` 삭제가 필요합니다.

## 참고와 알려진 제한

- 리셋 버튼이 케이스 밖에 드러나 있습니다. 짧게 누르면 공유기가 재부팅됩니다.
- 이 빌드는 하드웨어 플로우 오프로딩이 기본으로 켜져 있습니다. 원래 OpenWrt의 기본값은 꺼짐입니다. **Network → Firewall**에서 바꿀 수 있습니다.
- failsafe 모드는 `lan1`으로만 접속됩니다.
- 설치용(`factory`) 이미지는 일부러 작게 만들었습니다. 두 펌웨어 슬롯이 모두 쓰인 공유기에서 부트로더 복구 페이지가 받을 수 있는 커널은 약 9.9MB까지입니다.
- 부트로더는 전원을 끄지 않은 재부팅이 세 번 이어지면 해당 슬롯을 무효로 표시합니다. OpenWrt가 부팅에 성공할 때마다 이 표시를 지우고, 두 슬롯에 같은 이미지가 있으므로 평소 사용에서는 드러나지 않습니다.

## 시험한 것

| | BE7200M | BE7208M |
|---|---|---|
| 릴리스 파일로 복구 페이지 설치 | 시험 완료 | 시험 완료 |
| 정펌 상태에서 시작하는 설치 | 시험 완료 (정펌 16.016) | 시험 완료 (정펌 16.016) |
| 정펌으로 되돌리기 | 시험 완료 (정펌 16.016) | 시험 완료 (정펌 16.016) |
| 개발 중 시리얼 콘솔 | 사용 | 사용 안 함 (분해한 적 없음) |

## 소스와 빌드

- 소스: [junkim0215/openwrt](https://github.com/junkim0215/openwrt)의 `be7200m` 브랜치. 각 릴리스는 `be7200m-rNN` 태그에서 빌드합니다. 태그와 커밋은 릴리스 노트에 적습니다.
- 릴리스 번호 `rNN`은 OpenWrt 베이스 리비전 위에 쌓인 커밋 수이고, 버전 문자열(`r38517+NN-ef37e5ba83`)에 그대로 나옵니다.
- 이 브랜치에는 공식 OpenWrt에서 리뷰 중인 ipTIME BE5100plus 지원 커밋도 들어 있습니다.
- 릴리스마다 `sysupgrade`와 `factory` 빌드에 쓴 `diffconfig`, `feeds.conf.default`, `feeds.buildinfo`를 첨부합니다.

```sh
git clone https://github.com/junkim0215/openwrt.git
cd openwrt
git checkout be7200m-rNN
./scripts/feeds update -a && ./scripts/feeds install -a
cp /path/to/diffconfig-release .config
make defconfig
make -j$(nproc)
```

## 다른 ipTIME 기기

- [ipTIME BE5100M](https://github.com/junkim0215/iptime-be5100m-openwrt) (Airoha AN7563)
- [ipTIME BE3600plus](https://github.com/junkim0215/iptime-be3600plus-openwrt) (Airoha AN7563)
- [ipTIME BE5100plus](https://github.com/junkim0215/iptime-be5100plus-openwrt) (MediaTek MT7987, 공식 OpenWrt 지원 전까지 쓰는 미리보기)

## 크레딧

- [OpenWrt](https://openwrt.org)와 MediaTek Filogic 타깃
- RTL8372N DSA 드라이버: [airjinkela/rtl837x-dsa-driver](https://github.com/airjinkela/rtl837x-dsa-driver)

## 라이선스

이 저장소의 문서는 MIT 라이선스로 공개합니다. [LICENSE](LICENSE) 참고.

릴리스에 첨부된 펌웨어 이미지는 OpenWrt를 빌드한 것입니다. 이미지에는 MIT 라이선스가 아니라 각 구성 요소의 라이선스(리눅스 커널을 포함해 대부분 GPL-2.0)가 적용됩니다. 대응하는 소스는 [junkim0215/openwrt](https://github.com/junkim0215/openwrt)의 해당 태그 커밋입니다.
