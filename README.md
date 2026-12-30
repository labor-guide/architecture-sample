# 청솔 건축 CHEONGSOL ARCHITECTS — 건축 사무실 샘플 웹페이지 (진한 남색 · GEO 샘플)

김상순 님(IroKAI Lab)이 2026-12-30 밤 통화에서 지시한 **건축·인테리어 설계 사무소 소개 샘플 페이지** 완성본입니다.
앞서 만든 와인바 샘플(`projects/winebar-sample/`)의 틀(사진 중심 hero, 갤러리, 16개 언어, 하단 크레딧)을 이어 가되, 색은 **진한 남색(navy) + 절제한 골드**, 내용은 **GEO(Generative Engine Optimization) 샘플**로 만들었습니다.

- GitHub Pages로 배포되어 있습니다 — **https://labor-guide.github.io/architecture-sample/** (저장소 `labor-guide/architecture-sample`, main / ). `kimsangsoon.com`은 수정하지 않았습니다.
- 사무소명 **청솔 건축(CHEONGSOL ARCHITECTS)**, 사람·주소·전화·프로젝트·수치·답변은 **모두 가상·자리표시자**입니다. 실제 회사·실존 인물이 아닙니다.

## 바로 열기
- `index.html` 을 브라우저로 열면 됩니다 (인터넷 없이 로컬 동작 — 사진·폰트 모두 로컬 파일).
- 언어는 상단 오른쪽 지구본 버튼(또는 맨 아래 언어 버튼)으로 바꿉니다. 기본 표시어는 **한국어**.
- 주소 끝에 `?lang=en` 처럼 붙여 바로 특정 언어로 열 수 있습니다: `ko, en, ja, zh, es, vi, th, id, tl, ar, de, fr, pt, ru, hi, tr` (16개).
- 색인·GEO용 파일: `robots.txt`, `sitemap.xml`, `llms.txt` 가 같은 폴더에 있습니다.

## 구성 (위에서 아래로, 사진 중심)
1. **샘플 고지 바** — "샘플 페이지입니다" (16개 언어로 전환)
2. **헤더** — 첫 화면 전용 표기 **이로운 AI 청솔 건축**(영문 IROKAI AI CHEONGSOL ARCHITECTS) 로고, 메뉴 7개(스튜디오·서비스·프로젝트·평형 가이드·공간·갤러리·오시는 길), 16개 언어 선택기, `상담 문의` 버튼
3. **Hero(첫 화면)** — 해 질 녘 불 켜진 현대 주택 사진이 화면을 꽉 채우고, 그 위에 태그라인 `건축 설계 · 인테리어 · 시공 감리 — 서울`, 제목 "선을 긋고, 공간에 삶을 담습니다"
4. **스튜디오(소개)** — "도면 위에서 시작해, 사람의 하루로 끝나는 일" + 사진 3장 + 3기둥(건축 설계·인테리어 디자인·시공 감리) + 예시 수치 3개(120+ / 18년 / 32명, 모두 예시 표기)
5. **서비스** — 사진 4장 + 특징 4개(건축 설계·인테리어·시공 감리·공간 컨설팅) + 프로젝트 진행 과정 4단계(상담·현장 조사 → 개념 설계 → 실시 설계·인허가 → 시공 감리·준공) + 배너
6. **프로젝트** — 탭 5개(주거·상업·문화·업무·리노베이션), 탭마다 사진 1장 + 가상 프로젝트 3건(총 15건, 이름·설명·연도·면적·도시)
7. **평형 가이드 (GEO)** — 정의 3개(평·전용면적/공급면적·베이), 기본 평형 유형 카드 4개(TYPE 24A·33B·42C·50D), **평형별 비교표**(유형·평형·전용·공급·방·욕실·베이·추천 가족), **평 → ㎡ 환산표**(1평=3.3058㎡, 10행)
8. **공간 소개 (GEO)** — **사무소 배치도 SVG**(48평·약 159㎡, 9개 공간 번호 01~09) + 범례 9개 + **공간 구성표**(공간·면적·용도 9행) + 사무소 공간 사진 6장 + FAQ 11·12번 연결 링크
   - 배치: 가운데 **제도 테이블**(대형 도면 테이블 2대), **대표실·팀장실은 독립된 방**, 직원은 **2인 페어 데스크 4조**(두 명씩 마주 앉는 짝 책상), **휴게 공간**(커피 바·소파), **'비즈니스가 열리는 방'**(상담·미팅실 6평), 입구·상담 데스크, 모델·자료실, 창고·설비
