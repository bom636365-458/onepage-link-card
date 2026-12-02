# 📇 1장 링크 명함 (커스텀 링크트리)

프로필·링크·연락처·QR을 **한 장의 모바일 명함**에 담는 웹앱입니다.
`index.html` 단일 파일(외부 API·CDN·빌드 도구 없음)로 동작하고, 입력한 내용은 브라우저 `localStorage`에 저장됩니다.

라이브: https://bom636365-458.github.io/onepage-link-card/

## 실행

```bash
cd apps/onepage-link-card
python3 -m http.server 8788
# http://127.0.0.1:8788/index.html
```

`index.html`을 파일로 직접 열어도 대부분 동작하지만, QR·공유 링크는 **배포된 주소(https)** 에서 정확합니다.

## 기능

**1. 프로필 & 소개**
- 프로필 사진: 일러스트 아바타 6종(곰·고양이·별·꽃·스마일·구름) 또는 내 사진 업로드(512px JPEG로 자동 축소)
- 이름(20자)·한 줄 소개(60자)·키워드 태그(최대 5개)
- 팝 컬러 테마 5종 원클릭 전환: 모던 다크 · 라임 팝 · 피치 파스텔 · 오션 블루 · 네온 선셋

**2. 링크 블록**
- 9종 종류(인스타그램·블로그·유튜브·오픈채팅·스레드·포트폴리오·스마트스토어·깃허브·기타)로 링크 추가
- 위/아래 버튼으로 순서 변경, 탭해서 수정, 삭제(되돌리기 토스트)
- 링크별 클릭 수 카운트(방문자 미리보기에서 클릭 시 증가, 320px 이하에서는 링크 수정 시트에 표시)

**3. 원터치 연락 액션 바**
- 전화(`tel:`) · 문자(`sms:`) · 메일(`mailto:`) · 명함 저장(`.vcf` 다운로드)
- 연락처를 비워 두면 해당 버튼은 꺼진 상태로 표시되고, 누르면 입력 시트로 안내

**4. 공유 & QR**
- 내 명함 데이터를 압축해 링크(`#c=...`)에 담아 **실시간 QR** 생성 (명함을 고치면 QR도 즉시 갱신)
- QR 이미지 PNG 저장, 링크 복사, (지원 기기) 네이티브 공유
- 명함 전체를 **1080×1920 PNG 카드**로 저장 — 카드 안에 스캔 가능한 QR 포함
- 공유 링크로 들어온 사람은 **방문자 모드**로 열람(내 저장 내용은 덮어쓰지 않음)

**5. 편집 / 미리보기**
- 상단 토글로 편집 모드 ↔ 방문자 미리보기 전환 (미리보기에서는 편집 UI 숨김)

## 데이터

- 저장 키: `bom.onepageCard.v1`
- 값: `{ v, theme, avatar:{type,preset,src}, name, tagline, tags[], phone, email, links:[{id,kind,label,desc,url,clicks}] }`
- 공유 링크: `#c=`(deflate+base64url) 또는 `#r=`(base64url) 페이로드. **프로필 사진(업로드 이미지)은 공유 링크에 포함되지 않습니다.**

## 배포

```bash
bash push.sh   # bom636365-458/onepage-link-card 의 main 브랜치로 index.html 푸시
```

GitHub → Settings → Pages → Branch `main` / `/ (root)` → Save 후 `https://bom636365-458.github.io/onepage-link-card/`.

## 검증

```bash
cd /workspace
LD_LIBRARY_PATH=/workspace/.tmp/root/usr/lib/x86_64-linux-gnu python3 apps/onepage-link-card/tests/test_app.py
```

`tests/test_app.py` — 390×844·320×568·1440×900에서 76개 항목 통과:
프로필 편집(이름·소개·태그·연락처·사진 업로드), 테마 5종 전환·유지, 링크 추가/수정/순서/삭제·되돌리기,
클릭 카운트, vCard 다운로드, QR 생성·실제 스캔(cv2) 일치, 공유 URL 역복원, QR/카드 PNG 다운로드,
카드 속 QR 스캔, 방문자 모드, 320px 오버플로 0, 콘솔 에러 0.

`tests/capture.py` — `downloads/onepage-link-card-{mobile,desktop,preview,share,post}.png` 생성.
