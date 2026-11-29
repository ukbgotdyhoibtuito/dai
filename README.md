# AI와 함께, 일상은 더 편리하게!

Daily AI, D-AI

## 개발 메모

- `index.html`, `clickto3d.html` 은 Tailwind 클래스를 쓰고, 미리 만든 `tailwind.css` 를 불러옵니다.
  클래스를 추가하거나 바꿨다면 `npm install` 후 `npm run build:css` 로 `tailwind.css` 를 다시 만드세요.
- `site.css` / `site.js` 는 랜딩 성격의 페이지(index, clickto3d)가 같이 쓰는 공통 스타일·헤더 스크립트입니다.
  quickmod 레포에도 같은 파일이 있으니 수정하면 양쪽을 맞춰 주세요.
- `chat.html`, `character.html` 은 `shared.css` / `shared.js` 를 씁니다.
