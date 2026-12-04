# Xbox360 Dead or Alive 4 한글 패치

Xbox 360용 『Dead or Alive 4』 일본판의 한국어 번역 패치입니다. 게임 내 해금 요소도 함께 개방했습니다.

![조판 예시](docs/sample.png)

<sub>↑ 패치된 ISO에서 폰트 아틀라스와 코드포인트 테이블만 꺼내 게임과 동일한 조회 알고리즘으로 조판한 결과입니다. 실제 게임 화면 스크린샷으로 교체하세요.</sub>

---

## 요구 사항

| 항목 | 값 |
|---|---|
| 대상 | `Dead or Alive 4 (Japan).iso` |
| 크기 | 7,834,892,288 바이트 |
| CRC32 | `AAF1A9AF` |
| SHA-256 | `da87108daab1a166dfce0387eeea8c7fe1e27f2e53e54d9e412fe49439331d8d` |

ISO는 배포하지 않습니다. 본인이 소유한 디스크에서 직접 덤프한 파일을 쓰세요.

## 적용

**CLI**

```sh
xdelta3 -d -s "Dead or Alive 4 (Japan).iso" DOA4_KR.xdelta DOA4_KR.iso
```

**GUI** — DeltaPatcher 등에서 원본 ISO와 `DOA4_KR.xdelta`를 지정하면 됩니다.

### 패치 파일

| 항목 | 값 |
|---|---|
| 파일 | `DOA4_KR.xdelta` |
| 크기 | 14,726,245 바이트 |
| SHA-256 | `a0b1ff41b2d70b37fada1a5b3d65c22080036c3ccf5a7478a34f1cb04d11201c` |

### 적용 후

| 항목 | 값 |
|---|---|
| 크기 | 7,834,892,288 바이트 (원본과 동일) |
| CRC32 | `74B8A52D` |
| SHA-256 | `b04da7df53ec80d0d4cc47c92154d1afdeaf93d17cc8ad43eb70d0646684caae` |

---

## 포함 내용

### 번역

- 문자열 **886개** 한국어화
- 한글 **555자**를 폰트 아틀라스에 직접 렌더링해 주입
- 메시지당 8개 언어 슬롯을 전부 한국어로 재지정 → **본체 언어 설정과 무관하게** 한글 출력

이 게임은 일본판이지만 6개 언어(일·영·불·독·이·스) 텍스트를 모두 담고 있고, 본체 언어 설정에 따라 슬롯을 골라 씁니다. 일본어 슬롯만 번역하면 본체가 영어일 때 영어가 그대로 나옵니다. 8슬롯을 전부 채워 해결했습니다.

### 해금

- 전 캐릭터 (헬레나 · 아인 · 겐 후 · 레온 · 텐구 · SPARTAN-458)
- **Alpha-152** 선택 가능
- 전 캐릭터 코스튬 전부
- 컷신 전용 의상 3종 (헬레나 오페라 · 코코로 기모노 2벌 · 크리스티)

해금은 ISO에 내장되어 있습니다. 에뮬레이터 패치 파일이 따로 필요하지 않습니다.

---

## 알려진 제약

- **Alpha-152는 랜덤 선택 슬롯을 대체합니다.** 랜덤 선택이 사라집니다.
- 태그 모드 스테이지 전체 개방은 포함하지 않았습니다.
- "전 코스튬 해금" 집계 검사는 통과하지 않습니다. 그 검사에 걸린 해금(타타미 스테이지 등)은 열리지 않습니다. 코스튬 선택 자체는 정상입니다.
- 번역은 게임 내 텍스트에 한정됩니다. 음성, 동영상 자막 소스(`.sfd`), 텍스처에 그려진 글자는 원본 그대로입니다.

## 동작 확인

Xenia Canary (2026-12-02 빌드), Windows 11.

실기 검증은 하지 않았습니다. 패치는 모두 크기를 보존하므로 구조상 실기에서도 동작해야 하지만, 확인된 바는 없습니다.

---

## 검증

패치를 되돌려 복원한 결과를 원본 패치본과 대조했습니다. 변경이 들어간 두 구간 — `default.xex`(`0x013923000`)와 `spBase.xpr`(`0x037E8C800`) — 을 모두 포함하는 선두 3.08 GB 구간의 SHA-256이 일치합니다. 나머지 구간은 변경이 없는 복사 구간입니다.

빌드 시점 검증:

```
코드포인트 테이블 4개      전부 오름차순·중복 0
페이지 3                  942 엔트리 / 한글 555자
제자리 치환 문자열          630개 전부 일치
재배치 문자열              256개 전부 확인
언어 슬롯                 1,580그룹 11,060슬롯 전부 한국어
글리프 누락               없음
해금 패치                 49항목 전부 일치
```

---

## 크레딧

- 번역, 폰트 주입, 해금 코드 패치 — 운쌤
- 캐릭터 해금 · Alpha-152 선택 · 컷신 전용 의상 주소 — ryu_highabusa (Xenia Canary 패치 저장소). 해당 항목을 ISO에 내장하면서 주소를 바이너리에서 교차 검증했습니다.

## 라이선스

패치 자체(`DOA4_KR.xdelta`)와 문서는 자유롭게 재배포해도 됩니다. 게임 데이터는 포함되어 있지 않습니다.

『Dead or Alive 4』는 Team NINJA / KOEI TECMO GAMES의 저작물입니다. 이 패치는 비영리 팬 번역이며 권리자와 무관합니다. 원본 ISO를 배포하지 마세요.

---

## English

Korean translation patch for *Dead or Alive 4* (Xbox 360, Japanese release), with in-game unlockables opened.

Apply with xdelta3 against your own dump of `Dead or Alive 4 (Japan).iso` (7,834,892,288 bytes, CRC32 `AAF1A9AF`):

```sh
xdelta3 -d -s "Dead or Alive 4 (Japan).iso" DOA4_KR.xdelta DOA4_KR.iso
```

886 strings translated, 555 Hangul glyphs injected into the font atlas, and all eight per-message language slots repointed to Korean so the text shows regardless of console language. All characters including Alpha-152, all costumes, and three cutscene-only outfits are unlocked in the ISO itself — no emulator patch file needed.

No game data is distributed. See [TECHNICAL.md](TECHNICAL.md) for the reverse engineering notes.
