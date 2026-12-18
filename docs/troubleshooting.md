# 트러블슈팅 보고서

실습 중 실제로 겪은 오류 4건을 증상 → 가설 → 검증 → 조치 → 결과 → 재발방지 순서로 정리했습니다.
(오류 메시지의 계정 ID는 일부 가렸습니다.)

---

## 사례 1. IAM 사용자로 콘솔 로그인이 안 됨

| 항목 | 내용 |
|---|---|
| **증상** | 실습용 IAM 사용자 `cloud-lab-user`(정책 `LabEC2VpcMinimal` 연결)를 만들었지만 로그인 URL(`https://<계정ID>.signin.aws.amazon.com/console`)로 로그인되지 않았다. 사용자 상세의 보안 자격 증명 탭에 "콘솔 로그인" 항목이 없었다. |
| **원인 가설** | ① 사용자를 만들 때 콘솔 액세스를 켜지 않아 비밀번호가 없다. ② 계정 차원에서 IAM 사용자 콘솔 로그인이 제한되어 있다. |
| **검증 방법** | 콘솔에 설정 화면이 없어서 CloudShell에서 CLI로 비밀번호 생성을 직접 시도했다. |
| **검증 결과** | SCP(서비스 제어 정책)의 **명시적 거부**로 실패했다. 계정이 구글 로그인으로 가입한 AWS 무료 플랜 프로젝트 방식이라 AWS가 관리하는 조직 아래에 있고, 이 조직의 SCP가 IAM 사용자 비밀번호 생성을 막고 있다. 관리자 권한이 있어도 SCP 거부가 우선하므로 계정 안에서는 풀 수 없다. 가설 ②가 맞았다. |
| **조치 내용** | 요구사항에서 허용하는 **IAM Role**로 대체했다. 같은 최소권한 정책만 붙인 `cloud-lab-role`을 만들고, 콘솔의 역할 전환으로 이 Role을 쓰도록 했다. |
| **결과** | 역할 전환에 성공했다. 이후 모든 리소스는 `cloud-lab-role` 권한으로 만들었다. |
| **재발 방지** | 실습 전에 계정 가입 방식(새 프로젝트 방식인지, 기존 루트+IAM 방식인지)을 먼저 확인한다. 권한 거부 메시지에서 "identity-based policy"와 "service control policy" 중 어느 쪽이 막았는지 구분해서 원인 범위를 좁힌다. |

```text
$ aws iam create-login-profile --user-name cloud-lab-user --password '****' --no-password-reset-required

An error occurred (AccessDenied) when calling the CreateLoginProfile operation:
User: arn:aws:sts::5272****2493:assumed-role/AccountFullAccessRole/... is not authorized to perform:
iam:CreateLoginProfile on resource: user cloud-lab-user
with an explicit deny in a service control policy
```

---

## 사례 2. VPC 생성 시 `ec2:CreateVpc` 권한 없음 오류

| 항목 | 내용 |
|---|---|
| **증상** | `cloud-lab-role`로 VPC를 만들려고 하자 "You are not authorized to perform this operation" 오류가 났다. |
| **원인 가설** | ① 정책에 `ec2:CreateVpc`가 빠져 있다. ② 정책의 리전 제한 조건(`aws:RequestedRegion`)에 걸렸다. |
| **검증 방법** | ① 정책 JSON을 확인하니 `ec2:CreateVpc`는 포함되어 있었다. ② 오류 메시지의 리소스 ARN에 들어 있는 리전을 확인했다. |
| **검증 결과** | ARN이 `arn:aws:ec2:ap-southeast-2:...`였다. 콘솔이 시드니 리전에 있었고, 당시 정책은 `ap-northeast-2`만 허용하고 있었다. 가설 ②가 맞았다. "no identity-based policy allows"라는 문구로 SCP가 아니라 내 정책에서 막혔다는 것도 확인했다. |
| **조치 내용** | 콘솔 리전을 바꾸려고 했다. 그 과정에서 사례 3이 발견되어, 최종적으로 정책의 리전 조건을 실습 리전(`ap-southeast-2`)으로 바꿨다. |
| **결과** | VPC 생성 성공. 리전 제한 조건이 다른 리전 생성을 실제로 막는다는 것도 확인했다. |
| **재발 방지** | 리소스를 만들기 전에 콘솔 URL의 `region=` 값을 확인한다. 리전 제한 정책은 실수로 다른 리전에 리소스를 만들어 과금 추적이 누락되는 것도 막아 주므로 계속 유지한다. |

