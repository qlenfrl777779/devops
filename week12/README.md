# 12주차 - 깃허브 액션

> 워크플로: [build.yml](../.github/workflows/build.yml) / 테스트: [test_app.py](../guestbook/guestbook/tests/test_app.py)

## 파이프라인
```
push / PR → 린트(ruff) → 테스트(unittest) → 이미지 빌드 → ghcr.io 푸시 (main만)
```

## 초록✓
<!-- 캡처: Actions 탭 초록✓ -->
![actions success](images/actions-success.png)
<!-- 캡처: Packages의 커밋 해시 태그 -->
![ghcr tags](images/ghcr-tags.png)

## 빨간X
<!-- 캡처: 빨간X 또는 gh run view --log-failed -->
![actions fail](images/actions-fail.png)

## 브랜치 보호 규칙
<!-- 캡처: 검사 실패로 머지 버튼이 잠긴 PR -->
![branch protection](images/branch-protection.png)

## 막혔던 것
**워크플로가 실행되지 않음**
- 증상: 처음 올린 `build.yml`이 동작하지 않았다.
- 확인: Actions 탭 오류 메시지, `build.yml` 들여쓰기
- 원인: `defaults:`, `steps:`가 `build:` 밖에 있었다. 앱 폴더가 `guestbook/guestbook/`인데 `working-directory`와 `context`를 `guestbook`으로 썼다.
- 조치: 들여쓰기 수정, 경로를 `guestbook/guestbook`으로 변경 (`7b98832`)
- 배운 점: 교안을 따라 할 때 내 폴더 구조를 먼저 확인한다.
