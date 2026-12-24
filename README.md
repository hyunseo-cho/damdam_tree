# 🎄 담담씨네 트리 · 담담씨 갤러리 (v3)

에버그린 밤 · 벨벳 버건디 · 샴페인 골드 · 크림 종이로 다듬은, 두 페이지짜리 정적 크리스마스 사이트예요.
GitHub Pages에 그대로 올려 카카오톡으로 공유할 수 있습니다. v3 트리는 폭신한 5단 솔가지(눈 서리 테두리), 샴페인 골드 구슬 가랜드, 반짝이는 유리 볼·황금 방울·벨벳 리본·선물 상자, 69개의 트윙클 전구, 별 장식과 떠다니는 스파클로 꾸며져 있어요.

- **담담씨네 트리** (`index.html`) — 첫 화면에는 엽서가 걸린 트리만. `엽서 걸기`를 누르면 크림빛 엽서 한 장에 **올해 최고의 사진 1장 + 한마디**를 적어 `트리에 걸기`로 보내요. 보내면 봉인된 미니어처 엽서가 살랑 날아가 트리에 걸리고, 담담씨에게만 비밀리에 전달됩니다.
- **담담씨 갤러리** (`gallery.html`) — 담담씨가 직접 고른 2026년의 순간들(현재 라플란드·아비스코 겨울 사진과 헬싱키의 순간들 16장). 비율 그대로의 메이슨리 그리드와 전체 화면 라이트박스(← → / Esc / 스와이프).
- 상단 바의 `트리` · `갤러리` 탭으로 두 페이지를 오가요.

## 폴더 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 담담씨네 트리 (HTML + CSS + JS 한 파일, 외부 이미지 없음) |
| `gallery.html` | 담담씨 갤러리 (사진 목록을 `gallery/photos.json`에서 읽어요) |
| `gallery/photos.json` | 갤러리 사진 목록 (`id, src, title, date, caption`) |
| `gallery/images/` | 갤러리 사진 16장 (`01.jpg` ~ `16.jpg`, 긴 변 1600px 이하 · JPEG 품질 84) |
| `og-image.png` | 카카오톡·SNS 링크 미리보기 이미지 (1200×630) |
| `favicon.svg` | 탭 아이콘 |
| `README.md` | 이 문서 (설정 가이드) |

---

## 1단계 · GitHub Pages에 올리기

1. GitHub에서 새 저장소 **`damdam_tree`** 를 만듭니다 (Public).
2. `index.html`, `gallery.html`, `gallery/` 폴더, `og-image.png`, `favicon.svg`, `README.md` 를 저장소 루트에 그대로 업로드합니다. (폴더 구조를 유지해야 `gallery/images/01.jpg` 경로가 살아요.)
3. 저장소 **Settings → Pages → Build and deployment**
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` → **Save**
4. 1~2분 뒤 `https://<내아이디>.github.io/damdam_tree/` 에서 열립니다.
   (기본 설정은 `https://hyunseo-cho.github.io/damdam_tree/` 기준입니다.)

> **주소가 다르다면** `index.html`과 `gallery.html`의 `og:url`, `og:image`, `twitter:image`, `canonical` 링크 주소를 실제 주소로 바꿔 주세요. 그래야 카카오톡 미리보기에 새 `og-image.png`가 뜹니다.

---

## 2단계 · 담담씨 갤러리에 사진 추가하기

**딱 두 줄이에요.**

1. 사진 파일을 `gallery/images/` 에 넣습니다 (긴 변 1600px 이하 JPEG 권장 — 예: `09.jpg`).
2. `gallery/photos.json` 배열 맨 끝에 항목을 하나 추가합니다.

```json
{
  "id": "09",
  "src": "gallery/images/09.jpg",
  "title": "제목 한 줄",
  "date": "2026.12",
  "caption": "사진 아래에 남길 짧은 한 줄"
}
```

- 배열 **순서 그대로** 갤러리에 나타나요. 모바일은 1열, 태블릿(640px~)은 2열, 데스크톱(1040px~)은 3열 메이슨리로 자동 배치됩니다.
- 사진의 원래 비율을 그대로 보여 주고(잘라내지 않음) 라이트박스에서도 전체가 크게 보여요. 세로·가로 사진을 섞어도 돼요.
- `gallery.html` 안의 `FALLBACK_PHOTOS` 배열도 같은 내용으로 맞춰 주세요. (`file://`로 미리보기하거나 `photos.json`을 못 읽을 때 쓰는 예비 목록이에요 — `photos.json` 내용을 그대로 붙여넣고 `var FALLBACK_PHOTOS = [...]` 형태만 유지하면 됩니다.)
- 사진을 고치고 나면 브라우저 캐시 때문에 예전 사진이 보일 수 있어요. 새 파일 이름(`09.jpg` → `10.jpg`)을 쓰거나 주소 뒤에 `?v=2`를 붙여 확인하세요.

