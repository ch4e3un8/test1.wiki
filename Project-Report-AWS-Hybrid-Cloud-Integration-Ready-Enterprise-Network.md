# Project Report  
## AWS Hybrid Cloud Integration Ready Enterprise Network

---

## 1. 프로젝트 개요 (Project Overview)

### 1.1 프로젝트 명

**AWS 하이브리드 클라우드 연동을 고려한 고가용성 엔터프라이즈 네트워크 구축**

---

### 1.2 프로젝트 목적

본 프로젝트는 향후 AWS 클라우드 환경과의 연동(Site-to-Site VPN, Direct Connect)을 전제로,  
사내 네트워크의 **고가용성(HA)**, **확장성**, **보안성**을 확보한 엔터프라이즈급 네트워크 인프라를 설계·구축하는 것을 목표로 합니다.

주요 설계 목표는 다음과 같습니다.

- IP 주소 충돌 방지 및 체계적인 주소 설계
- Core 구간 단일 장애 지점(SPOF) 제거
- VLAN 기반 트래픽 분리
- 장애 발생 시 서비스 중단 없는 Failover 구성

---

### 1.3 구축 환경

- **Simulation Tool:** Cisco Packet Tracer  
- **Router:** Cisco 2911 (Edge / WAN)  
- **L3 Switch:** Cisco 3560-24PS (Core / Distribution)  
- **L2 Switch:** Cisco 2960-24TT (Access)

---

## 2. 네트워크 설계 전략 (Design Strategy)

### 2.1 IP 주소 설계 원칙

AWS VPC 기본 대역(`10.0.0.0/16`)과의 충돌을 사전에 방지하기 위해 사내 네트워크 IP 체계를 명확히 분리했습니다.

| 구분 | IP 대역 | 용도 |
|---|---|---|
| Backbone / WAN | 172.16.x.x | Core–Router–ISP 연결 |
| HQ Internal | 192.168.x.x | 본사 서버 및 사용자 VLAN |
| Branch Internal | 192.170.x.x | 지사 사용자 네트워크 |
| Public | ISP 할당 | 인터넷 구간 |

이를 통해 AWS 연동 시 별도의 주소 재설계 없이 확장이 가능하도록 구성했습니다.

---

### 2.2 계층형 네트워크 구조

본 네트워크는 **Hierarchical Network Model**을 기반으로 설계되었습니다.

- **Core Layer:** L3 Switch 이중화, 라우팅 및 게이트웨이 역할  
- **Distribution Layer:** VLAN 집선 및 트래픽 분기  
- **Access Layer:** 사용자 및 서버 단말 연결  

계층 분리를 통해 관리 편의성과 장애 범위 최소화를 동시에 확보했습니다.

---

## 3. VLAN 및 Core 스위치 설계

### 3.1 VLAN 구성

본사 내부 네트워크는 서버 영역과 사용자 영역을 분리하고, 부서 단위로 VLAN을 세분화했습니다.

| VLAN ID | VLAN 이름 | 용도 |
|---|---|---|
| 10 | Protocol_Server | 프로토콜 서버 |
| 20 | Groupware_Server | 그룹웨어 서버 |
| 30 | DB_Server | 데이터베이스 서버 |
| 50 | Executive | 임원실 |
| 60 | Strategy | 전략기획실 |
| 70 | Planning | 기획 부서 |
| 80 | Management | 경영지원 |
| 90 | Marketing | 마케팅부 |
| 100 | Advertising | 광고부 |
| 110 | Sales | 영업부 |
| 120 | Operation | 운영 부서 |

- **VLAN 10~30:** 서버 전용 VLAN  
- **VLAN 50~120:** 사용자 부서 VLAN  

---

### 3.2 Core L3 스위치 역할 분담

두 대의 Core L3 스위치를 활용하여 VLAN 처리 부하를 분산했습니다.

- **Switch 5**
  - VLAN **10~30** 메인 처리
  - 서버 트래픽 중심 처리

- **Switch 3**
  - VLAN **80~120** 메인 처리
  - 사용자 트래픽 중심 처리

각 VLAN은 양쪽 Core 스위치에 모두 SVI가 구성되어 있으며,  
장애 발생 시 상대 스위치가 해당 VLAN을 처리하도록 설계되었습니다.

---

## 4. 고가용성(HA) 및 Failover 구성

### 4.1 HSRP 기반 Gateway 이중화

각 VLAN의 Default Gateway는 **HSRP 가상 IP**로 구성했습니다.

- Core 스위치 장애 시 Standby 장비가 즉시 Active로 전환  
- 사용자 단말의 Gateway 변경 없이 통신 유지  

---

### 4.2 WAN 및 라우팅 이중화

- Edge Router 이중 구성  
- OSPF 단일 Area(Area 0) 적용  
- 장애 발생 시 자동 경로 우회  

---

## 5. 보안 및 트래픽 제어

### 5.1 VLAN 기반 보안 분리

- 서버 VLAN과 사용자 VLAN 분리  
- 부서 간 불필요한 브로드캐스트 트래픽 차단  
- 내부 보안 사고 확산 범위 최소화  

---

### 5.2 NAT / PAT 구성

- Edge Router에서 **PAT(Port Address Translation)** 적용  
- 내부 사설 IP 주소 외부 노출 방지  
- ACL을 통한 NAT 허용 트래픽 제한  

---

## 6. 트러블슈팅 및 설계 보완

### 6.1 Core 장애 대응

- Core 스위치 단일 장애 발생 시  
  - HSRP를 통한 Gateway 자동 전환  
  - VLAN 간 통신 및 외부 통신 유지  

---

### 6.2 IP 충돌 예방

- AWS 예약 대역(`10.x.x.x`) 미사용  
- 사내·지사·백본 IP 대역 명확히 분리  

---

## 7. 결론 및 기대 효과

본 프로젝트를 통해 다음과 같은 효과를 확보했습니다.

1. **고가용성 확보:** Core 및 WAN 이중화를 통한 서비스 연속성 보장  
2. **클라우드 연동 준비 완료:** AWS와 즉시 연동 가능한 IP 구조  
3. **확장성 확보:** VLAN 기반 부서 및 지사 확장 용이  
4. **운영 안정성 향상:** 장애 발생 시 자동 복구 가능한 네트워크 환경 구현  

---

## 8. 향후 확장 계획 (Next Step)

- AWS VPC 구성 (Public / Private Subnet)  
- Site-to-Site IPSec VPN 구축  
- 온프레미스–클라우드 보안 정책 통합  
- 네트워크 설정 자동화(Ansible)
