# 김태환 (Taehwan Kim) 👋
> **Flutter & Firebase 기반 서비스를 개발하고 있습니다.**

<br/>

### 🛠 Tech Stack

**App & Language**
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

**Backend & Cloud**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Cloud Functions](https://img.shields.io/badge/Cloud_Functions-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Cloud Firestore](https://img.shields.io/badge/Firestore-FFA611?style=flat-square&logo=firebase&logoColor=white)

**Tools & Environment**
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

---

### 🚀 현재 진행 중인 프로젝트

#### 🎮 [PlayCash (플레이캐시)](https://github.com/tkdwk1/PlayCash)
> **스팀 배틀그라운드(PUBG) 플레이 시간과 매치 성과를 실시간 감지하여 리워드로 전환하는 게이머 플랫폼**

**1. 크로스 플랫폼 앱 개발 (Flutter / Dart)**
- **0ms 체감 레이턴시 UI**: 상자 개봉 및 미션 수령 시 서버 응답을 대기하지 않고 즉각 피드백을 주는 Optimistic UI(낙관적 업데이트) 적용
- **상자 인벤토리 & 소멸 큐 시스템**: 상자별 24시간 개별 유효기간 타이머 계산 및 소멸 임박 순 자동 개봉 UX 구현
- **미션 & 리워드 시스템**: 일일(8종) / 주간(7종) 미션 진행도 추적, 올클리어 보너스, 출석 및 룰렛 보상 시스템 구축
- **게이머 파티 & 스토어**: 전적 기반 듀오/스쿼드 파티 매칭 및 적립 포인트를 통한 문화상품권 교환 플로우 구현

**2. 백엔드 및 자동화 파이프라인 (Firebase Cloud Functions 2nd Gen / Node.js)**
- **5분 주기 매치 자동 감지 워커**: Cloud Scheduler + Steam API(게임 실행 확인) + PUBG API(매치 데이터 조회)를 연동한 백그라운드 데이터 수집
- **멱등성(Idempotency) 보장**: 매치 중복 처리 방지 로직을 적용하여 안정적인 보상 자동 지급
- **서버리스 비즈니스 로직**: 일반/황금 상자 개봉 확률 연산, 광고 보너스 포인트 지급, 데모 상태 동기화 처리

**3. 데이터 무결성 및 보안 (Cloud Firestore)**
- **불변 원장(Ledger) 시스템**: 모든 상자 개봉 및 포인트 변동 내역을 서브컬렉션(`users/{uid}/ledger`)에 불변 기록하여 부정 수급 및 데이터 위변조 방지
- **Firestore Security Rules**: 사용자별 데이터 격리 및 비인가 접근 차단 보안 규칙 수립
- **계정 소유권 2단계 인증**: 닉네임 캐주얼 검증 및 실제 매치 플레이 기반 정식 인증 승격 프로세스 구현

---

### 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=tkdwk1&show_icons=true&theme=tokyonight" alt="GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=tkdwk1&layout=compact&theme=tokyonight" alt="Top Languages" />
</p>

<p align="center">
  <img src="https://github-profile-trophy.vercel.app/?username=tkdwk1&theme=flat&row=1&column=6" alt="GitHub Trophy" />
</p>
