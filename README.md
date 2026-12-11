## HJ Cho

**Cloud Platform & DevOps Engineer** — GCP·GKE 기반 대규모 데이터 수집 플랫폼을 운영합니다.

트래픽 변동성이 큰 수집 환경에서 HTTP Request·Pod·CPU·Kafka 지표를 분석해 운영 변경 필요 사항을 도출하고, 적용 후 결과를 검증합니다. 503 증가나 Alert 오탐 같은 문제는 Load Balancer 로그·Probe 실패 기록·메트릭을 대조해 원인을 분석합니다.

### What I Work On

- VM 기반 수집 시스템의 GKE·Managed Kafka 전환: 운영 전환 절차 정리와 단계별 진행 담당, 운영 트래픽 미러링 검증에서 유입·처리량 지표 확인
- 트래픽 급증 구간 분석을 바탕으로 한 HPA 설정 변경, Spot·On-Demand 혼합 Node Pool 운영
- Gateway API 전환 후 503 증가 분석: Load Balancer 로그와 Probe 실패 기록 대조
- MQL에서 PromQL로의 모니터링 전환과 Alert 오탐 원인 분석
- GitHub Actions·ArgoCD·Helm 기반 이미지 빌드와 GitOps 배포 운영

### Tech

`GCP` `GKE` `Kubernetes` `Managed Kafka` `Gateway API` `HPA` `Cloud Load Balancing` `Cloud Monitoring` `Cloud Logging` `PromQL` `BigQuery` `Cloud Composer` `Artifact Registry` `ArgoCD` `Helm` `GitHub Actions` `NAVER Cloud Platform`

### Writing — [Infra Internals](https://hjcho-blip.github.io)

Kubernetes·GKE 내부 동작, 데이터 수집 파이프라인, 클라우드 네트워크를 공식 문서 기준으로 정리합니다.

- **Kubernetes Internals:** [Architecture](https://hjcho-blip.github.io/posts/kubernetes-architecture/) · [Pod 생성 과정](https://hjcho-blip.github.io/posts/pod-creation-lifecycle/) · [Networking·CNI](https://hjcho-blip.github.io/posts/kubernetes-networking-cni/) · [Storage·CSI](https://hjcho-blip.github.io/posts/kubernetes-storage-csi/)
- **Operations & Troubleshooting:** [ContainerCreating 분석](https://hjcho-blip.github.io/posts/troubleshooting-container-creating/) · [Scheduling·Resource](https://hjcho-blip.github.io/posts/kubernetes-scheduling-resource-management/) · [HPA·Cluster Autoscaler](https://hjcho-blip.github.io/posts/hpa-and-cluster-autoscaler/) · [GKE Node Pool·Spot VM](https://hjcho-blip.github.io/posts/gke-node-pool-spot-vm/)
- **Data & Network:** [Kafka 수집 아키텍처](https://hjcho-blip.github.io/posts/kafka-large-scale-data-ingestion/) · [GCP vs AWS 네트워크](https://hjcho-blip.github.io/posts/gcp-vs-aws-network-architecture/)

### Certifications

- Google Cloud Certified: Professional Cloud Architect
- Google Cloud Certified: Professional Cloud Database Engineer
- AWS Certified Advanced Networking – Specialty
- AWS Certified Data Analytics – Specialty
- AWS Certified Generative AI Developer – Professional
- NAVER Cloud Platform Certified Professional
