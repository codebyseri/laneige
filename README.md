# LANEIGE 리디자인

라네즈 공식 몰의 메인 페이지와 워터뱅크 라인 목록 페이지를 재해석한 **반응형 웹 리디자인** 포트폴리오입니다.

> 본 프로젝트는 학습·포트폴리오 목적의 비공식 리디자인이며, 아모레퍼시픽 및 라네즈와 무관합니다.
> 사용된 브랜드 로고와 제품 이미지의 저작권은 각 권리자에게 있습니다.

**배포 링크**: https://codebyseri.github.io/laneige/

<p>
  <img src="docs/preview-desktop.jpg" alt="데스크톱 메인 화면" width="72%">
  &nbsp;
  <img src="docs/preview-mobile.jpg" alt="모바일 메인 화면" width="22%">
</p>

## 페이지 구성

| 페이지 | 경로 | 주요 내용 |
| --- | --- | --- |
| 메인 | `index.html` | 메가메뉴 헤더, 메인 비주얼 슬라이더, NEW & BEST 제품 탭, 립케어 에디토리얼, 피부 고민별 추천, 피처드 라인, 비스포크, 브랜드 스토리 |
| 워터뱅크 라인 | `page/water-bank.html` | 라인 소개, 카테고리 필터, 정렬(신상품 순·베스트 순·상품명 순), 더보기, 모바일 필터 패널 |

## 기술 스택

- HTML5, CSS3, Vanilla JavaScript (ES6+)
- 외부 라이브러리 없이 직접 구현 (아이콘: Font Awesome, 폰트: Pretendard)
- 배포: GitHub Pages

## 주요 구현

### 헤더 · 내비게이션
- 데스크톱 **메가메뉴**와 단순 드롭다운: hover, 클릭, 키보드(↓ / Enter / Space / Esc) 모두 지원
- 태블릿 · 모바일 **사이드 메뉴**: 아코디언 그룹, 배경 클릭 · Esc로 닫기, 닫을 때 포커스 복원
- **검색 오버레이**: `role="dialog"`, 포커스 트랩, 열기 전 포커스 위치로 복귀

### 메인 비주얼 슬라이더
- 자동 재생, 진행 바, 일시정지 / 재생 버튼, 현재 / 전체 카운터
- 좌우 방향키 이동, 모바일 **터치 스와이프**
- 슬라이드별 `data-theme`로 밝은 / 어두운 배경에 맞춰 컨트롤 색상 전환
- 비활성 슬라이드는 `aria-hidden`과 `tabindex="-1"`로 포커스 대상에서 제외
- 다른 탭으로 이동하면(`visibilitychange`) 자동 재생 일시정지

### 제품 목록 (워터뱅크)
- 카테고리 필터 · 정렬 · 더보기를 하나의 상태(`activeCategory`, `visibleLimit`)로 관리해 조합해도 결과가 일관됨
- 결과 개수 표시, 결과가 없을 때의 빈 상태 화면과 초기화 버튼
- 모바일에서는 필터를 슬라이드 패널로 전환

### 반응형 · 접근성
- 데스크톱 / 태블릿 / 모바일 브레이크포인트별 레이아웃
- `prefers-reduced-motion` 사용자에게는 스크롤 등장 효과와 부드러운 스크롤 비활성화
- `IntersectionObserver` 기반 스크롤 등장 효과 (미지원 브라우저는 즉시 표시)
- 아이콘 버튼 `aria-label`, 장식 아이콘 `aria-hidden`, `:focus-visible` 포커스 스타일

## 폴더 구조

```
├── index.html
├── page/
│   └── water-bank.html
├── script/
│   ├── index.js         # 공통(헤더, 검색, 슬라이더 등) + 메인 페이지
│   └── water-bank.js    # 필터 · 정렬 · 더보기
├── style/
│   ├── index.css
│   └── water-bank.css
├── images/
└── docs/              # README 스크린샷
```