현재 올라간 16장 (`gallery/images/01.jpg` ~ `16.jpg`):

| # | 제목 | 원본 → 저장 크기 |
| --- | --- | --- |
| 01 | 북극권의 밤 | 1182×666 → 1182×666 |
| 02 | 호수 위 오로라 | 1536×2048 → 1200×1600 |
| 03 | 눈 덮인 사우나 길 | 1152×2048 → 900×1600 |
| 04 | 겨울 호수의 여명 | 552×310 → 552×310 (원본 그대로) |
| 05 | 설원 한가운데 숲 | 552×310 → 552×310 (원본 그대로) |
| 06 | 별이 뜬 전나무 | 1152×2048 → 900×1600 |
| 07 | 빛나는 순록 떼 | 2048×1152 → 1600×900 |
| 08 | 달이 뜬 겨울 길 | 1152×2048 → 900×1600 |
| 09 | 헬싱키의 대관람차 | 666×1182 → 666×1182 |
| 10 | 항구의 블루아워 | 1182×666 → 1182×666 |
| 11 | 올드 마켓홀의 밤 | 1182×666 → 1182×666 |
| 12 | 분홍빛 대성당 | 665×1182 → 665×1182 |
| 13 | 고요한 부두의 저녁 | 1024×768 → 1024×768 |
| 14 | 오래된 벽돌 캠퍼스 | 2048×1152 → 1600×900 |
| 15 | 타오르는 수평선 | 2048×1152 → 1600×900 |
| 16 | 야트카사리의 밤 | 2048×1152 → 1600×900 |

---

## 3단계 · 비밀 엽서함(백엔드) 연결하기

처음 열면 `CONFIG.mode`가 `"demo"`(테스트 모드)예요. 이 상태에서는 저장되지 않고, 엽서를 걸면 날아가는 애니메이션 뒤에 *"테스트 중이라 아직 실제 저장은 안 됐어요 — 연결 후 바로 비밀 전달돼요"* 라는 작은 안내가 함께 나옵니다.

`index.html` 맨 아래 `<script>` 맨 위의 `CONFIG`만 바꾸면 돼요.

```js
const CONFIG = {
  mode: "demo",       // "demo" | "gas" | "formspree"
  endpoint: "",       // Apps Script 웹 앱 URL 또는 Formspree 주소
  ownerName: "담담"
};
```

| 방법 | 난이도 | 도착하는 곳 | 사진 전송 | 비고 |
| --- | --- | --- | --- | --- |
| **demo** | 없음 | (저장 안 됨) | — | 기본값. 화면·애니메이션만 확인 |
| **A. Formspree** | 아주 쉬움 | 내 이메일 | ❌ (`hasPhoto` 힌트만) | 한마디만 전달 · 무료 월 50통 |
| **B. Google Apps Script + 비공개 시트/드라이브** | 쉬움 | 비공개 Google Sheet (+ 사진은 비공개 Drive 폴더) | ✅ **가능** | 무료·사실상 무제한, **사진까지 받으려면 이 방법** |

### 방법 A · Formspree (한마디만 이메일로 받기)

1. <https://formspree.io> 가입 → **New form** → 받을 이메일 확인.
2. 생성된 endpoint(`https://formspree.io/f/xxxxxxxx`)를 복사해 `CONFIG`에 넣습니다.

```js
const CONFIG = {
  mode: "formspree",
  endpoint: "https://formspree.io/f/xxxxxxxx",
  ownerName: "담담"
};
```

- `nickname`, `message`, `hasPhoto`, `page`, `sentAt` 필드로 메일이 옵니다.
- **Formspree 무료 플랜은 사진(Base64) 전송을 지원하지 않아요.** 이 모드에서는 사진을 고르지 않아도 `트리에 걸기`가 가능하고, 사진을 골랐다면 `hasPhoto: true` 힌트만 함께 전달됩니다. (제출 버튼 아래에 "이 설정에서는 사진 없이 한마디만 전달돼요" 안내가 나와요.)

### 방법 B · Google Apps Script + 비공개 Google Sheet (추천 · 사진 저장 가능)

엽서(한마디)와 사진이 **내 계정의 비공개 Google Sheet와 비공개 Drive 폴더**에만 저장됩니다.

**① 시트 만들기** — <https://sheets.google.com> 에서 새 스프레드시트를 만듭니다(예: `담담씨네 트리 엽서함`). **공유는 절대 하지 말고 본인만 보기 상태로 두세요.**

**② Apps Script 열기** — 시트 메뉴 **확장 프로그램 → Apps Script** 를 엽니다.

**③ 아래 `Code.gs` 전체를 붙여넣고 저장** (`Ctrl/Cmd + S`):

