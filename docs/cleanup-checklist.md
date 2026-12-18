# 리소스 정리 체크리스트

- 리전: `ap-southeast-2` (시드니)
- 정리 일시: 2026-12-14 21:41 ~ 21:50 (KST)
- 작업 권한: 리소스 삭제는 `cloud-lab-role`, IAM 정리는 역할 전환을 해제한 계정으로 진행

> 시드니에 원래 있던 **기본 VPC**(`vpc-0864aedd7ff48b486`)와 그 IGW(`igw-0db505986f22d1c71`), 기본 보안 그룹은 직접 만든 리소스가 아니어서 삭제하지 않았습니다. 아래 "after" 캡처에 남아 있는 항목이 이것들입니다.

## 1. 정리 순서와 이유

의존 관계 때문에 순서가 중요합니다. 다른 리소스가 쓰고 있는 리소스는 삭제되지 않습니다.

1. **EC2를 먼저 종료**합니다. 인스턴스가 SG, 서브넷, 퍼블릭 IP를 쓰고 있어서 나머지를 지울 수 없습니다.
2. 인스턴스가 사라지면 **EBS 볼륨, 키 페어, SG**를 정리할 수 있습니다.
3. **IGW는 VPC에서 분리(Detach)한 뒤 삭제**합니다. 연결된 상태로는 VPC가 삭제되지 않습니다.
4. 마지막으로 **VPC를 삭제**하면 남은 서브넷, 라우팅 테이블, 기본 NACL·SG가 같이 정리됩니다.
5. 리소스를 다 지운 뒤 **IAM Role과 정책**을 삭제합니다. Role을 먼저 지우면 리소스를 지울 권한이 없어집니다.

## 2. 체크리스트

| # | 항목 | 대상 | 확인 결과 | 완료 | 근거 |
|---|---|---|---|---|---|
| 1 | **EC2 인스턴스 종료** | `lab-web` (`i-066a8b03685c6b3da`) | 인스턴스 상태 **종료됨(Terminated)**, 퍼블릭 IP 해제 | ☑ | [01](images/cleanup/01-ec2-terminated.png) |
| 2 | **EBS 볼륨 삭제** (미사용 포함) | `lab-web` 루트 볼륨 8GiB | "현재 이 리전에 볼륨이 없습니다" (종료 시 자동 삭제) | ☑ | [02](images/cleanup/02-ebs-volumes-empty.png) |
| 3 | **Elastic IP 반납** | 할당하지 않음 | "이 리전에서 탄력적 IP 주소를 찾을 수 없음" | ☑ | [03](images/cleanup/03-eip-empty.png) |
| 4 | 키 페어 삭제 | `lab-key` | 1개 → "표시할 키 페어 없음" | ☑ | [before](images/cleanup/04-keypair-before.png) / [after](images/cleanup/04-keypair-after.png) |
| 5 | 보안 그룹 삭제 | `lab-web-sg` (`sg-0646be863dd21e658`) | 3개 → 2개, `lab-web-sg` 사라짐 | ☑ | [before](images/cleanup/05-sg-before.png) / [after](images/cleanup/05-sg-after.png) |
| 6 | **Internet Gateway 분리 및 삭제** | `lab-igw` (`igw-0311468ad597b4a62`) | 2개 → 1개, 기본 VPC의 IGW만 남음 | ☑ | [before](images/cleanup/06-igw-before.png) / [after](images/cleanup/06-igw-after.png) |
| 7 | **VPC 삭제** (Subnet, Route Table 포함) | `lab-vpc` (`vpc-077317768cc855ff1`) | 2개 → 1개, 기본 VPC만 남음 | ☑ | [before](images/cleanup/07-vpc-before.png) / [after](images/cleanup/07-vpc-after.png) |
| 8 | NAT Gateway | 생성 안 함 | 해당 없음 | ☑ | - |
| 9 | ELB/ALB | 생성 안 함 | 해당 없음 | ☑ | - |
| 10 | RDS | 생성 안 함 (정책상 권한도 없음) | 해당 없음 | ☑ | - |
| 11 | IAM Role 삭제 | `cloud-lab-role` | 역할 목록에서 선택 후 삭제 | ☑ | [08-role](images/cleanup/08-iam-role-delete.png) |
| 12 | IAM 정책 삭제 | `LabEC2VpcMinimal` | 정책 목록에서 선택 후 삭제 | ☑ | [08-policy](images/cleanup/08-iam-policy-delete.png) |
| 13 | (권장) **Billing 확인** | - | 무료 플랜, 미수 금액 **$0.00** | ☑ | [09](images/cleanup/09-billing.png) |

## 3. 캡처

### EC2 · EBS · Elastic IP

![EC2 종료됨](images/cleanup/01-ec2-terminated.png)
![EBS 볼륨 없음](images/cleanup/02-ebs-volumes-empty.png)
![탄력적 IP 없음](images/cleanup/03-eip-empty.png)

### 키 페어 (before → after)

![키 페어 before](images/cleanup/04-keypair-before.png)
![키 페어 after](images/cleanup/04-keypair-after.png)

### 보안 그룹 (before → after)

![보안 그룹 before](images/cleanup/05-sg-before.png)
![보안 그룹 after](images/cleanup/05-sg-after.png)

### Internet Gateway (before → after)

![IGW before](images/cleanup/06-igw-before.png)
![IGW after](images/cleanup/06-igw-after.png)

### VPC (before → after)

![VPC before](images/cleanup/07-vpc-before.png)
![VPC after](images/cleanup/07-vpc-after.png)

### IAM

![IAM 역할 삭제](images/cleanup/08-iam-role-delete.png)
![IAM 정책 삭제](images/cleanup/08-iam-policy-delete.png)

### Billing

![청구 화면](images/cleanup/09-billing.png)

## 4. 정리 결과

- 직접 만든 리소스 중 남은 것: 없음 (기본 VPC 관련 리소스만 남음)
- 과금: 무료 플랜, 미수 금액 $0.00
- 특이사항: IAM 캡처는 삭제 직전 선택 화면입니다. 처음 만들었다가 쓰지 않은 IAM 사용자 `cloud-lab-user`는 사용자 목록에서 삭제했는지 한 번 더 확인합니다.
