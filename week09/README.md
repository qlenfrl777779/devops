# 9주차 - 쿠버네티스 첫 배포

> 사용한 도구: minikube

## kubectl get nodes
![get nodes](images/get-nodes.png)

## 자가 치유
![self-healing](images/self-healing.png)

## 쿠버네티스에서 실행한 내 방명록
![guestbook on k8s](images/guestbook-k8s.png)

## 선언형
원하는 상태만 적어 두면 쿠버네티스가 현재 상태를 계속 그 상태로 맞춘다.

## 막혔던 것
**kubectl 실행 파일을 커밋함**
- 증상: `8주차 kubectl` 커밋에 kubectl 파일(약 59MB)이 들어갔다.
- 확인: `git show --stat 34d0c09`
- 원인: 설치 후 `rm kubectl`을 하지 않고 `git add`를 했다.
- 조치: `git rm --cached kubectl`, `.gitignore`에 추가
- 배운 점: `git add` 전에 `git status`로 올라갈 파일을 확인한다.