```text
User: arn:aws:sts::5272****2493:assumed-role/cloud-lab-role/... is not authorized to perform:
ec2:CreateVpc on resource: arn:aws:ec2:ap-southeast-2:5272****2493:vpc/*
because no identity-based policy allows the ec2:CreateVpc action.
```

---

## 사례 3. 서울 리전(ap-northeast-2) 사용 불가

| 항목 | 내용 |
|---|---|
| **증상** | 새 콘솔 화면에는 리전 선택 메뉴가 없었다. 서울 리전 콘솔 URL로 직접 이동하니 "아시아 태평양(서울) 리전 사용 불가" 안내 창이 떴다. |
| **원인 가설** | 무료 플랜 프로젝트 방식 계정은 프로젝트마다 리전이 하나로 고정된다. |
| **검증 방법** | 서울 VPC 콘솔 URL(`...?region=ap-northeast-2`)에 접속해 안내 문구를 확인했다. |
| **검증 결과** | "프로젝트가 아시아 태평양(시드니) ap-southeast-2에 할당됨. 다른 상용 AWS 리전에 액세스하려면 플랜을 업그레이드한 다음 고급 기능을 활성화" 문구로 가설이 맞음을 확인했다. |
| **조치 내용** | 유료 플랜으로 전환하면 과금 위험이 있어서 전환하지 않았다. 정책의 리전 조건을 `ap-southeast-2`로 수정하고, 시드니에서 같은 구성으로 실습했다. README에 사유를 기록했다. |
| **결과** | 시드니 리전에서 네트워크, EC2, 웹 서비스를 모두 정상 구성했다. |
| **재발 방지** | 실습 계정을 만들 때 가입 방식과 플랜이 리전 요구사항을 만족하는지 먼저 확인한다. 리전 요구사항이 있는 과제는 시작 전에 해당 리전 콘솔에 접근할 수 있는지부터 테스트한다. |

![서울 리전 사용 불가 안내](images/trouble-region-seoul-blocked.png)

---

## 사례 4. SSH 접속 시 `Permission denied (publickey)`

| 항목 | 내용 |
|---|---|
| **증상** | `ssh -i .\lab-key.pem ubuntu@54.252.232.149` 실행 시 호스트 키 확인 후 `Permission denied (publickey)`로 실패했다. |
| **원인 가설** | ① 보안 그룹 22번 포트가 막혀 있다. ② 키 파일을 찾지 못했거나 권한이 잘못되었다. |
| **검증 방법** | 출력 메시지를 위에서부터 다시 읽었다. |
| **검증 결과** | 호스트 키(ED25519 fingerprint) 확인 단계까지 진행됐으므로 네트워크 경로(IGW, 라우팅, SG 22번)는 정상이다(가설 ① 기각). 첫 줄에 `Identity file .\lab-key.pem not accessible: No such file or directory`가 있었다. 현재 폴더(`C:\Users\<사용자>`)에 키가 없어서 키 없이 인증을 시도한 것이다. 가설 ②가 맞았다. |
| **조치 내용** | 키 파일이 있는 다운로드 폴더로 이동하고, `icacls`로 키 파일 상속 권한을 제거해 내 계정만 읽을 수 있게 한 뒤 다시 접속했다. |
| **결과** | SSH 접속 성공 (`ubuntu@ip-10-0-1-108`). 아래 캡처 참고. |
| **재발 방지** | 키 파일은 `%USERPROFILE%\.ssh\` 같은 고정된 위치에 두고 절대경로로 지정한다. SSH 오류는 "타임아웃(네트워크/SG 문제)"과 "Permission denied(키/사용자 문제)"를 구분해서 본다. |

```text
Warning: Identity file .\lab-key.pem not accessible: No such file or directory.
...
ubuntu@54.252.232.149: Permission denied (publickey).
```

조치 후 접속 성공 화면:

![SSH 접속 성공](images/02-ssh-login.png)
