<p align="center">
  <img src="bangul-subtitle-windows/frontend/images/bangwooli_logo.png" width="110" alt="방울이">
</p>

<h1 align="center">방울스튜디오</h1>

<p align="center">
  강의 영상을 올리면 한국어 자막, 목차, 요약, 문제를 만들어 주는 Windows용 프로그램입니다.<br>
  영상은 외부로 보내지 않고 모두 내 PC에서 처리합니다.
</p>

## 필요한 환경

| 항목 | 내용 |
|---|---|
| 운영체제 | Windows 10(1803 이상) 또는 Windows 11, 64비트 |
| 메모리 | 16GB 이상 권장 |
| 디스크 | 여유 공간 15GB 이상(설치 후 약 11GB 사용) |
| 프로그램 | [Git](https://git-scm.com/download/win), [Chrome](https://www.google.com/chrome/) |
| 인터넷 | 처음 설치할 때만 필요 |

Python은 따로 설치하지 않아도 됩니다. NVIDIA GPU가 있으면 GPU용 파일(약 4GB)을 더 받아 사용하고, 없으면 CPU로 실행합니다.

## 설치

1. 저장소를 내려받습니다.

   ```
   git clone https://github.com/sungcoook/bangul-studio.git
   ```

2. `bangul-studio` 폴더에서 **`방울자막 실행.bat`** 을 실행합니다.

처음 한 번은 필요한 프로그램과 AI 모델을 자동으로 내려받습니다. 인터넷 속도에 따라 20분 넘게 걸릴 수 있으며, 준비가 끝나면 Chrome에서 방울스튜디오가 열립니다.

## 실행과 종료

- **실행:** `방울자막 실행.bat`을 두 번 누릅니다. 설치가 끝난 뒤에는 인터넷 없이도 됩니다.
- **종료:** 화면 오른쪽 위의 **서버 종료**를 누르거나, 검은 창에서 `Ctrl+C`를 누릅니다.

## 업데이트

방울스튜디오를 종료하고 `bangul-studio` 폴더에서 아래 명령을 실행한 뒤, `방울자막 실행.bat`을 다시 실행합니다.

```
git pull
```

## 설치가 안 될 때

- 중간에 멈췄다면 인터넷 연결을 확인하고 `방울자막 실행.bat`을 다시 실행하세요.
- 계속 실패하면 `bangul-subtitle-windows\.state` 폴더의 `setup.log`(설치), `launcher.log`(실행)에서 원인을 확인할 수 있습니다.

## 문서

- [사용 설명서](bangul-subtitle-windows/README_WINDOWS.md): 영상 올리기, 자막 고치기, 다운로드
- [구조와 동작](docs/ARCHITECTURE.md): 처리 순서, 폴더와 파일 역할, 사용 라이브러리
- [설계와 검증](docs/ENGINEERING.md): 요구사항, 판단 근거, 검증 결과
- [모델](docs/MODELS.md): 사용하는 AI 모델 목록

## 라이선스

[PolyForm Noncommercial License 1.0.0](LICENSE)을 적용합니다. 비상업적 목적이면 무료로 쓰고, 고치고, 나눠 줄 수 있습니다. **상업적 사용은 금지합니다.**

- 방울이 캐릭터는 한국수자원공사의 공식 캐릭터이며 이 라이선스의 대상이 아닙니다. 허락 없이 따로 사용하거나 배포할 수 없습니다.
- 글꼴, 라이브러리, AI 모델, FFmpeg에는 각각의 라이선스가 적용됩니다.
