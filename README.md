<div align="center">
  <img src="[https://capsule-render.vercel.app/api?type=waving&color=0:10B981,100:059669&height=180&section=header&text=%EB%8F%99%EB%84%A4%ED%94%BD&fontSize=48&fontColor=ffffff&animation=fadeIn&desc=%EA%B0%80%EA%B9%8C%EC%9A%B4%20%EA%B0%80%EA%B2%8C%EC%9D%98%20%EC%A2%8B%EC%9D%80%20%EC%86%8C%EC%8B%9D%EC%9D%84%20%EC%9D%B4%EC%9B%83%EA%B3%BC%20%EB%82%98%EB%88%84%EB%8A%94%20%EB%AA%A8%EB%B0%94%EC%9D%BC%20SNS&descAlignY=70&descSize=16](https://capsule-render.vercel.app/api?type=waving&color=0:10B981,100:059669&height=180&section=header&text=%EB%8F%99%EB%84%A4%ED%94%BD&fontSize=48&fontColor=ffffff&animation=fadeIn&desc=%EA%B0%80%EA%B9%8C%EC%9A%B4%20%EA%B0%80%EA%B2%8C%EC%9D%98%20%EC%A2%8B%EC%9D%80%20%EC%86%8C%EC%8B%9D%EC%9D%84%20%EC%9D%B4%EC%9B%83%EA%B3%BC%20%EB%82%98%EB%88%84%EB%8A%94%20%EB%AA%A8%EB%B0%94%EC%9D%BC%20SNS&descAlignY=70&descSize=16)" width="100%" />

  <p>
    <img src="[https://img.shields.io/badge/Node.js-22.5+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white](https://img.shields.io/badge/Node.js-22.5+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)" />
    <img src="[https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)" />
    <img src="[https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)" />
    <img src="[https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)" />
    <img src="[https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)" />
    <img src="[https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)" />
  </p>

  <p>
    <b>소상공인의 신메뉴·이벤트 소식과 주민의 동네 탐색을 연결하는 지역 기반 모바일 SNS입니다.</b><br/>
    카카오·로컬 인증 · 지역 피드 &amp; 검색 · 사진 업로드 · 좋아요/댓글 · 모바일 반응형 UI
  </p>
</div>

<br/>

## 📌 프로젝트 개요