```javascript
/**
 * 담담씨네 트리 v2 · 비밀 엽서함
 * Google Sheet에 엽서(한마디)를 기록하고, 사진(data URL)은 내 Drive의 비공개 폴더에 저장합니다.
 */
const SHEET_NAME = '엽서';
const FOLDER_NAME = '담담씨네 트리 엽서 사진';

function doPost(e) {
  try {
    const data = JSON.parse((e && e.postData && e.postData.contents) || '{}');
    const ss = SpreadsheetApp.getActiveSpreadsheet();

    let sheet = ss.getSheetByName(SHEET_NAME);
    if (!sheet) {
      sheet = ss.insertSheet(SHEET_NAME);
      sheet.appendRow(['받은 시간', '보내는 사람', '한마디', '사진 있음', '사진 링크']);
      sheet.setFrozenRows(1);
    }

    let photoUrl = '';
    if (data.photoDataUrl) {
      const m = /^data:(image\/[a-zA-Z0-9.+-]+);base64,(.+)$/.exec(String(data.photoDataUrl));
      if (m) {
        let folder;
        const it = DriveApp.getFoldersByName(FOLDER_NAME);
        if (it.hasNext()) {
          folder = it.next();
        } else {
          folder = DriveApp.createFolder(FOLDER_NAME); // 기본 비공개 폴더
        }
        const bytes = Utilities.base64Decode(m[2]);
        const ext = m[1].indexOf('png') > -1 ? 'png' : 'jpg';
        const blob = Utilities.newBlob(bytes, m[1], 'postcard-' + new Date().getTime() + '.' + ext);
        const file = folder.createFile(blob);
        photoUrl = file.getUrl();
      }
    }

    sheet.appendRow([
      new Date(),
      String(data.nickname || '').slice(0, 30),
      String(data.message || '').slice(0, 300),
      data.hasPhoto ? 'Y' : 'N',
      photoUrl
    ]);

    return ContentService
      .createTextOutput(JSON.stringify({ ok: true }))
      .setMimeType(ContentService.MimeType.JSON);
  } catch (err) {
    return ContentService
      .createTextOutput(JSON.stringify({ ok: false, error: String(err) }))
      .setMimeType(ContentService.MimeType.JSON);
  }
}
```

**④ 웹 앱 배포** — 오른쪽 위 **배포 → 새 배포** → 톱니바퀴에서 **웹 앱** 선택
- 설명: `담담씨네 트리 엽서함`
- 실행 계정: **나**
- 액세스 권한: **모든 사용자** (링크를 아는 누구나 엽서를 보낼 수 있도록)
- **배포** → 권한 승인(처음 한 번 "고급 → 안전하지 않은 페이지로 이동 → 허용"이 나올 수 있음) → **웹 앱 URL**(`https://script.google.com/macros/s/.../exec`) 복사

**⑤ `CONFIG` 수정**

```js
const CONFIG = {
  mode: "gas",
  endpoint: "https://script.google.com/macros/s/xxxxxxxx/exec",
  ownerName: "담담"
};
```

- 엽서는 `nickname`, `message`, `photoDataUrl`(최대 900px · JPEG 0.78로 브라우저에서 압축한 Base64), `photoMime`, `hasPhoto`, `page`, `sentAt` 으로 전송돼요. 스크립트가 사진을 비공개 Drive 폴더에 저장한 뒤 시트에 링크를 기록합니다.
- **중요:** 앱을 수정하고 **새 배포**를 만들면 URL이 바뀝니다. URL이 바뀌면 `CONFIG.endpoint`도 새 주소로 바꿔 주세요. (기존 배포를 "편집"해서 새 버전으로 배포하면 URL이 유지됩니다.)
- "모든 사용자" 권한은 링크를 아는 사람이 **엽서를 추가**할 수 있다는 뜻이에요. 시트·Drive 폴더는 본인만 볼 수 있고 읽어 갈 수는 없습니다. 숨은 honeypot 필드로 스팸 봇을 한 번 걸러요.

---

## 4단계 · 동작 확인

1. `CONFIG` 저장 후 GitHub에 다시 올리면, 제출 영역의 "테스트 모드" 안내 문구가 사라집니다.
2. 첫 화면: 트리에 봉인된 엽서 6장이 걸려 있고, 아래 `엽서 걸기` 버튼 하나만 보이면 정상이에요.
3. `엽서 걸기` → 크림빛 엽서 카드가 아래에서 펼쳐지며 올라와요.
   - 사진은 탭해서 고르거나(모바일) 끌어다 놓으면(데스크톱) 브라우저 안에서만 최대 900px · JPEG 0.78로 압축돼 미리보기 프레임에 들어가요.
   - 한마디는 최대 300자, 글자 수가 실시간으로 세어집니다.
