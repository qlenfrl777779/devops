# 10주차 - Deployment와 Service

> 실습 코드: [service.yaml](../guestbook/guestbook/k8s/service.yaml)

## replicas 5
![replicas 5](images/replicas-5.png)

## Service를 통과한 요청의 Pod hostname
![host 1](images/host-1.png)
![host 2](images/host-2.png)

| 요청 | Pod/Host |
|---|---|
| 1 | guestbook-5474d9ffc-58dd5 |
| 2 | guestbook-5474d9ffc-klxds |

## 자가 치유
![self-healing](images/self-healing.png)

## 롤링 업데이트 v2 → eb11f73
![rollout history](images/rollout-history.png)

## 롤백
![rollback](images/rollback.png)

## 막혔던 것
**v1 이미지가 없어서 롤링 업데이트가 멈춤**
- 증상: `kubectl set image ... guestbook:v1` 후 `rollout status`가 `timed out`으로 끝났다.
- 확인: `kubectl get pods` → 새 Pod 3개가 `ImagePullBackOff`, `ErrImagePull` / `kubectl describe pod` → `guestbook:v1: not found`
- 원인: ghcr.io에 v1 태그를 올린 적이 없다 (6주차에 v2만 푸시).
- 조치: `kubectl rollout undo`로 되돌린 뒤, 있는 이미지인 `eb11f73`(12주차 CI가 만든 이미지)으로 업데이트했다.
- 배운 점: 새 Pod가 준비되지 않으면 옛 Pod를 지우지 않아서, 업데이트가 실패해도 서비스는 멈추지 않았다.

![imagepull fail](images/imagepull-fail.png)
![imagepull describe](images/imagepull-describe.png)
