# ATELIER RK — Official Static Homepage

아뜰리에 알케이(ATELIER RK) 공식 홈페이지 — **정적 사이트(Static Site)**.
빌드 도구 없이 `atelier-rk-site/` 폴더를 그대로 GitHub Pages · Netlify · Cloudflare Pages 등에 올리면 바로 동작합니다. 모든 이미지·스타일·스크립트는 상대 경로(`./assets/...`, `./styles.css`, `./script.js`)라서 루트(`/`)는 물론 하위 경로(`/atelier-rk/`)에서도 열립니다.

---

## 1. 폴더 구성

```
atelier-rk-site/
├── index.html            # 메인(단일) 페이지 — About · Team · Process · Collection · FAQ · Order
├── styles.css            # 전체 디자인 (에디토리얼 럭셔리, 반응형 390px / 1280px)
├── script.js             # 모바일 메뉴, 스크롤 스파이, 등장 애니메이션
├── robots.txt            # 모든 크롤러 + Naver Yeti 허용, sitemap 참조
├── sitemap.xml           # 배포 후 도메인만 바꿔 업로드
├── README.md
└── assets/
    ├── og-cover.jpg (1200×630) · favicon-32.png · favicon-192.png · apple-touch-icon.png · logo-mark.png
    ├── logo-botanical.png            # About 섹션용 크림/골드 엠블럼
    ├── hero-model.jpg                # 히어로 모델 컷 (brand-model-base 최적화)
    ├── product-romand.jpg / product-3ce.jpg / product-hince.jpg / product-nakeup.jpg / product-amuse.jpg
    ├── lip-edit-cover.jpg · feed-hince.jpg · feed-romand.jpg · feed-3ce.jpg · feed-amuse.jpg
    └── 원본 PNG/JPG (brief에서 요구한 원본 파일 그대로 복사):
        atelier-rk-logo-1.png · brand-model-base.png · reel-romand-photo.png · reel-3ce-photo.png ·
        reel-hince-photo.png · atelier-rk-lip-top10-cover-2026-12-16.jpg · atelier-rk-logo-3.png ·
        atelier-rk-pop-sample-amuse-cover.jpg · nakeup-lip-ref.jpg
```

> 원본 PNG(각 1~2MB)는 보관용으로 `assets/`에 그대로 두었고, 페이지에는 최적화본(`hero-model.jpg`, `product-*.jpg`, `feed-*.jpg` 등)을 사용해 초기 로딩이 가볍습니다.

---

## 2. 배포 방법 (택 1)

### GitHub Pages
1. GitHub에서 새 저장소(예: `atelier-rk`)를 만든다.
2. `atelier-rk-site/` **안의 내용물**(폴더 자체가 아니라 그 안의 파일들)을 저장소 루트에 push 한다.
   - `Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: main / (root) → Save`
3. 몇 분 뒤 `https://<계정>.github.io/<저장소>/`에서 열린다.
4. 커스텀 도메인을 붙이려면 `Settings → Pages → Custom domain`에 도메인 입력 후, 저장소 루트에 `CNAME` 파일을 추가한다.

### Netlify
- `app.netlify.com` → **Add new site → Deploy manually** → `atelier-rk-site/` 폴더를 드래그 앤 드롭.
- 또는 Git 저장소 연결 시 **Publish directory**: `atelier-rk-site` (저장소에 `atelier-rk-site` 폴더째 올린 경우).

### Cloudflare Pages
- `Workers & Pages → Create → Pages → Connect to Git` → 프로젝트 루트에 `atelier-rk-site` 폴더째 올렸다면 **Build output directory**: `atelier-rk-site`, 빌드 명령은 비워 둔다.

배포 후 아래 3곳의 `https://YOUR-DOMAIN.com` 를 실제 주소로 바꿔 주세요.

| 파일 | 위치 | 바꿀 내용 |
|---|---|---|
| `sitemap.xml` | `<loc>` | 실제 도메인 (예: `https://atelier-rk.com/` 또는 `https://<계정>.github.io/atelier-rk/`) |
| `robots.txt` | `Sitemap:` | `https://<도메인>/sitemap.xml` |
| `index.html` | `<head>` 주석 2곳 | canonical / `og:url` 주석 해제 + 도메인 입력, JSON-LD의 `https://YOUR-DOMAIN.com/` 2곳 |
| `index.html` | `og:image`, `twitter:image` | (권장) `./assets/og-cover.jpg` → `https://<도메인>/assets/og-cover.jpg` 절대 URL |
| `index.html` | `NAVER_SITE_VERIFICATION_HERE` 아래 주석 | 네이버 발급 코드 입력 후 주석 해제 |

---

## 3. 네이버 서치어드바이저 등록 (검색 노출)

1. `https://searchadvisor.naver.com` 로그인 → **웹마스터 도구 → 사이트 등록** → 배포된 주소 입력.
2. **소유확인 → HTML 태그** 선택 → 발급된 메타태그를 `index.html`의 `<!-- NAVER_SITE_VERIFICATION_HERE -->` 바로 아래 주석 처리된 줄에 붙여넣고 주석 해제 → 재배포 → **확인** 클릭.
   - 또는 **HTML 파일 업로드** 방식이면 발급된 `naverXXXX.html` 파일을 `atelier-rk-site/` 루트에 그대로 두면 됩니다.
