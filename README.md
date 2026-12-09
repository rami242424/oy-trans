# OY-trans

> 올리브영 인천공항점 크루를 위한 14개 언어 고객 응대 도구

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?logo=pwa&logoColor=white)

👉 **배포 주소** — https://oy-trans.netlify.app

---

## 왜 만들었나

인천공항점에는 외국인 고객이 많습니다. 크루들은 결제, 택스리펀, 액체류 반입 같은 안내를 할 때마다 번역 앱에 문장을 새로 입력했습니다.
자주 하는 안내를 미리 정해 두고 고객 언어로 바로 보여주면 이 반복을 없앨 수 있다고 봤습니다.

매장에서 일하며 직접 기획하고 개발해 배포했고, 크루 약 90명에게 공유했습니다.

## 화면

|                       언어 선택                       |                       문구 목록                       |                       고객 화면                       |
| :---------------------------------------------------: | :---------------------------------------------------: | :---------------------------------------------------: |
| <img src="src/data/screenshots/1.jpeg" width="220" /> | <img src="src/data/screenshots/2.jpeg" width="220" /> | <img src="src/data/screenshots/3.jpeg" width="220" /> |
|                     **문구 체인**                     |                  **자유 입력 번역**                   |                     **매장 지도**                     |
| <img src="src/data/screenshots/4.jpeg" width="220" /> | <img src="src/data/screenshots/5.jpeg" width="220" /> | <img src="src/data/screenshots/6.jpeg" width="220" /> |

## 주요 기능

- **14개 언어 · 99개 안내** — 결제, 택스리펀, 교환·수하물, 재고, 추천, 기타 6개 카테고리
- **고객 화면** — 고른 문구를 고객 언어로 크게, 한국어를 아래에 작게 보여줌
- **문구 체인** — 피부 타입처럼 고객의 대답에 따라 이어지는 안내가 달라지는 11가지 상황에서는, 고객이 답 버튼을 직접 누르면 그에 맞는 다음 안내로 넘어감
- **자유 입력 번역** — 목록에 없는 말은 직접 입력해 번역(MyMemory API) 후 고객 화면에 띄움. 기계 번역은 정확하지 않을 수 있어, 중요한 안내는 정해진 문구를 쓰라는 안내를 화면에 둠
- **매장 지도** — 찾는 구역과 현재 위치를 지도에 표시해 고객에게 보여줌
- **즐겨찾기 · 최근 검색어** — 바쁜 시간에 문구를 빨리 찾도록 배포 후 추가
- **PWA** — 휴대폰 홈 화면에 설치해 앱처럼 사용

## 구현 포인트

### 1. 문구는 데이터, 화면은 그대로

99개 안내를 `src/data/phrases.json` 한 파일에 14개 언어로 정리했습니다. 화면은 이 데이터를 목록 하나로 그립니다.
그래서 새 문구가 필요하면 JSON만 고치면 되고, push하면 자동 배포로 바로 반영됩니다.

```ts
interface Phrase {
  id: string;
  kr: string;
  translations: { en: string; "zh-Hans": string; ja: string /* … 14개 언어 */ };
  next?: { to: string; label: { [key: string]: string } }[]; // 문구 체인
}
```

`next`가 있는 문구는 고객이 고를 답 버튼을 함께 보여주고, 누르면 `to`에 적힌 문구로 넘어갑니다.

### 2. 200 OK 안에 숨은 실패

번역 API(MyMemory)는 하루 한도를 넘으면 실패 코드가 아니라 **HTTP 200**의 번역문 자리에 경고 문장을 담아 보냅니다.
상태 코드만 보면 그 경고문이 번역 결과처럼 고객 화면에 뜹니다. 그래서 응답 내용까지 검사합니다.

```ts
if (translated.toUpperCase().includes("MYMEMORY WARNING")) {
  throw new Error("quota");
}
```

### 3. 중복 요청 방지와 타임아웃

번역이 진행되는 동안에는 같은 요청이 다시 나가지 않게 막고, 10초 안에 응답이 없으면 `AbortController`로 요청을 끊습니다.
끊긴 경우와 실패한 경우는 서로 다른 안내 문구를 보여줍니다.

```ts
if (trimmed === "" || loading) return;

const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), TIMEOUT_MS); // 10000ms
```

### 4. 즐겨찾기는 id와 한국어 문구를 함께 저장

즐겨찾기는 `localStorage`에 저장합니다. 문구를 정리하다 id가 다시 매겨지면, id만 저장한 즐겨찾기는 엉뚱한 문구를 가리킬 수 있습니다.
그래서 `{ id, kr }`를 함께 저장하고, 불러올 때 둘 다 일치하는 것만 남깁니다. 예전 형식(id 문자열 배열)으로 저장된 데이터도 읽을 수 있게 했습니다.

### 5. 고객에게 묻는 버튼은 고객 언어로

처음에는 체인 질문의 답 버튼이 한국어로만 되어 있었습니다. 고객이 누를 버튼인데 고객이 읽을 수 없었습니다.
고객 언어를 크게, 한국어를 작게 함께 쓰는 방식으로 바꿨습니다.

### 6. 언어마다 다른 줄바꿈

한국어 기준으로 넣은 `word-break: keep-all`이 중국어·일본어에서는 줄바꿈을 막아 글자가 화면 밖으로 넘쳤습니다.
띄어쓰기가 없는 언어에서는 문장 전체가 한 단어로 취급되기 때문입니다. 언어 조건이 다르면 같은 CSS도 다르게 동작한다는 것을 이때 확인했습니다.

## 기술 스택

| 구분       | 사용                               |
| ---------- | ---------------------------------- |
| 프레임워크 | React 19, TypeScript               |
| 스타일     | Tailwind CSS 4                     |
| 빌드       | Vite 8                             |
| 외부 API   | MyMemory Translation API           |
| 배포       | Netlify (GitHub push 시 자동 배포) |

## 프로젝트 구조

```
src/
├── App.tsx                # 화면 전환, 즐겨찾기·최근 검색어 저장
├── data/
│   ├── phrases.json       # 6개 카테고리 · 99개 안내 · 14개 언어
│   ├── langs.ts           # 지원 언어 목록
│   └── zones.ts           # 매장 지도 구역
└── pages/
    ├── LanguageSelect.tsx # 고객 언어 선택
    ├── PhraseHome.tsx     # 문구 목록 · 검색 · 즐겨찾기
    ├── CustomerDisplay.tsx# 고객에게 보여주는 화면 · 체인 버튼
    ├── FreeInput.tsx      # 자유 입력 번역
    ├── StoreMap.tsx       # 매장 지도 (크루용)
    └── CustomerMap.tsx    # 매장 지도 (고객용)
```

## 실행

```bash
npm install
npm run dev
npm run build
```
