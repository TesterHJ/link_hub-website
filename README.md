# 대학생활 사이트 모음

대학생활에 필요한 **학교 사이트**와 **도구 사이트**를 카테고리별로 모아 빠르게 접속할 수 있도록 만든 웹 애플리케이션입니다. 일반 사용자는 새 사이트 추가를 요청할 수 있고, 관리자는 로그인 후 사이트를 직접 등록·수정·삭제하거나 요청 목록을 승인·거절할 수 있습니다.


---

## 주요 기능

### 일반 사용자 기능
- **메인 화면**: 4장의 배경 이미지가 16초 주기로 순환 페이드 전환되며, 모달이 열릴 때 배경 스크롤 잠금(`modal-open`), `ESC` 키 누르기, 모달 바깥 배경 클릭으로 창을 닫을 수 있습니다.
  - ![메인 화면 배경 1](docs/screenshots/main-slideshow1.png)
  - ![메인 화면 배경 2](docs/screenshots/main-slideshow2.png)
  - ![메인 화면 배경 3](docs/screenshots/main-slideshow3.png)
  - ![메인 화면 배경 4](docs/screenshots/main-slideshow4.png)
- **카테고리별 사이트 조회 및 설명 툴팁**: **학교 사이트**(`school`)와 **도구 사이트**(`tool`) 카드를 선택해 모달 창에서 등록된 사이트를 확인하고 새 탭에서 바로 열 수 있으며, 사이트 아이콘에 마우스를 올리면 등록된 사이트 설명(`data-desc`)이 툴팁으로 표시됩니다(설명이 없는 경우 `"설명이 없습니다"`로 안내).
  - ![학교 사이트 조회 및 설명 툴팁 화면](docs/screenshots/category-sites1.png)
  - ![도구 사이트 조회 및 설명 툴팁 화면](docs/screenshots/category-sites2.png)
- **사이트 추가 요청**: 요청 모달에서 사이트 이름, 주소(`url`), 카테고리, 요청 이유를 입력해 `requests` 컬렉션에 추가 요청을 제출할 수 있습니다.
  - ![사이트 추가 요청 모달 화면](docs/screenshots/add-request-modal.png)

### 관리자 기능
- **관리자 로그인 / 로그아웃**: 환경 변수(`ADMIN_USER`, `ADMIN_PASS`)로 인증을 수행하며, 로그인 성공 시 사이트 추가 폼과 **요청 목록** 버튼이 활성화됩니다.
  - ![관리자 로그인 모달 화면](docs/screenshots/admin-login.png)
- **사이트 등록 / 수정 / 삭제**:
  - 메인 화면 관리자 영역에서 새 사이트(이름, URL, 카테고리, FontAwesome 아이콘 클래스, 설명)를 추가할 수 있습니다.
    - ![관리자 사이트 추가 폼 화면](docs/screenshots/admin-add-site.png)
  - 관리자 로그인 상태에서 사이트 모달 내 각 항목의 **수정**·**삭제** 버튼을 통해 기존 사이트 정보를 갱신하거나 삭제할 수 있습니다.
    - ![사이트 수정·삭제 화면](docs/screenshots/admin-edit-delete-site.png)
- **사이트 추가 요청 관리 및 페이지네이션**:
  - 관리자용 **요청 목록** 모달에서 요청 항목을 페이지 단위로 조회합니다(프런트엔드 기본 페이지 크기 `5`, API 기본 `limit = 10`).
  - **승인** 시 `requests` 컬렉션에서 해당 요청을 삭제하고 `sites` 컬렉션에 새 사이트를 추가합니다(아이콘 기본값 `fa-solid fa-globe`, 설명 기본값 `""`).
  - **거절** 시 `requests` 컬렉션에서 해당 요청 문서를 삭제합니다.
  - ![요청 목록 관리 및 승인·거절 화면](docs/screenshots/admin-requests-modal.png)

---

## 기술 스택

- **Frontend**: HTML5, CSS3, Vanilla JavaScript (`async/await`, `fetch` API), FontAwesome (`6.5.2`)
- **Backend / Serverless API**: Vercel Serverless Functions (`api/*.js` 라우팅 기반 Node.js 핸들러)
- **Deployment & Hosting**: Vercel (정적 프런트엔드 호스팅, `api/` 서버리스 엔드포인트 배포 및 환경 변수 관리)
- **Database**: MongoDB (`mongodb` `^7.2.0`, 데이터베이스 `myAdminDB`, 컬렉션 `sites` · `requests`)

---

## 프로젝트 구조

```text
.
├── api/
│   ├── addRequest.js      # 사이트 추가 요청 등록 (POST)
│   ├── addSite.js         # 관리자 사이트 직접 추가 (POST)
│   ├── approveRequest.js  # 요청 승인 및 sites 컬렉션 반영 (POST)
│   ├── deleteSite.js      # 사이트 삭제 (POST)
│   ├── getRequests.js     # 요청 목록 페이지네이션 조회 (GET)
│   ├── login.js           # 관리자 인증 (POST)
│   ├── rejectRequest.js   # 요청 거절 및 삭제 (POST)
│   ├── sites.js           # 전체 사이트 목록 조회 (GET)
│   └── updateSite.js      # 사이트 정보 수정 (POST)
├── img/
│   ├── bg1.jpg            # 배경 슬라이드쇼 이미지 1
│   ├── bg2.jpg            # 배경 슬라이드쇼 이미지 2
│   ├── bg3.jpg            # 배경 슬라이드쇼 이미지 3
│   └── bg4.jpg            # 배경 슬라이드쇼 이미지 4
├── index.html             # 메인 페이지 및 각종 모달 마크업
├── package.json           # 프로젝트 의존성 정의 (mongodb ^7.2.0)
├── README.md              # 프로젝트 문서
├── script.js              # 프런트엔드 상태, 모달 제어 및 API 연동 로직
└── style.css              # 레이아웃, 애니메이션, 모달 및 버튼 스타일
