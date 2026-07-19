# 🌴 정글 러너 — GitHub + Render 배포 안내

이 폴더를 GitHub에 올리고 Render에 연결하면, 폰에서 앱처럼 설치해 오프라인에서도 실행됩니다.

## 폴더에 들어 있는 것

| 파일 | 역할 |
|------|------|
| `index.html` | 게임 본체 |
| `manifest.json` | 홈 화면 설치 정보 (앱 이름·아이콘·전체화면) |
| `icon.svg` | 앱 아이콘 |
| `sw.js` | 서비스 워커 — 오프라인 실행을 담당 |
| `render.yaml` | Render 자동 배포 설정 |

---

## 1단계 · GitHub에 올리기

> ⚠️ 재단 사내망은 GitHub이 막혀 있을 수 있습니다. 이 단계는 집이나 개인 네트워크에서 하세요.

### 방법 A — 웹으로만 (가장 쉬움, 설치 불필요)
1. https://github.com 에서 로그인 → 오른쪽 위 **+** → **New repository**
2. 이름을 `jungle-runner` 로 짓고 **Public** 선택 → **Create repository**
3. 다음 화면에서 **uploading an existing file** 링크 클릭
4. 이 폴더 안의 **파일 5개를 전부** 끌어다 놓기 → **Commit changes**

### 방법 B — 명령어로 (Git이 있다면)
```bash
cd jungle-runner
git init
git add .
git commit -m "정글 러너 첫 배포"
git branch -M main
git remote add origin https://github.com/내계정/jungle-runner.git
git push -u origin main
```

---

## 2단계 · Render에 연결하기

1. https://render.com 에서 **GitHub 계정으로 로그인**
2. 대시보드에서 **New +** → **Blueprint**
3. 방금 만든 `jungle-runner` 저장소 옆의 **Connect** 클릭
4. Render가 `render.yaml`을 자동으로 읽습니다 → 이름 확인 후 **Apply / Deploy**
5. 1~2분 기다리면 배포 완료. `https://jungle-runner-xxxx.onrender.com` 형태의 주소가 생깁니다.

> Blueprint가 안 보이면: **New +** → **Static Site** 를 골라 같은 저장소를 연결하고,
> Publish Directory 칸에 `.` (마침표) 하나만 넣어도 됩니다.

---

## 3단계 · 폰에 설치하기

폰 브라우저로 위 `onrender.com` 주소를 엽니다.

**아이폰 (Safari)**
- 하단 공유 버튼 → **홈 화면에 추가**

**안드로이드 (Chrome)**
- 오른쪽 위 ⋮ → **앱 설치** 또는 **홈 화면에 추가**

이제 홈 화면 아이콘으로 실행되고, 한 번 연 뒤에는 **인터넷 없이도** 게임이 켜집니다.

---

## 게임을 고친 뒤 다시 올릴 때

- 파일을 수정해 GitHub에 다시 올리면 (또는 `git push`) Render가 **자동으로 재배포**합니다.
- 단, 오프라인 캐시 때문에 폰이 옛 버전을 계속 보여줄 수 있습니다.
  이때는 `sw.js` 파일 맨 위의 `jungle-runner-v1` 을 `v2`, `v3` … 으로 한 칸 올려서 함께 올리세요.
  그러면 폰이 새 버전을 다시 받아옵니다.

---

## 무료 요금 참고

Render 무료 정적 사이트는 비용이 들지 않습니다. 다만 무료 플랜은 한동안 접속이 없으면
사이트가 잠들어, 다음 첫 접속이 몇 초 느릴 수 있습니다. 게임 자체는 한 번 설치하면
오프라인으로 돌아가므로 큰 문제는 없습니다.
