# URL 단축 서비스 하이브리드 인프라 구축

AWS와 온프레미스 환경을 연결하여 URL 단축 서비스를 운영하기 위한 하이브리드 인프라를 구축하는 프로젝트입니다. AWS 인프라는 Terraform으로 구성하고, 온프레미스의 WAS와 DB는 Docker Compose를 사용해 배포했습니다.

## 목차

- [프로젝트 개요](#프로젝트-개요)
- [기술 스택](#기술-스택)
- [아키텍처](#아키텍처)
- [실행 화면](#실행-화면)
- [사전 준비](#사전-준비)
- [설치 및 배포](#설치-및-배포)
- [보안 구성](#보안-구성)
- [향후 개선 사항](#향후-개선-사항)
- [팀원 및 역할](#팀원-및-역할)
- [라이선스](#라이선스)

## 프로젝트 개요

URL 단축 서비스를 운영하기 위한 하이브리드 3티어 인프라 구축 프로젝트입니다.

AWS에 웹 계층을 구축하고, 온프레미스 환경에 애플리케이션 계층과 데이터베이스 계층을 구축하여 Tailscale VPN으로 연결합니다.

- **Web (AWS)**: Apache를 실행합니다. HTTPS 요청을 수신하고 온프레미스 Tomcat으로 요청을 전달합니다.
- **WAS (On-Premises)**: Tomcat 컨테이너에서 URL 단축 애플리케이션을 실행합니다. 원본 URL의 단축을 처리하고, 단축 URL 접속 시 HTTP 302 리다이렉트를 수행합니다.
- **DB (On-Premises)**: MariaDB 컨테이너에 단축 URL 매핑 데이터를 저장합니다. 데이터는 Docker 볼륨을 통해 영구적으로 보관합니다.

### 주요 특징

- **하이브리드 아키텍처:** AWS 웹 서버와 온프레미스 WAS 및 DB 연동
- **IaC 기반 인프라 구축:** Terraform을 활용한 AWS 리소스 생성 및 설정 자동화
- **컨테이너 기반 배포:** Docker Compose를 활용한 Tomcat 및 MariaDB 환경 구성
- **네트워크 보안:** Tailscale VPN을 통한 AWS와 온프레미스 간 암호화 통신
- **자동화 및 복구:** EC2 User Data, 배포 스크립트, Docker 재시작 정책을 통한 자동화
- **역할별 구성 관리:** Terraform 리소스별 파일 분리 및 Docker 서비스별 구성 분리

## 기술 스택

- ![AWS](https://custom-icon-badges.demolab.com/badge/AWS-232F3E?style=for-the-badge&logo=aws&logoColor=FF9900)
- ![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
- ![Docker Compose](https://img.shields.io/badge/Docker_Compose-2496ED?logo=docker&logoColor=white)
- ![Apache](https://img.shields.io/badge/Apache-D22128?logo=apache&logoColor=white)
- ![Apache Tomcat](https://img.shields.io/badge/Apache_Tomcat-F8DC75?logo=apachetomcat&logoColor=black)
- ![MariaDB](https://img.shields.io/badge/MariaDB-003545?logo=mariadb&logoColor=white)
- ![Tailscale](https://img.shields.io/badge/Tailscale-242424?logo=tailscale&logoColor=white)

## 아키텍처

```mermaid
flowchart TB
    User([사용자]) --> Route53[Route 53]
    Route53 --> EC2

    subgraph AWS [AWS 클라우드]
        subgraph VPC [VPC · 퍼블릭 서브넷]
            EC2[EC2 · Apache]
        end
    end

    EC2 -->|  Tailscale VPN  | Tomcat

    subgraph Onprem [온프레미스 VM]
        Tomcat[Tomcat · WAS]
        Tomcat --> MariaDB[(MariaDB · DB)]
    end
```

## 실행 화면

<!-- 실행 화면 캡처 추가 -->

## 사전 준비

### 필수 설치 항목

- Git
- Docker Engine
- Terraform
- AWS CLI

### 사전 발급 및 설정

- AWS IAM 사용자 생성 및 CLI 액세스 키 발급
- `aws configure`를 통한 AWS CLI 인증 설정
- EC2 접속용 AWS 키 페어 생성
- Route 53 호스팅 영역 및 서비스 도메인 준비
- Tailscale 계정 생성 및 Auth Key 발급

## 설치 및 배포

### 1. 프로젝트 복제

온프레미스 서버에서 GitHub 저장소를 복제합니다.

```bash
git clone https://github.com/hynwkm/url-shortener.git

cd url-shortener
```

### 2. 온프레미스 환경 설정 및 배포

**① 환경 설정 파일 및 Secret 생성**

```bash
cp .env.example .env

cp -r secrets.example secrets
```

`.env` 파일의 환경변수와 `*_password.txt` 파일의 비밀번호를 실제 환경에 맞게 수정합니다.

| 변수                    | 설정 내용                                                     |
| ----------------------- | ------------------------------------------------------------- |
| `DB_NAME`               | MariaDB에서 생성 및 사용할 데이터베이스 이름                  |
| `DB_PORT`               | MariaDB 접속 포트 번호 (기본값: `3306`)                       |
| `DB_USER`               | 애플리케이션에서 사용할 MariaDB 계정 이름                     |
| `DB_HOST`               | Docker 네트워크에서 MariaDB 컨테이너에 접근할 서비스명 (`db`) |
| `TOMCAT_HOSTNAME`       | Tailscale 네트워크에 등록할 온프레미스 서버의 호스트명        |
| `mariadb_root_password` | MariaDB root 계정 비밀번호                                    |
| `mariadb_app_password`  | 애플리케이션용 MariaDB 계정 비밀번호                          |

**② Docker Compose 배포**

배포 스크립트를 실행하여 MariaDB와 Tomcat을 순서대로 기동합니다.

```bash
cd scripts

chmod u+x up.sh

./up.sh
```

### 3. 온프레미스 Tailscale 연결

온프레미스 서버에 Tailscale을 설치하고 네트워크에 등록합니다.

```bash
curl -fsSL https://tailscale.com/install.sh | sh

sudo systemctl enable --now tailscaled

sudo tailscale up --auth-key=<Tailscale-auth-key>
```

### 4. Terraform 변수 설정

`terraform/terraform.tfvars` 파일에 AWS 환경에 맞는 변수를 입력합니다.

| 변수                    | 설정 내용                                               |
| ----------------------- | ------------------------------------------------------- |
| `key_name`              | 준비 단계에서 생성한 AWS 키 페어 이름                   |
| `admin_cidr`            | SSH 접속을 허용할 관리자 PC의 공인 IP 주소 (`/32` 포함) |
| `zone_id`               | 서비스 도메인이 등록된 Route 53 호스팅 영역 ID          |
| `fqdn`                  | 서비스에 사용할 도메인 주소 (예: `www.example.store`)   |
| `tomcat_tailscale_name` | Tailscale에 등록된 온프레미스 서버의 호스트명           |
| `tailscale_auth_key`    | AWS EC2를 Tailscale 네트워크에 등록하기 위한 Auth Key   |

`tailscale_auth_key`는 민감정보이므로 Git에 커밋하지 않도록 주의합니다.

### 5. AWS 인프라 배포

Terraform 작업 디렉터리로 이동하여 AWS 인프라를 생성합니다.

```bash
cd terraform

terraform init

terraform validate

terraform plan -out=web.tfplan

terraform apply web.tfplan
```

배포가 완료되면 Terraform 출력값에 표시된 서비스 URL로 접속하여 동작을 확인합니다.

## 보안 구성

### 네트워크 보안

- **AWS 보안 그룹:** HTTP(80), HTTPS(443) 허용 및 SSH(22) `admin_cidr`에 지정된 관리자 IP로 제한
- **온프레미스:** 포트포워딩 없이 Tailscale VPN을 통한 통신
- **Docker 네트워크:** Tomcat과 MariaDB는 전용 Docker 네트워크를 통해 통신

### 인증 및 접근 제어

- **AWS CLI:** IAM 사용자 액세스 키를 통한 인증
- **EC2 SSH:** 관리자 PC의 공인 IP(`/32`) 기반 접근 제한
- **Tailscale:** Auth Key를 통한 AWS EC2 및 온프레미스 서버 인증

### 전송 및 데이터 암호화

- **외부 통신:** Let's Encrypt TLS 인증서 적용 및 HTTP에서 HTTPS로 강제 전환
- **AWS ↔ 온프레미스:** Tailscale VPN을 통한 통신 암호화
- **스토리지:** EC2 EBS 루트 볼륨 암호화

### 비밀정보 관리

- 환경변수와 DB 비밀번호 파일 분리
- Docker Secrets를 통한 DB 인증정보 관리
- Terraform 민감 변수(`sensitive`) 설정

## 향후 개선 사항

### 1. 고가용성 및 장애 복구

- **AWS:** Auto Scaling 및 재해 복구(DR) 환경 구축
- **온프레미스:** WAS와 DB 서버 분리 및 RAID 구성

### 2. 데이터 관리

- 정기적인 DB 백업 체계 구축
- Flyway 도입을 통한 DB 스키마 마이그레이션 관리

### 3. 모니터링 시스템 고도화

- CloudWatch Agent를 통한 서버 및 시스템 지표 수집
- Prometheus 및 Grafana를 활용한 통합 모니터링 환경 구축

## 팀원 및 역할

| 담당          | 역할   | 이름   | link                               |
| ------------- | ------ | ------ | ------------------------------------ |
| 프로젝트 총괄 | 팀장   | 박현태 | <hosiyori@gmail.com>                        |
| Terraform     | 파트장 | 풍기훈 | -                                    |
| Terraform     | 파트원 | 박승현 | -                                    |
| Docker        | 파트장 | 김현우 | [@hynwkm](https://github.com/hynwkm) |
| Docker        | 파트원 | 김지영 | -                                    |

## 라이선스

<!-- 사용할 라이선스 -->
