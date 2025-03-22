# 1. Manifest V3

---

: Chrome 확장 프로그램 설정 파일(`manifest.json`)의 최신 버전  
: 보안, 성능, 확장성 강화를 위해 Manifest V2에서 변경됨  
: Chrome Web Store 등록 시 필수

---

## 2. 주요 특징

- background script → service worker 구조로 변경
- webRequest API 제한 → declarativeNetRequest 사용
- Content Security Policy(CSP) 강화
- 브라우저 자원 효율 개선 (필요할 때만 동작)

---

## 3. V2와 V3 비교

| 항목 | Manifest V2 | Manifest V3 |
|------|-------------|-------------|
| background 방식 | 항상 실행 | 이벤트 기반 (service worker) |
| 자원 사용 | 지속 점유 | 필요 시 동작 |
| request 가로채기 | 가능 (webRequest) | 제한 (declarativeNetRequest) |
| 보안 정책 | 느슨함 | CSP 강화 |

---

## 4. 기본 구조 예시

```json
{
  "manifest_version": 3,
  "name": "My Extension",
  "version": "1.0",
  "background": {
    "service_worker": "background.js"
  },
  "action": {
    "default_popup": "popup.html"
  },
  "permissions": ["storage"],
  "icons": {
    "16": "icons/icon16.png",
    "48": "icons/icon48.png",
    "128": "icons/icon128.png"
  }
}
