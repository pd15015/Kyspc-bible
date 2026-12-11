# KYSPC 성경·주석 자료실 (정적 사본)

`index.html` 한 파일로 동작하는 성경·주석·원어 연구 페이지입니다.
GitHub Pages 같은 정적 호스팅에 그대로 올리면 됩니다(서버 코드 불필요).

## 무엇이 들어 있나

| 탭 | 내용 |
|---|---|
| **본문** | 한국어 성경(개역한글) · BSB · KJV, 한글/대조/영어 보기 전환, 66권·장 선택 |
| **주석** | 매튜 헨리, 틴데일 스터디, 존 길, 카일·델리취, 잼슨·파셋·브라운, 아담 클라크, TSK(관주 성경) + 블록마다 **🇰🇷 한국어 번역** 버튼 |
| **연구** | **관주**(OpenBible Cross References) · **원어**(BSB Interlinear 단어 → STEPBible 스트롱 사전, 한국어 번역 버튼) · **노트**(책·장별 묵상·설교 노트 저장/복사/내보내기) |

## 자료가 오는 곳

- 성경 본문·주석·관주·원어: `https://bible.helloao.org` (Free Use Bible API)
- 영어 → 한국어 번역: Google Apps Script `KYSPC 성경자료 번역` (`LanguageApp.translate`, 6시간 캐시)

helloao API는 CORS 헤더를 주지 않아 브라우저에서 직접 부를 수 없습니다.
그래서 이 사본은 **Apps Script 웹앱의 자료 API**(`?api=data&ep=...`)를 통해 받아옵니다.
같은 이유로 피클 미니앱 버전은 `app.py` 백엔드가 중계합니다.

## 배포 방법 (GitHub Pages)

이 저장소(`pd15015/Kyspc-bible`)의 `main` 브랜치 루트를 그대로 올리면 됩니다.

```bash
cp index.html README.md /경로/Kyspc-bible/
cd /경로/Kyspc-bible
git add index.html README.md && git commit -m "KYSPC 성경·주석 자료실" && git push
```

주소: `https://pd15015.github.io/Kyspc-bible/`

Settings → Pages에서 Source를 `Deploy from a branch` → `main` / `/ (root)`로 한 번 저장해야 켜집니다.

## 서버 쪽 (Apps Script)

`Code.gs`가 배포된 웹앱입니다.

- 프로젝트: `KYSPC 성경자료 번역` (pd@kychurch.com)
- 실행: 나 / 액세스: Anyone
- URL: `https://script.google.com/macros/s/AKfycbzau14Mprl8QQ9E5H9mm-4DhEupKIXv-ugHZD5LY8Js95-NKwTJhpRGiEJqkfcF9jFh7w/exec`
- `index.html` 상단의 `const AS_URL` 값을 서버를 새로 배포했을 때 바꿔 주세요.

### API 요약

```
GET  ?api=ping
GET  ?api=data&ep=load
GET  ?api=data&ep=chapter&tr=kor_old&bk=JHN&ch=3
GET  ?api=data&ep=comm&id=matthew-henry&bk=JHN&ch=3&off=0&lim=18
GET  ?api=data&ep=xref&bk=JHN&ch=3
GET  ?api=data&ep=il&bk=JHN&ch=3&from=16&to=16
GET  ?api=data&ep=lex&code=G0026
POST (Content-Type: text/plain) {"action":"translate_en_ko","text":"..."}
```

> ⚠️ `bk`/`ch`를 씁니다. Apps Script `/exec`는 `c=<숫자>` 파라미터를 400으로 거절합니다.

## 참고

- 베드로전서 5장처럼 한국어 본문이 없는 장은 영어 본문만 나옵니다(원본 데이터에 없음).
- 주석은 절이 아니라 단락 단위로 묶인 경우가 있어(예: 매튜 헨리 요한복음 3장은 1절·22절) 절 번호가 띄엄띄엄 나옵니다.