3. 등록 후 **요청 → 웹페이지 수집**에 사이트 주소를 넣고, **요청 → 사이트맵 제출**에 `sitemap.xml` 주소를 제출합니다.
4. `robots.txt`에 `User-agent: Yeti / Allow: /` 가 이미 포함되어 있고, `<meta name="robots" content="index, follow">` 와 구조화 데이터(Organization · FAQPage), 한글 브랜드명(아뜰리에 알케이) · 키워드가 `<head>`와 본문에 반영되어 있습니다.

### 구글 검색 노출(권장)
- `https://search.google.com/search-console` → **URL 접두어**로 사이트 등록 → `sitemap.xml` 제출.
- `<meta name="google-site-verification">` 는 구글 콘솔 발급 코드를 `<head>`에 추가하면 됩니다.

---

## 4. 콘텐츠·가격·링크 정리 (사이트에 반영된 실제 값)

- **브랜드**: ATELIER RK · 아뜰리에 알케이 · *Curated K-Beauty from Seoul · 서울에서 전하는 K-뷰티 큐레이션*
- **소재지**: Seoul, South Korea (상세 영업소 주소·사업자등록번호는 넣지 않았습니다 — 실제 확인된 정보만 표기)
- **설립/리드 큐레이터**: RK (Kang Byeong-rok / 강병록) — Founder & Lead Curator
- **운영 데스크**: Seoul Curation & Trend Research Desk · Global Sourcing & Logistics Desk
- **공식 채널**
  - Instagram: https://www.instagram.com/atelier.rk.official/
  - TikTok: https://www.tiktok.com/@atelier.rk.official
  - Pre-Order & Wishlist Form(Google Form): https://docs.google.com/forms/d/e/1FAIpQLSdAMoLU1hi935DnDhV8l3V5OrHPeZPIhavcIIAqPgmsw-We1g/viewform
- **Batch 01** (~12/23 Pre-Order, SG · MY · PH · BR · MX, 12/23 마감 후 일괄 배송)

| # | 브랜드 | 제품 | 가격(USD) | 사진 |
|---|---|---|---|---|
| 01 | rom&nd | The Juicy Lasting Tint | 2 pcs $22 / 3 pcs $32 | `product-romand.jpg` |
| 02 | 3CE | Blur Water Tint | 2 pcs $34 / 3 pcs $50 | `product-3ce.jpg` |
| 03 | hince | Mood Enhancer Water Liquid Glow | 2 pcs $30 / 3 pcs $45 | `product-hince.jpg` |
| 04 | NAKEUP | One Night Lipstick | 2 pcs $35 | `product-nakeup.jpg` |
| 05 | AMUSE | Jel-Fit Tint · 06 Seoul Girl | Batch 01 & Wishlist — 번들 가격은 폼에서 안내 (가격 미표기) | `product-amuse.jpg` |

- **팔로우 혜택(안 A)**: 팔로우(@atelier.rk.official, IG 또는 TikTok) + 2개 주문 → 한국 마스크팩 1장 무료 / 3개 이상 주문 → **$2 OFF + 마스크팩 1장 무료**
- **운영 3단계**: ① Daily Trend Curation in Seoul ② Direct Official Sourcing & Quality Check ③ Consolidated Batch Pre-Order & Global Dispatch

> 가짜 후기·가짜 사업자번호·가짜 주소·가짜 팀원 이름은 일절 넣지 않았습니다. AMUSE 가격은 brief에 없어 임의로 만들지 않고 "Bundle pricing available on request"로 표기했습니다.

---

## 5. 이미지 출처 (큐레이션 용도)

- 브랜드 로고·모델·피드 이미지: `downloads/`의 기존 ATELIER RK 자산(직접 제작/AI 생성 모델, SNS 게시물 커버)
- `product-romand.jpg`: Glowpick 제품 이미지(rom&nd The Juicy Lasting Tint) — `work/lip-top10/img_raw/romand_gp.jpg`
- `product-3ce.jpg`: 3CE 글로벌 공식몰 제품 이미지(3CE Blur Water Tint) — `work/site-product-imgs/3ce_test_big.jpg`
- `product-hince.jpg`: hince 공식몰 제품 이미지(hince Mood Enhancer Water Liquid Glow) — `work/site-product-imgs/hince_official.jpg`
- `product-nakeup.jpg`: `downloads/nakeup-lip-ref.jpg` (NAKEUP One Night Lipstick)
- `product-amuse.jpg`: AMUSE 공식몰 제품 이미지(AMUSE Jel-Fit Tint) — `work/lip-top10/img_raw/amuse_off.jpg`
- 푸터에 "브랜드·제품 이미지는 각 소유자에게 권리가 있으며 큐레이션 목적으로만 표시, ATELIER RK는 브랜드와 제휴 관계 아님" 고지를 넣었습니다.

---

## 6. 배포 전 체크리스트

- [ ] `YOUR-DOMAIN.com` 4곳 교체 (sitemap.xml · robots.txt · index.html canonical/og:url · JSON-LD)
- [ ] `NAVER_SITE_VERIFICATION_HERE` 에 네이버 인증 메타태그 입력
- [ ] `og:image` 절대 URL로 교체(권장)
- [ ] Batch 01 마감(12/23) 이후: 상단 공지·히어로 배지·혜택·컬렉션 문구를 다음 배치로 업데이트하고 `sitemap.xml`의 `lastmod` 갱신
- [ ] 배포 후 모바일 390px · PC 1280px에서 메뉴/링크/폼 이동 확인