4. `트리에 걸기` → 부드럽게 트리로 돌아가, 봉인된 미니 엽서가 화면 아래에서 트리의 빈 자리로 살랑 날아가 걸리고 반짝임이 터져요. 새 엽서는 이 탭을 닫기 전까지 트리에 남아 있어요(비공개 내용은 전혀 보이지 않아요).
5. 트리 아래에 **"담담씨네 트리에 엽서가 걸렸어요"** 와 **"갤러리 보러 가기 →"** 링크가 나타납니다.
6. 갤러리 페이지: `갤러리` 탭 → 사진 16장이 비율 그대로 보이고, 누르면 라이트박스가 열려요(← → 이동, Esc 닫기, 모바일 스와이프).
7. GAS 모드에서 시트의 `사진 링크` 열에 Drive 파일 링크가, Drive 폴더 `담담씨네 트리 엽서 사진` 에 사진이 들어오면 성공이에요.

---

## 개인정보·보안 메모

- **트리 엽서의 사진·한마디**는 `index.html`, 저장소, `localStorage`, DOM 어디에도 공개 저장되지 않습니다. `gas` 모드에서 제출할 때만 설정한 비공개 endpoint로 전송돼요.
- 이 사이트가 브라우저에 남기는 건 `sessionStorage`의 **걸린 엽서 개수(숫자 하나)** 뿐이에요. 사진·한마디·이름은 저장하지 않아요.
- 모든 사용자 입력은 `textContent`로만 화면에 그려요(`innerHTML` 미사용). 갤러리 목록의 `photos.json` 항목도 길이를 자르고 `javascript:` 같은 주소는 거릅니다.
- **갤러리 사진은 공개 페이지에 올라가는 사진**이에요. 비공개로 두고 싶은 사진은 `gallery/images/`와 `photos.json`에 넣지 마세요.
- Google Sheet·Drive 폴더·Formspree 대시보드는 **비공개**로 두세요. 링크나 스크린샷을 공개 게시하지 마세요.
- `prefers-reduced-motion`을 존중합니다: 날아가는 애니메이션·흔들림·눈 내림이 멈추고 바로 결과가 보여요.
- 트리·장식·UI 아이콘은 모두 인라인 SVG예요. 글꼴만 Google Fonts(Hahmlet, Bodoni Moda)와 jsDelivr(Pretendard)에서 불러옵니다. 갤러리 사진은 저장소 안의 파일이에요.

## 카카오톡 공유 팁

- 공유할 때는 `https://hyunseo-cho.github.io/damdam_tree/` 주소를 그대로 붙여넣으면 됩니다. 갤러리는 `.../damdam_tree/gallery.html`.
- 배포 후 미리보기 이미지가 예전 것으로 보이면 카카오 DEVELOPERS(<https://developers.kakao.com/tool/clear/og>)에서 OG 캐시를 초기화하거나 주소 뒤에 `?v=2`를 붙여 다시 공유해 보세요.
- `og:image`는 실제 배포 주소와 같아야 합니다(`https://<내아이디>.github.io/damdam_tree/og-image.png`).

## 문제 해결

| 증상 | 해결 |
| --- | --- |
| 제출 영역에 "테스트 모드로 동작 중이에요"가 계속 보임 | `CONFIG.mode`와 `endpoint`가 올바른지, 저장 후 다시 배포했는지 확인 |
| `전송하지 못했어요` | Formspree endpoint 오타, GAS 배포 권한("모든 사용자"), URL 끝 `/exec` 확인 |
| GAS인데 시트에 안 쌓임 | 배포를 "새 배포"로 만들면 URL이 바뀝니다. 새 URL을 `CONFIG.endpoint`에 넣거나 기존 배포를 편집해 새 버전 배포 |
| GAS 응답이 HTML로 옴 | 액세스 권한이 "모든 사용자"가 아니거나 승인이 안 된 상태 |
| Formspree로 사진이 안 옴 | 정상 동작입니다. 사진은 GAS 모드에서만 전송돼요. Formspree에는 `hasPhoto` 힌트만 갑니다 |
| 갤러리에 새 사진이 안 보임 | `gallery/photos.json` 저장 여부·경로(`gallery/images/09.jpg`) 확인, 배열 순서 확인, 브라우저 캐시 새로고침 |
| `file://`로 열면 갤러리 사진 목록이 안 바뀜 | `file://` 미리보기는 `gallery.html` 안의 `FALLBACK_PHOTOS`를 사용해요. `photos.json`과 같은 내용으로 맞춰 주세요 |
| 고른 사진이 미리보기에 안 뜸 | HEIC 등 브라우저가 못 여는 형식이면 JPG·PNG로 바꾸거나 화면 캡처로 올려 주세요 |