9. **갤러리** — 사진 20장(마소니리). 클릭하면 라이트박스로 크게 보기, 좌우 이동·Esc 닫기
10. **팀** — 카드 6장(이니셜 모노그램 + 자리표시자 이름 D. Kim 등 + 역할·담당). **샘플 · 가상 인물** 표기
11. **자주 묻는 질문 (GEO)** — 질문 12개(24평 리모델링 설계비, 33평 리모델링 기간, 도면 기간, 설계비 산정, 리모델링 vs 신축, 시공 감리, 상업 공간 시작, 평형 선택, 수도권 외 지역, 계약 후 변경 + **사무실 평수(11)**, **좌석 배치(12)**)를 H3 질문 + 단답형 답변(40~60어절 안팎)으로 실제 화면에 표시
12. **오시는 길** — 주소·운영시간·전화·이메일·예약 모두 '준비 중/예시' 자리표시자, 지도 준비 중, 프로젝트 보기 버튼
13. **Footer** — 한 줄 태그라인, **기획 · 제작 김상순 · 이로운 코리아 AI (IroKAI Lab)**, © 2026 IroKAI Lab, 사진 출처 안내, 16개 언어 버튼, 맨 위로

## GEO(Generative Engine Optimization) 항목 — 이 페이지에 모두 들어 있음
### 1) 구조화 데이터 (JSON-LD, `<head>` 안 `@graph` 13개 노드)
| @type | 개수 | 내용 |
|---|---|---|
| Organization | 1 | 청솔 건축(CHEONGSOL ARCHITECTS) · 설립 2008 · 대표 D. Kim(가상) · 주소(성동구, 준비 중) · areaServed 서울·경기·인천 · knowsLanguage 16개 · `disambiguatingDescription`에 가상 샘플임을 명시 |
| WebSite | 1 | 16개 언어 inLanguage, publisher → Organization |
| WebPage | 1 | 이름·설명·대표 이미지(hero.jpg)·breadcrumb·날짜 |
| BreadcrumbList | 1 | 홈 → 프로젝트 → 평형 가이드 → 공간 소개 → 자주 묻는 질문 (5단계) |
| ProfessionalService | 1 | 영업시간 예시·가격범위 샘플 표기·OfferCatalog(서비스 4) |
| Service | 4 | 건축 설계 · 인테리어 디자인 · 시공 감리 · 공간 컨설팅 (provider → ProfessionalService) |
| FAQPage | 1 | **Question 12개 / Answer 12개** — 화면에 보이는 FAQ 12문항과 같은 문구 |
| HowTo | 1 | 프로젝트 진행 과정 4단계(HowToStep 4) |
| DefinedTermSet | 1 | DefinedTerm 3개 — 평(坪), 전용면적·공급면적, 베이(bay) |
| ItemList | 1 | 기본 평형 유형 4종(TYPE 24A·33B·42C·50D) — 각 항목에 면적·방·욕실·베이·추천 가족 |

- 중첩 노드: OfferCatalog·Offer×4, Question×12·Answer×12, HowToStep×4, DefinedTerm×3, ListItem×4(Breadcrumb 포함), PostalAddress, Person(가상 대표), ImageObject, City×2·AdministrativeArea.
- 모든 수치·사람·서비스는 샘플임을 `disambiguatingDescription`과 페이지 곳곳의 chip·tiny-note로 밝힙니다.

