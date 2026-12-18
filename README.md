# AWS 웹 서비스 인프라 구축 (VPC · EC2 · Security Group · IAM 최소권한)

VPC로 격리한 네트워크에 EC2 웹 서버(Nginx)를 배포하고, 외부에서 접속할 수 있는 웹 서비스를 구성했습니다. 보안 그룹은 필요한 포트만 열었고, IAM은 최소권한 정책으로 제한했습니다.

## 1. 외부 접속 검증

| 항목 | 내용 |
|---|---|
| **선택한 방식** | **(A) 브라우저로 `http://<퍼블릭IP>` 접속** |
| 접속 URL | `http://54.252.232.149` |
| 결과 | `Welcome to nginx!` 페이지 정상 표시 |

![외부 접속 결과](docs/images/01-external-access.png)

> 퍼블릭 IP는 인스턴스를 중지·시작하면 바뀝니다. 위 IP는 검증 당시(2026-12-14) 값입니다.

## 2. 아키텍처

![아키텍처](docs/architecture.png)

트래픽 흐름: 사용자 브라우저 → Internet → Internet Gateway(`lab-igw`) → Route Table(`lab-public-rt`) → Public Subnet → Security Group(`lab-web-sg`, 80 허용) → EC2(`lab-web`)의 Nginx :80

## 3. 리전 관련 안내 (요구사항과 다른 점)

과제 요구사항은 서울(`ap-northeast-2`)이지만, **시드니(`ap-southeast-2`)에서 같은 구성으로 진행했습니다.**

- 계정이 AWS 무료 플랜의 프로젝트 방식으로 생성되어 프로젝트 리전이 `ap-southeast-2`에 고정되어 있습니다.
- 서울 리전에 접근하면 "프로젝트가 아시아 태평양(시드니)에 할당됨. 다른 리전은 플랜 업그레이드 후 고급 기능 활성화 필요"라는 안내가 나옵니다.
- 유료 플랜으로 전환하면 과금 위험이 생기므로 전환하지 않았습니다. 네트워크·보안·IAM 구성은 리전과 관계없이 같습니다.
- 자세한 경위는 [트러블슈팅 보고서](docs/troubleshooting.md)의 사례 3에 있습니다.

## 4. 구성 리소스

| 구분 | 이름 | 설정 |
|---|---|---|
| VPC | `lab-vpc` | `10.0.0.0/16` |
| Subnet | `lab-public-subnet` | `10.0.1.0/24`, `ap-southeast-2a`, 퍼블릭 IPv4 자동 할당 활성화 |
| Internet Gateway | `lab-igw` | `lab-vpc`에 연결 |
| Route Table | `lab-public-rt` | `10.0.0.0/16 → local`, `0.0.0.0/0 → lab-igw`, `lab-public-subnet`에 연결 |
| Security Group | `lab-web-sg` | 아래 표 참고 |
| EC2 | `lab-web` | t3.micro, Ubuntu Server LTS, EBS 8GiB, 키페어 `lab-key` |
| IP | - | Public `54.252.232.149` / Private `10.0.1.108` |
| Elastic IP | - | 할당하지 않음 (자동 할당 퍼블릭 IP 사용) |

### Security Group 인바운드 규칙

| 유형 | 포트 | 소스 | 이유 |
|---|---|---|---|
| HTTP | 80 | `0.0.0.0/0` | 누구나 웹 서비스에 접속해야 하므로 |
| SSH | 22 | 내 IP `/32` | 관리용 포트라 내 IP 하나만 허용 |

- `0.0.0.0/0`에 전체 포트(0-65535)를 여는 규칙은 만들지 않았습니다.
- 아웃바운드는 기본값(전체 허용)을 유지했습니다. 패키지 설치(apt)와 외부 통신 확인(curl)에 필요합니다.
- 작업 장소가 바뀌면 22번 규칙의 소스를 "내 IP"로 다시 지정합니다. `0.0.0.0/0`으로 열지 않습니다.

## 5. IAM 최소권한

계정의 SCP가 IAM 사용자 콘솔 로그인(`iam:CreateLoginProfile`)을 막고 있어서, 요구사항에 있는 **IAM Role**로 진행했습니다. 경위는 [트러블슈팅 보고서](docs/troubleshooting.md)의 사례 1에 있습니다.

| 항목 | 내용 |
|---|---|
| Role | `cloud-lab-role` (신뢰 엔터티: 같은 계정, 콘솔에서 역할 전환으로 사용) |
| 연결 정책 | `LabEC2VpcMinimal` (고객 관리형) **1개만** |
| 관리자 권한 | `AdministratorAccess` 미부여 |
| 제외한 서비스 | S3, RDS, IAM 등 실습과 무관한 서비스 권한 없음 |

정책 설계 원칙:
- 조회(`Describe*`, `Get*`)는 콘솔이 화면을 그리는 데 필요하므로 허용했습니다.
- 생성·변경·삭제는 실습에 쓰는 작업만 하나씩 나열했습니다. VPC, Subnet, IGW, Route Table, SG, 인스턴스, 키페어, EIP, 볼륨, 태그가 해당됩니다.
- `aws:RequestedRegion` 조건으로 실습 리전에서만 생성할 수 있게 했습니다. 이 조건이 실제로 다른 리전 생성을 막는 것도 확인했습니다(트러블슈팅 사례 2).

