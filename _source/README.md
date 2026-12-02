# 우리반 리틀 시티 — 바꾼 코드

이 저장소에 올라간 파일은 빌드된 완성본이에요.
원본: https://github.com/yaoderek/littlecity (MIT License, Derek Yao)

- `BASE_COMMIT.txt`: 고치기 시작한 원본 커밋
- `littlecity-classroom.patch`: 교실용으로 바꾼 코드 (선생님 잠금, 찾기 모드, 미션, 도감 순위판, 마을 갤러리)

다시 빌드하려면: 원본을 그 커밋으로 받아 `git am littlecity-classroom.patch` 후 `npx vite build --base=./`