### 2) 질문형 콘텐츠 (화면에 보이는 Q&A)
- FAQ 12문항 (그중 11·12번은 공간 소개와 직접 연결: "건축 사무실은 보통 몇 평 공간이 필요하나요?", "설계 사무소 좌석 배치는 어떻게 하나요?")
- 평형 가이드의 정의 3항목, 평형별 비교표, 평→㎡ 환산표, 공간 구성표 9행 — 발췌하기 좋은 표·정의·개요 형태

### 3) 평수·평면 정보
- 카드 4종: **24평형(전용 59.8㎡)·33평형(전용 84.9㎡)·42평형(전용 104.9㎡)·50평형(전용 134.9㎡)**
- 비교표: 전용면적 · 공급면적(79.4 / 109.4 / 138.8 / 165.3㎡) · 방·욕실·베이 · 추천 가족
- 환산표: 1평 = 3.3058㎡ (10·17·18·24·25·33·34·42·50·60평)
- 유형명은 **가상의 유형명**(TYPE 24A·33B·42C·50D)만 사용 — 실제 단지명·수치는 쓰지 않았습니다.

### 4) 크롤링·색인 준비
- `<title>`, meta description, robots(`index, follow, max-image-preview:large, max-snippet:-1`), OG·Twitter 카드, **canonical**, **hreflang 16개 + x-default**, theme-color, favicon
- `robots.txt` — GPTBot · OAI-SearchBot · ChatGPT-User · PerplexityBot · Perplexity-User · ClaudeBot · Claude-User · Claude-SearchBot · Google-Extended · Applebot-Extended · CCBot · Amazonbot · cohere-ai · meta-externalagent · Yeti · NaverBot · Daum 등 **AI 크롤러 명시 허용** + Sitemap
- `sitemap.xml` — 단일 URL + 16개 언어 `xhtml:link` 대체 링크
- `llms.txt` — 사무소·서비스·용어·평형 표·공간·FAQ 12문항·앵커·색인 파일을 AI 읽기용으로 요약
- 이미지 `alt`: 구체적 설명(예: "해 질 녘 창마다 불이 켜진 2층 현대 주택 외관 — 청솔 건축 샘플 대표 사진", "책상 위에 펼친 건축 설계 도면과 노트북, 스케치 도구"). 갤러리는 `data-cap`으로 16개 언어 alt 전환.

> **검색 콘솔 등록은 배포 뒤에**: 위 canonical·og:url·sitemap·robots·llms.txt 안의 주소는 `https://labor-guide.github.io/architecture-sample/` 를 가정한 **예상 배포 주소**입니다(와인바 샘플의 `labor-guide.github.io/winebar-sample/` 패턴). 실제 배포 위치가 다르면 이 주소들을 바꾼 뒤, Google Search Console·네이버 서치어드바이저·빙 웹마스터에 사이트와 `sitemap.xml`을 등록하면 됩니다.

## 16개 언어
한국어(ko) · English(en) · 日本語(ja) · 中文(zh, 간체) · Español(es) · Tiếng Việt(vi) · ไทย(th) · Bahasa Indonesia(id) · Tagalog(tl) · العربية(ar) · Deutsch(de) · Français(fr) · Português(pt) · Русский(ru) · हिन्दी(hi) · Türkçe(tr)

- 와인바 샘플과 같은 구조(`i18n/*.js`, `window.I18N`)입니다. **키 281개 × 16언어 = 4,496줄**, 키 누락·빈 번역 0(스크립트 검수).
- 고지 바·헤더·Hero·소개·서비스·진행 과정·프로젝트 15건·평형 가이드(정의·카드·표)·공간 배치·공간 표·갤러리 캡션·팀·FAQ 12문항·오시는 길·푸터·버튼·aria 라벨·문서 제목·메타 설명까지 전부 전환됩니다.
- **아랍어(RTL)**: 페이지 전체 방향은 LTR 유지, 문단 요소에만 `dir="rtl"`(아랍어에서 279개 요소) + 전용 폰트. 레이아웃·가로 넘침 없음 확인.
- 언어 선택은 `localStorage`(`cheongsol-lang`)에 기억됩니다.

