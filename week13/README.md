# 13주차 - 깃옵스

> Argo CD 설정: [argocd-application.yaml](../argocd-application.yaml)

## Argo CD
![argocd synced](images/argocd-synced.png)

| PR | 한 일 | 결과 |
|---|---|---|
| #6 | replicas 2 → 4 | Pod 4개로 동기화 |
| #7 | #6 revert | Pod 2개로 복귀 |
| #8, #9 | hello ConfigMap 추가 → 삭제 | prune으로 클러스터에서도 삭제 |
| #10, #11 | 제목 변경, image 태그 변경 | 새 이미지로 배포 |

## 모니터링
![kubectl top](images/kubectl-top.png)

## 막혔던 것
**1. 이미지 태그가 빈 값으로 커밋됨**
- 증상: `image: ghcr.io/qlenfrl777779/guestbook:` 처럼 태그 없이 main에 올라갔다 (`eb11f73`).
- 확인: `git show eb11f73`
- 원인: 태그 값이 비어 있는 상태로 커밋했다.
- 조치: 태그를 넣어 다시 커밋 (`0bb7a53`)
- 배운 점: Argo CD는 Git에 적힌 값을 그대로 배포하므로 틀린 값도 배포된다.

**2. revert가 probe까지 지움**
- 증상: replicas 4를 되돌렸더니 probe도 사라졌다.
- 확인: `git show 45222ed`
- 원인: replicas 변경과 probe 추가가 한 커밋에 있었다.
- 조치: probe만 따로 커밋해서 다시 추가 (PR #14)
- 배운 점: 커밋 하나에는 목적 하나만 담는다.
