# deploy-demo-release

[deploy-demo](https://github.com/ShinSeungHo1/deploy-demo)의 배포 저장소입니다.
ArgoCD가 이 저장소의 `helm/deploy-demo`를 감시해 `demo-dev` 네임스페이스에 배포합니다.

| 폴더                | 내용                                                                 |
| ------------------- | -------------------------------------------------------------------- |
| `helm/deploy-demo/` | Helm 차트. `values-dev.yaml`의 이미지 태그는 Jenkins가 빌드마다 수정 |
| `argocd/`           | ArgoCD Application (수정 후 `kubectl apply`로 반영)                  |
| `k8s/`              | Helm 이전 단계의 순수 YAML (기록용, `01-namespace.yaml`은 계속 사용) |

이 저장소의 커밋 이력이 곧 배포 이력입니다. `jenkins` 작성자의 커밋이 자동 배포입니다.
전체 구조와 설계 결정은 [deploy-demo README](https://github.com/ShinSeungHo1/deploy-demo)를 참고하세요.
