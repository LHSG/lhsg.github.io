# LHSG 홈페이지 (www.lhsg.co.kr)

(주)엘에이치에스지 회사 홈페이지입니다. 이 저장소의 `master` 브랜치 루트가 GitHub Pages로 그대로 배포됩니다(Jekyll 사용 안 함, `.nojekyll`).

| 파일 | 내용 |
|---|---|
| `index.html`, `en/index.html` | 한국어 홈페이지(`/`)와 영문 홈페이지(`/en/`) |
| `assets/` | 두 언어가 함께 쓰는 스크립트, 스타일, 글꼴, 3D를 쓸 수 없는 기기에 보이는 그림. 스크립트와 스타일은 내용이 바뀌면 파일 이름이 바뀝니다 |
| `llms.txt` | AI가 읽는 요약 |
| `icon-lhsg.*`, `icon-lhsg-*.png`, `favicon.ico`, `og-ko.jpg`, `og-en.jpg` | 아이콘과 공유 그림 |
| `links/`, `prompts/` | 따로 만든 페이지. `favicon.svg`와 `og-en.png`는 `links/`가 쓰므로 지우지 않습니다 |
| `privacy.html`, `privacy-en.html` | 모바일 게임 개인정보 처리방침. 앱 등록 정보가 가리키는 주소이므로 옮기거나 지우지 않습니다 |
| `copyright.html` | Shoot & Rush: Multiply 저작권 안내 |
| `app-ads.txt`, `shootnrush/app-ads.txt` | AdMob 인증 파일. 지우지 않습니다 |
| `CNAME` | 연결된 도메인 `www.lhsg.co.kr` |
| `about/`, `services/`, `products/`, `portfolio/`, `contact/`, `blog/` | 이전 홈페이지 주소에서 새 홈페이지로 넘기는 페이지 |
| `404.html`, `robots.txt`, `sitemap.xml`, `sw.js` | 부속 파일 |

## 고칠 때

이 저장소의 파일은 직접 고치지 않고 작업 폴더 `ProjectLHSG/v5-source/`에서 만듭니다. 문구는 `text5.py`, 낱말은 `dict/words.txt`, 화면과 움직임은 `src/`에 있고, `python3 deploy5.py YYYY-MM-DD`가 `dist/`에 배포할 파일을 만듭니다.

## DNS (가비아)

- `www` CNAME → `lhsg.github.io.`
- 루트(`@`) A → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
