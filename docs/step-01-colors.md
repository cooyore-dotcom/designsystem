# 1단계: 컬러 토큰 실험

## 목표

- `tokens/color-primitives.json`과 `tokens/color-semantic.json`으로 **원시(primitive)** 와 **의미(semantic)** 레이어를 파일 단위로 나누어 본다.
- Figma Variables / 스타일과 이름·값을 맞춰 가며 “한 곳에서 정의 → 여기저기 재사용” 흐름을 익힌다.

## 파일

| 경로 | 역할 |
|------|------|
| `tokens/color-primitives.json` | 팔레트(중립·브랜드·상태) |
| `tokens/color-semantic.json` | UI 역할(표면, 텍스트, 액션, 피드백), primitive 참조 |

## 실습 아이디어

1. `color-primitives.json`의 `brand.500`만 바꿔 보고, `color-semantic.json`의 `action.primary` 참조가 같은 의미인지 확인한다.
2. `{primitive...}` 문자열은 **참조 표기**이다. 지금은 JSON만 있으므로 빌드 도구 없이도 “이 토큰은 primitives 파일의 값에서 온다”고 적어 둔 것으로 이해하면 된다.
3. 다크 모드를 상상해 `color-semantic.json`만 바꾸는 연습을 해 본다 (2단계 이후 CSS/문서와 연결하면 효과가 크다).

## 다음 단계 (예정)

- 2단계: `typography/` — 폰트 크기·행간·굵기 토큰 초안.
