# BUG_NOTES

주석 작업(브랜치 `docs/add-comments`, 2026-12-07) 중 코드를 읽다가 발견한 의심 버그와 문서 불일치 목록이다.
고친 항목은 이 목록에서 지운다(고친 내용과 테스트는 Git 기록에 있다). 줄 번호는 기록 당시 기준이다. 대부분 코드 판독으로 찾았고, 재현이나 실측을 따로 적은 항목만 확인한 것이다.

등급: **중** 사용자 결과나 데이터에 영향이 있을 수 있음 / **하** 표시·로그·수동 도구·드문 경로 / **확인** 의도인지 사용자 판단이 필요함.

## 1. 백엔드

| 등급 | 위치 | 내용 |
|---|---|---|
| 확인 | `backend/app/analysis_overview.py:38` `save` | 수정 저장은 요약의 `chapter_hash`는 다시 묶지만 `question_runs`는 묶지 않는다. 그래서 제목만 고쳐도 문제가 '낡음'이 되고, km101 `question_answer`가 빈 목록이 된다. |
| 확인 | `backend/app/checkpoints.py:382` `transcribe` | 말소리가 없는 영상은 빈 자막 목록으로 `eof`가 된다. 이때 `store.complete`가 자막 0줄인 결과를 완료로 저장할 수 있다. |
| 하 | `backend/app/sentence_segmentation.py:179` `is_protected_pair` | 오른쪽 검사가 `re.match`라 시작 부분만 본다. 왼쪽이 숫자로 끝나면, '시·분·초'로 시작하는 일반 낱말 앞에서도 끊지 않는다. |

## 2. 프런트엔드

| 등급 | 위치 | 내용 |
|---|---|---|
| 하 | `frontend/analysis.css:19` | `.result-top .review-heading-actions button`의 구체성(0,2,1)이 `workspace-shell.css:211` `.view-controls button`(0,1,1, 36px)보다 높다. 그래서 보기 칩이 30px로 그려진다. DESIGN.md는 36px 칩이라고 적는다(headless Chromium 1400px 측정). |
| 확인 | `frontend/generation-controls.js:460` `start` | `model`에 `state.model`을 그대로 넣는다. 서버가 모르는 모델이면 값이 null인데, 자막 파일만 있는 작업은 시작 버튼이 켜져 `model:null`로 422가 날 수 있다(확신 낮음). |
| 하 | `frontend/analysis.js:373` `paint` | `km101_ready`가 거짓인 분기는 실행되지 않는다. 서버(`analysis_status.py`)가 `km101_ready`를 `available`과 같게 내기 때문이다. |
| 하 | CSS 죽은 규칙과 토큰 | 다음 규칙은 화면에 영향이 없다. `workspace-shell.css:133` `.setup .wave-hint`, `batch-download.css:36` `.batch-confirm-file small`, `subtitle-workspace.css:133` `.workspace{flex-direction}`, `style.css:123` `#b45309`. `tokens.css:95,161`의 `--color-workflow-done`·`--shadow-toast`는 어디서도 쓰지 않는다. |

## 3. 실행기·설치

| 등급 | 위치 | 내용 |
|---|---|---|
| 하 | `prepare_ffmpeg.py:134` `prepare` | 서버가 ffmpeg.exe로 렌더링하는 중에 다시 받으면 `partial.replace(target)`가 실행 중인 파일을 덮지 못해 실패할 수 있다. ready가 False일 때만 받으므로 드물다. |

## 4. 문서와 코드가 다른 점 (이번 작업에서 고치지 않은 것)

이번 작업에서 이미 고친 불일치는 이 목록에서 뺐다. 그 내역은 README 변경 이력과 Git 기록에 있다.

- `DESIGN.md`는 보기 칩을 36px로 적는다. 실제로는 30px이다(2절 `analysis.css` 항목, 코드와 문서 중 어느 쪽을 맞출지 결정이 필요하다).
