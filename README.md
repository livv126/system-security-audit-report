# 이기종 서버 인프라 모의해킹 보고서

![Nmap](https://img.shields.io/badge/Nmap-Enabled-blue) ![OpenVAS](https://img.shields.io/badge/OpenVAS-Scanned-green) ![Metasploit](https://img.shields.io/badge/Metasploit-Exploited-red) ![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT&CK-Mapped-lightgrey)

## 1. 프로젝트 개요
본 프로젝트는 가상의 내부망 환경(Metasploitable3)을 대상으로 수행된 블랙박스(Black-box) 기반 모의해킹 진단 결과 및 하드닝 내역임. 실제 위협 그룹의 전술, 기술, 절차(TTPs)를 시뮬레이션하여 운영 중인 서버 내 잠재된 기술적 취약점을 식별함. 이를 통해 시스템 장악 가능성을 검증하고, 인프라 관점의 근본적인 보안 대책 및 개선 방안을 수립하는 것을 목적으로 함. 종합 점검 결과, 대상 시스템은 '위험(Critical)' 수준으로 평가됨.

## 2. 점검 대상 환경 (Audited Environment)
평가는 사전에 정의된 격리된 내부 네트워크에서 수행됨.

| 구분 | IP 주소 | 운영체제 (OS) | 주요 역할 및 특징 |
| :--- | :--- | :--- | :--- |
| **Target 1** | `10.0.0.41` | Windows Server 2008 R2 | 웹(IIS/Apache), DB, 파일 서버 (EOL 운영체제, SMBv1 활성화) |
| **Target 2** | `10.0.0.42` | Ubuntu 14.04 LTS | 웹(Apache/Drupal), FTP, 프린터 서버 (EOL 운영체제, 커널 구버전) |

## 3. 정보 수집 및 취약점 분석 (Reconnaissance)
Nmap 및 OpenVAS를 활용한 인프라 스캐닝 결과, 다수의 EOL(End of Life) 소프트웨어와 기본 설정 미흡이 식별됨.

* **Target 1 (Windows) 주요 식별 포트:** TCP 80 (IIS 7.5), 445 (SMB), 1617 (JMX), 8022 (Desktop Central), 8282 (Axis2), 9200 (Elasticsearch)
* **Target 2 (Linux) 주요 식별 포트:** TCP 21 (ProFTPD), 22 (SSH), 80 (Apache/Drupal), 6697 (UnrealIRCd)

## 4. 상세 침투 시나리오 및 위험 평가 (Exploitation)
식별된 공격 표면(Attack Surface)을 바탕으로 총 15개의 침투 시나리오를 수행하였으며, 인프라 장악에 치명적인 영향을 미친 주요 공격 경로는 다음과 같음.

### 4.1 OS 및 커널 취약점을 통한 시스템 장악
* **[Vulnerability]** Windows SMBv1 취약점 (MS17-010, EternalBlue)
    * **[Impact]** 인증 없는 원격 커널 코드 실행(RCE) 및 SYSTEM 권한 즉시 획득.
    * **[Exploit Path]** TCP 445 포트로 조작된 SMB 패킷 전송 $\rightarrow$ 커널 레벨 코드 실행 $\rightarrow$ Meterpreter 세션 획득 $\rightarrow$ 패스워드 해시 덤프(Hashdump).
* **[Vulnerability]** Linux 커널 권한 상승 (CVE-2021-4034, PwnKit)
    * **[Impact]** 일반 사용자 권한에서 즉시 Root 권한으로 수직 상승.
    * **[Exploit Path]** 웹 서비스 취약점으로 획득한 일반 사용자 쉘에서 `pkexec` 메모리 손상 유발 모듈 실행 $\rightarrow$ Root 권한 획득 $\rightarrow$ `/etc/shadow` 중요 시스템 파일 유출.

### 4.2 웹 애플리케이션 및 데몬 서비스 RCE
* **[Vulnerability]** ManageEngine Desktop Central 역직렬화 취약점 (CVE-2020-10189)
    * **[Impact]** 인증 우회 RCE 및 권한 상승을 통한 정보 탈취.
    * **[Exploit Path]** TCP 8022 포트에 악성 JSP Stager 업로드 $\rightarrow$ 초기 쉘 획득 (LOCAL SERVICE) $\rightarrow$ Rotten Potato 변형 기법(ms16_075)으로 SYSTEM 권한 상승 $\rightarrow$ 프로세스 마이그레이션(services.exe) 후 해시 덤프.
* **[Vulnerability]** Apache Axis2 기본 계정 및 JMX 설정 누락
    * **[Impact]** 관리자 콘솔 탈취 및 악성 애플리케이션 배포.
    * **[Exploit Path]** TCP 8282 포트 Axis2 관리자 페이지에 기본 계정(`admin`/`axis2`) 로그인 $\rightarrow$ 악성 `.aar` 페이로드 업로드 $\rightarrow$ Windows Native 페이로드 교체 및 권한 상승.
* **[Vulnerability]** UnrealIRCd 백도어 및 ProFTPD mod_copy (CVE-2015-3306)
    * **[Impact]** 백도어 트리거를 통한 즉각적인 쉘 획득 및 인증 없는 임의 파일 복사.
    * **[Exploit Path]** TCP 21 포트에 Netcat 접속 $\rightarrow$ `SITE CPFR /etc/passwd`, `SITE CPTO /var/www/html/passwd.txt` 명령어로 평문 계정 정보 웹 디렉토리 유출.

### 4.3 데이터베이스 유출 및 시스템 가용성(DoS) 침해
* **[Vulnerability]** Drupal Coder 모듈 RCE 및 SQL Injection
    * **[Impact]** 관리자 계정 강제 생성, 평문 DB 자격 증명 유출 및 데이터베이스 덤프.
    * **[Exploit Path]** SQL Injection 스크립트 실행으로 관리자 계정 생성 $\rightarrow$ `settings.php` 파일에서 DB 평문 패스워드 탈취 $\rightarrow$ DB 접속 후 `users` 테이블 해시 탈취 및 변조.
* **[Vulnerability]** Microsoft HTTP.sys 취약점 (MS15-034)
    * **[Impact]** 커널 메모리 손상으로 인한 블루스크린(BSOD) 유발 및 가용성 파괴.
    * **[Exploit Path]** TCP 80 포트 IIS 서버에 조작된 `Range: bytes=0-18446744073709551615` HTTP 헤더 전송 $\rightarrow$ 시스템 강제 종료(Stop Code: 0x00000050) 검증.

## 5. 보안 강화 권고 (Security Hardening)
다중 침투 시나리오를 방어하기 위한 인프라 설정 변경 및 조치 방안임.

### 5.1 단기 조치 사항 (Immediate Actions)
* **방화벽(ACL) 기반 불필요 포트 접근 통제:**
  외부에서 접근 불필요한 관리/데이터 포트(21, 22, 445, 1617, 6697, 8022, 8282, 9200 등)에 대한 인바운드 방화벽 룰킷을 전면 차단함.
  ```bash
  # Ubuntu UFW를 이용한 인바운드 통제 예시
  sudo ufw default deny incoming
  sudo ufw allow 80/tcp # 필수 웹 포트만 오픈
  ```
* **취약한 서비스 모듈 및 스크립트 엔진 비활성화:**
  * ProFTPD `mod_copy` 모듈 주석 처리.
  * Elasticsearch(구버전)의 동적 스크립팅(Groovy) 기능 비활성화 (`script.disable_dynamic: true` 설정).
* **기본 자격 증명(Default Credentials) 파기 및 평문 저장 금지:**
  * Apache Axis2, Tomcat 등의 기본 계정 패스워드를 복잡도가 높은 암호로 즉시 변경함.
  * Drupal 등 웹 애플리케이션의 `settings.php` 내 DB 접속 정보를 암호화하거나 시스템 환경 변수(Environment Variable)로 분리함.

### 5.2 중장기 개선 방안 (Strategic Recommendations)
* **운영체제 및 인프라 마이그레이션:** EOL(End of Life) 운영체제(Windows Server 2008 R2, Ubuntu 14.04)를 최신 버전으로 마이그레이션하여 EternalBlue, PwnKit과 같은 커널 레벨 제로데이 공격을 원천 차단함.
* **이상 행위 탐지 체계 구축:** 시스템 장악 후 발생하는 프로세스 마이그레이션(예: `services.exe`에 인젝션) 및 비정상적인 권한 상승 행위를 탐지할 수 있는 EDR(Endpoint Detection and Response) 솔루션을 도입함.

## 6. Technical Insights (Q&A)

**Q. 취약점 조치 시 소스코드 패치보다 네트워크/인프라 레벨의 차단을 단기 조치로 우선시한 이유는 무엇인가?**
> 운영 환경에서는 즉각적인 보안 패치 적용이 예기치 못한 서비스 장애로 이어질 위험이 있음. 따라서 인바운드 방화벽(ACL)을 통해 취약한 포트의 외부 접근을 먼저 차단하고, 불필요한 데몬을 비활성화하여 당장의 침투 경로를 차단하는 것을 우선함. 이후 검증된 테스트 환경에서 패치 안정성을 확인한 뒤 운영망에 반영하는 것이 인프라 가용성을 해치지 않는 실무적인 조치라고 판단함.

**Q. MS15-034와 같은 시스템 가용성(DoS) 침해 공격을 굳이 실증해 본 이유는 무엇인가?**
> 데이터 유출 방지만큼이나 서비스의 연속성을 유지하는 것 역시 인프라 운영의 핵심임. 조작된 HTTP 패킷 하나만으로 윈도우 커널(BSOD)이 다운되는 것을 직접 확인함으로써 해당 레거시 서버의 패치 우선순위를 최상향 조정하고, 단일 장애점(SPOF)에 대한 경각심을 기록하고자 함.

**Q. 다수의 권한 상승 취약점(PwnKit, Rotten Potato)이 쉽게 성공한 근본적인 인프라 설계 결함은 무엇이라 생각하는가?**
> 서비스 구동 시 '최소 권한의 원칙'이 적용되지 않은 점이 가장 큰 결함임. 톰캣이나 데몬 서비스가 굳이 필요 이상의 시스템 권한을 쥐고 있었고, 컨테이너 등을 활용한 프로세스 격리 환경도 구축되지 않음. 이로 인해 단일 애플리케이션 하나가 뚫렸을 때 서버 전체의 Root/SYSTEM 권한까지 연쇄적으로 장악당하는 구조적 약점이 발생함.