<details>
<summary>정책 JSON (LabEC2VpcMinimal)</summary>

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ReadOnly",
      "Effect": "Allow",
      "Action": ["ec2:Describe*", "ec2:Get*"],
      "Resource": "*"
    },
    {
      "Sid": "LabResourcesRegionLimited",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateVpc", "ec2:DeleteVpc", "ec2:ModifyVpcAttribute",
        "ec2:CreateSubnet", "ec2:DeleteSubnet", "ec2:ModifySubnetAttribute",
        "ec2:CreateInternetGateway", "ec2:AttachInternetGateway",
        "ec2:DetachInternetGateway", "ec2:DeleteInternetGateway",
        "ec2:CreateRouteTable", "ec2:DeleteRouteTable",
        "ec2:CreateRoute", "ec2:DeleteRoute",
        "ec2:AssociateRouteTable", "ec2:DisassociateRouteTable",
        "ec2:CreateSecurityGroup", "ec2:DeleteSecurityGroup",
        "ec2:AuthorizeSecurityGroupIngress", "ec2:RevokeSecurityGroupIngress",
        "ec2:AuthorizeSecurityGroupEgress", "ec2:RevokeSecurityGroupEgress",
        "ec2:ModifySecurityGroupRules",
        "ec2:RunInstances", "ec2:StartInstances", "ec2:StopInstances",
        "ec2:RebootInstances", "ec2:TerminateInstances",
        "ec2:CreateKeyPair", "ec2:ImportKeyPair", "ec2:DeleteKeyPair",
        "ec2:AllocateAddress", "ec2:AssociateAddress",
        "ec2:DisassociateAddress", "ec2:ReleaseAddress",
        "ec2:DetachVolume", "ec2:DeleteVolume",
        "ec2:CreateTags", "ec2:DeleteTags"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:RequestedRegion": "ap-southeast-2" }
      }
    }
  ]
}
```
</details>

## 6. 서버 내부 검증

SSH로 접속해 Nginx를 설치하고 확인했습니다.

```bash
sudo apt update && sudo apt install -y nginx
systemctl status nginx --no-pager   # Active: active (running), enabled
curl -I http://localhost            # HTTP/1.1 200 OK, Server: nginx/1.28.3 (Ubuntu)
curl -I https://example.com         # HTTP/2 200 → 인터넷 아웃바운드 통신 확인
```

**① SSH 접속**: 키 파일 권한을 정리(`icacls`)한 뒤 접속했고, 서버 사설 IP `10.0.1.108`을 확인했습니다.

![SSH 접속](docs/images/02-ssh-login.png)

**② Nginx 설치**: 서버 안에서 `apt update`, `apt install nginx`를 실행했습니다.

![Nginx 설치](docs/images/03-nginx-install.png)

**③ 상태와 응답 확인**: 위에서부터 `systemctl status nginx`, `curl -I http://localhost`, `curl -I https://example.com` 결과입니다.

![Nginx 상태와 curl 결과](docs/images/04-nginx-curl-verify.png)

| 요구사항 | 결과 |
|---|---|
| SSH로 인스턴스 접속 | 성공 (`ubuntu@ip-10-0-1-108`) |
| 웹 서버 실행 상태 | `active (running)` |
| `curl http://localhost` 200 응답 | `HTTP/1.1 200 OK` |
| 인터넷 아웃바운드 통신 | `curl https://example.com` → `HTTP/2 200` |
| 외부 접속 (방식 A) | `http://54.252.232.149`에서 Nginx 페이지 표시 |

## 7. 리소스 정리

실습이 끝난 뒤(2026-12-14) EC2, EBS, Elastic IP, 키 페어, 보안 그룹, Internet Gateway, VPC를 모두 종료하거나 삭제했습니다. 청구 화면에서 미수 금액 $0.00을 확인했습니다. 항목별 근거 캡처는 [리소스 정리 체크리스트](docs/cleanup-checklist.md)에 있습니다.

## 8. 폴더 구조

```text
B3-1/
├── README.md
└── docs/
    ├── architecture.png          # 아키텍처 다이어그램
    ├── troubleshooting.md        # 트러블슈팅 보고서 (4건)
    ├── cleanup-checklist.md      # 리소스 정리 체크리스트
    └── images/
        ├── 01-external-access.png        # 외부 접속 증빙 (방식 A)
        ├── 02-ssh-login.png
        ├── 03-nginx-install.png
        ├── 04-nginx-curl-verify.png
        ├── trouble-region-seoul-blocked.png
        └── cleanup/                      # 정리 단계별 before/after 캡처
```

## 9. 제출물

| 제출물 | 경로 |
|---|---|
| 아키텍처 다이어그램 | [`docs/architecture.png`](docs/architecture.png) |
| 외부 접속 증빙 | 이 README의 1절 + [`docs/images/01-external-access.png`](docs/images/01-external-access.png) |
| 트러블슈팅 보고서 | [`docs/troubleshooting.md`](docs/troubleshooting.md) |
| 리소스 정리 체크리스트 | [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md) (증빙: `docs/images/cleanup/`) |
