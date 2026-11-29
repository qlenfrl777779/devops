# 11주차 - ConfigMap, Secret, probe

> 실습 코드: [configmap.yaml](../guestbook/guestbook/k8s/configmap.yaml), [secret.yaml.example](../guestbook/guestbook/k8s/secret.yaml.example), [redis.yaml](../guestbook/guestbook/k8s/redis.yaml), [deployment.yaml](../guestbook/guestbook/k8s/deployment.yaml)

## Secret을 base64 -d로 읽기
![secret decode](images/secret-decode.png)

Secret은 base64로 인코딩만 되어 있고 암호화가 아니다. 명령 한 줄로 원래 값을 볼 수 있어서 안전하지 않다.
그래서 `secret.yaml`은 `.gitignore`로 제외하고 `secret.yaml.example`만 올렸다.

## ConfigMap만 변경
![configmap change](images/configmap-change.png)

## readiness 실패 (READY 0/1)
![readiness fail](images/readiness-fail.png)

## liveness 실패 (RESTARTS 증가)
![liveness fail](images/liveness-fail.png)

## 트러블슈팅 3단 루틴
1. `kubectl get pods` - STATUS, READY, RESTARTS로 문제가 있는 Pod를 찾는다.
2. `kubectl describe pod <이름>` - Events에서 원인을 확인한다.
3. `kubectl logs <이름>` - 앱이 남긴 로그를 확인한다.
