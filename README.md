# MY PLACE — 84A 3D 인테리어

전용 84.99㎡(84A) 실측 도면(13.5 m × 9.81 m) 위에 **이미 가진 가구 21점**을 그대로 올려 두고,
새 가구를 얹어 보는 방식의 3D 배치 시제품입니다. "내 집에 내 가구를 먼저, 새 가구는 그다음."

- **Three.js r160** — ES module + importmap (unpkg CDN)
- **조명·환경** — `PCFSoftShadowMap` 실시간 그림자, 남향 창문 `DirectionalLight`+`HemisphereLight`, **실내 HDRI(small_empty_room_1k) → PMREM** 반사광, ACES Filmic 톤매핑
- **실사 PBR 텍스처** — 강마루(오크 플랭크 diff/normal/roughness), 주방 대리석 상판·백스플래시(베인+클리어코트), 거실 울 러그, 침구 린넨, 벽 페인트, 원목 결 — 모두 이미지 파일로 함께 배포(`textures/`)
- **실제 3D 가구(.glb)** — 소파(벨벳), 거실 테이블, 6인 식탁+의자, 원목 책상, TV 거실장, 서랍장·협탁, 전면 책장, 엔틱 킹 침대, 펜던트 조명 — `models/`에 로컬 커밋, `GLTFLoader`로 로드(외부 CDN CORS 없음)
- **치수 정합** — 각 `.glb`은 로드 후 바운딩 박스를 실측해 실측 치수(mm)에 맞춰 스케일·회전하고 바닥 y=0에 접지. 모델이 없거나 로드에 실패하면 고디테일 PBR 메시로 자동 폴백
- **공간** — 15개 실(거실·주방/식당·알파공간·안방·드레스룸·침실2·침실3·욕실·현관 등), 벽·걸레받이·창호·문, 고정 주방(싱크대·상부장·아일랜드)과 욕실 설비
- **가구 21점** — L자 카우치, 원목 테이블, 5도어 TV장 + 75인치 TV, 공기청정기, 6인 식탁 + 의자, 스탠바이미, 비스포크 4도어, 세탁·건조기, 엔틱 킹 침대, 협탁, 6통 붙박이장(거울 도어), 5단 서랍장, 드레스룸 서랍장, 복도 콘솔, 침실2·3 침대와 책상·책장
- **조작** — `OrbitControls` 회전·핀치 줌, 가구 탭 선택 → 바닥 드래그 이동, 90° 회전, 치수(mm) 직접 입력, 추가·삭제, 배치 초기화(자동 저장)
- **시점** — 전체 3D / 1인칭 둘러보기(눈높이 1.62 m, 방 바로가기, 조이스틱) / 탑뷰
- **실시간 계산** — 가구 부피 → 예상 CBM(포장 계수 1.45) → 이사 톤수(4 CBM ≈ 1톤)와 권장 차량

배치는 브라우저 `localStorage`에 저장됩니다. 개인 주소·실명·실제 집 사진은 포함하지 않았습니다.

## 에셋 출처

| 파일 | 출처 | 라이선스 |
| --- | --- | --- |
| `models/coffee_table.glb` | Poly Haven — modern_coffee_table_01 | CC0 |
| `models/dining_table.glb` | Poly Haven — wooden_table_02 | CC0 |
| `models/dining_chair.glb` | Poly Haven — dining_chair_02 | CC0 |
| `models/sideboard.glb` | Poly Haven — modern_wooden_cabinet | CC0 |
| `models/drawer.glb` | Poly Haven — drawer_cabinet | CC0 |
| `models/side_table.glb` | Poly Haven — side_table_01 | CC0 |
| `models/bookshelf.glb` | Poly Haven — steel_frame_shelves_03 | CC0 |
| `models/bed_antique.glb` | Poly Haven — GothicBed_01 | CC0 |
| `models/pendant.glb` | Poly Haven — modern_ceiling_lamp_01 | CC0 |
| `models/sofa_velvet.glb` | Khronos glTF Sample Assets — GlamVelvetSofa (Eric Chadwick / Wayfair) | CC BY 4.0 |
| `textures/floor` | Poly Haven — laminate_floor_03 | CC0 |
| `textures/wall` | Poly Haven — beige_wall_001 | CC0 |
| `textures/rug` | Poly Haven — poly_wool_herringbone | CC0 |
| `textures/linen` | Poly Haven — polar_fleece | CC0 |
| `textures/wood` | Poly Haven — oak_veneer_01 | CC0 |
| `textures/marble` | ambientCG — Marble021 | CC0 |
| `hdri/room_1k.hdr` | Poly Haven — small_empty_room_1 | CC0 |

`.glb`는 Poly Haven glTF(1k 텍스처)를 텍스처 512px JPEG로 줄여 단일 `.glb`로 재포장한 것입니다.
