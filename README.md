# PUBG MOBILE Live APK Image Gallery

## 구성
- `index.html`: GitHub Pages 정적 갤러리
- Colab 코드: Google Drive APK를 직접 읽는 읽기 전용 Flask API
- 이미지 파일은 GitHub나 별도 데이터베이스에 저장하지 않습니다.

## 설치
1. 이 저장소의 파일을 GitHub에 업로드합니다.
2. GitHub 저장소 Settings → Pages → Deploy from a branch → `main` / `(root)` 설정.
3. Colab에서 제공된 서버 코드를 실행합니다.
4. 출력된 `https://....trycloudflare.com` 주소를 `index.html`의 `API_BASE`에 붙여넣고 커밋합니다.
5. GitHub Pages 주소를 새로고침합니다.

## 주의
- Colab 세션과 Cloudflare Quick Tunnel이 살아 있어야 갤러리가 작동합니다.
- Colab을 재시작하면 임시 주소가 바뀌므로 `API_BASE`를 업데이트해야 합니다.
- API는 APK 내부 이미지 읽기 전용입니다. 민감한 APK를 공개 터널로 노출하지 마세요.
- GitHub Pages는 정적 호스팅이므로 Colab API를 대신 실행하지 않습니다.