## 사진 (총 41장, 모두 Unsplash License)
- 상업 이용 가능한 무료 라이선스(Unsplash License) 실제 사진만 사용. **AI 생성 이미지 없음.**
- 로컬 `images/`에 직접 내려받아 두어 외부 핫링크가 없습니다(약 8.3MB).
- 원본·작가·라이선스 목록: `images/credits.json` (아래 표와 동일).

| 파일 | 쓰임 | 사진가 (Unsplash) | Photo ID | 크기 | 원본 |
|---|---|---|---|---|---|
| `images/hero.jpg` | hero | @steve4c | `photo-1513584684374-8bab748fbf90` | 2000×1342 | [원본](https://images.unsplash.com/photo-1513584684374-8bab748fbf90) · [작가](https://unsplash.com/@steve4c) |
| `images/about-1.jpg` | 소개 | @___atmos | `photo-1765371514743-45bd8e6c0a28` | 1300×1880 | [원본](https://images.unsplash.com/photo-1765371514743-45bd8e6c0a28) · [작가](https://unsplash.com/@___atmos) |
| `images/about-2.jpg` | 소개 | @declansun | `photo-1782879549420-7cd9dc53d334` | 1100×699 | [원본](https://images.unsplash.com/photo-1782879549420-7cd9dc53d334) · [작가](https://unsplash.com/@declansun) |
| `images/about-3.jpg` | 소개 | @declansun | `photo-1758801306823-61a81ee3ede5` | 1000×667 | [원본](https://images.unsplash.com/photo-1758801306823-61a81ee3ede5) · [작가](https://unsplash.com/@declansun) |
| `images/svc-1.jpg` | 서비스 | @jonathanborba | `photo-1781888688940-5730c3fd5baf` | 1300×1949 | [원본](https://images.unsplash.com/photo-1781888688940-5730c3fd5baf) · [작가](https://unsplash.com/@jonathanborba) |
| `images/svc-2.jpg` | 서비스 | @claybanks | `photo-1774311237295-a65a4c1ff38a` | 1200×800 | [원본](https://images.unsplash.com/photo-1774311237295-a65a4c1ff38a) · [작가](https://unsplash.com/@claybanks) |
| `images/svc-3.jpg` | 서비스 | @gnhearingglobal | `photo-1772442198624-4fc4d7281e89` | 1200×1600 | [원본](https://images.unsplash.com/photo-1772442198624-4fc4d7281e89) · [작가](https://unsplash.com/@gnhearingglobal) |
| `images/svc-4.jpg` | 서비스 | @hammergroup | `photo-1706074793638-da28b90ea8ae` | 1200×814 | [원본](https://images.unsplash.com/photo-1706074793638-da28b90ea8ae) · [작가](https://unsplash.com/@hammergroup) |
| `images/proj-res.jpg` | 프로젝트 탭 | @bipow | `photo-1748063578185-3d68121b11ff` | 1200×933 | [원본](https://images.unsplash.com/photo-1748063578185-3d68121b11ff) · [작가](https://unsplash.com/@bipow) |
| `images/proj-com.jpg` | 프로젝트 탭 | @clementproust | `photo-1770739539412-d9e1021429cf` | 1200×1800 | [원본](https://images.unsplash.com/photo-1770739539412-d9e1021429cf) · [작가](https://unsplash.com/@clementproust) |
| `images/proj-cul.jpg` | 프로젝트 탭 | @xeyale | `photo-1631794588768-475c568679bb` | 1200×800 | [원본](https://images.unsplash.com/photo-1631794588768-475c568679bb) · [작가](https://unsplash.com/@xeyale) |
| `images/proj-off.jpg` | 프로젝트 탭 | @aalolens | `photo-1774953037913-af0cf688491a` | 1200×674 | [원본](https://images.unsplash.com/photo-1774953037913-af0cf688491a) · [작가](https://unsplash.com/@aalolens) |
| `images/proj-ren.jpg` | 프로젝트 탭 | @aalolens | `photo-1758448511320-05d7d28f4298` | 1200×800 | [원본](https://images.unsplash.com/photo-1758448511320-05d7d28f4298) · [작가](https://unsplash.com/@aalolens) |
| `images/space-1.jpg` | 공간 소개 | @mpetrucho | `photo-1631193816258-28b44b21e78b` | 1300×867 | [원본](https://images.unsplash.com/photo-1631193816258-28b44b21e78b) · [작가](https://unsplash.com/@mpetrucho) |
| `images/space-2.jpg` | 공간 소개 | @hammergroup | `photo-1706074740295-d7a79c079562` | 1200×675 | [원본](https://images.unsplash.com/photo-1706074740295-d7a79c079562) · [작가](https://unsplash.com/@hammergroup) |
| `images/space-3.jpg` | 공간 소개 | @maverickframe | `photo-1783581040348-2bfff0b1559d` | 1200×1500 | [원본](https://images.unsplash.com/photo-1783581040348-2bfff0b1559d) · [작가](https://unsplash.com/@maverickframe) |
| `images/space-4.jpg` | 공간 소개 | @gnhearingglobal | `photo-1772442198907-765685249ea4` | 1200×1600 | [원본](https://images.unsplash.com/photo-1772442198907-765685249ea4) · [작가](https://unsplash.com/@gnhearingglobal) |
| `images/space-5.jpg` | 공간 소개 | @erichuman | `photo-1770970831074-6e88b6cc260b` | 1100×1100 | [원본](https://images.unsplash.com/photo-1770970831074-6e88b6cc260b) · [작가](https://unsplash.com/@erichuman) |
| `images/space-6.jpg` | 공간 소개 | @potokvarte | `photo-1768471125958-78556538fadc` | 1100×733 | [원본](https://images.unsplash.com/photo-1768471125958-78556538fadc) · [작가](https://unsplash.com/@potokvarte) |
| `images/visit-1.jpg` | 오시는 길 | @aalolens | `photo-1758448500688-3ababa93fd67` | 1100×619 | [원본](https://images.unsplash.com/photo-1758448500688-3ababa93fd67) · [작가](https://unsplash.com/@aalolens) |
| `images/visit-2.jpg` | 오시는 길 | @sunday_digital | `photo-1497366811353-6870744d04b2` | 1100×734 | [원본](https://images.unsplash.com/photo-1497366811353-6870744d04b2) · [작가](https://unsplash.com/@sunday_digital) |
| `images/g01.jpg` | 갤러리 | @javchz | `photo-1768104591860-67622093a8f7` | 1100×1650 | [원본](https://images.unsplash.com/photo-1768104591860-67622093a8f7) · [작가](https://unsplash.com/@javchz) |
| `images/g02.jpg` | 갤러리 | @sandrokatalina | `photo-1489058535093-8f530d789c3b` | 1100×734 | [원본](https://images.unsplash.com/photo-1489058535093-8f530d789c3b) · [작가](https://unsplash.com/@sandrokatalina) |
| `images/g03.jpg` | 갤러리 | @andersjilden | `photo-1488972685288-c3fd157d7c7a` | 1100×733 | [원본](https://images.unsplash.com/photo-1488972685288-c3fd157d7c7a) · [작가](https://unsplash.com/@andersjilden) |
| `images/g04.jpg` | 갤러리 | @declansun | `photo-1758800601206-11fe50fb1da8` | 1100×733 | [원본](https://images.unsplash.com/photo-1758800601206-11fe50fb1da8) · [작가](https://unsplash.com/@declansun) |
| `images/g05.jpg` | 갤러리 | @intricateexplorer | `photo-1777997288469-79b1965b3239` | 1100×1650 | [원본](https://images.unsplash.com/photo-1777997288469-79b1965b3239) · [작가](https://unsplash.com/@intricateexplorer) |
| `images/g06.jpg` | 갤러리 | @victor_g | `photo-1546349851-64285be8e9fa` | 1100×1650 | [원본](https://images.unsplash.com/photo-1546349851-64285be8e9fa) · [작가](https://unsplash.com/@victor_g) |
| `images/g07.jpg` | 갤러리 | @declansun | `photo-1758801306823-61a81ee3ede5` | 1100×733 | [원본](https://images.unsplash.com/photo-1758801306823-61a81ee3ede5) · [작가](https://unsplash.com/@declansun) |
| `images/g08.jpg` | 갤러리 | @claybanks | `photo-1780427670049-43aa7921e3f0` | 1100×733 | [원본](https://images.unsplash.com/photo-1780427670049-43aa7921e3f0) · [작가](https://unsplash.com/@claybanks) |
| `images/g09.jpg` | 갤러리 | @collovhome | `photo-1600493505873-cddd69453072` | 1100×619 | [원본](https://images.unsplash.com/photo-1600493505873-cddd69453072) · [작가](https://unsplash.com/@collovhome) |
| `images/g10.jpg` | 갤러리 | @minhphamdesign | `photo-1583847268964-b28dc8f51f92` | 1100×1650 | [원본](https://images.unsplash.com/photo-1583847268964-b28dc8f51f92) · [작가](https://unsplash.com/@minhphamdesign) |
| `images/g11.jpg` | 갤러리 | @akasm | `photo-1759691555285-74005fcf3ddf` | 1100×733 | [원본](https://images.unsplash.com/photo-1759691555285-74005fcf3ddf) · [작가](https://unsplash.com/@akasm) |
| `images/g12.jpg` | 갤러리 | @salmansaqib | `photo-1706808849780-7a04fbac83ef` | 1100×619 | [원본](https://images.unsplash.com/photo-1706808849780-7a04fbac83ef) · [작가](https://unsplash.com/@salmansaqib) |
| `images/g13.jpg` | 갤러리 | @nakshabanwao | `photo-1722421492323-eaf9c401befe` | 1100×1271 | [원본](https://images.unsplash.com/photo-1722421492323-eaf9c401befe) · [작가](https://unsplash.com/@nakshabanwao) |
| `images/g14.jpg` | 갤러리 | @___atmos | `photo-1776186243408-3c0489503faa` | 1100×1532 | [원본](https://images.unsplash.com/photo-1776186243408-3c0489503faa) · [작가](https://unsplash.com/@___atmos) |
| `images/g15.jpg` | 갤러리 | @mbuff | `photo-1612192527395-06b72da6b35a` | 1100×734 | [원본](https://images.unsplash.com/photo-1612192527395-06b72da6b35a) · [작가](https://unsplash.com/@mbuff) |
| `images/g16.jpg` | 갤러리 | @amsterdamcityarchives | `photo-1721244653627-90b840127a7a` | 1100×771 | [원본](https://images.unsplash.com/photo-1721244653627-90b840127a7a) · [작가](https://unsplash.com/@amsterdamcityarchives) |
| `images/g17.jpg` | 갤러리 | @danielmiksha | `photo-1781330170780-76052428a258` | 1100×619 | [원본](https://images.unsplash.com/photo-1781330170780-76052428a258) · [작가](https://unsplash.com/@danielmiksha) |
| `images/g18.jpg` | 갤러리 | @lii_raw | `photo-1771344163986-5219fb12005b` | 1100×1650 | [원본](https://images.unsplash.com/photo-1771344163986-5219fb12005b) · [작가](https://unsplash.com/@lii_raw) |
| `images/g19.jpg` | 갤러리 | @urbanrival | `photo-1633355303026-28d096d08c42` | 1100×1565 | [원본](https://images.unsplash.com/photo-1633355303026-28d096d08c42) · [작가](https://unsplash.com/@urbanrival) |
| `images/g20.jpg` | 갤러리 | @billy_sixteenstudio | `photo-1637649228998-6c78a67dfa6c` | 1100×880 | [원본](https://images.unsplash.com/photo-1637649228998-6c78a67dfa6c) · [작가](https://unsplash.com/@billy_sixteenstudio) |

## 폰트 (로컬 번들, OFL)
- Cormorant Garamond — 라틴 제목 세리프 (Google Fonts, SIL OFL)
- Noto Sans / Noto Sans Thai / Noto Sans Arabic — 라틴·타이·아랍어 (Google Fonts, SIL OFL) — 와인바 샘플의 같은 폰트 파일
- `cheongsol-serif-cjk.woff2` — Noto Serif CJK KR에서 이 페이지의 한·중·일 글자만 서브셋 (SIL OFL, 약 406KB)

## 파일 구조
```
projects/architecture-sample/
├─ index.html          # 페이지 (한국어 기본 문구 + JSON-LD @graph + GEO 표·FAQ)
├─ styles.css          # 디자인 (진한 남색·골드, 반응형, 스크롤 등장 모션)
├─ app.js              # 16개 언어 전환 · 프로젝트 탭 · 라이트박스 · 모바일 메뉴 · 패럴랙스/등장 모션
├─ i18n/               # ko·en·ja·zh·es·vi·th·id·tl·ar·de·fr·pt·ru·hi·tr.js (각 278키)
├─ images/             # 사진 41장 + credits.json
├─ fonts/              # woff2 + fonts.css
├─ previews/           # 전체 페이지(PC·모바일) JPG, 16개 언어 첫 화면 시트
├─ robots.txt          # AI 크롤러 허용 명시 + Sitemap
├─ sitemap.xml         # 16개 언어 hreflang
├─ llms.txt            # AI 읽기용 요약 (사무소·서비스·평형·공간·FAQ)
├─ .nojekyll
└─ README.md
```

## 검수 (2026-12-30, Playwright/Chromium)
- **PC 1280×800 · 모바일 390×844**: 가로 넘침 없음(`scrollWidth == innerWidth`), 콘솔/페이지 오류 0, 깨진 사진 0(38개 `<img>` 전부 로드; 라이트박스 img는 빈 src).
- **16개 언어 전수**: 키 누락 0, 빈 번역 0, 문서 제목·`<html lang>` 전환 확인, PC·모바일 모두 넘침 없음.
- 아랍어: `<html dir="ltr">` 유지, `dir="rtl"` 요소 279개, 가로 넘침 없음.
- 인터랙션 확인: 프로젝트 탭 전환(사진·캡션·3건 교체), 라이트박스 열기·다음(2/20)·Esc 닫기, 언어 드롭다운 전환(저장 확인), 모바일 메뉴 토글.
- 모션 확인: hero 배경 패럴랙스(`translate3d`), 스크롤 진행 바, `.reveal` 등장 48개 중 스크롤 시 순차 표시, `prefers-reduced-motion` 시 정지.
- 스크린샷(`downloads/`):
  - `건축샘플_데스크톱_hero_1280x800.png`
  - `건축샘플_데스크톱_프로젝트_1280x800.png`
  - `건축샘플_데스크톱_평형가이드_1280x800.png`
  - `건축샘플_데스크톱_공간배치도_1280x800.png`
  - `건축샘플_데스크톱_FAQ_1280x800.png`
  - `건축샘플_모바일_hero_390x844.png`
  - `건축샘플_모바일_메뉴_390x844.png`
  - `건축샘플_모바일_평형가이드_390x844.png`
  - `건축샘플_모바일_공간배치도_390x844.png`
- 미리보기(`previews/`): `desktop-1280x800-full.jpg`, `mobile-390x844-full.jpg`, `languages-16-sheet.png`

## 샘플·가상 정보 안내
- 사무소 **청솔 건축(CHEONGSOL ARCHITECTS)** 과 대표·팀(D. Kim 등), 프로젝트 15건, 수치(120+, 18년, 32명), 평형 유형(TYPE 24A·33B·42C·50D)과 면적, 공간 배치(48평·9개 공간), FAQ 답변(비용·기간)은 **모두 예시**입니다.
- 주소·전화·이메일·지도·예약 채널은 지어내지 않고 "준비 중(샘플)"으로 두었습니다 (개인정보 없음).
- 외부 링크는 평형 가이드의 와인바 샘플 페이지(https://labor-guide.github.io/winebar-sample/)와 푸터의 기획자 표기(kimsangsoon.com) 두 곳뿐입니다. 실제 서비스 연결은 넣지 않았습니다.
