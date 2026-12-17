Nhiều công ty dùng **Argo CD** thường bỏ qua cơ chế quản lý phiên bản của **Helm** (như `helm upgrade --install` hay bump `version` trong `Chart.yaml` / Helm Repository) và quản lý toàn bộ qua **Git + Argo CD** vì **Git mới là nguồn chân lý duy nhất (Single Source of Truth)** trong mô hình GitOps.

Khi phụ thuộc vào version của Helm chart hoặc Helm repo, bạn dễ gặp các vướng mắc sau:

- **Lệch nhịp giữa code và chart:** Sửa một dòng cấu hình hoặc thêm một field trong `values.yaml` nhưng quên tăng `version` của chart (hoặc quên đẩy gói chart lên registry), khiến deploy không phản ánh thay đổi.
    
- **Khó truy vết lịch sử tổng thể:** Lịch sử thay đổi bị tách đôi giữa commit code/config và version của Helm chart, thay vì nhìn thấy một commit Git duy nhất mô tả trạng thái cụm Kubernetes.
    
- **Rườm rà khi dùng internal chart:** Với các microservice nội bộ do chính công ty viết chart, việc đóng gói `.tgz`, bump `appVersion`/`version` liên tục cho từng môi trường `dev`/`staging`/`prod` thường tạo thêm overhead không cần thiết.
    

### Trường hợp 1: Quản lý qua Git + Argo CD (không phụ thuộc version/repo của Helm)

Argo CD đọc trực tiếp thư mục Helm chart (hoặc `values-*.yaml`) nằm ngay trong Git repo, tự render manifest và đồng bộ vào cluster theo từng Git commit. Khi cần rollback, đội ngũ chỉ cần `git revert` commit.

Plaintext

```
apps/
└── payment-service/
    ├── Chart.yaml          # version có thể giữ cố định hoặc ít đổi
    ├── templates/
    │   ├── deployment.yaml
    │   └── service.yaml
    ├── values-dev.yaml
    └── values-prod.yaml
```

Ví dụ khai báo `Application` trong Argo CD trỏ thẳng vào thư mục trên Git và chọn file values theo môi trường:

YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: payment-service-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/company/k8s-manifests.git
    targetRevision: main
    path: apps/payment-service
    helm:
      valueFiles:
        - values-prod.yaml
      parameters:
        - name: image.tag
          value: v1.8.3
  destination:
    server: https://kubernetes.default.svc
    namespace: payment-prod
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Trường hợp 2: Có sử dụng quản lý version của Helm kết hợp Argo CD

Cách này phổ biến khi công ty dùng **third-party chart** (ví dụ `ingress-nginx`, `cert-manager`, `prometheus-stack`) hoặc **common chart nội bộ** được publish lên Helm repository / OCI registry với `targetRevision` là một **Helm chart version** cụ thể (ví dụ `4.11.2`).

YAML

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ingress-nginx
  namespace: argocd
spec:
  project: platform
  source:
    repoURL: https://kubernetes.github.io/ingress-nginx
    chart: ingress-nginx
    targetRevision: 4.11.2   # Quản lý theo version của Helm chart
    helm:
      values: |
        controller:
          replicaCount: 3
          service:
            annotations:
              service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
  destination:
    server: https://kubernetes.default.svc
    namespace: ingress-nginx
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### So sánh nhanh hai cách tiếp cận

|**Tiêu chí**|**Git + Argo CD trực tiếp (ít/không dùng Helm version)**|**Có quản lý Helm version (Chart Repo / OCI)**|
|---|---|---|
|**Phù hợp nhất cho**|App nội bộ, cấu hình thay đổi thường xuyên theo môi trường|Third-party chart, thư viện chart dùng chung có vòng đời release riêng|
|**Cách nâng cấp / rollback**|Sửa file / `values` trên Git, rollback bằng `git revert`|Đổi `targetRevision` sang version chart khác trên Git rồi sync|
|**Độ linh hoạt**|Cao, sửa nhanh trong 1 commit|Chặt chẽ hơn, phụ thuộc quy trình release/publish chart|