| 항목 | 내용 |
| :--- | :--- |
| **개발 기간** | 2026.11.23 ~ 2026.12.05 (13일간) |
| **개발 인원** | 4인 팀 프로젝트 (풀스택) |
| **담당 역할 (노경빈)** | 소통·모바일 (좋아요·댓글·작성자 권한 제어, 반응/수정·삭제 UI, 320px+ 모바일 반응형, QA·통합 리뷰) |
| **저장소** | [GitHub Repository](https://github.com/rohkp99-rin/cafesnsnode) |

---

## 👥 팀 구성 및 역할

| 이름 | 역할 | 담당 영역 |
| :--- | :--- | :--- |
| 김승연 | 풀스택 · 회원 인증 | Kakao OAuth, JWT·HttpOnly 쿠키 인증 API, 가입·로그인 화면, 요구사항·통합 리뷰 |
| 민하연 | 풀스택 · 피드/검색 | 피드·지역(종로구·중구·마포구·성동구) 검색 API 및 쿼리, 검색·필터 UI, API 계약 공유 |
| 소강민 | 풀스택 · DB/게시물 | SQLite 스키마, `multer` 사진 업로드(JPG/PNG/WEBP, 5MB), 게시물 CRUD 및 미리보기 폼 |
| 노경빈 | 풀스택 · 소통/모바일 | 좋아요·댓글·작성자 권한 제어, 반응/수정·삭제 UI, 모바일 반응형(320px+), QA·통합 리뷰 |

---

## ✨ 주요 기능 및 담당 구현

### 담당 구현 (노경빈)
- **소통 기능 (BE/FE):** 회원별 중복 방지 좋아요 토글 및 댓글(1~500자) 등록·조회 연동, 반응 후 목록·개수 즉시 갱신
- **권한·인증 흐름:** 로그인 여부 및 작성자 권한 검증 반영, 로그아웃 시 쿠키 만료 및 비회원 상태 전환 처리
- **모바일 UI·반응형 (FE):** 320px 이상 화면 대응 레이아웃, 터치 친화적 버튼·입력 폼, 하단 내비게이션(홈·둘러보기·소식 올리기·내 정보) 구성
- **품질 점검·협업:** 반응형 QA, 작성자 권한·반응 시나리오 검증, API 계약 공유·코드 리뷰·통합 및 시연 공동 수행

### 서비스 전반 기능
- **인증:** 카카오 OAuth 자동 가입/로그인 및 로컬 계정 가입·로그인(`bcrypt`, HttpOnly JWT 쿠키)
- **피드·검색:** 서울 4개 구 지역 필터 및 가게명·소개·해시태그 검색
- **게시물 관리:** 사진 업로드(UUID 저장, DB 경로 기록), 작성자 본인 수정(사진 교체 선택)·삭제(댓글·좋아요 CASCADE)

---

## 🖼️ 화면 예시

| 로그인 · 가입 화면 | 지역 피드 · 태그 검색 |
| :---: | :---: |
| <img src="images/a.jpg" alt="로그인 및 가입 화면" width="100%" /> | <img src="images/a.jpg" alt="지역 피드 및 검색 화면" width="100%" /> |

| 소식 작성 · 수정 | 좋아요 · 댓글 및 모바일 화면 |
| :---: | :---: |
| <img src="images/a.jpg" alt="소식 작성 및 수정 화면" width="100%" /> | <img src="images/a.jpg" alt="좋아요, 댓글 및 모바일 화면" width="100%" /> |

---

## 📐 시스템 구조 및 DB (SQLite · 4개 테이블)

```mermaid
flowchart LR
    A[React 18 + Vite<br/>모바일 웹 화면] -->|fetch API / Cookie JWT| B[Express REST API<br/>routes · controllers]
    B --> C[Auth / Upload Middleware<br/>state 검증 · multer]
    C --> D[(SQLite<br/>USERS · POSTS · COMMENTS · LIKES)]
    C --> E[public/uploads<br/>UUID 이미지 파일]
```

- **테이블 구성:** `USERS`, `POSTS`, `COMMENTS`, `LIKES`
- **주요 제약:** `LIKES(postId, userId)` 복합 UNIQUE로 중복 좋아요 방지, 게시물 삭제 시 댓글·좋아요 CASCADE, 회원 삭제 시 작성자 NULL 처리

---

## 📡 API 명세

<details>
<summary><b>인증 및 소식·소통 API 표 보기 (클릭해서 펼치기)</b></summary>

### 인증 API
| Method | Endpoint | 설명 | 권한 |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/auth/me` | 로그인 사용자 조회 | 전체 |
| `POST` | `/api/auth/register` | 로컬 계정 회원가입 | 비회원 |
| `POST` | `/api/auth/login` | 로컬 계정 로그인 | 비회원 |
| `GET` | `/api/auth/kakao` | 카카오 인증 시작 | 전체 |
| `GET` | `/api/auth/kakao/callback` | 카카오 콜백 (`state` 검증) | 전체 |
| `POST` | `/api/auth/logout` | 로그아웃 (쿠키 제거) | 회원 |

### 소식 · 소통 API
| Method | Endpoint | 설명 | 권한 |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/posts?tag=&region=` | 지역·키워드 피드 검색 | 전체 |
| `POST` | `/api/posts` | 사진 첨부 소식 작성 (`multipart`) | 회원 |
| `PATCH` | `/api/posts/:id` | 본인 소식 수정 (사진 교체 선택) | 작성자 |
| `DELETE` | `/api/posts/:id` | 본인 소식 삭제 | 작성자 |
| `POST` | `/api/posts/:id/like` | 좋아요 토글 (중복 방지) | 회원 |
| `POST` | `/api/posts/:id/comments` | 댓글 등록 (1~500자) | 회원 |

</details>

---

## 📝 회고

- **배운 점:** 작은 화면의 버튼 크기, 하단 메뉴 같은 세밀한 UI 요소가 체감 사용성을 좌우한다는 점을 확인했고, 권한 검증과 반응 흐름을 함께 점검하는 습관을 다졌습니다.
- **아쉬운 점:** 단기 일정으로 인해 알림 기능과 웹 접근성 점검을 더 깊게 다루지 못했습니다.

---

## 🔮 향후 개선 계획

- 지도·반경 기반 주변 가게 검색 기능 추가
- 가게 프로필 및 영업시간 정보 제공
- 게시물·댓글 신고 및 관리자 검토 기능 도입
- HTTPS 적용, 정기 DB 백업 및 접근성(A11y) 보완

---

## 🚀 실행 방법

```bash
git clone https://github.com/rohkp99-rin/cafesnsnode.git
cd cafesnsnode

# 환경변수(.env: JWT_SECRET, 카카오 REST 키, Redirect URI 등) 설정 후 의존성 설치 및 실행
npm install
npm run dev
```
