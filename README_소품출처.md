# 종이 미니카 경주 — 소품 출처 · 저작권

2026-12-20 D 판(«햇살 드는 장난감 방») 기준.

## 3D 소품 (CC0 1.0 = 누구나 자유롭게 써도 되는 공공 저작물)

모두 Poly Pizza(poly.pizza)에서 «CC0 1.0» 표시를 확인하고 받았다.
게임 파일(`index.html`)에는 원본 glb를 그대로 넣지 않았다. 모양(꼭짓점)과 색만 뽑아 작게 줄인 값(`const CC0 = {...}`)을 넣었다.
공룡 넷은 색을 다시 칠했고(초록 · 주황 · 노랑 · 보라), 움직임(뼈대 · 애니메이션)은 쓰지 않았다.

| 게임 안 이름 | 원래 이름 | 만든 사람 | 라이선스 | 주소 |
|---|---|---|---|---|
| trex | T-Rex | Quaternius | CC0 1.0 | https://poly.pizza/m/UYtneO5FpF |
| trice | Triceratops | Quaternius | CC0 1.0 | https://poly.pizza/m/IGvrUqGrRM |
| apato | Apatosaurus | Quaternius | CC0 1.0 | https://poly.pizza/m/fvo0x8Zk3z |
| stego | Stegosaurus | Quaternius | CC0 1.0 | https://poly.pizza/m/eFcNbOlpvl |
| duck | Rubber Duck | CreativeTrio | CC0 1.0 | https://poly.pizza/m/oH3dEdlDpB |
| plant | Houseplant | Quaternius | CC0 1.0 | https://poly.pizza/m/bfLOqIV5uP |
| ship | Spaceship | Quaternius | CC0 1.0 | https://poly.pizza/m/Jqfed124pQ |
| robot | Robot | Polygonal Mind | CC0 1.0 | https://poly.pizza/m/ejDr8lRglP |
| piggy | Piggy Bank | CreativeTrio | CC0 1.0 | https://poly.pizza/m/1KAexv0Erv |
| boat | Sail Boat | Quaternius | CC0 1.0 | https://poly.pizza/m/BgSZXwmm7k |

- 받은 원본 glb는 `assets_cc0/<번호>.glb`에 있고, 줄인 값은 `assets_cc0/baked.json`에 있다(게임은 이 두 파일 없이 돈다).
- `30Iealxb0p.glb`(Bookshelf · CreativeTrio · CC0 1.0)는 받았지만 틀만 남아 보여서 쓰지 않았다.
- CC0는 출처를 적지 않아도 되지만, 고마움과 확인을 위해 적어 둔다.

## 그 밖의 것 — 모두 직접 만듦

- 길 · 연석 · 벽 · 창밖 · 커튼 · 깃발 줄 · 아이 그림 · 색종이 · 햇살 · 먼지 · 책 · 연필 · 컵 · 램프: 코드로 직접 그렸다(캔버스 그림 · 기본 도형).
- 종이비행기 날개 · 드리프트 불꽃 · 큰 글자 효과: 직접 만든 것.
- 소리 · 경주 음악: Web Audio로 그 자리에서 직접 만든다(녹음 파일 없음). 음악 가락(다장조 I-vi-IV-V · 132 BPM)도 직접 지었다.
- 참고 그림(sheet.jpg)에서는 «밝은 색 · 꽉 찬 배경 · 휘두른 자국 · 큰 글자» 느낌만 가져왔다. 그림 · 캐릭터 · 코스 · 음악은 가져오지 않았다.

## 바깥에서 불러오는 라이브러리 (그대로 씀)

- three.js 0.160.0 (MIT) — cdn.jsdelivr.net. 빛 번짐(UnrealBloomPass · EffectComposer · OutputPass)도 같은 판의 examples/jsm에서 불러온다.
- MediaPipe tasks-vision 0.10.14 (Apache-2.0) — 달리기 모드 몸 인식.
