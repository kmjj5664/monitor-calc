# 모니터 인치·PPI·책상 거리 시뮬레이터

모니터의 대각선 인치·화면 비율·해상도·시청 거리를 입력하면 **실제 크기(cm/inch), PPI, 도트 피치, 레티나 최소 거리, 권장 시청 거리, 수평 시야각(HFOV), 책상 점유율, Windows/macOS 권장 배율**을 실시간으로 비교·계산해 주는 무료 정적 웹사이트입니다.

- **기본 배포 주소 (GitHub Pages):** https://kmjj5664.github.io/monitor-calc/
- **저장소:** https://github.com/kmjj5664/monitor-calc
- **기술 구성:** 외부 스크립트·폰트·이미지 의존성이 없는 자체 완결형 정적 HTML/CSS/JS (다크·라이트 모드 자동 지원)

## 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 메인 시뮬레이터 + 모니터 선택 가이드/FAQ + JSON-LD(WebApplication, FAQPage) |
| `about.html` | 사이트 소개, 계산 공식(PPI·레티나 거리·HFOV), 로드맵, 문의처 |
| `privacy.html` | 개인정보처리방침 (localStorage, Google AdSense 쿠키·맞춤형 광고 거부 안내 포함) |
| `terms.html` | 이용약관 (참고용 계산 결과 면책, 저작권, 광고·제휴 링크 안내) |
| `404.html` | GitHub Pages 404 페이지 |
| `robots.txt` | 크롤링 허용 + Sitemap 주소 |
| `sitemap.xml` | 4개 페이지 사이트맵 (`lastmod` 2026-12-20) |
| `ads.txt` | Google AdSense `ads.txt` 자리 (승인 후 게시자 ID 입력) |
| `.nojekyll` | GitHub Pages에서 Jekyll 처리 없이 정적 파일 그대로 배포 |

## 배포 절차

1. 저장소 `kmjj5664/monitor-calc`를 GitHub에 만듭니다. (Public 권장)
2. 이 폴더의 내용을 `main` 브랜치로 푸시합니다.
   ```bash
   git push -u origin main
   ```
3. GitHub 저장소 → **Settings → Pages**에서
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   로 저장하면 잠시 후 https://kmjj5664.github.io/monitor-calc/ 에서 열립니다.
4. 배포 후 `https://kmjj5664.github.io/monitor-calc/` 의 `robots.txt`, `sitemap.xml`, `ads.txt`가 모두 `200`으로 열리는지 확인합니다.

## ✅ 체크리스트

### 1) 배포 전 공통 (필수)
- [ ] **문의 이메일 교체:** `about.html`, `privacy.html`, `terms.html`의 `이메일 문의 주소 입력 예정 (예: contact@yourdomain.com)` 문구를 실제 운영자 이메일 주소로 바꾸고, `mailto:` 링크로 연결합니다. (개인 Gmail 주소를 그대로 공개해도 되는지 먼저 결정 — 원치 않으면 도메인 이메일 별칭이나 별도 문의용 주소를 사용)
- [ ] **대표 이미지(선택):** 1200×630 PNG를 준비했다면 `index.html`의 `og:image` 주석 자리에 추가합니다.

### 2) 커스텀 도메인을 연결하는 경우
- [ ] 저장소 → **Settings → Pages → Custom domain**에 도메인 입력 (예: `monitor-calc.example.com` 또는 `example.com`) 후 저장 → GitHub가 DNS 레코드를 확인하면 **Enforce HTTPS** 체크
- [ ] **DNS 설정** (도메인 등록기관에서):
  - `www` 또는 하위 도메인(예: `monitor-calc.example.com`): `CNAME` 레코드 → `kmjj5664.github.io`
  - 루트 도메인(예: `example.com`): `A` 레코드 4개 → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` (또는 `AAAA`: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`)
  - `www` ↔ 루트 도메인 리디렉션을 함께 설정하면 좋습니다.
- [ ] 저장소 루트에 `CNAME` 파일이 생겼는지 확인 (GitHub Pages 설정 시 자동 생성). 내용 예: `monitor-calc.example.com`
- [ ] 아래 파일들의 `https://kmjj5664.github.io/monitor-calc/` 주소를 새 도메인으로 모두 교체:
  - `index.html`, `about.html`, `privacy.html`, `terms.html`의 `canonical` 및 `og:url`
  - `index.html` JSON-LD의 `url`
  - `robots.txt`의 `Sitemap`
  - `sitemap.xml`의 4개 `<loc>`

### 3) Google Search Console
- [ ] https://search.google.com/search-console 에서 **URL 접두어** 속성으로 배포 주소 등록 후 소유권 확인
- [ ] **Sitemaps**에 `sitemap.xml` 제출 (`https://<도메인>/sitemap.xml`)
- [ ] **URL 검사**로 메인 페이지 색인 요청

### 4) 네이버 서치 어드바이저
- [ ] https://searchadvisor.naver.com 에서 사이트 등록 → 소유확인(HTML 파일 또는 메타 태그) → `robots.txt`·`sitemap.xml` 제출
- [ ] 웹마스터 도구 → **요청 → 웹 페이지 수집**으로 메인 페이지 수집 요청

### 5) Google AdSense 신청 (승인 전)
- [ ] 사이트가 HTTPS로 정상 배포되고, `about.html`·`privacy.html`·`terms.html`이 모두 열리는지 확인
- [ ] 문의 이메일이 실제 주소로 교체되었는지 확인 (AdSense 심사 시 필수 요소)
- [ ] `ads.txt`는 승인 전까지 주석 상태 그대로 둡니다. (승인 후 게시자 ID 입력)
- [ ] AdSense > **사이트**에 도메인 추가 → 소유권 확인(ads.txt 또는 메타 태그/스크립트) → **검토 요청**

### 6) AdSense 승인 후
- [ ] AdSense에서 받은 스크립트(`adsbygoogle.js`, `data-ad-client="ca-pub-..."`)를 `index.html` `</head>` 직전에 삽입 (상세 안내는 `index.html` 상단 주석 참고)
- [ ] `index.html`의 `광고 영역` 주석 3곳(상단·중간·하단)에 `<ins class="adsbygoogle" ...>` 광고 코드 삽입
- [ ] `ads.txt`의 `# google.com, pub-0000000000000000, DIRECT, f08c47fec0942fa0` 줄에서 `#`을 지우고 `pub-0000000000000000`을 실제 게시자 ID로 교체
- [ ] 사이트 상단의 `광고 자리 보기` 버튼은 미리보기용이며, 실제 광고 코드 삽입 후에도 그대로 두거나 제거해도 됩니다.
- [ ] `privacy.html`의 "현재 상태: 아직 AdSense 광고 코드를 삽입하지 않았습니다" 안내 문구를 광고 게재 시작에 맞게 수정

## 로컬 미리보기

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000/ 열기
```
