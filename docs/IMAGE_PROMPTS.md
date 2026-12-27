# Monologue Gaze — 이미지 프롬프트 모음

> 이 파일은 `node tools/prompts.js` 로 자동 생성됩니다. 프롬프트를 고치려면 각 사건 파일(`cases/*.js`)의 `art` 항목을 고친 뒤 다시 생성하세요.
총 **277장**.


## 쓰는 법

1. 아래 프롬프트를 이미지 생성 AI(GPT 등)에 그대로 붙여 넣는다. 각 사건의 **공통 스타일** 문단을 프롬프트 뒤에 이어 붙이면 사건 안에서 그림체가 통일된다.
2. 받은 이미지를 표에 적힌 경로·이름으로 저장한다 (`img/<사건>/<키>.png`, `.jpg` 도 된다).
3. `node tools/optimize-images.js` 를 실행하면 webp 로 줄여 게임에 연결하고, 원본은 `img/_src/` 로 옮긴다. 없는 그림은 SVG 임시 그림으로 남는다.
4. 검수에서 걸린 그림은 `docs/IMAGE_REDO.md` 에 모인다 (사건 파일 `art` 의 `redo` 표시). 다시 뽑아 넣은 뒤 `redo` 를 지운다.

**모든 이미지 공통 원칙**: 실제 인물·실제 피해자의 얼굴을 닮게 만들지 않는다 / 보통 사건의 시신은 가리거나 암시만 / 혐오감 주의 사건은 범행 흔적(비산흔·낙하흔·닦아 낸 자국·피가 밴 포대와 봉투)을 진하게 보여 주고, 시신은 가려진 채 손·발·머리카락처럼 일부가 비치거나 삐져나온 정도까지 (절단면·장기·상처·죽은 사람의 얼굴은 없음) / 실제 상표·로고 없음 / 글자는 넣지 않는다 (신문 제목, 간판 글씨 등은 게임이 HTML 로 따로 쓴다). 글자가 꼭 필요해 보이는 자리는 "no readable text" 를 유지하고 흐릿한 형태만 둔다.

## 생성 규칙 v2 — CASE 03 부터 적용

CASE 00~02 를 실제로 뽑아 보고 보강한 규칙이다. 00~02 는 나중에 필요한 것만 다시 뽑는다.

1. 제목 줄의 설명과 **꼭 보여야 할 것** 이 그 그림의 단서다. 프롬프트의 다른 부분보다 우선한다. 개수(벽돌 네 장, 촛불 세 개)·색·위치를 정확히 지킨다.
2. 흑백 스타일 사건이라도, 프롬프트가 색을 말하는 증거물(붉은 실, 파란 가방 같은)은 그 색이 보여야 한다. 그 물건만 손으로 색칠한 듯 부분 채색하거나 바랜 컬러 사진으로 만든다. (01 의 붉은 무명실이 회색으로 나와 단서가 사라졌다.)
3. 정물·증거물 사진에는 창밖 거리, 걸어가는 사람 실루엣, 먼 도시 스카이라인을 넣지 않는다. 배경은 책상·증거물 판·벽처럼 단순하게. (01 에서 거의 모든 정물 뒤에 같은 창밖 풍경이 반복됐다.)
4. 숫자·날짜가 보이는 그림(달력, 시계, 번호판)은 프롬프트가 준 숫자만 쓴다. 프롬프트가 숫자를 말하지 않으면 숫자를 넣지 않는다. (02 의 달력이 본문의 26일 대신 7로 나왔다.)
5. 신문 제목·전단·쪽지·간판처럼 글자가 들어갈 자리는 뭉개진 회색 띠나 흐린 선으로만 둔다. 또렷한 가짜 한글·한자·가나는 한국·일본 플레이어 눈에 바로 엉터리로 보인다. (08 의 전단·신문·쪽지에서 엉터리 한글이 읽혔다.)
6. 한 장에 장면 하나. 작은 삽입 칸, 여러 칸 조합, 카탈로그식 칸 나누기는 프롬프트가 요구할 때만. (02 의 광고 삽화가 판화 + 사진 두 칸으로 나왔다.)
7. 모두 가상 지명이다. 실존 랜드마크(유명 성당 돔, 타워, 다리)는 프롬프트가 이름을 댈 때만 넣는다.
8. 한 사건 안에서 같은 장소·물건·인물이 여러 장에 나오면 같은 모습으로 맞춘다 (같은 방, 같은 가방 색, 같은 옷 실루엣).
9. 한 장 만들 때마다 위 규칙을 스스로 확인하고, 단서가 빠졌으면 한 번 다시 만든다.

- **추가 스타일** (CASE 03 부터, 공통 스타일 뒤에 이어 붙이기):
```
Show exactly what the prompt names: counts, colours and positions. If the style is black-and-white but an object has a named colour, keep that colour on that object only, as if hand-tinted. For still-life and evidence shots use a simple background: no window view, no street scene, no passers-by, no city skyline. Show no numerals or dates except those the prompt gives. Wherever text would appear (headlines, flyers, notes, signs), render it only as smeared grey bands or soft blurred strokes, never as crisp pseudo-Hangul, pseudo-kanji or pseudo-kana. One single image, no inset panels, no collage, no second version of the scene. No recognizable real landmarks unless the prompt names them.
```

## 공통 이미지

### _global/hero — 기록실(첫 화면) 맨 위에 까는 대표 이미지
- 저장 경로: `img/_global/hero.webp` · 비율: 16:9 (1920×1080)
```
Overhead photograph of a cluttered detective's desk at night in a Korean police station, lit by a single warm desk lamp. An open wooden drawer full of old manila case folders tied with string, a yellowed ruled notebook with a fountain pen, scattered black-and-white photographs face down, a cold cup of instant coffee leaving a ring stain, a brass drawer key on a paper tag. Deep shadows at the edges, warm tungsten light in the center, film grain, muted brown and ochre palette, shot on 35mm film, shallow depth of field. No readable text, no people, no faces.
```

### _global/desk — 사건 화면 뒤에 까는 책상 질감 (반복 타일로 써도 됨)
- 저장 경로: `img/_global/desk.webp` · 비율: 1:1 (2048×2048), 이음매 없는 타일
```
Seamless tileable texture of a dark walnut wooden desk surface, worn varnish, faint scratches and coffee ring stains, seen from directly above, soft even lighting, very subtle, low contrast, dark brown. No objects, no text.
```

### _global/paper — 형사 수첩 종이 질감 (반복 타일)
- 저장 경로: `img/_global/paper.webp` · 비율: 1:1 (1024×1024), 이음매 없는 타일
```
Seamless tileable texture of aged yellowed notebook paper, subtle fibers, faint foxing spots, very light and even, warm cream-ochre tone, scanned flat. No lines, no text, no shadows.
```

### _global/warn — 잔혹한 사건 폴더 표지에 붙는 「혐오감 주의」 스티커의 바탕 (글자는 게임이 위에 올린다)
- 저장 경로: `img/_global/warn.webp` · 비율: 3:1 (600×200), 배경 투명 PNG 권장
```
A single blank rectangular warning sticker label, flat top-down scan, deep brick-red vinyl with a thin white inner border, slightly worn corners, a few fine scratches and a faint crease, subtle paper-tape residue at one edge, even lighting, isolated on a transparent background. Completely blank: no text, no letters, no symbols, no icons.
```

## CASE 00 · 청운하이츠 504호 (2025, 서울 서대문구 (가상))

- 사건 파일: `cases/c00-cheongun.js` · 이미지 11장
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Casual smartphone photo taken in 2025 Seoul, natural window light, slightly soft focus, subtle JPEG compression, warm muted colors, social-media snapshot feel. No faces, no readable text, no logos.
```

### c00/desk — 정밀 관찰 사진
- 저장 경로: `img/c00/desk.webp` · 비율: 4:3
```
Top-down photograph of a freelance illustrator's work desk in a small Seoul studio apartment, left exactly as it was found: an open laptop in the middle, a yellow sticky note stuck on the desk just left of the laptop near the top edge with a short handwritten line (blurred, unreadable), an unopened small cardboard delivery box at the upper right with a shipping label and its packing tape still sealed, two mugs of cold coffee side by side at the lower right, one with a faint lip-balm mark on the rim, a drawing tablet and pens, a few cat hairs, dull daylight through blinds, a still, stale feeling.
```
- **꼭 보여야 할 것**: 노트북 왼쪽 위 포스트잇 · 오른쪽 위 뜯지 않은 택배 상자 · 오른쪽 아래 머그잔 두 개 (한 잔에만 립밤 자국)

### c00/desk_snap — 서윤의 10.08 스냅로그 게시물 — 같은 책상 (감식 사진과 전후 대조)
- 저장 경로: `img/c00/desk_snap.webp` · 비율: 4:3
```
Not a new picture: the desk photo itself, edited by hand (wood grain patched in from the same desk and blended at the edges) so both line up pixel for pixel. Removed the yellow sticky note left of the laptop, removed the plain white mug with the lip-balm mark together with its coaster and its long cast shadow down to the desk edge, and turned the street painting on the laptop screen back into a pencil line sketch on a blank canvas. Everything else is the unchanged pixels of desk.
```
- **꼭 보여야 할 것**: desk 와 같은 크기·같은 구도 · 포스트잇 없음 · 점박이 머그 하나만 · 택배 상자는 그대로 (테이프 붙은 채) · 노트북 화면은 연필 밑그림

### c00/cover — 기록실 폴더 표지 — 증거물 꼬리표가 달린 노트북
- 저장 경로: `img/c00/cover.webp` · 비율: 4:3
```
Top-down photo of a closed silver laptop lying on a grey police evidence table, a yellow paper evidence tag tied to it with white string, a single white cat hair on the lid, cold fluorescent light, clinical and quiet mood.
```

### c00/cup — 서윤 계정의 10.11 "집콕" 게시물 사진
- 저장 경로: `img/c00/cup.webp` · 비율: 4:3
```
A cup of latte on a windowsill of a small Seoul studio apartment on a grey afternoon, a knitted blanket edge in the corner, cozy stay-home mood, shot from slightly above.
```

### c00/cat — 서윤 계정 — 키보드 위의 흰 고양이 "두부"
- 저장 경로: `img/c00/cat.webp` · 비율: 4:3
```
A fluffy white Korean shorthair cat lying across a laptop keyboard on a cluttered illustrator's desk, drawing tablet and pencils nearby, soft daylight, playful.
```

### c00/cake — 서윤 계정 — 3월 17일 생일 케이크 (비밀번호 단서)
- 저장 경로: `img/c00/cake.webp` · 비율: 4:3
```
A small strawberry birthday cake with three lit candles on a white table, a white cat's ear and paw peeking in from the edge of the frame, pink and cream tones, warm evening indoor light.
```

### c00/sketch — 서윤의 2024년 연필 스케치 「버스정류장 연작 #1」 (핵심 증거)
- 저장 경로: `img/c00/sketch.webp` · 비율: 4:3
```
Graphite pencil sketch on off-white drawing paper: a lonely bus stop shelter at night in the rain, a single figure holding an umbrella standing to the right of the shelter beside a round bus-stop sign, a small moon in the upper right, diagonal rain strokes, loose construction lines, tiny initials "SY" in the lower right corner.
```
- 주의: 이 그림과 award 는 반드시 같은 구도여야 한다. sketch 를 먼저 만들고, award 는 이 이미지를 참고 이미지로 넣어 "같은 구도로 채색" 요청할 것.

### c00/award — 재희의 공모전 대상작 〈푸른 정류장〉 — sketch 와 같은 구도의 채색본
- 저장 경로: `img/c00/award.webp` · 비율: 4:3
```
Polished digital painting with exactly the same composition as the reference pencil sketch: a bus stop shelter at night in the rain, a single figure with a yellow umbrella to the right beside a round bus-stop sign, a pale moon upper right. Deep blue night palette with warm yellow accents, soft glow, award-winning illustration. No signature.
```
- 주의: sketch 이미지를 참고 이미지로 넣을 것. 서명(SY)은 넣지 않는다.

### c00/bridge — 강도현 계정 — 10.9 밤 부산 광안리 사진 (알리바이)
- 저장 경로: `img/c00/bridge.webp` · 비율: 4:3
```
Night photo of a long illuminated suspension bridge over a dark sea seen from a sandy beach in Busan, city lights reflecting on the water, slightly tilted handheld shot, a little motion blur.
```

### c00/booth — 윤재희 계정 — 일러스트 페어 부스 사진
- 저장 경로: `img/c00/booth.webp` · 비율: 4:3
```
A small artist booth at a busy illustration fair in a large exhibition hall, a table covered with postcards and art prints, a blue night-scene print pinned on the back wall, a tablet on a stand used as a card reader, visitors blurred in the background.
```

### c00/doorbag — 배달앱 — 504호 문 앞에 놓인 배달봉지 (라이더 촬영)
- 저장 경로: `img/c00/doorbag.webp` · 비율: 4:3
```
Delivery rider's proof-of-delivery photo: a white plastic takeout bag with two soup containers left on the floor in front of a dark grey apartment door with a digital door lock, narrow officetel corridor, harsh flash, slightly crooked framing.
```

## CASE 01 · 화이트게이트의 편지 (1888, 런던 이스트엔드 화이트게이트 (가상 지명))

- 사건 파일: `cases/c01-london-1888.js` · 이미지 17장 · 난이도 ★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
19th-century British newspaper wood engraving, dense cross-hatched black ink on off-white newsprint, Victorian London East End c.1888: gas-lit fog, wet cobblestones, soot-dark brick. Evidence items are drawn like engraved catalogue plates with the same hatching. Figures only as silhouettes, from behind or with faces hidden in shadow. No faces, no blood, no wounds, no bodies, no readable text, no real brands.
```

### c01/patrollog — 압수한 자경위원회 순찰 일지 펼친 면
- 저장 경로: `img/c01/patrollog.webp` · 비율: 4:3
```
Engraved catalogue plate: an open patrol logbook lying on a plain pub back-room table, beside an oil lamp and a folded white armband. The left page is filled with rows of handwriting rendered as hatched lines whose ink weight changes from line to line, some heavy black, some faint grey; the right page is filled top to bottom in one single even ink weight. All writing is illegible hatching, no letters.
```
- **꼭 보여야 할 것**: 왼쪽 쪽은 줄마다 잉크 짙기가 다름 · 오른쪽 쪽은 처음부터 끝까지 고른 한 가지 짙기 · 흰 완장 · 등잔 · 글자는 읽히지 않게

### c01/roseletter — 투서 더미 속 뜯지 않은 봉투
- 저장 경로: `img/c01/roseletter.webp` · 비율: 4:3
```
Engraved catalogue plate: a heap of opened, torn-open Victorian letters and envelopes on a desk, and lying on top of them one sealed, unopened envelope whose wax seal is intact, marked in the corner with a single simple cross (X) where a name should be; a round receiving handstamp on it rendered only as illegible hatching; a paper knife lying beside the heap. No legible writing.
```
- **꼭 보여야 할 것**: 뜯긴 편지 더미 위 뜯지 않은 봉투 하나 (봉인 그대로) · 봉투 귀퉁이 가위표 하나 · 접수 소인은 읽히지 않게 · 종이칼

### c01/cover — 기록실 폴더 표지 — 끈으로 묶인 붉은 잉크 편지 다발
- 저장 경로: `img/c01/cover.webp` · 비율: 4:3
```
A bundle of old handwritten letters in red ink, tied crosswise with coarse string, lying on a scarred wooden police desk beside a brass oil lamp and a police constable's whistle on a chain, a folded Victorian newspaper underneath, 1888 London, low warm lamplight, deep shadows, still life seen from slightly above. The handwriting is an illegible scrawl.
```

### c01/s_court — 호외 삽화 — 가스등이 꺼진 로프워크 코트 입구
- 저장 경로: `img/c01/s_court.webp` · 비율: 4:3
```
Night view into a narrow dead-end court off a London alley in 1888, seen through a low brick archway, a single cast-iron gas lamp at the far end unlit, wet cobblestones catching faint light from the street behind the viewer, drifting fog, tall soot-black brick walls with shuttered windows, empty of people.
```

### c01/s_tanners — 9월 17일 자 삽화 — 새벽의 태너스 야드
- 저장 경로: `img/c01/s_tanners.webp` · 비율: 4:3
```
Dawn in a cramped tannery yard in the Victorian East End, an empty two-wheeled carter's cart with its shafts resting on the ground, stacked hides under a lean-to roof, puddles, low grey sky, a lone carter seen from behind at a distance holding a lantern. Nothing on the ground.
```

### c01/s_candle — 10월 8일 자 삽화 — 캔들 마켓 뒤 통 창고 마당
- 저장 경로: `img/c01/s_candle.webp` · 비율: 4:3
```
A cooperage yard behind a Victorian street market at first light, pyramids of wooden barrels and casks bound with iron hoops, a heavy gate with a loose hanging chain, cobbles, mist, gas lamp on the wall, no people.
```

### c01/s_patrol — 10월 16일 자 삽화 — 손등불을 든 자경단원 두 사람
- 저장 경로: `img/c01/s_patrol.webp` · 비율: 4:3
```
Two men of a Victorian neighbourhood vigilance patrol walking away from the viewer down a foggy East End street at night, each carrying a small hand lantern, white cloth bands tied around their left upper arms, heavy coats and caps, gas lamps receding into the fog. Seen from behind.
```

### c01/s_fundbox — 10월 13일 자 삽화 — 스리 키스 뒷방의 모금함
- 저장 경로: `img/c01/s_fundbox.webp` · 비율: 4:3
```
A sturdy tin collection box with a coin slot and a brass padlock standing on a pub back-room table, beside a pewter tankard, a stub of candle and a ledger, Victorian public-house back room with panelled walls.
```

### c01/s_sailor — 10월 29일 자 삽화 — 목격담으로 그린 「챙모자 선원」 (얼굴 없는 실루엣)
- 저장 경로: `img/c01/s_sailor.webp` · 비율: 4:3
```
Victorian newspaper "likeness from a witness description": a tall man in a sailor's pea coat and a peaked cap, standing full-length, drawn as a solid black silhouette with no facial features, plain background, engraved border.
```

### c01/q_lamp — 10월 25일 자 삽화 — 꼭지 달린 코트 안쪽 가스등
- 저장 경로: `img/c01/q_lamp.webp` · 비율: 4:3
```
A single cast-iron Victorian gas street lamp on a short post against a brick wall at the end of a narrow court, a small brass gas tap sticking out from the side of the post, the lantern glass dark, damp stones, engraved detail study.
```

### c01/l_letter — 투서함 — 붉은 잉크의 첫 편지 (왼쪽 끝이 잘린 괘선지)
- 저장 경로: `img/c01/l_letter.webp` · 비율: 4:3
```
A single sheet of ruled writing paper covered in an illegible rounded scrawl in red ink, the left edge visibly cut off with scissors leaving a sliver of a printed red vertical margin rule, a small knot doodle at the bottom, lying on dark blotting paper, Victorian evidence still life.
```

### c01/l_postcard — 투서함 — 매듭장이의 엽서
- 저장 경로: `img/c01/l_postcard.webp` · 비율: 4:3
```
A Victorian halfpenny postcard lying on a desk, a small stamp in the corner overlapped by a round black postmark, a few lines of illegible red-ink scrawl, worn corners.
```

### c01/l_slip — 투서함 — 스타 편집국 원고 용지 쪽지
- 저장 경로: `img/c01/l_slip.webp` · 비율: 4:3
```
A newspaper office copy slip from 1888: ruled paper with a printed red vertical margin rule and a narrow strip of small vertical printed lettering beyond it (unreadable), a short note in rounded black handwriting (illegible), pinned with a brass pin to a bundle of envelopes.
```

### c01/b_register — 압수 장부 — 공동숙소 숙박부
- 저장 경로: `img/c01/b_register.webp` · 비율: 4:3
```
An open common lodging-house register on a scrubbed kitchen table, columns ruled in faded red and blue, rows of cramped illegible entries, a stub of pencil and a few copper pennies beside it, a coal fire glowing out of focus in the background.
```

### c01/q_thread — 경찰의 소견 — 증거물 붉은 무명실
- 저장 경로: `img/c01/q_thread.webp` · 비율: 4:3
```
A short length of red cotton thread tied in a small knot, laid on a plain white evidence card with a blank paper label, on a police surgeon's wooden table beside a magnifying glass, clinical still life. The thread is bright red, the only colour in the image, as if hand-tinted.
```
- **꼭 보여야 할 것**: 실은 붉은색 (흑백 판화라도 실만 붉게)

### c01/sk_backroom — 정밀 관찰 스케치
- 저장 경로: `img/c01/sk_backroom.webp` · 비율: 3:2
```
A Victorian police detective's scene sketch, redrawn in pen for an inquest: the small back room of an East End public house that a vigilance patrol uses as its night headquarters, on the grey morning of 28 October 1888. Black ink with careful cross-hatching on yellowed paper, like a 19th-century wood-engraving study, monochrome. Seen at eye level from the doorway from the bar, looking at the far wall; empty of people. Left: a small cast-iron fireplace grate with cold ash, and beside it on the floor a black iron coal scuttle heaped above the rim with lumps of coal, fire tongs leaning on it. Upper left: a peg rail with two white cloth armbands hanging. Left half of the far wall: a narrow shelf with exactly five small hand lanterns in a row. Centre: a plain wooden table with two chairs; on it an open logbook (illegible hatching), an ink bottle with one dip pen, a small oil lamp. Right of centre: the closed plank back door with a big iron box lock and keyhole, and a small two-pane glazed fanlight directly above it. Right: a tall plain cupboard with a padlocked tin collection box with a coin slot on top. No people, no writing, no inset panels, no window views.
```
- **꼭 보여야 할 것**: 왼쪽 난로 옆 석탄 통은 테두리 위까지 석탄이 수북 · 선반 위 손등불 정확히 다섯 · 벽 못에 흰 완장 둘 · 닫힌 뒷문과 그 위 채광창, 큰 상자 자물쇠 · 탁자 위 펼친 일지·잉크병·펜·등잔 · 오른쪽 벽장 위 자물쇠 채운 모금함 · 사람·글자 없음

### c01/map — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c01/map.webp` · 비율: 4:3
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
Hand-drawn 1888 London police beat map, pen and ink with pale watercolour washes on yellowed paper, seen straight from above like a plan. A main street runs across the top; a narrow lane runs down the left side; another lane runs along the bottom; a narrow alley runs down the right side from the main street. Buildings are small washed rectangles: a newspaper office above the main street at the top right, a public house in the upper middle with a small red square marking its back door on its right wall, a small enclosed courtyard with a dot at the right, a church with a tiny cross at the left middle, a larger building at the bottom middle, a tiny coal shed at the lower right of the block, a pillar box at the top left corner. A red dashed line traces one rectangular patrol loop around the whole block along the four streets. Leave all building and street names blank: no words, no letters anywhere.
```
- **꼭 보여야 할 것**: 블록 한 바퀴를 도는 붉은 점선 순찰로 · 위쪽 가운데 선술집 오른쪽 벽의 작은 붉은 네모 (뒷문) · 글자 없음 (지명은 게임이 얹는다)

## CASE 02 · 하젤외드의 열흘 (1923, 바이에른 켈바흐 군 오버뢰딩 (가상 지명))

- 사건 파일: `cases/c02-bavaria-1922.js` · 이미지 18장 · 난이도 ★★★★
- **혐오감 주의 사건 (빨간 별)**: 폴더 표지에는 게임이 「혐오감 주의」 스티커를 붙이고 흐리게 처리한다. 🔞 그림은 흐리게 가려진 채 나오고 눌러야 보인다. **수위** — 범행 흔적은 진하게: 벽의 비산흔, 바닥의 낙하흔, 닦아 낸 호 모양 자국, 줄눈·배수구에 스민 피, 피가 밴 포대·봉투, 루미놀 반응. 시신은 천·방수포·포대·봉투에 가려진 채로, 손·아래팔·발, 비닐 너머 비치는 팔다리 윤곽, 매듭에 걸린 머리카락 정도까지. 절단면·장기·상처·죽은 사람의 얼굴은 넣지 않는다. 생성 AI 가 거절하면 한 단계 낮춰(예: 손 → 비닐 너머 윤곽) 다시 만들고 저장한다.
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Early 1920s Bavarian police and press photography: silver gelatin print from a glass-plate camera, heavy grain, warm sepia toning, soft vignetting, faint dust and scratches, cold overcast winter daylight and deep snow. Documentary, still and quiet. Where the scene calls for it, dried and frozen blood is shown plainly and specifically (pooled into straw and floorboards, spattered low on posts and walls, dragged in wide swept trails), and the dead stay covered: under hay, planks or linen sheets, at most a sleeved forearm showing. No wounds, no faces, no readable text.
```

### c02/plan — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c02/plan.webp` · 비율: 3:2
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A 1923 Bavarian gendarme's ink floor plan of an isolated farmhouse, drawn on squared paper with a ruler, slightly smudged, top-down. Across the top edge a row of small fir-tree symbols for the forest. In the middle left a long farmhouse block: the living part on the left divided into four rooms in a two-by-two grid, the stable attached on its right, and a dashed rectangle above the living part for the attic. A separate barn stands to the right with a gap between. From the front door a dotted path runs down to a small gate with a mailbox at the bottom middle. A small arrow at the bottom right points toward the village. No words, no letters, no numbers.
```
- **꼭 보여야 할 것**: 위쪽 숲 · 가운데 왼쪽 살림채 네 칸 + 붙은 외양간 · 오른쪽에 따로 선 헛간 · 살림채 위 점선 다락 · 아래 가운데 대문 우편함까지 점선 길 · 글자 없음

### c02/cover — 기록실 폴더 표지 — 눈 덮인 외딴 농가 사진
- 저장 경로: `img/c02/cover.webp` · 비율: 4:3
```
Evidence photograph from a 1920s police file: a remote Bavarian farmstead in deep snow at the edge of a dark fir forest, seen across an open white field under a flat grey sky. A long low farmhouse with a steep roof and attached stable, a separate wooden barn, no smoke from the chimney, no people. A small manila evidence tag on a string lies slightly out of focus in the lower corner of the print.
```

### c02/farm — 주보 2월 7일자 기사 사진 — 하젤외드 농가 원경
- 저장 경로: `img/c02/farm.webp` · 비율: 4:3
```
Newspaper photograph of an isolated farmstead in Upper Bavaria, January 1923, seen from a distance across a snowy field: whitewashed farmhouse with a steep shingled roof, attached stable and a separate wooden barn, a dense fir forest pressing right up behind it. Flat grey sky, a single snowy footpath leading to the gate, utterly still and empty. Coarse newsprint halftone feel.
```

### c02/kitchen — 부엌 검증 조서 — 접힌 주보와 반쯤 잘린 빵이 놓인 식탁
- 저장 경로: `img/c02/kitchen.webp` · 비율: 4:3
```
Interior of a 1920s Bavarian farmhouse kitchen photographed for a police inspection: a heavy scrubbed wooden table with a folded, unopened local newspaper, a half-cut round loaf of dark bread with a knife, a single earthenware cup; a cold tiled stove heaped with ash in the background, pale window light. No people.
```

### c02/stall — 외양간 검증 조서 — 야윈 소들과 빈 여물통
- 저장 경로: `img/c02/stall.webp` · 비율: 4:3
```
Dim interior of an old Bavarian cattle stable in winter 1923: a row of thin brown cows standing in straw, a long wooden feed trough whose bottom holds only scraps while hay is heaped knee-high on its rim and spilled across the aisle, far more than one feeding, an overturned tin milk pail beside a pig trough, a wooden ladder leading up to a hay loft, weak light from a small frosted window. Documentary police photograph.
```

### c02/suitcase — 하녀 방 검증 조서 — 짐을 풀지 않은 가방과 문 쪽 바닥의 핏자국 🔞 열람 주의
- 저장 경로: `img/c02/suitcase.webp` · 비율: 4:3
```
Police inspection photograph of a servant's small bare room in a 1920s Bavarian farmhouse, taken from the doorway after the body was removed: a narrow wooden bed with a plain sheet, smooth and never slept in, and beside it an old brown leather-cornered suitcase with its straps undone but still fully packed, the edge of a folded white apron showing, an empty candlestick on the windowsill, a single coat on a wall peg. In the foreground, just inside the door, the bare pine floorboards carry a large dark dried bloodstain about a metre across, soaked into the grain and running along the gaps between the boards toward the threshold; fine dark spatter on the whitewashed wall and on the door frame, most of it below waist height and thickest near the floor. Nothing wiped, nothing moved. Cold, quiet, no people.
```
- **꼭 보여야 할 것**: 짐을 풀지 않은 가방 · 누운 흔적 없는 침대 · 앞쪽 문 안쪽 널바닥에 스며 검게 굳은 큰 핏자국 · 문설주와 벽의 허리 아래 비산흔
- 주의: 시신은 없다 (수습한 뒤). 상처·얼굴 없음.

### c02/calendar — 안방 검증 조서 — 벽의 뜯는 달력과 십자가
- 저장 경로: `img/c02/calendar.webp` · 비율: 4:3
```
Corner of a Bavarian farmhouse living room in 1923: a simple wooden crucifix on a whitewashed wall and beside it a tear-off daily wall calendar with a thick block of unturned pages, its top sheet showing the large date numeral 26 (the only legible mark). Below, the edge of a treadle sewing machine and an unopened envelope on a table. No other readable text.
```
- **꼭 보여야 할 것**: 달력 맨 위 장은 26 (1월 26일에서 멈췄다). 다른 숫자가 나오면 이야기와 어긋난다.

### c02/kasten — 증거물 카드 — 지폐 다발이 그대로 든 쇠 금고
- 저장 경로: `img/c02/kasten.webp` · 비율: 4:3
```
Evidence photograph: a small iron strongbox standing open on a table, holding thick bundles of 1920s German inflation banknotes tied with string, a few old silver coins and folded papers; a blank police evidence card beside it, flat overhead light, heavy grain. Plain wall behind, no window.
```

### c02/attic — 다락 검증 조서 — 사람이 누웠던 건초 자국과 들창
- 저장 경로: `img/c02/attic.webp` · 비율: 4:3
```
The hay loft of a Bavarian farmhouse in 1923: steep rafters under a shingled roof, loose hay with two hollows pressed into it where someone had lain, one filmed with dust and one fresh, bread crusts and a pinch of tobacco ash beside the fresh one, a few hay stalks stiffened with a rust-brown stain, and a small square hatch window through which the edge of a snowy fir forest is visible. Dusty beams of light, no people.
```

### c02/mailbox — 우편함 검증 조서 — 넘친 대문 우편함
- 저장 경로: `img/c02/mailbox.webp` · 비율: 4:3
```
A weathered wooden mailbox nailed to the gatepost of a snowbound Bavarian farm in 1923, stuffed so full that folded newspapers and an envelope stick out of its slot, snow drifted on its little roof, an untrodden snowy yard and farmhouse blurred behind. Grey winter light.
```

### c02/hut — 오두막 수색 기록 — 발자국 없는 눈 속의 나무꾼 오두막
- 저장 경로: `img/c02/hut.webp` · 비율: 4:3
```
A small woodcutter's log hut at the edge of a fir forest in deep fresh snow, Bavaria 1923: door shut, the snow in front perfectly smooth and untrodden, a stack of old grey weathered firewood under the eaves, no smoke from the stovepipe. Police documentation photograph, overcast light.
```

### c02/hausbuch — 미하엘의 가계 수첩 — 우유·달걀 셈 사이의 연필 메모
- 저장 경로: `img/c02/hausbuch.webp` · 비율: 4:3
```
Close-up of a small open farmer's household account book with faded pencil entries in old German handwriting, blurred and illegible, columns of little numbers, a stub of pencil lying across the pages, on a scrubbed wooden table. Shallow depth of field, no readable text.
```

### c02/sledge — 주보 광고면 삽화 — 장작 실은 말썰매 (목판화풍)
- 저장 경로: `img/c02/sledge.webp` · 비율: 4:3
```
Small-town newspaper advertisement illustration from the 1920s in woodcut style: a white horse pulling a wooden work sledge loaded with split firewood through snow, bold black lines on off-white paper, letterpress printing texture. One single woodcut panel only: no photograph, no second panel. No text.
```
- **꼭 보여야 할 것**: 흰 말이 끄는 장작 썰매, 목판화 한 칸만

### c02/lock — 대장간 주문 장부 — 찾아가지 않은 새 자물쇠
- 저장 경로: `img/c02/lock.webp` · 비율: 4:3
```
A new hand-forged iron box lock for a farmhouse door with two large iron keys, lying on a sooty wooden shelf in a village blacksmith's forge in 1923, faint glowing embers out of focus in the background. The lock and keys are brand-new and unrusted: bright freshly filed iron, crisp edges, clearly never used.
```
- **꼭 보여야 할 것**: 새것인 자물쇠 (찾아가지 않은 새 주문품)

### c02/barn_floor — 헛간 검증 조서 — 앞문 안쪽 짚 바닥의 언 핏자국과 덮인 구석 🔞 열람 주의
- 저장 경로: `img/c02/barn_floor.webp` · 비율: 4:3
```
Police inspection photograph, February 1923, inside the dim timber barn of a remote Bavarian farm, taken from just inside the big front door. On the straw-strewn earth floor in the foreground, three dark pools of frozen blood soaked deep into the straw, each marked with a small white numbered card; from each pool a wide swept trail runs through the straw back to the far corner, bare earth showing along it, its edges smeared dark. In that corner a heap of hay with an unhinged wooden plank door laid flat on top of it and a fourth numbered card; from under the edge of the hay only one stiff forearm in a dark woollen sleeve shows, the hand turned down. On the inner wooden post, below waist height, fine dark spatter; on the underside of the low crossbeam overhead a single line of elongated drops. Hobnailed boot prints pressed into the frozen surface of the nearest pool. On the plank wall a tool rack holding a pitchfork, a shovel and an axe, with one empty peg. Grey winter light through the open door, frost on the beams, no people standing.
```
- **꼭 보여야 할 것**: 앞쪽 짚 바닥의 언 핏자국 웅덩이 셋 (번호표) · 웅덩이마다 안쪽 구석까지 짚이 쓸린 넓은 자국 · 구석 건초 더미 위에 얹힌 문짝과 그 밑으로 나온 소맷자락에 덮인 아래팔 하나 · 안쪽 기둥 허리 아래 비산흔과 들보 아랫면의 한 줄 핏방울 · 웅덩이 위 징 박은 장화 자국 · 연장 걸이의 빈 못
- 주의: 시신은 건초와 문짝에 덮인 채 아래팔 하나까지만. 상처·얼굴은 보이지 않게.

### c02/autopsy_table — 검안 소견 — 헛간 타작마당 널판 위, 흰 천을 덮은 네 사람 🔞 열람 주의
- 저장 경로: `img/c02/autopsy_table.webp` · 비율: 4:3
```
Police file photograph, February 1923, on the threshing floor of a Bavarian farm barn: four long shapes lying side by side on rough planks laid across wooden trestles, each completely covered by a coarse white linen sheet, a dark brownish-red stain seeping through the linen at the head end of every sheet. In front, a country doctor's worn leather bag standing open, an enamel basin of pinkish water with a stained cloth draped over its rim, a folding wooden rule and a pair of long scissors on a stool. A paraffin lantern hangs from a beam; cold grey daylight from the half-open barn door, frost on the timber. No people.
```
- **꼭 보여야 할 것**: 흰 천을 덮은 형체 넷이 널판 위에 나란히 · 천마다 머리 쪽에 배어 나온 핏자국 · 앞쪽 왕진 가방과 불그스름한 물이 든 대야, 가위
- 주의: 천 밖으로 몸이 나오지 않게. 상처·얼굴 없음.

### c02/sk_kitchen — 정밀 관찰 사진
- 저장 경로: `img/c02/sk_kitchen.webp` · 비율: 3:2
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A court clerk's pencil sketch from February 1923 of a Bavarian farmhouse kitchen, drawn from the doorway "as seen, nothing moved": loose graphite lines on off-white paper with light hatching. On the left a big tiled wood-fired stove whose ash drawer overflows, grey ash spilling onto the floor, an empty firewood crate beside it. In the middle a kitchen table with a folded newspaper lying on it, never opened, and a loaf of bread. On the right a steep wooden ladder-stair rising to a plank trapdoor-door at the top right, its bolt drawn on the far side. At the far right the doorway, and on the floor right in the doorway at the lower right a wooden dog bowl with dried crusts. A small window at the top middle, pots hanging on the wall. Tiny margin notes appear only as unreadable pencil squiggles.
```
- **꼭 보여야 할 것**: 왼쪽 아래 넘친 재받이와 빈 장작 궤짝 · 가운데 식탁 위 접힌 신문 · 오른쪽 위 층계 끝 다락 문 · 오른쪽 아래 문간의 나무 개 밥그릇

### c02/sk_stall — 정밀 관찰 사진
- 저장 경로: `img/c02/sk_stall.webp` · 비율: 3:2
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A court clerk's pencil sketch from February 1923 of a Bavarian farmhouse cow stable opening into the barn, loose graphite on off-white paper. On the left a long wooden feeding trough with three cows' heads behind it; hay heaped thickly on the trough rim and spilled over the aisle floor in front, far more than one day's feed. In the middle a ladder to the hayloft and a hanging lantern. On the right a small pig pen; in front of it at the lower right an overturned milk can and a three-legged milking stool that faces the pig pen, not the cows. At the far right edge, in the barn's west bay, a wooden post with a few long white horse hairs caught on a nail, a heap of horse droppings and spilled oats at its foot. A cart wheel leaning at the lower left. Unreadable pencil squiggles only, no words.
```
- **꼭 보여야 할 것**: 왼쪽 구유와 수북이 흘린 건초 · 오른쪽 아래 돼지우리 쪽을 본 착유 의자와 엎어진 우유 통 · 맨 오른쪽 기둥의 흰 말털과 말똥

## CASE 03 · 백난초 사건 (1935, 경성 종로 3정목 뒤 수남골 (가상 골목))

- 사건 파일: `cases/c03-gyeongseong-1930s.js` · 이미지 12장 · 난이도 ★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Colonial-era Gyeongseong (Seoul), autumn 1935. Newspaper pictures look like 1930s Korean newspaper halftone photographs on cheap yellowed newsprint: coarse dot screen, heavy black ink, slight misregistration, faded contrast. Police photographs look like grainy silver gelatin prints with soft vignetting. Tiled-roof hanok shopfronts, narrow dirt alleys, electric poles, trams, paper-covered lattice doors. People only as silhouettes, from behind or blurred. No faces, no blood, no bodies, no readable text or signage, no real brands.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c03/cover — 기록실 폴더 표지 — 증거물 꼬리표가 달린 1930년대 진공관 라디오와 전보 뢰신지
- 저장 경로: `img/c03/cover.webp` · 비율: 4:3
```
A 1930s wooden cathedral-style vacuum-tube radio with a cloth speaker grille and a small lit tuning dial, standing on a low lacquered table in a Korean hanok room at night, a yellow paper evidence tag tied to its knob with string, a few blank telegram forms and a folded newspaper beside it, single warm electric bulb, deep shadows.
```

### c03/n_jodk — 11월 4일 자 편성표 사진 — 정동 경성방송국 안테나 철탑
- 저장 경로: `img/c03/n_jodk.webp` · 비율: 4:3
```
A modest two-storey 1930s radio broadcasting station building on a hillside in Seoul with two tall steel lattice antenna towers and a long wire strung between them, bare autumn trees, seen from a distance, overcast sky.
```

### c03/n_singer — 10월 20일 자 학예면 — 마이크 앞에 선 가수 (뒷모습)
- 저장 경로: `img/c03/n_singer.webp` · 비율: 4:3
```
A young woman singer in a 1930s modern-style dress with a short permed bob, seen from behind, standing before a large ribbon microphone on a tall stand in a small draped radio studio, a studio window glowing in the background.
```

### c03/n_boheol — 광고면 — 보춘당 보혈환 약 봉지
- 저장 경로: `img/c03/n_boheol.webp` · 비율: 4:3
```
Advertisement-style halftone of a paper packet of traditional Korean herbal pills beside a small ceramic medicine jar and scattered dried roots on a wooden tray, plain background, no lettering on the packet.
```

### c03/p_shop — 현장 사진 — 수남골에서 본 보춘당 앞
- 저장 경로: `img/c03/p_shop.webp` · 비율: 4:3
```
Early morning police photograph of a small traditional Korean herbal medicine shop in a narrow alley off Jongno, 1935: tiled roof, wooden shutter boards stacked by the door, paper lattice doors, a blank wooden signboard, a neighbouring tailor shop sharing the wall, dirt lane, no people.
```

### c03/p_radio — 현장 사진 — 안방의 라디오 수신기
- 저장 경로: `img/c03/p_radio.webp` · 비율: 4:3
```
Police photograph of the same 1930s wooden cathedral-style vacuum-tube radio as on the folder cover, left switched on with its small tuning dial glowing warm, on a low table in a Korean ondol room, lattice paper doors behind, a floor cushion pushed aside, a cold brass ashtray, flat flash lighting, nobody in the frame.
```
- **꼭 보여야 할 것**: 표지와 같은 모양의 라디오, 다이얼 불이 켜진 채 (스위치가 켜져 있었다)

### c03/p_safe — 현장 사진 — 열린 안방 금고
- 저장 경로: `img/c03/p_safe.webp` · 비율: 4:3
```
Police photograph of a small old iron safe standing in the corner of a Korean room with its heavy door swung open, empty shelves inside, a scatter of loose papers on the floor mat, harsh flash.
```

### c03/p_well — 현장 사진 — 두 집이 같이 쓰는 뒷마당 우물
- 저장 경로: `img/c03/p_well.webp` · 비율: 4:3
```
Police photograph of a small stone well with a wooden frame and a wet wooden bucket on a rope in a cramped shared backyard between two hanok shops, two back doors facing each other, a brushwood fence behind, damp ground, grey morning light.
```

### c03/ph_anbang — 정밀 관찰 — 시신을 옮긴 뒤의 보춘당 안방 전경
- 저장 경로: `img/c03/ph_anbang.webp` · 비율: 3:2
```
A grainy sepia-toned silver gelatin police photograph from 1935: the record photograph of a small Korean ondol bedroom in the back of a herbal medicine shop, taken the morning after a death from the doorway, one wide view of the whole room, the body already removed, nobody in the frame, yellow oiled-paper floor. Left third: a paper lattice sliding back door slid open a third, and through the gap a cramped back yard in grey daylight with a small round stone well, a wooden crossbar frame and a wooden bucket on a rope, and across the yard the closed wooden back door of the neighbouring house. Center foreground on the floor: a flat square silk floor cushion lying a little askew in front of a low dark lacquered table. On the table, center-right: the same 1930s wooden cathedral-style vacuum-tube radio as on the folder cover, its small round tuning dial still lit and glowing, and beside it a round brass ashtray full of ash and cigarette ends. Back wall center: a low dark wooden chest with brass fittings with only one white porcelain jar on top, nothing else. Right corner: a small black iron safe with its heavy door swung wide open to the right, top shelf empty, a gold pocket watch with chain, a small round wooden seal box and a thin bankbook on the middle shelf, a few coins at the bottom. Heavy grain, sepia toning, dark vignetting, worn pale border, flat harsh flash.
```
- **꼭 보여야 할 것**: 왼쪽 열린 미닫이 너머 우물(나무 틀·두레박)과 옆집 뒷문 · 가운데 앞 방석 · 상 위 라디오 (다이얼 불 켜짐) · 라디오 옆 재가 담긴 놋쇠 재떨이 · 뒤쪽 반닫이 위엔 백자 항아리 하나뿐 (축음기·레코드판 없음) · 오른쪽 구석 열린 금고: 위 칸 빔, 가운데 칸 회중시계·인감 함·통장, 아래 동전 · 사람·시신·글자 없음

### c03/b_sewing — 압수 장부 — 전당포 선반의 재봉틀
- 저장 경로: `img/c03/b_sewing.webp` · 비율: 4:3
```
A black cast-iron treadle sewing machine head with gold-painted decoration (no brand name) on a shelf in a 1930s pawnshop storeroom, a paper pawn tag tied to its handwheel, other pawned goods blurred behind, dim window light.
```

### c03/b_cafe — 압수 장부 — 본정 카페 흑조 안
- 저장 경로: `img/c03/b_cafe.webp` · 비율: 4:3
```
Interior of a small 1930s Seoul cafe at night: bentwood chairs, round marble tables with beer bottles, frosted glass lamps, a gramophone on a side table, patrons only as dark silhouettes in the background, smoky warm light.
```

### c03/map — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c03/map.webp` · 비율: 4:3
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A 1935 Keijo (colonial Seoul) police site sketch drawn in brush-pen ink and red ink on thin ruled Japanese government paper, top-down. Across the top a main street with a small red dot for the tram stop at the upper left. A narrow alley runs across the middle from the left. Above the alley at the right a large inn building. Below the alley two joined shop-houses side by side: a herbal medicine shop on the left and a tailor shop on the right; inside them two small back rooms next to each other, each with a small red mark at its back door, and a black bar for a shutter on the tailor shop roof line. Behind them a back yard with a round well at the lower left of centre. A dotted night-watchman path runs across the very bottom. No words, no letters, no numbers.
```
- **꼭 보여야 할 것**: 위쪽 큰길과 왼쪽 위 붉은 점 (전차 정류장) · 가운데 골목 · 오른쪽 위 여관 · 아래 나란한 두 가게와 안쪽 두 방 · 두 방 뒷문의 붉은 표시 · 뒷마당 우물 · 맨 아래 점선 샛길 · 글자 없음

## CASE 04 · 빗속의 흰 오토바이 (1968, 도쿄도 미즈오시 (가상 지명))

- 사건 파일: `cases/c04-tokyo-1968.js` · 이미지 15장 · 난이도 ★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Late-1960s Japanese press and police evidence photography, Tokyo suburbs in the rainy season of 1968: black-and-white 35mm Tri-X film, pushed grain, slightly soft focus, flat overcast light, wet asphalt sheen, muted grey tonality; evidence-card shots on a plain board with a small ruler, occasionally as faded early color prints with a cyan shift. Showa-era details only. No readable text, no logos, no recognizable faces.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c04/l3_back — 협박장 (3) 봉투 뒷면 — 귀퉁이의 흰 도료
- 저장 경로: `img/c04/l3_back.webp` · 비율: 4:3
```
Late-1960s black-and-white Tri-X police evidence photograph on a plain grey board: the BACK of a plain white envelope, flap side up, with no writing on it; at the lower-right corner a small smear of thick white road-marking paint about 5 mm wide, with tiny glass beads glinting in it; a small steel ruler below and a pair of steel tweezers beside it. Flat overcast light, grain.
```
- **꼭 보여야 할 것**: 봉투 뒷면 (덮개 쪽, 글씨 없음) · 오른쪽 아래 귀퉁이 흰 도료 얼룩 (작은 유리알) · 자와 핀셋

### c04/coat — 유류품 No.17·18 — 비닐 우비와 헌팅캡
- 저장 경로: `img/c04/coat.webp` · 비율: 4:3
```
Late-1960s black-and-white Tri-X police evidence-card photograph on a plain grey board with a small ruler: a crumpled clear vinyl men's raincoat laid out flat, one cuff torn open, and beside it a grey wool hunting cap turned inside out, showing the spot inside where the maker's label has been cut away, leaving loose stitch holes; two blank evidence tags. Flat light, grain.
```
- **꼭 보여야 할 것**: 투명 비닐 우비 (소매 끝 찢어짐) · 뒤집은 회색 모직 헌팅캡 · 모자 안쪽 상표 떼어 낸 자리 (실밥 구멍) · 빈 증거 꼬리표

### c04/cover — 기록실 폴더 표지 — 빗속에 버려진 흰 오토바이
- 저장 경로: `img/c04/cover.webp` · 비율: 4:3
```
A white-painted 250cc motorcycle left alone on a narrow wet road beside a tall grey concrete wall, heavy rainy-season drizzle, a small acrylic windshield on the handlebars, a wooden box on the rear rack, puddles reflecting an overcast sky, no people, documentary press-photo framing from across the road.
```

### c04/bike — 유류품 카드 No.1 — 붓으로 흰색 덧칠한 가짜 백바이 (증거 사진)
- 저장 경로: `img/c04/bike.webp` · 비율: 4:3
```
Police evidence photograph of a 1960s 250cc two-cylinder motorcycle crudely hand-painted white with visible brush strokes, dark green original paint peeking out under the fender, a small clear acrylic windshield, an empty wooden box strapped to the rear rack, parked against a plain grey wall in a police garage, a scale ruler on the floor, flat flash lighting. The dark green original paint under the white brush strokes must stay clearly visible: make this a faded early colour print, or hand-tint only that green.
```
- **꼭 보여야 할 것**: 흰 붓칠 사이로 보이는 원래 색(암녹색). 흑백으로 뽑으면 이 단서가 사라진다.

### c04/montage — 신문에 실린 몽타주 사진 (특정 인물 아님)
- 저장 경로: `img/c04/montage.webp` · 비율: 3:4
```
A 1960s police photo-composite portrait printed in a newspaper: a generic young man in a white open-face helmet and black leather jacket, face assembled from mismatched photo fragments with faint seams, coarse halftone dots, flat grey tones, deliberately generic features that resemble no real person. Make the composite obvious: eyes, nose and mouth come from three different photos that do not match in scale or tone, with visible cut lines, and the whole print is coarse, blurry newspaper halftone on yellowed newsprint rather than a clean photo.
```
- 주의: 실존 인물(특히 실제 사건 몽타주의 얼굴)을 닮지 않게. 여러 얼굴을 조합한 듯 어색하게.

### c04/scene — 실황조사서 — 비 오는 정수장 담장길 현장
- 저장 경로: `img/c04/scene.webp` · 비율: 16:9
```
A long narrow single-lane road running beside a tall featureless concrete wall of a water purification plant, open vegetable fields on the other side, steady rain, grey sky, a few police officers in raincoats far in the distance measuring the road, 1968 Tokyo suburb, wide documentary shot. The plant wall runs along the LEFT side of the road, the fields on the right.
```
- **꼭 보여야 할 것**: 정수장 담은 길 왼쪽 (본문 캡션: 왼쪽이 정수장 담)

### c04/wind — 유류품 카드 No.2 — 가격표 스티커를 긁어낸 바람막이
- 저장 경로: `img/c04/wind.webp` · 비율: 4:3
```
Evidence photograph of a clear acrylic motorcycle windshield with two metal clamps lying on a grey evidence board, a scraped-off remnant of a small paper price sticker on its lower corner, raking light showing faint scratches, a small scale ruler beside it.
```

### c04/flare — 유류품 카드 No.3 — 타고 남은 도로용 발연통
- 저장 경로: `img/c04/flare.webp` · 비율: 4:3
```
Evidence photograph of a burnt-out red road emergency flare cylinder, blackened at one end, rain-soaked cardboard casing, lying on a grey evidence board next to a small ruler, even overhead lighting, no readable labels.
```

### c04/matchbox — 유류품 카드 No.41 — 다방 성냥갑
- 저장 경로: `img/c04/matchbox.webp` · 비율: 4:3
```
Evidence photograph of a small half-wet 1960s Japanese coffee-shop promotional matchbox with a simple decorative angel motif (no readable text), a few pencil marks on the back, lying on a grey evidence board beside a ruler.
```

### c04/boxes — 유류품 카드 No.113~115 — 빈 두랄루민 현금 상자 3개
- 저장 경로: `img/c04/boxes.webp` · 비율: 4:3
```
Three empty dented duralumin cash-transport cases with their clasps sawn off, sitting open in the cargo area of a dusty navy-blue 1960s light van, bundled old newspapers and a single cotton work glove beside them, harsh flash, police evidence photo.
```

### c04/letter — 협박장 봉투 — 자를 대고 쓴 가타카나 (글자는 흐리게)
- 저장 경로: `img/c04/letter.webp` · 비율: 4:3
```
Close-up of a plain 1960s Japanese envelope on a police desk, the address written in angular stencil-like katakana strokes that are illegible and blurred, a 15-yen postage stamp with a round postmark, one small white paint speck on the back corner, tweezers beside it.
```
- 주의: 글자는 읽을 수 없게 흐릿하게.

### c04/siteboard — 사카에초 공사 현장 안내판과 교통정리 깃발
- 저장 경로: `img/c04/siteboard.webp` · 비율: 4:3
```
A white roadside construction information board at a street intersection under grey sky, 1968 Tokyo suburb, a small wooden prefab site office and a tiny post office building beside it, a yellow signal flag leaning against a barricade, orange traffic cones, trenches with water pipes, the board text illegible.
```

### c04/kurotaki — 구로타키 신사 뒤 숲길에 버려진 수송차
- 저장 경로: `img/c04/kurotaki.webp` · 비율: 4:3
```
A black four-door 1960s sedan abandoned on a muddy forest path behind a small Shinto shrine, tall cedar trees, rain dripping, doors left ajar, a transparent plastic raincoat crumpled on the ground nearby, two plainclothes detectives in the distance, no faces visible.
```

### c04/bikephoto — 정밀 관찰 사진
- 저장 경로: `img/c04/bikephoto.webp` · 비율: 16:10
```
Police evidence photograph of a late-1960s Japanese 250cc two-cylinder road motorcycle (a full-size bike with a separate fuel tank between the knees, twin exhaust pipes, a flat dual seat and a proper tubular frame; NOT a step-through scooter, NOT a Cub-style underbone moped) standing side-on in front of a plain garage wall: it has been hastily brush-painted white by hand, like a police patrol bike, visible brush strokes, while the inner curve of the front mudguard still shows the original dark green paint. A wooden box is strapped to the rear rack at the upper left of the bike; under its white paint, in raking light, the ghost of large stencil strokes shows faintly (unreadable). At the lower corner of the windscreen at the upper right, a scraped-off price sticker leaves torn paper fibres. Hardened white paint drips hang under the rear mudguard at the lower left. The frame and engine number plate area in the lower middle has been filed flat with even file marks. A folding ruler on the floor and a blank evidence card.
```
- **꼭 보여야 할 것**: 붓으로 흰 칠한 오토바이 · 왼쪽 위 짐받이 나무 상자 (칠 밑으로 비치는 획, 읽히지 않게) · 오른쪽 위 바람막이 아래 긁어낸 스티커 · 오른쪽 가운데 앞 흙받이 안쪽 암녹색 · 왼쪽 아래 흰 칠 방울 · 가운데 아래 줄로 간 번호 자리

### c04/map — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c04/map.webp` · 비율: 3:2
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A detective's hand-drawn map of a Tokyo suburb in 1968, pencil and coloured pencil on pale graph paper, top-down. A small bank building at the far left, upper middle. A road runs from the bank across to the right. In the lower middle a large pale-blue rectangle for a water purification plant, with a long walled road running along its north side; that walled road is traced in red. A small construction site at the top left of centre with a short side road. A round clump of green trees for a shrine at the right of centre. A block of public housing at the top right, a factory building at the bottom right. No words, no letters.
```
- **꼭 보여야 할 것**: 왼쪽 은행 · 아래 가운데 큰 정수장 (연한 파랑)과 북쪽 담장길을 따라 붉은 선 · 위쪽 공사 현장 · 가운데 오른쪽 신사 숲 · 오른쪽 위 공영주택 · 글자 없음

## CASE 05 · 모래시계의 편지 (1968–1969, 캘리포니아 카브릴로 만 연안 (가상 지명))

- 사건 파일: `cases/c05-westcoast-1969.js` · 이미지 19장 · 난이도 ★★★★
- **혐오감 주의 사건 (빨간 별)**: 폴더 표지에는 게임이 「혐오감 주의」 스티커를 붙이고 흐리게 처리한다. 🔞 그림은 흐리게 가려진 채 나오고 눌러야 보인다. **수위** — 범행 흔적은 진하게: 벽의 비산흔, 바닥의 낙하흔, 닦아 낸 호 모양 자국, 줄눈·배수구에 스민 피, 피가 밴 포대·봉투, 루미놀 반응. 시신은 천·방수포·포대·봉투에 가려진 채로, 손·아래팔·발, 비닐 너머 비치는 팔다리 윤곽, 매듭에 걸린 머리카락 정도까지. 절단면·장기·상처·죽은 사람의 얼굴은 넣지 않는다. 생성 AI 가 거절하면 한 단계 낮춰(예: 손 → 비닐 너머 윤곽) 다시 만들고 저장한다.
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
1969 American newspaper wire photo and police file photography, Northern California coast: black-and-white 35mm Tri-X, heavy grain, harsh on-camera flash at night, coastal fog and sodium streetlight glow, halftone dot texture when reproduced in the newspaper, late-1960s cars, phone booths and street furniture without brand logos. Police scene photographs may show dark dried blood traces (fine spatter on upholstery, pooled stains soaked into seats, smeared palm marks on doors, drops on gravel), shattered safety glass and forms completely covered by grey blankets. No wounds, no exposed bodies, no recognizable faces, no weapons, no readable text.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c05/cover — 기록실 폴더 표지 — 편집국 책상 위의 봉투 더미와 모래시계
- 저장 경로: `img/c05/cover.webp` · 비율: 4:3
```
Night-time newsroom desk under a single green-shaded desk lamp: a small pile of opened plain white envelopes with 6-cent stamps, one stamp glued upside down, and round postmarks, a manual typewriter at the edge, a brass sand hourglass standing beside the letters, cigarette smoke, 1969 American newspaper city desk, no readable text.
```

### c05/letter1 — 편지 (1) — 파란 볼펜 대문자 편지와 봉투 (글자 흐리게)
- 저장 경로: `img/c05/letter1.webp` · 비율: 4:3
```
Photostat copy of a one-page handwritten letter in blue ballpoint block capitals, completely illegible and blurred, with its envelope beside it showing a 6-cent stamp and a round postmark, lying on a grey police evidence table, a small hand-drawn hourglass shape at the bottom of the letter, harsh overhead light. The ballpoint ink must read as blue: a colour photostat, or hand-tint only the ink blue.
```
- **꼭 보여야 할 것**: 파란 볼펜 글씨 (글자는 여전히 읽히지 않게)
- 주의: 글자는 읽을 수 없게.

### c05/typed — 편지 (3) — 타자로 친 가짜 편지
- 저장 경로: `img/c05/typed.webp` · 비율: 4:3
```
Close-up of a typewritten letter on cheap paper, the typed lines blurred and unreadable, some letters faintly broken, a clumsy pen-drawn hourglass at the bottom with uneven triangles, evidence tag string in the corner, flash photo.
```

### c05/sketch — 생존자 진술로 만든 몽타주 (특정 인물 아님)
- 저장 경로: `img/c05/sketch.webp` · 비율: 3:4
```
A 1969 police artist composite pencil sketch of a generic man around thirty with short hair and heavy-rimmed glasses, dark work jacket, frontal view, simple shading on off-white paper, printed in a newspaper with coarse halftone, deliberately generic features that resemble no real person.
```
- 주의: 실존 인물(실제 사건의 몽타주 포함)을 닮지 않게.

### c05/masonhill — 메이슨 힐 전망대 주차장 (사건 이튿날 아침, 아직 서 있는 피해 차량) 🔞 열람 주의
- 저장 경로: `img/c05/masonhill.webp` · 비율: 16:9
```
A gravel lookout parking area on a coastal hill in the grey morning fog after a night shooting: the early-1960s sedan of the two victims still parked against a low wooden guard rail, its driver window half lowered, a grey blanket thrown over the windshield so nothing inside can be seen, small numbered evidence markers on the gravel within a metre of the driver door, dark dried stains on the gravel and running down the lower edge of the door, one deputy standing far off with his back turned, the bay faintly visible below, 1968 Northern California newspaper photo, desolate and quiet.
```
- **꼭 보여야 할 것**: 반쯤 내린 운전석 창 · 운전석 문 옆 자갈 위 번호표와 마른 얼룩

### c05/cedar — 시더 크릭 트레일 주차장 (다음 날 아침, 줄을 둘러친 피해 차량) 🔞 열람 주의
- 저장 경로: `img/c05/cedar.webp` · 비율: 16:9
```
A small dirt-and-gravel trailhead parking lot among redwood trees at dawn, mist between the trunks. Inside a rope cordon stands a 1960s two-door sedan: its passenger-side window smashed out, only jagged glass edges left in the frame, glass crumbs glinting on the ground; a dark smeared palm print on the rear fender and a dark patch soaked into the gravel about six feet behind the passenger-side rear wheel; small numbered evidence markers in a half-circle beside the passenger door. A police sawhorse barricade, a wooden trail sign with illegible text, a distant patrol car, 1969 Northern California.
```
- **꼭 보여야 할 것**: 조수석 창이 깨진 차 · 뒤 펜더의 손바닥 자국과 조수석 뒤쪽 자갈의 짙은 얼룩 · 조수석 옆 반원 모양 번호표

### c05/mh_car — 검시 보고서 첨부 — 메이슨 힐 현장, 앞좌석의 두 사람 (담요로 덮음) 🔞 열람 주의
- 저장 경로: `img/c05/mh_car.webp` · 비율: 4:3
```
Police flash photograph at night, December 1968: an early-1960s sedan parked at the edge of a gravel lookout lot, seen from the front-left corner, black night and fog beyond the reach of the flash. The driver window is half lowered. Through the windshield two human forms sit slumped in the front seats, each completely covered by a grey wool blanket, nothing of the bodies visible but the blanket shapes. The radio dial glows faintly on the dashboard. Fine dark spatter on the inside of the driver window glass and a dark run down the outer door sill; small numbered evidence markers stand on the gravel beside the driver door where a few brass casings lie. No faces, no wounds, no weapons, no readable text.
```
- **꼭 보여야 할 것**: 반쯤 내린 운전석 창 · 담요로 덮인 앞좌석의 두 형체 · 운전석 문 옆 자갈 위 번호표 · 계기판의 라디오 불빛

### c05/cedar_car — 감식 사진 — 깨진 조수석 창 너머 차 안 (섬광 촬영) 🔞 열람 주의
- 저장 경로: `img/c05/cedar_car.webp` · 비율: 4:3
```
Police flash photograph at night, May 1969, taken from outside the passenger side of an early-1960s two-door sedan, looking in through the smashed-out passenger window; only jagged edges of safety glass remain in the frame. Inside: the empty bench seat glittering with crumbs of glass, dozens of small dark spatter dots across the passenger seat back, the headrest and the pale headliner, a dark pool soaked into the passenger seat cushion, and on the far side dark smeared palm marks on the inside driver door handle and window frame. No people, no bodies, no weapons, no readable text.
```
- **꼭 보여야 할 것**: 창틀에 가장자리만 남은 조수석 창 · 좌석 위 유리 알갱이 · 등받이와 천장의 작은 비산흔 수십 점 · 시트에 스민 고인 얼룩 · 건너편 운전석 문 손잡이의 손자국

### c05/payphone — 도크 스트리트 주유소 옆 공중전화 — 줄에 매달린 수화기
- 저장 경로: `img/c05/payphone.webp` · 비율: 3:4
```
A glass-panelled roadside telephone booth next to a gas station at night, its pumps dark but a coffee vending machine glowing under the canopy, the receiver hanging down on its metal cord, a sodium streetlight glowing in fog, across the street the lit loading bay of a newspaper distribution warehouse with bundled papers, 1969, harsh police flash, no readable signs.
```

### c05/truck — 쿠리어 배송 트럭 (신문 사고 사진)
- 저장 경로: `img/c05/truck.webp` · 비율: 16:9
```
A late-1960s boxy newspaper delivery truck with bundles of Sunday papers stacked in the open rear door, parked at a warehouse loading dock at night under bare bulbs, a driver seen only from behind in a work jacket, no logos or readable lettering, newspaper halftone reproduction.
```

### c05/lighthouse — 그레이록 등대길 잠복 (8월 새벽)
- 저장 경로: `img/c05/lighthouse.webp` · 비율: 16:9
```
A coastal road leading to a small white lighthouse before dawn, thick fog, the lighthouse beam cutting through it, two unmarked police sedans parked dark on the shoulder, a pair of distant headlights of a delivery truck coming along the road, 1969 Northern California.
```

### c05/depot — 도크 스트리트 배송 창고의 토요일 밤
- 저장 경로: `img/c05/depot.webp` · 비율: 16:9
```
A newspaper distribution warehouse on a waterfront street late on a Saturday night, three loading bays lit with bare bulbs, workers in silhouette stacking tied bundles of thick Sunday newspapers onto trucks, wet pavement, 1969, grainy press photo.
```

### c05/cipherimg — 편지 (2) 둘째 장 — 파란 볼펜으로 그린 기호 (사본)
- 저장 경로: `img/c05/cipherimg.webp` · 비율: 4:3
```
A single sheet of cheap white letter paper, folded in quarters and flattened, photographed from above on a grey board: six uneven lines of small geometric symbols hand-drawn in blue ballpoint (half-filled circles, crossed circles, triangles up and down, diagonal crosses, diamonds, crosshairs, bow-ties, a squared cross, an hourglass at the end), no letters or readable words. This picture was rendered straight from the cipher text in the letter; do not regenerate it.
```
- **꼭 보여야 할 것**: 편지 속 암호문과 같은 기호 · 같은 순서 (암호문에서 바로 그린 그림 — 새로 생성하지 않는다)

### c05/ph_haley — 정밀 관찰 사진
- 저장 경로: `img/c05/ph_haley.webp` · 비율: 3:2
```
Black-and-white 35mm police file photograph, Kodak Tri-X, heavy grain, taken before sunrise on a foggy Sunday in late August 1969 in a tiny Northern California coastal village, eye level from the far side of a quiet empty street. Centre: a small single-storey clapboard post office, three concrete steps up to a closed glass-panelled double door with its roller blinds pulled all the way down, a bare flagpole with no flag. Left of centre, at the foot of the steps: a 1960s curbside mail collection box with a rounded top on four short legs, a pull-down slot and a small blank metal plate screwed on just below the slot; immediately to its right, almost touching, a coin-operated newspaper vending box of the same height with a thick stack of folded Sunday papers behind its glass. On the sidewalk at the foot of the newspaper box, two short pieces of cut white twine and a crumpled wrapper sheet. Right: an early-1960s sedan parked in front of the wooden house next door, its windshield and roof evenly beaded with dew, untouched, no badge on the grille. Left edge: a wooden utility pole with a streetlight still glowing; fog over the sea and rocks beyond, no sun in the sky. No people, no readable text, no logos or emblems.
```
- **꼭 보여야 할 것**: 왼쪽 가운데 우체통 (투입구 밑 쇠판, 글자 없음) · 바로 오른쪽에 붙어 선 신문함 (유리 너머 일요일판) · 신문함 발치의 잘린 노끈 두 가닥과 겉종이 · 가운데 블라인드 내린 우체국 유리문 · 오른쪽 이슬 앉은 승용차 (와이퍼 자국 없음) · 사람 없음 · 해 없음 (서쪽 바다)

### c05/env_ref — 대조 감정 시료
- 저장 경로: `img/c05/env_ref.webp` · 비율: 16:9
```
Evidence photograph on a grey board, 1969: on the left a plain white envelope, front side, addressed in blue ballpoint block capitals (the address itself blurred and unreadable), a postage stamp at the upper right glued UPSIDE DOWN (its picture clearly inverted), a round postmark with wavy cancel lines beside it; the envelope bulges. On the right the letter sheet taken out and opened, showing its crease pattern: folded three times across and then once down the middle. Flat light, grain.
```
- **꼭 보여야 할 것**: 파란 볼펜 대문자 (읽히지 않게) · 오른쪽 위 거꾸로 붙은 우표 · 편지지 접힌 자국 가로 세 번 + 세로 한 번 · 불룩한 봉투

### c05/env_typed — 대조 감정 시료
- 저장 경로: `img/c05/env_typed.webp` · 비율: 16:9
```
Evidence photograph on a grey board, 1969: on the left a plain white envelope, front side, its address TYPEWRITTEN (unreadable), the postage stamp at the upper right glued upright and straight, a round postmark beside it; the envelope lies flat. On the right the letter sheet opened, creased by only two folds across. Flat light, grain.
```
- **꼭 보여야 할 것**: 타자로 친 주소 (읽히지 않게) · 똑바로 붙은 우표 · 편지지 가로로 두 번만 접은 자국

### c05/env_star — 대조 감정 시료
- 저장 경로: `img/c05/env_star.webp` · 비율: 16:9
```
Evidence photograph on a grey board, 1969: on the left a plain white envelope, front side, addressed in blue ballpoint block capitals (unreadable), the postage stamp at the upper right glued upright and straight, a round postmark beside it; the envelope bulges. On the right the letter sheet opened, folded three times across and once down the middle. Flat light, grain.
```
- **꼭 보여야 할 것**: 파란 볼펜 대문자 (읽히지 않게) · 똑바로 붙은 우표 · 편지지 가로 세 번 + 세로 한 번

### c05/env_four — 대조 감정 시료
- 저장 경로: `img/c05/env_four.webp` · 비율: 16:9
```
Evidence photograph on a grey board, 1969: on the left a plain white envelope, front side, addressed in blue ballpoint block capitals (unreadable), the postage stamp at the upper right glued UPSIDE DOWN (its picture clearly inverted), a round postmark beside it; the envelope bulges. On the right the letter sheet opened, folded three times across and once down the middle. Flat light, grain. Same kind of envelope and hand as the reference letter.
```
- **꼭 보여야 할 것**: 파란 볼펜 대문자 (읽히지 않게) · 오른쪽 위 거꾸로 붙은 우표 · 편지지 가로 세 번 + 세로 한 번 · 불룩한 봉투

### c05/env_sheriff — 대조 감정 시료
- 저장 경로: `img/c05/env_sheriff.webp` · 비율: 16:9
```
Evidence photograph on a grey board, 1969: on the left a plain white envelope, front side, addressed in grey PENCIL block capitals (unreadable), the postage stamp at the upper right glued UPSIDE DOWN (its picture clearly inverted), a round postmark beside it. On the right the letter sheet opened flat, showing exactly three horizontal creases that divide the sheet into four equal bands, and no vertical crease at all. Flat light, grain.
```
- **꼭 보여야 할 것**: 연필 대문자 (읽히지 않게) · 거꾸로 붙은 우표 · 편지지 가로 세 번만 (세로 접힘 없음)

## CASE 06 · 크비트달의 여인 (1969, 노르웨이 서해안 헬레순 (가상 지명))

- 사건 파일: `cases/c06-norway-1970.js` · 이미지 15장 · 난이도 ★★★★★
- **혐오감 주의 사건 (빨간 별)**: 폴더 표지에는 게임이 「혐오감 주의」 스티커를 붙이고 흐리게 처리한다. 🔞 그림은 흐리게 가려진 채 나오고 눌러야 보인다. **수위** — 범행 흔적은 진하게: 벽의 비산흔, 바닥의 낙하흔, 닦아 낸 호 모양 자국, 줄눈·배수구에 스민 피, 피가 밴 포대·봉투, 루미놀 반응. 시신은 천·방수포·포대·봉투에 가려진 채로, 손·아래팔·발, 비닐 너머 비치는 팔다리 윤곽, 매듭에 걸린 머리카락 정도까지. 절단면·장기·상처·죽은 사람의 얼굴은 넣지 않는다. 생성 AI 가 거절하면 한 단계 낮춰(예: 손 → 비닐 너머 윤곽) 다시 만들고 저장한다.
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
1969 Norwegian police and press photography on 35mm film: Tri-X style black-and-white grain for police documentation, faded early colour film with a cool blue-green cast for everything else; overcast west-coast light, wet rock, heather and harbour mist. Documentary and quiet. No readable text, no faces. Graphic content is limited to fire traces and covered remains: heather burned down to black ash, soot-streaked rock, charred and melted personal belongings, and a body kept fully covered under a grey tarp or white sheet with only its outline and soot seeping through the cloth: no burned skin or flesh, no wounds, no faces.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c06/bags_table — 정밀 관찰 사진
- 저장 경로: `img/c06/bags_table.webp` · 비율: 4:3
```
Top-down police evidence photograph from 1969: the contents of two suitcases laid out in three neat rows on a grey table, each object with a small blank paper tag, the two empty open suitcases along the top edge. Top row from left to right: three wigs (a black bob, a long chestnut one, a grey one pinned up), two pairs of glasses (horn-rimmed and wire-rimmed), a pair of 8x30 binoculars with a worn leather strap, a small 35mm camera, folded clothes (blouse, skirt, sweater) with small squares cut out at the collar where the labels were. Middle row: a palm-sized notebook, a folded tourist map, a brass hotel key tag with a key, a crumpled soap wrapper, an empty shoe box. Bottom row: two envelopes with banknotes, one train ticket. A ruler at the bottom edge.
```
- **꼭 보여야 할 것**: 세 줄 배열 — 위: 가발 셋·안경 둘·쌍안경·카메라·상표를 오려 낸 옷 / 가운데: 수첩·관광 지도·놋쇠 열쇠고리·구겨진 비누 포장지·빈 신발 상자 / 아래: 돈 봉투 둘·기차표

### c06/cover — 기록실 폴더 표지 — 증거물 꼬리표가 달린 가방 두 개
- 저장 경로: `img/c06/cover.webp` · 비율: 4:3
```
Police evidence photograph, 1969: two worn 1960s suitcases, one brown leather and one grey-blue, standing on a concrete floor under a cold overhead lamp, a paper left-luggage ticket tied to one handle and a manila evidence tag lying in front of them. Slightly soft focus, heavy 35mm black-and-white grain.
```

### c06/valley — 신문 10월 20일자 — 크비트달 등산로
- 저장 경로: `img/c06/valley.webp` · 비율: 4:3
```
Newspaper photograph of a remote rocky valley above a small Norwegian west-coast town in late October 1969: a narrow hiking path winding up between boulders, heather and a few bare birches, low cloud on the ridges, wet stone. On the right, below a steep boulder slope some sixty metres off the path, a small dark scorched patch in the heather and a black soot streak on the rock above it, three tiny distant figures of policemen in long coats standing around it, one holding a folded grey tarp. Taken from far away, nothing at the patch itself can be made out. Coarse halftone newsprint look.
```
- **꼭 보여야 할 것**: 오른쪽 바위 비탈 아래 까맣게 탄 작은 자리와 바위의 그을음 · 그 둘레에 멀리 선 경찰 셋 (자리 안은 알아볼 수 없게)

### c06/thermos — 현장 유류품 1호 — 히스 덤불 속 보온병 뚜껑 컵
- 저장 경로: `img/c06/thermos.webp` · 비율: 4:3
```
Police close-up photograph of the screw-on cup lid of a 1960s vacuum flask lying in wet purple heather on a rocky Norwegian hillside, a dark coffee stain inside the cup, a blank evidence number card beside it. Overcast light, 35mm black-and-white film.
```

### c06/scene_hollow — 현장 사진 3호 — 바위 비탈 밑 불탄 자리 (방수포를 허리까지 걷은 시신). 잔혹 표현을 끄면 끝까지 덮은 판(scene_hollow_mild) 🔞 열람 주의
- 저장 경로: `img/c06/scene_hollow.webp` · 비율: 4:3
```
Black-and-white 1969 Norwegian police scene photograph on 35mm Tri-X, overcast afternoon after rain, wet rock: the foot of a steep grey boulder slope where a shallow hollow in the heather has burned. A ring about two metres across of heather burned down to black ash and stubble, singed brown tips beyond it, and on the rock face above a tongue of black soot rising to head height. In the middle of the ring a human form lies on its back, the grey canvas tarp folded back from the head end to about the hips: the exposed upper body burned black like charcoal, clothing burned to curled ash flakes, the surface cracked like burnt bark, both forearms raised stiffly in front of the chest with blackened clenched fists (the heat "boxer" pose), the head turned away toward the rock and crusted with ash so no face shows. Around it, each with a small blank white numbered card: the black wire skeleton of a burnt folding umbrella by the right shoulder, two small opaque 1960s polyethylene bottles (squat, white and brown, like household cleaner flasks, not clear water bottles) melted into shapeless blackened lumps, lying on the ash about half a metre beyond the foot end of the tarp and clearly separate from it, a charred matchbox wedged in a rock crack above the head. The muddy rubber boots of a policeman at the frame edge, raindrops beading on the tarp, heavy grain.
```
- **꼭 보여야 할 것**: 지름 2m쯤 까맣게 탄 히스 고리 · 바위 벽을 사람 키만큼 타고 오른 그을음 · 허리까지 걷은 방수포 · 까맣게 탄 윗몸과 가슴 앞에 들린 두 팔·쥔 주먹 (얼굴은 안 보임) · 번호표가 붙은 우산 뼈대(어깨 곁)·녹은 병 둘(발치)·성냥갑(머리 위 바위틈)
- 주의: 얼굴은 보이지 않게 (돌려 있거나 재에 덮이게). 알몸·성적인 것 없이. 흑백만.

### c06/autopsy_sheet — 시립병원 병리과 부검실 — 천을 허리까지 내린 탄 시신. 잔혹 표현을 끄면 끝까지 덮은 판(autopsy_sheet_mild) 🔞 열람 주의
- 저장 경로: `img/c06/autopsy_sheet.webp` · 비율: 4:3
```
Black-and-white 1969 photograph of a small Norwegian hospital pathology room: white tiled walls, a single enamel lamp hanging low over a steel autopsy table. On the table a body lies with the white sheet drawn down to the waist: the upper body charred black and cracked, the forearms rigidly raised in front of the chest and bent at the elbows with blackened clenched fists. A small folded white cloth lies over the face and head, grey with soot seeping through, so no face shows. Soot and ash have come off onto the sheet around the body. On a side tray a blank dental chart form showing only printed tooth outlines, a dental mirror and probe; a hanging scale and a folded stack of clean towels (no specimen jars, no organs anywhere in the room); a pathologist in a white coat seen from behind writing at a desk by a tall window. Cold daylight, grain.
```
- **꼭 보여야 할 것**: 허리까지 내린 천 · 까맣게 탄 윗몸과 가슴 앞에 들린 두 팔·쥔 주먹 · 얼굴을 덮은 작은 천에 밴 그을음 · 옆 쟁반의 치과 차트(치아 그림만)와 치경
- 주의: 얼굴은 작은 천으로 덮어 보이지 않게. 알몸·성적인 것 없이. 차트에 읽히는 글자 없이.

### c06/suitcases — 역 보관소 가방 두 개의 내용물
- 저장 경로: `img/c06/suitcases.webp` · 비율: 4:3
```
Two 1960s suitcases opened on a police table with their contents laid out for documentation: three wigs of different hair colours, plain-glass spectacles, neatly folded clothes with the labels cut out, small binoculars, a compact camera and a slim notebook. Flat fluorescent light, faded 35mm colour film.
```

### c06/touristmap — 관광 지도 — 연필 동그라미와 기호
- 저장 경로: `img/c06/touristmap.webp` · 비율: 4:3
```
A folded 1968 tourist map of a small Norwegian harbour town lying on a desk, two hand-drawn pencil circles on it, one at a harbour quay and one at a mountain trailhead, a short row of tiny pencil geometric symbols beside the second circle. All printed lettering blurred and illegible. Warm desk-lamp light.
```

### c06/harbor — 현상한 필름 3번 — 새벽 항구와 화물선
- 저장 경로: `img/c06/harbor.webp` · 비율: 4:3
```
Grainy 35mm photograph taken at dawn from a high hotel window: a small Norwegian harbour with a long quay, wooden warehouses and a single rusty coastal freighter moored, a few lights still on, mist on the water. Slightly underexposed, cool colour shift.
```

### c06/stern — 현상한 필름 7번 — 새 페인트 밑 옛 글자 자국이 보이는 고물
- 저장 경로: `img/c06/stern.webp` · 비율: 4:3
```
Close-up 35mm photograph of the stern of a rusty small cargo ship at a quay: freshly painted name letters on the dark hull, and beneath the new paint the faint raised outlines of older, different letters showing in low raking morning light. The two rows must be clearly visible as shapes: a short row of fresh white painted letters, and around and beneath it a longer row of older letter outlines standing out as raised ridges and paint edges in the raking light. Letter shapes only, blurred so no word can be read. Water reflections, cool muted colours.
```
- **꼭 보여야 할 것**: 새로 칠한 흰 글자 HAVØRN 과 아래 PANAMA (사진에 따로 그려 넣음) + 그 밑으로 도드라진 옛 글자 윤곽 (읽히지는 않게)

### c06/station — 신문 10월 23일자 — 역 수하물 보관소 창구
- 저장 경로: `img/c06/station.webp` · 비율: 4:3
```
Interior of a small Norwegian railway station left-luggage office in 1969: a wooden counter with a hinged hatch, shelves behind it holding suitcases and parcels with paper tags, a round wall clock, empty benches. Newspaper halftone photograph, no people.
```

### c06/regcard — 브뤼겐 호텔 외국인 숙박 신고서
- 저장 경로: `img/c06/regcard.webp` · 비율: 4:3
```
A 1960s hotel foreign-guest registration slip on a wooden reception counter, filled in with blue ballpoint handwriting that is blurred and unreadable, a brass room-key tag beside it. Close-up, shallow depth of field, warm lamp light.
```

### c06/hytte — 산장 방명록 — 능선 위의 크비트달 산장
- 저장 경로: `img/c06/hytte.webp` · 비율: 4:3
```
A small red-painted wooden mountain hut on a bare Norwegian ridge above a valley in late October 1969, low cloud, heather and grey rocks, a thin line of smoke from the chimney, no people. Faded 35mm colour film.
```

### c06/ship — 1968년 신문 — 폭풍 속 화물선 (흐린 사진)
- 저장 경로: `img/c06/ship.webp` · 비율: 4:3
```
1968 newspaper photograph of a small coastal cargo ship rolling in heavy North Sea waves at night, lit only by a trawler's searchlight, spray and black water, very grainy and blurred. No text.
```

### c06/fuel — 주유소 외상 장부 — 크비트달 길 주유소
- 저장 경로: `img/c06/fuel.webp` · 비율: 4:3
```
A small roadside petrol station on a rural Norwegian road in 1969: a white wooden building with a red canopy, two old fuel pumps, wet asphalt, mountains behind in low cloud. No logos, no readable signs.
```

## CASE 07 · 송월각 장부 (1971, 서울 서하구 버들개 (가상 지명))

- 사건 파일: `cases/c07-seoul-1970.js` · 이미지 14장 · 난이도 ★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
1971 Seoul in black-and-white: Tri-X 35mm police and press photography, coarse grain, harsh on-camera flash or dim tungsten light, slight motion blur, printed look with a coarse newspaper halftone dot screen and yellowed newsprint tones where it appears in a newspaper. Early-1970s Korean details: unpaved riverside embankment roads, willow trees, wooden utility poles, tile-roofed hanok and tin-roofed shacks, late-1960s four-door sedans with round headlights. No faces (backs, silhouettes or out-of-focus figures only), no readable text, no logos or emblems, no blood or injuries.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c07/cover — 기록실 폴더 표지 — 갱지 서류철 위에 놓인 흑백 현장 사진과 장부
- 저장 경로: `img/c07/cover.webp` · 비율: 4:3
```
Top-down photo of a stack of yellowed Korean police case files on a dark wooden desk, a faded black-and-white photograph of a dark 1960s sedan parked on a dirt riverside road clipped to the top file, an old hand-bound guest ledger with a cloth cover beside it, a red ink seal smudge, a brass paper clip, dim tungsten desk lamp light.
```

### c07/scene_map — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c07/scene_map.webp` · 비율: 4:3
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A 1971 Korean police scene sketch map drawn in pencil and red ink on thin yellowish paper, top-down. At the top left a three-way junction; a road runs down from it and joins a riverside road that runs left to right across the lower middle. Below the road an embankment and a grey-blue river band along the whole bottom. Above the road on the right a small house with a well beside it (a tobacco shop). On the road at the right, between two roadside trees, a black car shape with a small red X beside it. A short arrow along the road shows the distance from the junction. No words, no letters, no numbers.
```
- **꼭 보여야 할 것**: 왼쪽 위 삼거리 · 아래로 이어진 강변도로 · 맨 아래 둑과 강 · 오른쪽 우물집 · 오른쪽 나무 두 그루 사이 검은 차와 붉은 X · 글자 없음

### c07/photo_car — 현장 사진 1 — 둑길 버드나무 앞에 선 검정 승용차
- 저장 경로: `img/c07/photo_car.webp` · 비율: 4:3
```
Black-and-white police evidence photo at grey dawn: a dark late-1960s four-door sedan with round headlights parked on the edge of an unpaved riverside embankment road beside two bare willow trees, passenger window half rolled down, headlights off, flat grey river beyond the embankment, a blurred policeman in a long coat standing far off with his back turned, flash falloff and heavy grain.
```

### c07/photo_seat — 현장 사진 2 — 뒷좌석 발판의 담배꽁초 한 개
- 저장 경로: `img/c07/photo_seat.webp` · 비율: 4:3
```
Black-and-white close evidence photo inside the back seat footwell of a 1960s sedan: worn rubber floor mat, a single filtered cigarette butt lying on it, a hand-drawn white arrow on the print pointing at the butt, harsh direct flash, deep shadows under the seat, grainy.
```

### c07/ph_crown — 감식 사진 — 뒷문을 연 크라운, 오른쪽 뒤에서
- 저장 경로: `img/c07/ph_crown.webp` · 비율: 3:2
```
Black-and-white 35mm police forensic photograph, grey overcast October morning in 1971 Seoul, Tri-X grain, soft daylight plus on-camera flash. A black late-1960s four-door sedan parked at the edge of an unpaved dirt road, seen from its right rear three-quarter at chest height, the whole car in frame, nose at the left. The rear right door is swung wide open toward the camera: on its light grey vinyl inner panel, a few dark smudges of wet mud near the inside handle (no handprint). On the black ribbed rubber mat of the rear right footwell lies one single white filter cigarette butt. The front right window is lowered half way, glass intact. Both right tyres fully inflated. The rear licence plate is caked with dried dirt, unreadable. The river is behind the camera, no water visible. Beyond the road: dry fields and reeds, two wooden utility poles, and fifty metres away a small tin-roofed shack shop with a bare bulb under the eave and a box-shaped public telephone on its wall, above the car bonnet at the left. A bare willow at the left edge. No people, no faces, no text, no logos or emblems.
```
- **꼭 보여야 할 것**: 오른쪽 뒤 3/4 · 열린 오른쪽 뒷문 안쪽 손잡이 둘레의 진흙 자국 · 뒷좌석 오른쪽 발판의 흰 꽁초 하나 · 반쯤 내린 조수석 창 (유리 성함) · 바람 찬 바퀴 · 흙 덮인 뒤 번호판 (글자 없음) · 왼쪽 길 건너 판잣집 가게와 공중전화 · 강물 안 보임

### c07/handbag — 유류품 사진 — 검정 비닐 핸드백과 내용물
- 저장 경로: `img/c07/handbag.webp` · 비율: 4:3
```
Black-and-white evidence table photo, top-down: a small black vinyl handbag with a short strap, next to it a round compact mirror, a lipstick, a folded handkerchief, a thin cloth wallet, a folded paper packet of headache powder, a small pocket notebook with its last page torn out, and two old keys on a string, laid out in a row on grey paper with a small blank evidence card, flat flash, grain.
```

### c07/news_car — 신문 1보 사진 — 현장에 남은 승용차 (망점 인쇄)
- 저장 경로: `img/c07/news_car.webp` · 비율: 4:3
```
A 1971 Korean newspaper photograph printed with a coarse halftone dot screen on yellowed newsprint: a dark sedan standing alone on a dark unpaved road at night lit by a single flash, a few blurred onlookers in hats at the edge, heavy contrast, ink spread.
```

### c07/songwol_gate — 신문 사진 — 닫힌 요정 대문
- 저장 경로: `img/c07/songwol_gate.webp` · 비율: 4:3
```
Black-and-white newspaper photo of the closed wooden double gate of an upscale traditional Korean restaurant-house in 1970s Seoul: tiled hanok roof over the gate, high plastered walls, two unlit paper lanterns, a black sedan partly visible at the edge, overcast daylight, halftone dots.
```

### c07/ledger_page — 송월각 손님 장부 펼친 면 (글씨는 흐릿하게)
- 저장 경로: `img/c07/ledger_page.webp` · 비율: 4:3
```
Close photo of an open handwritten guest ledger from a 1970s Korean restaurant-house: thread-bound mulberry paper, faint blue ruled columns, neat brush-pen strokes that are blurred and illegible, one final line written in a thicker crooked pencil, a small red star-like mark in the margin, dim desk light, shallow depth of field.
```
- 주의: 글씨가 읽히지 않게. 마지막 줄만 다른 필체로.

### c07/switchboard — 송월각 교환실의 사설 교환대
- 저장 경로: `img/c07/switchboard.webp` · 비율: 4:3
```
Black-and-white photo of a small wooden 1970s private telephone switchboard in a dim back room of a Korean restaurant-house, rows of jacks and dangling patch cords, a desk lamp, a pencil and a ruled log sheet on the shelf, a young woman operator seen from behind wearing a headset, soft tungsten light, grain.
```

### c07/shop — 버들개 강변의 판잣집 담배가게 "우물집" — 공중전화와 흑백 TV
- 저장 경로: `img/c07/shop.webp` · 비율: 4:3
```
Night photo of a tiny tin-roofed roadside shack shop near a riverside embankment in 1971 Seoul outskirts: an open front window with cigarettes and candy on shelves, a boxy black-and-white television glowing inside, an old public payphone mounted on the outside wall by the door, one bare bulb, empty dirt road in front, grainy black and white.
```

### c07/tv — 신문 편성표 옆의 흑백 TV 월부 광고 그림
- 저장 경로: `img/c07/tv.webp` · 비율: 1:1
```
A 1971 Korean newspaper advertisement illustration printed in black ink: a boxy wooden-cabinet black-and-white television set on four splayed legs with rabbit-ear antenna and two round dials, simple line engraving with halftone shading, generic, no brand, no readable text.
```

### c07/seokcar — 대양흥업 차고의 검정 코로나 (1972년 봄)
- 저장 경로: `img/c07/seokcar.webp` · 비율: 4:3
```
Black-and-white photo inside a 1970s company garage in Seoul: a polished dark late-1960s luxury sedan being washed, a bucket and rag on the concrete floor, dried pale mud caked under the front bumper and wheel arches, a man in a work jacket seen from behind crouching by the wheel, window light, grain.
```

### c07/house — 솔밭동 전셋집 — 지붕 위 새 TV 안테나
- 저장 경로: `img/c07/house.webp` · 비율: 4:3
```
Black-and-white photo of a modest tile-roofed single-storey house in an early-1970s Seoul alley, cement wall and blue-painted iron gate, a brand-new television antenna mast standing out on the roof, laundry line, overcast spring day, a child's bicycle leaning on the wall, grainy.
```

## CASE 08 · 목소리의 지도 (1991, 서울 한울구 새터·가람 (가상 지명))

- 사건 파일: `cases/c08-seoul-1991.js` · 이미지 16장 · 난이도 ★★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Early-1990s Seoul, shot on a consumer compact 35mm film camera: color negative film look, on-camera flash at night, slight green-orange color cast from sodium street lamps, visible grain, soft focus; police evidence photos are flat flash on grey paper; newspaper images are coarse black-and-white halftone. 1991 Korean street details: card-and-coin public phone booths, an elevated steel subway bridge, red-brick multi-family houses, small corner shops with sliding aluminium-glass doors, tangled utility wires, a church bell tower with a red neon cross. No faces (backs, silhouettes or blurred figures only), no readable text, no logos or brand marks.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c08/solmaru — 솔마루 시장 입구 공중전화 부스
- 저장 경로: `img/c08/solmaru.webp` · 비율: 4:3
```
Early-1990s Seoul, colour-negative compact-camera photo at Saturday dusk: a single coin-operated public phone booth standing at the entrance of a busy traditional market, right beside a small rice shop with open sacks of rice and grain on its stall; blurred shoppers seen only from behind; a small junk-collecting pickup truck with a loudspeaker on its roof passing in front; warm shop lights and a sodium street lamp. The station here is underground: no elevated railway, no trains in view. No faces, no readable text or signs.
```
- **꼭 보여야 할 것**: 동전식 공중전화 부스 하나 · 바로 옆 쌀가게 (쌀 포대) · 확성기 단 고물 트럭 · 뒷모습 행인 · 고가 철로 없음

### c08/cover — 기록실 폴더 표지 — 카세트 녹음기와 라벨 붙은 테이프, 전화기
- 저장 경로: `img/c08/cover.webp` · 비율: 4:3
```
Top-down photo on a grey police desk in 1991 Seoul: a black portable cassette recorder with a small microphone clipped to a beige push-button home telephone handset by a suction-cup pickup, six audio cassette tapes in clear cases with handwritten labels that are blurred and unreadable, a ballpoint pen, harsh overhead fluorescent light, slight color cast.
```

### c08/map — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c08/map.webp` · 비율: 4:3
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A detective's hand-drawn district map from Seoul in 1991, black felt pen and a red pen on photocopied grid paper, top-down. An elevated subway line runs left to right across the middle as a thick line with three station circles: left, centre and right (the right one lighter). A small red cross for a church at the upper left; small squares for phone booths near the left and centre stations; a small square for a market at the lower right; a crane symbol for a construction site at the lower middle; a university block at the top right; plain blocks as pale rectangles. No words, no letters, no numbers.
```
- **꼭 보여야 할 것**: 가운데를 가로지르는 지상 철로와 역 셋 (왼쪽·가운데·오른쪽) · 왼쪽 위 붉은 십자가 · 역 옆 공중전화 네모 · 오른쪽 아래 시장 · 아래 가운데 크레인 (공사 현장) · 글자 없음

### c08/booth — 새터역 2번 출구 앞 공중전화 부스 두 대 — 머리 위 2호선 철교
- 저장 경로: `img/c08/booth.webp` · 비율: 4:3
```
Dusk photo in 1991 Seoul: two glass-and-aluminium public telephone booths standing side by side under a massive elevated steel subway bridge, the lit window of a small corner shop next to them, a church bell tower with a red neon cross in the distant background, wet pavement, a lone figure in a work jacket seen from behind inside one booth with a handkerchief raised to his mouth, on-camera flash falloff, grain.
```

### c08/ph_booth — 정밀 관찰 사진
- 저장 경로: `img/c08/ph_booth.webp` · 비율: 3:2
```
Early-1990s Seoul police photograph on colour negative film, taken with a compact 35mm camera and its on-camera flash at dusk in light drizzle, from INSIDE a glass-and-aluminium public telephone booth, looking out through the rain-speckled glass panes across a two-lane street. Left foreground: the booth's inner side wall with a plain beige card-only public telephone, handset in its cradle with a coiled metal cord, a narrow slot for a magnetic phone card and a small dark LCD window above a push-button keypad, no coin slot, a small empty metal shelf below; the flash makes the phone and the aluminium frames bright. Across the top of the frame: the dark riveted steel underside of a massive elevated subway bridge spanning right over the booth, one thick riveted steel pillar just outside the left glass. Across the wet street: a low pale concrete school wall with a closed iron gate, just behind it a pole with two metal horn loudspeakers, and a dark three-storey school building with rows of unlit windows. Above the school roofline in the distance, centre: a red-brick church bell tower with an open arched belfry where a bronze bell hangs, a glowing red neon cross on top. Right edge: the lit sliding aluminium-glass door of a tiny corner shop right beside the booth, a small CRT television glowing on a shelf inside. No people, no readable text, no logos.
```
- **꼭 보여야 할 것**: 왼쪽 앞 카드식 전화기 (카드 구멍 · 작은 숫자 창 · 동전 구멍 없음) · 위쪽을 가로지르는 철교 밑면과 왼쪽 유리 밖 철교 기둥 · 길 건너 학교 담장과 기둥의 나팔 스피커 둘 · 학교 지붕 너머 종탑 (열린 종루 안 쇠종 · 붉은 네온 십자가) · 오른쪽 가게 유리문 안 켜진 텔레비전 (화면엔 아무것도 알아볼 수 없게) · 사람 없음 · 글자 없음

### c08/rail — 신문 사진 — 새터역과 가람역을 잇는 2호선 철교
- 저장 경로: `img/c08/rail.webp` · 비율: 4:3
```
A 1991 Korean newspaper photograph in coarse black-and-white halftone: an elevated steel subway bridge running over a crowded low-rise shopping street, a four-car commuter train crossing overhead, shop awnings and tangled wires below, overcast daylight, ink spread on newsprint.
```

### c08/church — 신문 사진 — 종탑이 남아 있는 새터제일교회
- 저장 경로: `img/c08/church.webp` · 비율: 3:4
```
Black-and-white newspaper photograph of a modest red-brick church in a dense early-1990s Seoul residential neighbourhood, a square bell tower with an open belfry and a real cast bronze bell visible, a cross on top, surrounded by multi-family brick houses and rooftop water tanks, halftone dots.
```

### c08/note_paper — 가람역 부스 전화번호부 사이에서 나온 쪽지 (복사본)
- 저장 경로: `img/c08/note_paper.webp` · 비율: 4:3
```
Photocopy-style evidence photo of a small torn scrap of lined notebook paper lying on the open pages of a thick public telephone directory, a short message written in stiff angular ballpoint strokes drawn along a ruler, the strokes blurred so nothing is readable, flat flash, grey tones.
```
- **꼭 보여야 할 것**: 자를 대고 그은 듯 곧은 획 (읽히지는 않게)
- 주의: 글자가 읽히지 않게.

### c08/warehouse — 가람동 현장 뒤편 가설창고 — 풀린 자물쇠
- 저장 경로: `img/c08/warehouse.webp` · 비율: 4:3
```
Night flash photo at a halted apartment construction site in 1991 Seoul: a corrugated steel site storage shed behind a blue temporary fence, its door slightly ajar, an open padlock still hanging on the hasp, scattered rebar and concrete forms, a police flashlight beam, rain-wet mud, grain and color cast.
```

### c08/ransom_bag — 몸값 1억 원이 든 여행 가방 두 개
- 저장 경로: `img/c08/ransom_bag.webp` · 비율: 4:3
```
Police evidence photo, 1991: two cheap vinyl travel bags, one brown and one navy, standing on a grey table, one unzipped showing tightly packed bundles of used banknotes held with rubber bands (denominations and designs not identifiable), flat on-camera flash, slight color cast.
```
- 주의: 지폐 도안이 알아볼 수 있게 나오지 않게.

### c08/montage — 몽타주 — 얼굴은 흐릿한 연필 선만 (특정인을 닮지 않게)
- 저장 경로: `img/c08/montage.webp` · 비율: 3:4
```
Early-1990s Korean police composite sketch on off-white paper in soft graphite: a deliberately generic, unfinished head-and-shoulders outline of a man, only thick black-rimmed glasses, a hairline and the collar of a work jacket with pens in the chest pocket drawn clearly, the facial features left faint, smudged and unfinished so no real person is depicted, paper clipped to a police form.
```
- 주의: 실존 인물을 닮지 않게, 얼굴은 미완성으로.

### c08/montage_print — 신문에 실린 몽타주 (망점 인쇄)
- 저장 경로: `img/c08/montage_print.webp` · 비율: 3:4
```
The same generic police composite sketch reproduced small in a 1991 Korean newspaper with a coarse halftone dot screen on yellowed newsprint, blurred and low-detail, only the black-rimmed glasses and work-jacket collar clearly visible.
```
- 주의: 제목·본문 모두 뭉개진 회색 줄로만. montage 이미지를 참고 이미지로 넣어 같은 그림을 신문 인쇄 느낌으로.

### c08/news_site — 신문 사진 — 피해자가 발견된 가람동 공사 현장
- 저장 경로: `img/c08/news_site.webp` · 비율: 4:3
```
Black-and-white 1991 newspaper photograph with coarse halftone: an unfinished concrete apartment block skeleton at night behind a temporary fence, a still tower crane, police car headlights and a few blurred officers in the foreground, no faces.
```

### c08/shop_ledger — 새터슈퍼 계산대 밑에서 나온 외상 장부
- 저장 경로: `img/c08/shop_ledger.webp` · 비율: 4:3
```
Close photo of a cheap spiral-bound ledger notebook from a tiny Seoul corner shop in 1991, ruled pages filled with a shopkeeper's blue ballpoint and pencil entries that are blurred and unreadable, a red ballpoint pen and a prepaid telephone card lying on the page, shop counter with candy jars out of focus, warm fluorescent light.
```
- 주의: 글씨가 읽히지 않게, 전화카드에 상표 없게.

### c08/keys — 가설창고 열쇠 — 꼬리표 두 개, 세 번째 자리는 비어 있다
- 저장 경로: `img/c08/keys.webp` · 비율: 4:3
```
Evidence photo on grey card: two old brass padlock keys hanging from hooks on a wooden key board, each with a small paper tag on string, and a third empty hook with a blank tag and no key, flat flash, 1991 construction company storeroom.
```

### c08/flyer — 실종 전단 사진 자리 — 인쇄가 번져 얼굴은 알아볼 수 없음
- 저장 경로: `img/c08/flyer.webp` · 비율: 3:4
```
A 1991 photocopied missing-person flyer lying on a police desk: the student ID photo area is a heavily smeared, over-copied grey blob so no face can be made out, dense lines of Korean text below reduced to illegible grey stripes, a thumbtack hole at the top, flat light.
```
- 주의: 얼굴이 드러나지 않게. 제목도 뭉개진 회색 띠로만.

## CASE 09 · 열세 칸 (2006, 은천시 은골동 (가상 지명))

- 사건 파일: `cases/c09-seoul-2006.js` · 이미지 17장 · 난이도 ★★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Photo taken in 2006 with a cheap compact digital camera: 3-megapixel, visible sensor noise, flat on-camera flash at night with dark falloff behind the subject, slightly blown highlights, cool white balance, mild JPEG blockiness, casual amateur framing like a Korean mini-homepage photo album or a police canvass snapshot. Seoul low-rise residential alleys of the late 1980s–90s: red-brick multi-family houses with external iron staircases. People only from behind, blurred or out of frame; no faces, no readable text, no logos, nothing graphic.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c09/pyogu — 은골표구 가게 앞 탐문 사진
- 저장 경로: `img/c09/pyogu.webp` · 비율: 4:3
```
Photo taken in 2006 with a cheap compact digital camera on an overcast day, in a narrow traditional market alley in Seoul: a tiny single-storey picture-framing shop only about 2.5 metres wide, its rolling shutter half raised, a glass door with a small handwritten notice taped on it (the writing only as smeared grey strokes), wooden and gilt frame mouldings leaning against the walls inside, one work table, no staircase anywhere. No people, no readable text or signs.
```
- **꼭 보여야 할 것**: 폭 좁은 단층 표구 가게 · 반쯤 올린 셔터 · 유리문에 붙인 손글씨 쪽지 (읽히지 않게) · 안쪽 액자 틀과 작업대 하나 · 계단 없음

### c09/cover — 기록실 폴더 표지 — 비 오는 밤, 다가구 주택의 바깥 철계단
- 저장 경로: `img/c09/cover.webp` · 비율: 4:3
```
Rainy night in a narrow Seoul residential alley in 2006: the side of an old red-brick multi-family house with an external iron staircase that turns once halfway up, white styrofoam planter boxes with green onions on the landing, a single yellow streetlight, wet asphalt reflecting light, an empty black umbrella lying at the foot of the stairs. Quiet, ominous, no people.
```

### c09/map — 지도 (글자는 게임이 얹는다)
- 저장 경로: `img/c09/map.webp` · 비율: 4:3
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
A detective's map of a dense hillside neighbourhood in Seoul in 2006, printed street-map style with pen marks, top-down: narrow white alleys wind between many small block rectangles; a bus stop at the left, a convenience store at the lower left, a small framing shop in the middle left, a traditional market block at the left of centre, a stream along the bottom edge, a dashed line at the top right. Five houses spread across the upper half are circled lightly in pen. No words, no letters, no numbers.
```
- **꼭 보여야 할 것**: 좁은 골목과 작은 집 블록 · 왼쪽 정류장 · 왼쪽 아래 편의점 · 맨 아래 개천 · 위쪽 절반에 펜으로 동그라미 친 집 다섯 · 글자 없음

### c09/cctv — 은골시장 입구 방범 CCTV 캡처 — 우산 하나 아래 두 사람
- 저장 경로: `img/c09/cctv.webp` · 비율: 4:3
```
Grainy low-resolution black-and-white security camera frame from 2006, high angle over a rain-soaked market alley entrance at night, two small indistinct figures walking close together under one large black umbrella, streetlight glare, heavy rain streaks, interlaced video noise, faces and clothing unidentifiable. No readable timestamp text.
```

### c09/busstop — 은골시장 정류장 탐문 사진
- 저장 경로: `img/c09/busstop.webp` · 비율: 4:3
```
Flash-lit night snapshot of a small bus stop on a narrow road beside a closed traditional market in 2006 Seoul, one pole sign, a bench, wet pavement, dark shuttered shop fronts, the mouth of a residential alley on the left. Taken by a detective with a compact digital camera.
```

### c09/sora_photo — 민소라 미니홈피 사진첩 — 새로 산 우산 셀카 대신 우산만 찍은 사진
- 저장 경로: `img/c09/sora_photo.webp` · 비율: 4:3
```
Cute early-2000s Korean mini-homepage photo: a brand-new pink folding umbrella opened on a small studio-apartment floor next to a single bed, fluorescent room light, slightly overexposed, playful and ordinary. No people.
```

### c09/haeun_photo — 주하은 미니홈피 사진첩 — 학원 교무실 책상
- 저장 경로: `img/c09/haeun_photo.webp` · 비율: 4:3
```
Snapshot of a cram-school teacher's desk in 2006: stacked English workbooks, a CRT monitor, a red marker, a few small chocolate boxes left by students, a sticky note with a heart doodle, fluorescent office light, compact camera flash. No people, no readable text.
```

### c09/mt_photo — 하진우 미니홈피 — 8월 가평 동아리 MT 사진 (알리바이)
- 저장 경로: `img/c09/mt_photo.webp` · 비율: 4:3
```
Summer 2006 group outing by a mountain river in Gapyeong-like countryside: orange dome tents on a pebble riverbank, a yellow rafting boat pulled onto the shore, a dozen people seen from behind in life vests waving, bright midday sun, compact camera snapshot with slight lens flare.
```

### c09/courier_room — 구태현 미니홈피 — 반지하 자취방 (계단 세 칸)
- 저장 경로: `img/c09/courier_room.webp` · 비율: 4:3
```
Cramped Seoul semi-basement studio room in 2006, a high window half below street level showing wet pavement and passing feet, a folded blue delivery vest hanging on a hook, a motorcycle helmet on the floor, three concrete steps leading up to the door, dim fluorescent light.
```

### c09/roof — 표구쟁이 미니홈피 — 철계단 꺾이는 곳의 스티로폼 텃밭
- 저장 경로: `img/c09/roof.webp` · 비율: 4:3
```
Sunny daytime photo of the turning landing of an external iron staircase on an old red-brick house: six white styrofoam boxes planted with chili peppers and green onions crowded on the landing, rusty handrail, laundry line above, blue summer sky. Proud amateur gardener's snapshot, compact digital camera.
```

### c09/door — 표구쟁이 미니홈피 — 현관문의 노란 웃음 스티커
- 저장 경로: `img/c09/door.webp` · 비율: 4:3
```
Close flash photo of an old varnished wooden apartment door with a brass keyhole lock (no digital lock), a round yellow smiley-face sticker stuck at eye level, slightly crooked, scuffed paint around it. Plain everyday snapshot. No readable text, no logos.
```

### c09/frames — 표구쟁이 미니홈피 — 집 작업실 벽에 기대 둔 액자 틀들
- 저장 경로: `img/c09/frames.webp` · 비율: 4:3
```
Cluttered home workshop of a picture framer in 2006: many empty wooden frame mouldings and backing boards leaning against a papered wall, a pot of wheat-starch paste and wide brushes on newspaper, rolls of silk mounting fabric, warm incandescent light mixed with flash. No people, no artwork visible inside the frames.
```

### c09/house204 — 일제 탐문 카드 사진 — 204-11
- 저장 경로: `img/c09/house204.webp` · 비율: 4:3
```
Police canvass snapshot at night, 2006: a light-brick multi-family house with a straight external iron staircase of twelve steps and no landing, a newly installed metal door with a digital keypad lock at the top, rolled-up old linoleum by the wall. Harsh flash.
```

### c09/house226 — 일제 탐문 카드 사진 — 226-2
- 저장 경로: `img/c09/house226.webp` · 비율: 4:3
```
Police canvass snapshot at night, 2006: a multi-family house on an uphill alley with a straight poured-concrete external staircase and a black iron handrail, no landing and no turn, many potted plants crowded in the small front yard below, a metal door with a keypad lock at the top. Harsh flash.
```

### c09/ph217 — 정밀 관찰 사진
- 저장 경로: `img/c09/ph217.webp` · 비율: 4:3
```
Photograph taken from a narrow alley in Seoul in 2006, looking straight at the side wall of a two-storey red-brick multi-family house on a damp night. Fixed flat against the brick wall is a Z-shaped switchback exterior staircase of rusty steel with open treads: every tread is a separate steel plate with a dark gap above and below it, so the treads can be counted one by one. LOWER FLIGHT: one plain concrete bottom step, then exactly SEVEN steel treads (eight steps in all), starting at the ground at the lower RIGHT and climbing diagonally up to the LEFT, to a narrow steel landing at mid-height in the centre of the wall. At the landing the staircase doubles back. UPPER FLIGHT: exactly FIVE treads climbing diagonally up to the RIGHT, the opposite direction to the lower flight, ending at a small top platform at the upper right. Thirteen treads in all. A wooden front door on the second floor stands immediately to the right of the last tread of the upper flight, with a bare bulb above it; the door has a single keyhole and no digital lock, and at eye height a round faded patch where a sticker was peeled off. On the steel floor of the landing six square soil marks in a neat row, left by pots that were taken away, with white styrofoam crumbs along the edge. A black telephone wire comes down from a utility pole at the far left and enters the wall beside a second-floor window at the upper left. At the foot of the wall at the lower left, dumped soil with dried scallion roots and pepper stems, half washed away by rain. A bicycle leans against the wall under the landing.
```
- **꼭 보여야 할 것**: 철계단이 Z자로 꺾인다: 아래 단 여덟 칸 (오른쪽 아래 → 왼쪽 위) → 가운데 계단참 → 위 단 다섯 칸 (반대로 오른쪽 위) · 모두 열세 칸, 칸이 하나씩 셀 수 있게 · 계단참 바닥에 네모난 흙 자국 여섯 · 오른쪽 위 2층 나무문, 위 단 끝 바로 오른쪽 (도어락 없음, 스티커 뗀 둥근 자국) · 왼쪽 위 전화선 · 왼쪽 아래 담 밑 흙
- 주의: 계단이 한 방향으로만 오르면 다시 뽑는다. 칸 수가 8 + 5 가 아니면 다시 뽑는다.

### c09/ph219 — 정밀 관찰 사진
- 저장 경로: `img/c09/ph219.webp` · 비율: 4:3
```
Photograph taken from a small front yard in Seoul in 2006 of a two-storey red-brick multi-family house (1990) at night. An L-shaped exterior staircase of solid poured CONCRETE steps, not steel treads, with only a thin steel handrail. LOWER FLIGHT: exactly SEVEN concrete steps facing the camera, climbing straight up toward the house in the centre of the picture, to a square concrete landing against the wall. On the landing three geranium pots with red flowers. At the landing the stairs turn LEFT. UPPER FLIGHT: exactly SIX concrete steps seen from the side (only six, fewer than the lower flight, each step clearly separate), climbing along the wall toward the upper left, to a small top platform in front of a steel door on the second floor at the upper left. Thirteen steps in all. The steel door has a digital keypad lock and a small plain yellow square sticker with nothing on it. A window at the upper right, a first-floor door at the lower right. No second small staircase anywhere.
```
- **꼭 보여야 할 것**: 콘크리트 계단이 L자로 꺾인다: 아래 일곱 칸 (정면, 가운데) → 계단참 → 왼쪽으로 꺾여 여섯 칸 (옆모습) · 계단참에 제라늄 화분 셋 · 왼쪽 위 2층 철문 (번호 도어락, 노란 네모 스티커) · 오른쪽 위 창, 오른쪽 아래 1층 문
- 주의: 계단이 곧게 올라 문에 닿거나, 따로 떨어진 작은 계단이 또 생기면 다시 뽑는다. 위 단이 여섯 칸이 아니면 다시 뽑는다 (2차는 여덟 칸이었다). 위 단 디딤판이 옆에서 하나씩 셀 수 있게.

### c09/house230 — 일제 탐문 카드 사진 — 230-5
- 저장 경로: `img/c09/house230.webp` · 비율: 4:3
```
Police canvass snapshot at night, 2006: an older brick house with a tall external iron staircase that switches back twice up to a rooftop, styrofoam vegetable boxes visible at the roof edge, a plain door with a key lock. Harsh flash.
```

## CASE 10 · 마지막 통화 (2014, 해진시 신항 일대 (가상 항구 도시))

- 사건 파일: `cases/c10-harbor-2014.js` · 이미지 11장 · 난이도 ★★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Stills from a 2014 Korean provincial port city. Dashcam and CCTV frames: wide-angle fisheye distortion, low-light sensor noise, sodium-vapor orange streetlights, smeared headlight flare, H.264 compression blocking, slightly washed-out blacks. Smartphone photos: early-2010s phone camera, over-sharpened, mild HDR haze, cool grey sea light. Wet concrete, container cranes, apartment parking lots. No on-screen timestamps or overlays, no readable text or license plates, no logos, no identifiable faces (people only from behind or as silhouettes), nothing graphic.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c10/cover — 기록실 폴더 표지 — 증거물 꼬리표가 달린 노트북과 항구 불빛
- 저장 경로: `img/c10/cover.webp` · 비율: 4:3
```
A closed dark-grey office laptop with a yellow paper evidence tag tied on with string, lying on a cluttered seafood-trading office desk beside a window at dusk; outside the window, blurred container cranes and orange harbor lights of a Korean port city, rain drops on the glass. Quiet, heavy mood.
```

### c10/cam_a — 피해자 차량 블랙박스 — 23:55 대리 기사가 혼자 걸어 나감
- 저장 경로: `img/c10/cam_a.webp` · 비율: 16:9
```
Dashcam still from inside a parked car at night, wide-angle fisheye view over an outdoor apartment-complex parking lot in Korea, rows of parked cars, sodium streetlights, a lone man in a dark jacket seen from behind walking away toward the lit barrier gate. Grainy, compressed, no overlays.
```

### c10/cam_b — 피해자 차량 블랙박스 — 00:14 검은 SUV 조수석에 타는 피해자
- 저장 경로: `img/c10/cam_b.webp` · 비율: 16:9
```
Dashcam still at night from a parked car: a black SUV with a roof rack stopped crosswise in the parking aisle just ahead, its front passenger door open, a man's silhouette in a navy padded jacket stepping in from the left, license plate lost in streetlight glare. Fisheye distortion, noise, compression artifacts.
```

### c10/cam_taxi — 택시 블랙박스 제보 — 신항대로에서 마주 지나가는 검은 SUV (안개등 한쪽 꺼짐)
- 저장 경로: `img/c10/cam_taxi.webp` · 비율: 16:9
```
Taxi dashcam still on a wide coastal road at night: an oncoming black SUV with a roof rack in the opposite lane, headlights on, only its left front fog lamp lit and the right front fog lamp dark, sodium streetlights, dark sea on one side, container cranes far away. Fisheye, noise, headlight flare, no readable plate.
```

### c10/cam_pier — 신항 3부두 공사장 정문 CCTV — 안쪽으로 들어가는 헤드라이트
- 저장 경로: `img/c10/cam_pier.webp` · 비율: 4:3
```
Fixed CCTV frame, high angle, of a construction-site gate at a dark container pier at night: temporary fencing, unlit lamp posts, a single pair of car headlights passing through the gate toward the pitch-black interior of the pier, the vehicle itself invisible. Black-and-white-ish low-light noise, heavy compression.
```

### c10/cam_store — 구항동 편의점 CCTV — 00:40 계산대 앞 차명수 (뒷모습, 알리바이)
- 저장 경로: `img/c10/cam_store.webp` · 비율: 4:3
```
Overhead convenience-store CCTV frame at night, 2014 Korea: a middle-aged man in a padded work jacket seen from behind at the counter, two small hangover-drink bottles and a pack of cigarettes on the counter, bright fluorescent light, shelves of snacks, fisheye distortion, grainy. No readable text or logos.
```

### c10/cap — 카페 실종 글 — 피해자가 늘 쓰던 경매 번호 모자
- 저장 경로: `img/c10/cap.webp` · 비율: 4:3
```
Smartphone photo of a worn navy baseball cap with a small white rectangular number patch on the front (number not legible), lying on a wooden table in a small apartment, soft window light, slightly over-sharpened early-2010s phone camera look.
```

### c10/hoesik — 단체 대화방 사진 — 등대횟집 큰방 회식 자리
- 저장 경로: `img/c10/hoesik.webp` · 비율: 4:3
```
Smartphone snapshot of a private room in a Korean seaside raw-fish restaurant: low table crowded with a big sashimi platter, side dishes, green soju bottles and beer glasses, several men seen only from behind or cropped at the shoulders, warm fluorescent light, a little motion blur. No faces, no readable labels.
```

### c10/crates — 혼자 남은 대화방에 올린 사진 — 냉동창고 안 상자를 바꿔 담은 흔적 (동기)
- 저장 경로: `img/c10/crates.webp` · 비율: 4:3
```
Dim smartphone photo taken inside a cold-storage warehouse at night: stacks of brown cardboard boxes with foreign-language printing (illegible) on one side and fresh plain white boxes on the other, frozen fish being moved between them, frost haze, harsh ceiling lights, taken hurriedly and slightly tilted. No readable text, no logos.
```

### c10/pier_day — 카페 민원 글 사진 — 신항 3부두 공사 현장 낮 풍경
- 저장 경로: `img/c10/pier_day.webp` · 비율: 16:9
```
Overcast daytime smartphone photo of an unfinished container pier in a Korean port: temporary fencing, unlit lamp posts, piles of concrete tetrapods along the breakwater, grey sea, gulls, distant cranes. Bleak and empty.
```

### c10/gate_cam — 정밀 관찰 사진
- 저장 경로: `img/c10/gate_cam.webp` · 비율: 4:3
```
Fixed security-camera still at a few minutes after midnight, the asphalt wet from drizzle. The camera is mounted high on a pole at the main vehicle gate of a 2000s Korean high-rise apartment complex and looks into the complex along the exit lane. In the centre a boxy black mid-size SUV with a two-bar black roof rack drives toward the camera, about to pass under a raised red-and-white striped barrier arm, seen almost head-on; headlights on, the licence plate blown out to a plain white smear with no characters, plain grille with no badge. In the lower bumper two round fog lamps: the one on the right side of the image lit and throwing light onto the wet asphalt, the one on the left side of the image dead, a dark hole with a cracked lens. Behind the windshield two dark faceless shapes: the driver on the right side of the image with pale hands on the wheel, a passenger on the left side of the image in a puffy padded winter jacket. At the right edge a small white guard booth with a lit window and an empty office chair, a yellow-and-black barrier motor box beside it. Background: the internal road curving away, parked cars, 15-storey towers with a few lit windows, sodium-orange streetlights, bare trees. 2014 low-resolution colour CCTV look, noise, compression blocking, washed-out blacks; a plain dark band across the top for the on-screen timestamp.
```
- **꼭 보여야 할 것**: 가운데 정면으로 다가오는 검은 SUV · 지붕의 두 줄 루프랙 · 범퍼 안개등: 화면 오른쪽만 켜짐, 왼쪽은 렌즈가 깨져 꺼짐 · 앞유리 너머 운전석(화면 오른쪽, 핸들 위 두 손)과 조수석(화면 왼쪽, 부푼 패딩)의 얼굴 없는 윤곽 · 올라간 빨강·흰 차단기 · 오른쪽 경비실 창 안의 빈 의자 · 하얗게 날아간 번호판 · 위 띠의 시각 「CH03」「2014-11-22 00:16:05」 (PIL 로 넣음)

## CASE 11 · 물길을 거슬러 (1986, 은천시 목골동 · 은천강 (가상 지명))

- 사건 파일: `cases/c11-riverside-1986.js` · 이미지 26장 · 난이도 ★★★★★
- **혐오감 주의 사건 (빨간 별)**: 폴더 표지에는 게임이 「혐오감 주의」 스티커를 붙이고 흐리게 처리한다. 🔞 그림은 흐리게 가려진 채 나오고 눌러야 보인다. **수위** — 범행 흔적은 진하게: 벽의 비산흔, 바닥의 낙하흔, 닦아 낸 호 모양 자국, 줄눈·배수구에 스민 피, 피가 밴 포대·봉투, 루미놀 반응. 시신은 천·방수포·포대·봉투에 가려진 채로, 손·아래팔·발, 비닐 너머 비치는 팔다리 윤곽, 매듭에 걸린 머리카락 정도까지. 절단면·장기·상처·죽은 사람의 얼굴은 넣지 않는다. 생성 AI 가 거절하면 한 단계 낮춰(예: 손 → 비닐 너머 윤곽) 다시 만들고 저장한다.
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Provincial South Korea in 1986, a slow river city in late autumn: 35mm press and police photography on Kodak Tri-X black-and-white or faded Fujicolor negative film, coarse grain, harsh on-camera flash or flat overcast light, slightly lifted blacks, a coarse newspaper halftone dot screen and yellowed newsprint where it appears in print. Period details: cement-block and tin-roof houses, stacks of coal briquettes, reed beds, concrete bridges on piers, an old iron sluice gate, hand carts, white woven polypropylene rice sacks, green-and-cream city buses with round headlights. No readable text, no logos or emblems, no recognizable faces (backs, silhouettes or out-of-focus figures only). Graphic content is limited to dried bloodstains on surfaces and covered or sacked remains seen at a distance: no wounds, no cut surfaces, no gore close-ups.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c11/knot_ev — 포대 아가리 매듭 (감식계 사진)
- 저장 경로: `img/c11/knot_ev.webp` · 비율: 4:3
```
1986 black-and-white police evidence photograph under flat flash on grey paper: close-up of the tied mouth of a white woven polypropylene rice sack. Pale-blue polypropylene twine is wound round the neck; in the middle of the line a small loop has been twisted into the twine, the free end is passed through that loop and pulled back on itself like a pulley to cinch it tight, and the knot is finished with two half hitches. A wooden folding ruler lies below. Only the twine is hand-tinted pale blue; everything else black-and-white.
```
- **꼭 보여야 할 것**: 포대 아가리 · 줄 가운데를 비틀어 만든 작은 고 · 끝이 고를 지나 되꺾여 당겨짐 · 반매듭 두 개 · 노끈만 옅은 파랑

### c11/nfs_nacre — 포대 속 톱밥 — 실체현미경 사진
- 저장 경로: `img/c11/nfs_nacre.webp` · 비율: 4:3
```
Faded 1986 Fujicolor macro photograph taken through a stereo microscope: pale, fine hardwood sawdust spread in a glass dish on black card, and scattered among it dozens of paper-thin flakes of mother-of-pearl glinting iridescent pink, green and blue, a few of them with dark lacquer-brown edges; the tip of a steel probe at the edge of the frame. Soft ring light, shallow depth of field.
```
- **꼭 보여야 할 것**: 옅은 활엽수 톱밥 · 그 사이 무지갯빛 얇은 자개 박편 여럿 · 몇 개는 가장자리에 짙은 옻 빛 · 유리 접시와 탐침 끝

### c11/cover — 기록실 폴더 표지 — 새벽 강가의 포대와 통제선 (사진 한 장이 서류철에 클립으로 끼워져 있다)
- 저장 경로: `img/c11/cover.webp` · 비율: 4:3
```
Cold dawn on the muddy bank of a slow, misty river in a 1986 provincial Korean city: a single white woven polypropylene rice sack tied tight at the mouth with twine lying alone on the mud among cut reeds, a sagging police rope line strung between wooden stakes, a concrete bridge on piers fading into fog behind, an empty wooden rowboat pulled up on the bank, no people, blue-grey light, faded color negative film, grain.
```

### c11/news_reeds — 신문 1보 사진 — 하류 갈대밭 발견 현장 (멀리서) 🔞 열람 주의
- 저장 경로: `img/c11/news_reeds.webp` · 비율: 4:3
```
1986 Korean newspaper photograph printed with a coarse halftone dot screen on yellowed newsprint: a trampled reed bed on a riverbank on a grey morning, seen from a distance, several policemen in dark winter uniforms and a laborer holding a sickle standing in a loose circle with their backs to the camera around a white rice sack lying opened on a straw mat, a grey tarp thrown over what came out of it with only a pale limp shape showing at the tarp edge, heavy contrast, ink spread.
```
- 주의: 잘린 부위나 상처가 보이지 않게. 방수포 가장자리에 창백한 형체만.

### c11/news_bridge — 신문 사진 — 두 번째 포대가 걸린 시장교 교각
- 저장 경로: `img/c11/news_bridge.webp` · 비율: 4:3
```
1986 Korean newspaper halftone photograph on an overcast afternoon: a plain concrete city bridge on square piers over a slow river, two policemen in a small wooden rowboat at the third pier reaching with a boat hook toward a closed white sack snagged on the pier, a long row of onlookers in winter jackets lined along the bridge railing seen from behind, flat grey light, halftone dots.
```

### c11/news_shop — 신문 사진 — 셔터를 반쯤 내린 시장 정육점 🔞 열람 주의
- 저장 경로: `img/c11/news_shop.webp` · 비율: 4:3
```
1986 Korean newspaper halftone photograph at dusk in a crowded traditional market alley: the corrugated steel shutter of a small butcher shop half lowered, a bare bulb glowing inside over empty meat hooks, two plainclothes detectives in trench coats seen from behind leading away a stocky man in a white apron, market women watching from their stalls, flash, heavy contrast.
```

### c11/news_divers — 신문 사진 — 목골 나루에서 네 번째 포대를 건지는 잠수부
- 저장 경로: `img/c11/news_divers.webp` · 비율: 4:3
```
1986 Korean newspaper photograph with halftone dots: an old stone ferry landing on a riverbank at midday, two divers in black wetsuits climbing out of cold water, a closed dripping white rice sack and exactly four separate red clay bricks (stacked two by two, each outline visible) tied together with twine laid on a tarp on the landing stones, a timber sawmill with stacked logs and a tin roof behind, policemen and onlookers kept at a distance, flat light. The four bricks must read as red: a faded colour newspaper print, or hand-tint only the bricks.
```
- **꼭 보여야 할 것**: 포대에 묶인 붉은 벽돌 네 장

### c11/news_workshop — 신문 연재 사진 — 청학 나전칠기 작업장 (지면에 실린 것)
- 저장 경로: `img/c11/news_workshop.webp` · 비율: 4:3
```
1986 Korean newspaper feature photograph in black and white: the interior of a small traditional mother-of-pearl lacquerware workshop, a craftsman in a grey work coat seen from behind bent over a half-finished black lacquered wardrobe inlaid with iridescent shell cranes, a wall pegboard with chisels and a Japanese-style pull saw, pale sawdust on a cement floor, soft window light, halftone print.
```

### c11/photo_sack — 감식 사진 — 벽돌이 달린 넷째 포대 🔞 열람 주의
- 저장 경로: `img/c11/photo_sack.webp` · 비율: 4:3
```
Black-and-white 1986 police evidence photograph under harsh flat flash, seen from above: a wet white woven polypropylene rice sack lying on a grey tarp on a concrete floor, the heavy round lump of what is inside pressing hard against the weave, the lower half of the sack soaked through with a dark rust-brown stain that has bled out into a wide watery ring on the tarp, the mouth tied tight with twine, a few strands of long dark wet hair caught in the knot, the twine running on to exactly four separate red bricks, stacked two by two and bound together in a cross with twine, beside it (four bricks, each outline clearly visible), a small numbered evidence card and a wooden folding ruler, grain. The bricks are the only colour in the image, hand-tinted brick red.
```
- **꼭 보여야 할 것**: 붉은 벽돌 네 장 (벽돌만 붉게) · 아가리 매듭에 걸린 젖은 머리카락 몇 가닥 · 포대 아래로 번진 얼룩
- 주의: 포대는 닫힌 채로. 안은 불룩한 형체만. 절단면·장기·상처·죽은 사람의 얼굴은 보이지 않게.

### c11/autopsy_room — 은천의료원 부검실 — 흰 천 아래 수습된 시신 🔞 열람 주의
- 저장 경로: `img/c11/autopsy_room.webp` · 비율: 4:3
```
Black-and-white 1986 photograph of a small provincial hospital autopsy room: on a steel table under a single hanging lamp, not one body-shaped form but several separate shapes laid out in order beneath white sheets with clear gaps between them, rust-brown fluid seeping through the cloth in blotches where each covered piece ends, one pale limp hand visible at the edge of a sheet, a bone saw and rib shears on the instrument tray, an enamel basin of cloudy pink-grey water, a floor drain in the white tiles with a dark trickle running to it, a doctor in a gown seen from behind writing on a clipboard, cold light, grain.
```
- **꼭 보여야 할 것**: 천 아래가 한 사람 모양이 아니라 여러 덩어리로 떨어져 놓여 있다 (사이사이 틈) · 덩어리 끝마다 배어 나온 얼룩 · 손 하나
- 주의: 천 아래는 형체와 배어 나온 얼룩만. 절단면·장기·상처·죽은 사람의 얼굴은 보이지 않게.

### c11/items_table — 증거물 사진 — 잠바와 주머니 속 물건 🔞 열람 주의
- 저장 경로: `img/c11/items_table.webp` · 비율: 4:3
```
Top-down black-and-white evidence photograph under flat flash: a wet navy quilted vinyl jacket laid face-down on grey paper so its back panel faces the camera (no zipper visible), dark dried stains running down its left collar and shoulder and a wide smeared stain across the lower back with pale sawdust and tiny glittering flecks of mother-of-pearl dust stuck in it, beside it in a neat row a small soggy paper matchbox, two brass bus tokens, a few coins and a folded handkerchief, a numbered evidence card and a ruler, grain.
```
- **꼭 보여야 할 것**: 잠바 등판이 위로 (지퍼 안 보이게). 왼쪽 깃·어깨의 흐름흔, 등판 아래의 넓은 문질린 혈흔에 흰 톱밥과 반짝이는 가루

### c11/butcher_floor — 우성정육점 검증 중 가게 안 — 압수 꼬리표를 단 뼈톱, 톱밥 바닥과 도마 🔞 열람 주의
- 저장 경로: `img/c11/butcher_floor.webp` · 비율: 4:3
```
Night flash photograph inside a tiny 1980s Korean market butcher shop after a police search, no people: a sawdust-covered cement floor, a scarred round wooden chopping block with dark dried stains, a row of empty steel meat hooks on a rail, a hand bone saw hanging on the tiled wall, a pile of empty white rice sacks in the corner, small paper evidence tags on string, harsh flash, grain.
```

### c11/gauge — 은천 수위관측소 앞 수위표와 유속 측정
- 저장 경로: `img/c11/gauge.webp` · 비율: 4:3
```
Photograph from 1986 of a small concrete river gauging station on a riverbank in late autumn: a tall white staff gauge post with black markings standing in slow flat water, a narrow wooden footbridge, a man in a padded jacket seen from behind on the bridge dropping a small wooden float into the water with a stopwatch in his other hand, bare willows, overcast, faded color negative film.
```

### c11/ledger_page — 대원상사 원장 펼친 면 (글씨는 흐릿하게)
- 저장 경로: `img/c11/ledger_page.webp` · 비율: 4:3
```
Close photograph of an open hand-ruled private loan ledger from 1980s Korea on a desk: thin ruled paper with columns of blurred illegible ballpoint entries, the name column left empty, a few red ink circles, a wooden abacus and a red seal ink pad beside it, warm desk lamp light, shallow depth of field, no readable text.
```

### c11/bus — 11번 버스 목골 종점의 밤
- 저장 경로: `img/c11/bus.webp` · 비율: 4:3
```
Night photograph from 1986 at a provincial city bus terminus on a dirt lot: a green-and-cream city bus with round headlights parked under a single street lamp, a young female bus conductor in uniform and cap seen from behind at the rear door, a man carrying a small blue vinyl bag under his arm walking away into a dark narrow alley between cement-block houses, grain, sodium and tungsten light. Faded colour film, so the small vinyl bag reads clearly as blue.
```
- **꼭 보여야 할 것**: 남자가 옆구리에 낀 파란 비닐 가방 (피해자의 수금 가방)

### c11/workshop_floor — 재조사 — 빈 작업장 바닥과 번호표 🔞 열람 주의
- 저장 경로: `img/c11/workshop_floor.webp` · 비율: 4:3
```
Photograph of an empty abandoned small workshop in early spring 1987: a bare cement floor with a round iron drain, a pale bleached patch scrubbed around the drain, dark dried brown bloodstains lingering in the cement joints and around the drain grate, small yellow numbered evidence markers set on the floor, an empty wall pegboard showing dust outlines of tools, one old workbench, cold window light, faded color negative film, grain.
```

### c11/occ_reeds — 제1보 첨부 — 갈밭에서 연 첫 포대 (현장 사진) 🔞 열람 주의
- 저장 경로: `img/c11/occ_reeds.webp` · 비율: 4:3
```
Black-and-white 1986 police scene photograph taken close with harsh flash on a grey November morning: a trampled reed bed at the edge of a slow river, a wet white woven rice sack lying on a straw mat with its twine untied and its mouth folded back, a pale, water-wrinkled human forearm and hand lying out of the sack mouth on the mat, fingers slightly curled, the rest hidden inside the sack, a grey tarp half pulled back beside it, the muddy rubber boots of policemen and a sickle on the ground at the edge of the frame, cut reeds and river mist behind, grain.
```
- **꼭 보여야 할 것**: 포대 아가리 밖으로 나온 창백한 아래팔과 손 (잘린 쪽은 포대 안에 가려져 안 보이게)
- 주의: 절단면·장기·상처·죽은 사람의 얼굴은 보이지 않게.

### c11/butcher_lumi — 우성정육점 검증 — 루미놀 암실 사진 🔞 열람 주의
- 저장 경로: `img/c11/butcher_lumi.webp` · 비율: 4:3
```
Darkroom luminol photograph from 1986, a 30-second exposure inside a tiny market butcher shop with every light off: almost the whole sawdust-covered floor glowing an eerie pale blue, a brighter blue ring around the base of the round chopping block, blue streaks running down into the floor drain and smeared hand-height on the front of the refrigerator, the meat hooks and counter only faint dark outlines, grainy, slightly blurred.
```
- **꼭 보여야 할 것**: 불 끈 가게 바닥 거의 전체가 푸르게 빛난다

### c11/cut_ev — 대조 감정 시료
- 저장 경로: `img/c11/cut_ev.webp` · 비율: 3:2
- 이 그림은 **공통 스타일을 붙이지 않는다** (지도·손 스케치·증거물 접사처럼 프롬프트 안에 그림체가 들어 있다).
```
Macro forensic laboratory photograph of ONE single object: a flat oval grey silicone cast lying horizontally and filling most of the frame, on a plain matte pure-black background, lit by low raking light from the upper left, sharp focus, neutral grey monochrome, fine photographic grain, 3:2 frame. A small black-and-white segmented scale bar lies flat in the lower right corner. Down the middle of the oval runs a wide horizontal saw groove. Inside the groove about nine raised ridges cross it, spaced fairly wide apart (about 2.5 to 3 mm), each ridge bowed into a curved arc and leaning toward the right, as if the stroke was pulled to one side. At the left end of the groove three or four short, overlapping false-start nicks sit slightly above and below the main groove, where the cut was restarted in slightly different places. Only the silicone cast and the scale bar: no saw, no tools, no hands, no bone, no flesh, no blood, no sacks, no people, no room, no second panel, no collage, no inset, no text or numbers.
```
- **꼭 보여야 할 것**: 검은 바탕에 회색 실리콘 본 하나 + 오른쪽 아래 눈금자 · 줄무늬 간격 넓음 (아홉 줄 남짓) · 활처럼 휜 결, 한쪽으로 당겨짐 · 왼쪽 끝에 시작 자국 서너 개 · 피·뼈·살·톱 없음
- 주의: 여러 장면을 이어 붙이거나 톱·포대·핏자국이 나오면 다시 뽑는다. 대조 시료 cut_a~d 와 같은 구도 (가로 타원, 검은 바탕, 오른쪽 아래 눈금자).

### c11/cut_a — 대조 감정 시료
- 저장 경로: `img/c11/cut_a.webp` · 비율: 3:2
```
Macro forensic photograph under raking light of a grey silicone cast of a test cut, an oval on a black background with a tiny scale bar: very fine, closely spaced straight striations (about 1.4 mm apart), thin and even, cut by pushing. Clinical, grey.
```
- **꼭 보여야 할 것**: 촘촘하고 곧은 가는 줄무늬

### c11/cut_b — 대조 감정 시료
- 저장 경로: `img/c11/cut_b.webp` · 비율: 3:2
```
Macro forensic photograph under raking light of a grey silicone cast of a test cut made by a band saw machine, an oval on a black background with a tiny scale bar: perfectly straight, evenly spaced parallel striations (about 6 mm apart) as if ruled, no false starts. Clinical, grey.
```
- **꼭 보여야 할 것**: 자로 잰 듯 곧고 고른 넓은 줄무늬 · 시작 자국 없음

### c11/cut_c — 대조 감정 시료
- 저장 경로: `img/c11/cut_c.webp` · 비율: 3:2
```
Macro forensic photograph under raking light of a grey silicone cast of a test cut made by a hacksaw, an oval on a black background with a tiny scale bar: extremely fine striations under 1 mm apart, a narrow kerf, almost smooth. Clinical, grey.
```
- **꼭 보여야 할 것**: 아주 고운 줄무늬 · 좁은 켠 자리

### c11/cut_d — 대조 감정 시료
- 저장 경로: `img/c11/cut_d.webp` · 비율: 3:2
```
Macro forensic photograph under low raking light of a grey silicone cast of a test cut made by a Korean pull saw with a wide tooth set, an oval on a black background with a tiny scale bar: striations spaced fairly wide (about 2.5 to 3 mm), bowed into a curve following the arm's swing, a wide kerf. Clinical, grey.
```
- **꼭 보여야 할 것**: 넓은 줄무늬 간격 · 활처럼 휜 결 · 넓은 켠 자리 (증거 cut_ev 와 같은 결)

### c11/ph_match — 정밀 관찰 사진
- 저장 경로: `img/c11/ph_match.webp` · 비율: 3:2
```
Infrared black-and-white forensic photograph from 1986 of a small paper matchbox that had been soaked in river water, now opened out flat and dried on a dark board. The left half is the printed outside: a simple picture of a celadon jar with lines of print beneath it (blurred, unreadable). The right half is the inside, showing two lines of faint ballpoint writing, the first line struck through with three lines (the writing blurred, unreadable). A dark blotch soaked into the top corner. At the lower right seven matchsticks, two with half-burnt heads. At the lower left a small evidence number card and a ruler.
```
- **꼭 보여야 할 것**: 왼쪽 겉면 청자 항아리 그림 · 오른쪽 안쪽 볼펜 두 줄 (첫 줄은 세 줄로 그어 지움, 읽히지 않게) · 위쪽 모서리 검은 얼룩 · 오른쪽 아래 성냥개비 일곱 · 왼쪽 아래 번호표와 자

### c11/ph_print — 정밀 관찰 사진
- 저장 경로: `img/c11/ph_print.webp` · 비율: 3:2
```
Large black-and-white enlargement of a 1986 newspaper photograph of a small Korean mother-of-pearl lacquerware workshop, coarse grain. Top left a tool rack board with chisels and planes, a brand-new pull saw with a white rattan-wrapped handle and a price tag, and just below it a clean saw-shaped outline in the dust where another saw used to hang. Top middle a wall calendar with a pencil circle on one day. At the left middle a handcart by the back door, its bed newly boarded. In the centre right a basket of abalone shells, with glittering shell dust piled on the workbench edge. At the right a half-finished black lacquer cabinet inlaid with two cranes, one crane missing half a wing. At the lower left of centre three white rice sacks stuffed with sawdust. At the lower middle a floor drain with a pale, scrubbed circle around it on the dark cement. At the lower right a neat stack of bricks with a few missing from one top corner.
```
- **꼭 보여야 할 것**: 왼쪽 위 공구걸이의 새 톱과 그 아래 먼지 덜 앉은 톱 모양 자리 · 위 가운데 달력 · 왼쪽 리어카 · 가운데 오른쪽 전복 껍데기 바구니 · 오른쪽 학 두 마리 자개장 · 왼쪽 아래 흰 톱밥 포대 셋 · 아래 가운데 배수구 둘레 하얗게 바랜 동그라미 · 오른쪽 아래 귀퉁이가 빈 벽돌 더미

### c11/ph_lumi — 정밀 관찰 사진
- 저장 경로: `img/c11/ph_lumi.webp` · 비율: 3:2
```
Darkroom luminol photograph from 1986, a 30-second exposure inside the same small lacquer workshop with every light off; the room is only faint dark outlines traced by torchlight. Pale blue glow: overlapping curved wipe marks in rings around the floor drain at the lower middle; bright thin lines along the cement joints at the lower left of centre; a cluster of coin-sized round drops in front of the workbench in the middle; small elongated spatter dots low on the wall at the lower right; a whole saw shape glowing on the tool-rack board at the top left; two parallel wheel tracks glowing toward the back door at the lower left. The lacquer cabinet at the right and the window frame at the top stay dark. Grainy, slightly blurred.
```
- **꼭 보여야 할 것**: 아래 가운데 배수구 둘레 호 모양 결 · 줄눈의 밝은 선 · 가운데 작업대 앞 둥근 점 · 오른쪽 아래 벽 밑 비산흔 · 왼쪽 위 공구걸이의 톱 모양 · 왼쪽 아래 바퀴 자국 두 줄 · 옻장·창틀은 어둡게

## CASE 12 · 스물한 개의 봉투 (1994, 도쿄도 아사기구 가시와다이 (가상 지명))

- 사건 파일: `cases/c12-tokyo-1994.js` · 이미지 22장 · 난이도 ★★★★★
- **혐오감 주의 사건 (빨간 별)**: 폴더 표지에는 게임이 「혐오감 주의」 스티커를 붙이고 흐리게 처리한다. 🔞 그림은 흐리게 가려진 채 나오고 눌러야 보인다. **수위** — 범행 흔적은 진하게: 벽의 비산흔, 바닥의 낙하흔, 닦아 낸 호 모양 자국, 줄눈·배수구에 스민 피, 피가 밴 포대·봉투, 루미놀 반응. 시신은 천·방수포·포대·봉투에 가려진 채로, 손·아래팔·발, 비닐 너머 비치는 팔다리 윤곽, 매듭에 걸린 머리카락 정도까지. 절단면·장기·상처·죽은 사람의 얼굴은 넣지 않는다. 생성 AI 가 거절하면 한 단계 낮춰(예: 손 → 비닐 너머 윤곽) 다시 만들고 저장한다.
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Tokyo, autumn 1994 (Heisei 6), Japanese police and press documentation: 35mm color negative film with slightly faded Fuji-like greens and magentas, fine grain, harsh on-camera flash for night and interior shots, flat grey dawn light outdoors; press photos reproduced as coarse black-and-white newspaper halftone. Period details only: milky semi-transparent garbage bags, green wire-mesh park trash bins, pink coin payphones, VHS tapes, dedicated word processors, pagers, wooden sento lockers and tiled washing floors. No readable text, no logos, no recognizable faces.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c12/knot_bag — 봉투 21개의 매듭 (감식 사진)
- 저장 경로: `img/c12/knot_bag.webp` · 비율: 4:3
```
1994 colour-negative police evidence photograph, flat flash on grey paper: the neck of a milky semi-transparent garbage bag, twisted once, then wound twice round to the left, and its end pulled back through the windings as a slip loop that would come undone with one pull; a blank numbered tag and a small scale ruler beside it; the contents of the bag are not visible. Fine grain.
```
- **꼭 보여야 할 것**: 반투명 봉투 목 · 한 번 비틂 · 왼쪽으로 두 번 감음 · 끝을 고리로 뺌 (당기면 풀리는 매듭) · 빈 번호표와 자 · 속은 안 보이게

### c12/saw_cast — 정강이뼈 절단면 실리콘 본
- 저장 경로: `img/c12/saw_cast.webp` · 비율: 4:3
```
1994 forensic laboratory macro photograph under flat flash: a grey silicone-rubber cast of a cut bone end lying on black card; the cast face shows fine, straight, parallel saw striations about 2 mm apart, all running in one direction, across three slightly offset cutting planes where the cut was made in three passes; no heat discoloration; a small scale ruler beside it. Only the grey rubber cast: no bone, no flesh, no blood.
```
- **꼭 보여야 할 것**: 회색 실리콘 본 (뼈·살·피 없음) · 가늘고 곧은 톱 자국이 한 방향으로 · 조금씩 어긋난 세 면 · 자

### c12/jiage — 신문 사진 — 빈 터 사이에 홀로 남은 목욕탕
- 저장 경로: `img/c12/jiage.webp` · 비율: 4:3
```
June 1994 Japanese newspaper photograph reproduced in coarse black-and-white halftone dots: a Tokyo shitamachi block cleared into empty fenced gravel lots behind corrugated metal hoardings, and standing alone in the middle an old two-storey wooden public bathhouse with a tall brick chimney; overcast sky, no people, no readable signs.
```
- **꼭 보여야 할 것**: 가림막 친 빈 자갈 터 · 한가운데 홀로 남은 2층 목조 목욕탕 · 높은 벽돌 굴뚝 · 망점 인쇄 · 사람 없음

### c12/cover — 기록실 폴더 표지 — 새벽 공원길의 쓰레기통과 폴리스 라인
- 저장 경로: `img/c12/cover.webp` · 비율: 4:3
```
A narrow sand path through a small Tokyo neighborhood park at grey dawn in autumn 1994, a row of green wire-mesh trash bins along the path with milky semi-transparent garbage bags inside whose contents are indistinct, yellow police tape strung between two cherry trees, a long pond glinting behind, a distant brick bathhouse chimney over low shop roofs, no people, cold flat light, documentary press-photo framing from a low angle.
```
- 주의: 봉투 속은 보이지 않게. 표지는 흐림 처리 없이 보이므로 핏자국·시신 암시를 넣지 않는다.

### c12/n_park — 신문 사진 — 출입이 막힌 공원 동문과 시트 덮인 쓰레기통
- 저장 경로: `img/c12/n_park.webp` · 비율: 4:3
```
Black-and-white 1994 Japanese newspaper halftone photograph of a small park entrance with two concrete gate pillars, police tape across the gate, three trash bins covered with blue plastic sheets, two uniformed officers standing with their backs to the camera, onlookers blurred at the edge, overcast morning, coarse dot screen.
```

### c12/scene_bin — 발생 보고 첨부 — 새벽 쓰레기통 둘레와 시트 위의 봉투 (멀리서) 🔞 열람 주의
- 저장 경로: `img/c12/scene_bin.webp` · 비율: 4:3
```
Early-morning 1994 Tokyo park crime scene seen from a few metres away: forensic officers in navy uniforms and caps crouching around a green wire-mesh trash bin, a blue tarp on the sand path with a row of milky semi-transparent garbage bags laid out on it, the contents pressing against the film so that some shapes clearly read as parts of human limbs, the bend of a knee, the pale curve of a heel, fingertips flattened against the plastic, blood-tinged moisture beaded inside the film and pooled in the bag corners, dried brown stains smeared on the outside of the bags and on the tarp, small yellow numbered evidence markers, harsh flash mixing with grey dawn light, officers with their backs to the camera.
```
- **꼭 보여야 할 것**: 비닐 너머로 무릎·발뒤꿈치·손가락 끝처럼 사람 팔다리임을 알 수 있는 형태가 비친다
- 주의: 비닐 너머로 비치는 형태까지만. 절단면·장기·상처·죽은 사람의 얼굴은 보이지 않게.

### c12/bagsample — 감정서 첨부 — 번호표를 단 반투명 봉투 21장 (증거 사진) 🔞 열람 주의
- 저장 경로: `img/c12/bagsample.webp` · 비율: 4:3
```
Overhead police evidence photograph on a grey laboratory bench: a single row of eight tied milky semi-transparent 45-liter garbage bags, each with a small yellow numbered tag, through the frosted plastic the contents read as pale, water-bleached sections of human limbs, in one bag fingers pressed flat against the film, in another the outline of a foot, reddish-brown fluid pooled in the bottom corner of every bag, dried reddish-brown transfer stains on the outer film, one bag with a strip of clear packing tape over a tear, a scale ruler at the edge, flat fluorescent light with a slight green cast.
```
- **꼭 보여야 할 것**: 봉투 여덟 장 한 줄 · 비닐 너머 손가락·발 윤곽 · 봉투 구석에 고인 붉은 물기
- 주의: 비닐 너머로 비치는 형태까지만. 절단면·장기·상처·죽은 사람의 얼굴은 보이지 않게.

### c12/cleancart — 청소 작업 일지 첨부 — 청소 수레와 일지 판
- 저장 경로: `img/c12/cleancart.webp` · 비율: 4:3
```
A municipal park cleaning handcart parked beside a small prefab park office at dawn, a bamboo broom and a long-handled dustpan leaning on it, a clipboard with a handwritten ruled log sheet hanging from a nail on the wall (writing illegible), a folded stack of empty semi-transparent bags on the cart, puddles on the concrete, 1994 Tokyo, color film, soft grey light.
```

### c12/store — 편의점 저널 첨부 — 새벽의 역 앞 편의점
- 저장 경로: `img/c12/store.webp` · 비율: 4:3
```
A small 1994 Japanese convenience store across a quiet street from a suburban train station at 4:30 in the morning, glowing fluorescent interior seen through large windows, magazine rack by the glass, an empty parking space with a single delivery bicycle leaning on the wall, wet asphalt reflecting the light, orange fascia band with no readable lettering, color negative film, no people visible.
```
- 주의: 실제 편의점 체인의 색 배합·로고를 닮지 않게.

### c12/room — 가택 수색 조서 첨부 — 피해자 방 책상의 워드프로세서
- 저장 경로: `img/c12/room.webp` · 비율: 4:3
```
A cramped one-room apartment desk in 1994 Tokyo photographed with on-camera flash: a beige dedicated Japanese word processor with a small green-grey monochrome screen and built-in keyboard, a short stack of dark blue 3.5-inch floppy disks without labels, a wall calendar with pencil marks (illegible), an overflowing ashtray, a business card holder, harsh shadows, police search documentation style.
```

### c12/wp — 압수한 워드프로세서 화면 (글자는 흐리게)
- 저장 경로: `img/c12/wp.webp` · 비율: 4:3
```
Close-up of a 1990s Japanese dedicated word processor on an evidence table, its small backlit monochrome LCD screen glowing green-grey with blurred rows of characters and four empty password boxes, a 3.5-inch floppy disk half inserted in the side slot, an evidence tag string tied to the carrying handle, flash reflection on the screen, the screen text completely illegible.
```

### c12/sento — 신문 사진 — 굴뚝이 선 동네 목욕탕 「가시와유」
- 저장 경로: `img/c12/sento.webp` · 비율: 3:4
```
Black-and-white 1994 newspaper halftone photo of an old wooden Tokyo public bathhouse with a temple-like tiled gable roof and a tall brick chimney, standing alone between empty fenced vacant lots after a land-assembly buyout, a short cloth curtain at the entrance, a stack of scrap firewood by the side wall, late-afternoon light, curtain lettering illegible.
```

### c12/boiler — 감식 보고 첨부 — 가시와유 보일러실 아궁이와 장작 🔞 열람 주의
- 저장 경로: `img/c12/boiler.webp` · 비율: 4:3
```
Interior of a cramped 1994 Tokyo bathhouse boiler room lit by camera flash: a soot-blackened iron firebox door of a wood-fired water heater with a low orange glow, split scrap firewood stacked to waist height, an iron poker leaning against the wall, a concrete floor with a hose drain, dozens of fine dried dark brown spatter dots on the whitewashed wall 40 to 70 cm above the floor beside the door, their little tails pointing upward, a forensic scale ruler taped beside them, and a line of round dried drip stains leading across the floor from the firebox toward the doorway.
```
- **꼭 보여야 할 것**: 문 옆 벽 낮은 자리의 비산흔 수십 점 (꼬리가 위로) · 바닥을 가로지르는 둥근 낙하흔 한 줄
- 주의: 사람·시신 없음.

### c12/dengon — 역 전언판 (분필 글씨는 읽을 수 없게)
- 저장 경로: `img/c12/dengon.webp` · 비율: 4:3
```
A green chalk message blackboard mounted on a tiled wall beside the ticket gates of a small Tokyo commuter station in 1994, covered with scrawled chalk messages in many hands that are completely illegible, a chalk tray with stubs and an eraser, a row of green and pink payphones below, evening fluorescent light, commuters blurred in motion.
```

### c12/pinkphone — 전화 가입자 회신 첨부 — 탈의실 앞 분홍 공중전화 (참고 사진)
- 저장 경로: `img/c12/pinkphone.webp` · 비율: 3:4
```
A pink 10-yen coin payphone of the early-1990s Japanese type sitting on a worn wooden counter at the entrance of an old public bathhouse changing room, wooden shoe lockers and a folded cloth curtain in the soft-focus background, warm tungsten light, color film, no people.
```

### c12/videocard — 비디오 대여 회원증과 대여 봉투 (참고 사진)
- 저장 경로: `img/c12/videocard.webp` · 비율: 4:3
```
A 1990s Japanese video rental membership card with a cartoon panda mascot silhouette (no readable text) lying on a counter next to two black VHS tapes in a plain rental carry bag, flat flash lighting, evidence-reference photo style, all printing illegible.
```

### c12/butcher — 신문 사진 — 셔터를 반쯤 내린 정육점
- 저장 경로: `img/c12/butcher.webp` · 비율: 4:3
```
Black-and-white 1994 newspaper halftone photo of a small neighborhood butcher shop in a Tokyo shopping street with its metal shutter pulled half down in daytime, an empty refrigerated display case visible below the shutter, a hand-painted shop sign above (illegible), a bicycle parked in front, no people.
```

### c12/luminol — 현장 검증 조서 첨부 — 세척장 배수구와 핏자국, 번호표 🔞 열람 주의
- 저장 경로: `img/c12/luminol.webp` · 비율: 4:3
```
Forensic documentation photo of an old Japanese bathhouse washing floor of small white square tiles, flash-lit: a round cast-iron drain cover at the center, dried reddish-brown bloodstains smeared in wide sweeping arcs where someone wiped the floor again and again, dark brown lines settled in every grout joint around the drain, a trail of round drip stains 5 to 8 mm wide coming in from a doorway at the edge of the frame, three small yellow triangular numbered evidence markers and a scale ruler, a wooden bath stool and a plastic basin pushed to the side, no people.
```
- **꼭 보여야 할 것**: 닦아 낸 넓은 호 · 줄눈마다 스민 갈색 선 · 문 쪽에서 들어오는 둥근 낙하흔 한 줄
- 주의: 시신·신체 부위 없음. 흥건한 생피 말고 마르고 닦인 자국으로.

### c12/trap — 현장 검증 조서 첨부 — 분해한 세척장 배수구 트랩 🔞 열람 주의
- 저장 경로: `img/c12/trap.webp` · 비율: 4:3
```
Close forensic flash photograph, November 1994: the U-shaped cast-iron drain trap from under an old Japanese bathhouse washing floor taken apart and laid on a white enamel tray, its inside coated with dark red-brown sludge and settled sediment with a fine pale gritty powder mixed in, a few long strands of hair tangled in it, small chips of white tile, a steel ruler and a yellow numbered evidence marker, the gloved hands of a forensic officer at the edge of the frame, white tiles behind.
```
- **꼭 보여야 할 것**: U자 트랩 안의 검붉은 침전물과 섞인 희끄무레한 가루
- 주의: 사람 신체 부위 없음.

### c12/sk_east — 정밀 관찰 사진
- 저장 경로: `img/c12/sk_east.webp` · 비율: 16:10
```
Forensic photograph at grey dawn in October 1994 of the inside of the east gate of a small Tokyo neighbourhood park. The gate pillar stands at the far left; beyond it low shop roofs and one brick chimney. A sand path runs from the gate diagonally up toward a small pond at the upper right. Along the path three green wire-mesh trash bins: one at the left, one in the middle, one right of centre. The lid of the left bin sits crooked with a small brown stain on its rim. Two lines of wide cargo-bicycle tyre tracks run in the sand from the gate at the lower left. In front of the left bin rubber-boot prints with a wavy sole pattern pressed into mud. A windblown shop flyer lies on the path in the middle. A bench at the lower right with a cigarette butt under it. No people. No readable text.
```
- **꼭 보여야 할 것**: 왼쪽 동문 기둥 · 모래길의 짐자전거 바퀴 자국 두 줄 (왼쪽 아래) · 철망 쓰레기통 셋 · 왼쪽 통의 삐뚠 뚜껑 · 장화 발자국 · 가운데 전단지 · 오른쪽 아래 벤치 밑 꽁초 · 오른쪽 위 연못

### c12/sk_sento — 정밀 관찰 사진
- 저장 경로: `img/c12/sk_sento.webp` · 비율: 16:10
```
Forensic photograph from 1994 of the back yard of an old Tokyo public bathhouse. At the top left scrap firewood stacked waist-high with an axe stuck in it. At the lower left a heavy cargo bicycle with a wooden crate on its rear rack. In the middle the arched firebox mouth of the boiler, and three white laundry sacks tied with the same knot. On the right the back door stands open onto the white-tiled washing floor: on a shelf at the upper right a box of translucent 45-litre garbage bags; at the lower right, on the concrete just outside the door sill, a round drain whose rim has been freshly sealed with bright new cement, the grout of the nearest tiles beyond the sill bleached white; at the far right a pair of black rubber boots. Flash light, no people, no readable text.
```
- **꼭 보여야 할 것**: 왼쪽 아래 짐자전거와 나무 짐상자 · 가운데 빨래 자루 셋 · 오른쪽 위 선반의 봉투 상자 · 오른쪽 아래 문턱 앞 새 시멘트로 메운 배수구 · 맨 오른쪽 고무장화 · 왼쪽 위 장작 더미와 도끼

### c12/sk_lum — 정밀 관찰 사진
- 저장 경로: `img/c12/sk_lum.webp` · 비율: 16:10
```
Forensic luminol photograph from 1994, a 30-second exposure on the dark tiled washing floor of an old Tokyo bathhouse. Pale blue glow: the drain cover and trap mouth at the lower right glow brightest; in the middle the grout lines glow as a grid while the tile faces stay dark; at the left of centre overlapping arm-length arcs of wiping; a line of round drops glows from the boiler-room door at the upper left toward the middle; a fan of tiny spatter dots glows low on the wall beside that door at the top left corner. A wooden bath stool and basin at the right show no glow. Grainy.
```
- **꼭 보여야 할 것**: 오른쪽 아래 배수구가 가장 밝게 · 가운데 줄눈 격자 · 왼쪽 호 모양 닦은 자국 · 왼쪽 위 문에서 이어지는 둥근 점 · 맨 왼쪽 위 벽 밑 비산흔 · 오른쪽 목욕 의자는 반응 없음

## CASE 13 · 초승달 각인 (2023, 하람시 새솔동 (가상의 수도권 신도시))

- 사건 파일: `cases/c13-drop-2023.js` · 이미지 14장 · 난이도 ★★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Stills from a 2023 new-town district of a Korean satellite city in November. CCTV frames: fixed high-angle fisheye, low-light sensor noise, greyish night-mode colour with a little sodium orange, H.264 compression blocking. Smartphone photos: 2020s phone camera, computational HDR, noise at night, harsh flash on close-ups. Police evidence photos: flat flash on a grey backdrop with a scale ruler. Officetels, narrow residential alleys with air-conditioner outdoor units, bright convenience stores. No on-screen overlays, no readable text or signs, no logos or brand marks, no identifiable faces (people only from behind, hooded or blurred), nothing graphic.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c13/cover — 기록실 폴더 표지 — 증거 봉투 속 휴대폰과 작은 지퍼백
- 저장 경로: `img/c13/cover.webp` · 비율: 4:3
```
A clear police evidence bag lying on a grey metal desk at night under cold fluorescent light: inside it a black smartphone with its lock screen faintly glowing and a tiny empty zip-lock bag; a yellow paper evidence tag tied to the bag with string. Shallow depth of field, quiet and heavy mood.
```

### c13/door — 초동 보고 — 새벽 804호 현관 앞 (폴리스라인)
- 저장 경로: `img/c13/door.webp` · 비율: 4:3
```
Smartphone photo at 3 a.m. of a narrow officetel corridor in a Korean new town: one dark grey apartment door with a digital door lock left slightly ajar, yellow police tape strung across it, a pair of worn sneakers by the door, harsh overhead corridor light. No people, no readable numbers.
```

### c13/cctv_drop — 후면 카메라 22:14 — 실외기 앞에 쪼그린 후드 남성과 골목 입구의 초록 킥보드
- 저장 경로: `img/c13/cctv_drop.webp` · 비율: 16:9
```
Fixed CCTV frame from a high rear-wall camera looking down a narrow residential alley at night: on the right-hand side a villa wall with a blue metal gate, and just right of the gate, nearer the camera, an air-conditioner outdoor unit; the alley runs away to the left toward a lit street; a man in a black hoodie and black backpack crouching in front of the unit with his back to the camera, a green shared electric kick-scooter parked far off at the alley entrance on the left. Fisheye distortion, night-mode grey noise, compression blocking.
```
- **꼭 보여야 할 것**: 높은 고정 카메라 시점 · 파란 철 대문 옆 에어컨 실외기 · 그 앞에 쪼그려 앉은 검은 후드·백팩 남성(뒷모습) · 골목 입구에 선 초록색 공유킥보드

### c13/cctv_pick — 후면 카메라 00:18 — 남색 패딩 남성이 실외기 아래를 더듬음 (피해자)
- 저장 경로: `img/c13/cctv_pick.webp` · 비율: 16:9
```
The same fixed CCTV view of the night alley (blue gate and outdoor unit on the right-hand side, the alley running away to the left): a young man in a navy padded jacket kneeling by the air-conditioner outdoor unit next to the blue gate, reaching one hand underneath it, face turned away from the camera. Fisheye, grainy night-mode noise, compression artifacts.
```
- **꼭 보여야 할 것**: 같은 골목 · 같은 실외기 · 남색 패딩 남성이 무릎을 굽혀 실외기 아래로 손을 넣는 자세 (얼굴 안 보임)

### c13/alley_day — 동네 커뮤니티 글 — 편의점 뒤 골목, 실외기 쪽으로 돌려 놓은 돔 카메라
- 저장 경로: `img/c13/alley_day.webp` · 비율: 4:3
```
Daytime smartphone photo of a narrow alley behind a small convenience store in a Korean residential district: a blue metal gate of a low villa, an air-conditioner outdoor unit right beside it, and on the back wall of the store across a low wall a small white dome security camera clearly angled toward the unit. Overcast light, a few trash bags, no people, no readable signs.
```
- **꼭 보여야 할 것**: 파란 철 대문 · 대문 옆 에어컨 실외기 · 담 너머 건물 뒷벽의 돔 카메라가 실외기 쪽을 향함

### c13/bread — 동네 맛집 글 — 새벽제과 소금빵 (피해자가 굽던 빵)
- 저장 경로: `img/c13/bread.webp` · 비율: 4:3
```
Early-morning smartphone photo in a small neighbourhood bakery: a black baking tray of freshly baked Korean salt-butter rolls, glossy golden crusts with coarse salt flakes, steam in the warm light, a flour-dusted wooden counter. Cosy, no people, no labels.
```

### c13/tablet — 국과수 감정서 — 초승달 각인 정제 (증거 사진)
- 저장 경로: `img/c13/tablet.webp` · 비율: 4:3
```
Forensic evidence photograph on a neutral grey backdrop with flat flash: a single small round white tablet inside a tiny clear evidence bag, a crescent-moon shape embossed on its top face, a black-and-white scale ruler along the bottom edge. Clinical, sharp focus, no text.
```
- **꼭 보여야 할 것**: 흰색 원형 정제 한 알 · 윗면에 초승달 모양 각인 · 작은 증거 봉투와 눈금자

### c13/kick — 하람킥 회신 — 이용자가 찍은 반납 사진 (초록 공유킥보드)
- 저장 경로: `img/c13/kick.webp` · 비율: 4:3
```
Top-down-ish smartphone photo taken as an e-scooter return picture at night: a green shared electric kick-scooter parked upright on paving tiles beside a subway station exit staircase, streetlight glare, slight blur. No people, no readable text or logos.
```
- **꼭 보여야 할 것**: 초록색 공유킥보드 한 대 · 지하철역 출구 계단 옆 · 밤

### c13/locker — 체포서 — 하람역 무인택배함 앞 (체포 현장)
- 저장 경로: `img/c13/locker.webp` · 비율: 4:3
```
Night photo of a bank of self-service parcel lockers beside a subway station exit in a Korean new town, grey metal doors in a grid, one small blue-lit touch screen, empty wet pavement, a police car light reflecting faintly blue and red on the metal. No people, no readable text, no logos.
```

### c13/store — 동네 커뮤니티 글 — 새벽 네 시의 하루마트 새솔중앙점
- 저장 경로: `img/c13/store.webp` · 비율: 4:3
```
Smartphone photo at 4 a.m. of a small bright convenience store on a quiet residential street in a Korean new town, seen from across the road: glowing glass front, an empty counter inside with a CCTV monitor screen visible beside the till, snack shelves, dark wet street. No people visible, no readable signage or logos.
```
- **꼭 보여야 할 것**: 새벽 어둠 속 환한 작은 편의점 · 유리창 너머 계산대 옆에 켜진 CCTV 모니터 · 손님 없음

### c13/room — 정밀 관찰 사진
- 저장 경로: `img/c13/room.webp` · 비율: 3:2
```
Forensic photograph taken straight down with an on-camera flash at 3 a.m. of the wooden desk of a young baker, under a clear glass sheet in a small studio apartment, just after paramedics left: under the glass at the upper centre a cream certificate with a small red round seal and a hand-written recipe sheet (illegible); a yellow sticky note with blue scribbles at the upper right; a round white analog alarm clock with hands only and a folded white baker cap at the right; a smartphone lying face-up at the left, its lock screen lit with one blurred notification; a tiny clear zip bag holding one white round tablet in the middle; a crumpled long thermal receipt at the lower right; a white paper pharmacy envelope at the lower left; a small milk carton and a charging cable.
```
- **꼭 보여야 할 것**: 왼쪽 가운데 켜진 휴대폰 · 가운데 알약 한 알 든 작은 지퍼백 · 오른쪽 위 노란 포스트잇 · 오른쪽 알람 시계와 흰 위생모 · 오른쪽 아래 구겨진 영수증 · 왼쪽 아래 약봉투 · 위 가운데 유리 밑 자격증

### c13/drop — 정밀 관찰 사진
- 저장 경로: `img/c13/drop.webp` · 비율: 4:3
```
A hurried smartphone photo at night with harsh phone flash in a narrow residential alley, the kind a street dealer sends as a "drop location": a blue steel double gate between red-brick pillars at the left, a grey gas meter on the concrete wall beside the gate, a white air-conditioner outdoor unit on two small concrete feet against the wall in the middle with a strip of black electrical tape stuck in the gap under it, a small blank white sign board with a red band on the wall at the right, beyond the wall at the top right the corner of a building with a white dome security camera looking down toward the unit, two cigarette butts on the wet ground at the lower right, the alley running off into the dark.
```
- **꼭 보여야 할 것**: 왼쪽 파란 철 대문 · 대문 옆 가스 계량기 · 가운데 실외기와 받침 아래 검정 테이프 · 오른쪽 위 담 너머 건물의 돔 카메라 · 빨간 띠 안내판 · 바닥의 꽁초 두 개

### c13/drop_1006 — 전후 대조 — 정우진 사진첩, 10월 6일 같은 자리의 좌표 사진
- 저장 경로: `img/c13/drop_1006.webp` · 비율: 4:3
```
Edit of the drop photo (same phone, same spot, same framing, six weeks earlier on 6 October 2023): the red-banded sign board removed from the concrete wall (bare stained concrete), the lens module behind the smoked dome cover faintly visible turned to the right and down (toward the store back door), three dumped white food-waste trash bags (one torn) at the foot of the wall right of the unit, the small red maple at the right edge still green. Everything else pixel-identical to drop.
```
- **꼭 보여야 할 것**: drop 과 같은 구도 · 안내판 없는 빈 벽 · 돔 덮개 속 렌즈가 오른쪽 아래를 봄 · 실외기 오른쪽 담 밑 음식물 쓰레기봉투 세 개 (하나 터짐) · 받침 아래 검정 테이프는 그대로 · 오른쪽 끝 나무는 아직 푸름

### c13/counter — 정밀 관찰 사진
- 저장 경로: `img/c13/counter.webp` · 비율: 3:2
```
Smartphone photo taken by a young police officer from behind the checkout counter of a small, bright Korean neighbourhood convenience store at night under white LED light: a black security monitor with a four-way split view at the upper left, its lower-left quadrant showing a dark alley with a blue gate; a staff work-schedule grid sheet taped to the wall at the top centre (illegible marks); an empty wicker bread basket on a small wall shelf at the upper right; two paper cups of instant coffee on the counter; a tall white self-service parcel kiosk with a blank blue screen at the right edge; under the counter at the lower left a black router with two green lights and an old closed laptop on a charging cable.
```
- **꼭 보여야 할 것**: 왼쪽 위 네 칸 CCTV 모니터 (왼쪽 아래 칸에 파란 대문 골목) · 벽의 근무표 · 빈 빵 바구니 · 종이컵 두 개 · 오른쪽 택배 키오스크 · 계산대 밑 공유기와 노트북

## CASE 14 · 귤 하나 (2021, 가온시 솔매동 일대 (가상 도시))

- 사건 파일: `cases/c14-runner-2021.js` · 이미지 13장 · 난이도 ★★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Photos and stills from a mid-sized Korean city in late November 2021. Smartphone photos: 2021 phone camera, slightly over-processed HDR, cool grey daylight or harsh fluorescent light, mild JPEG compression, casual framing. CCTV and ATM camera stills: high-angle wide lens, low resolution, H.264 blocking, greenish fluorescent cast, washed-out blacks. Old low-rise villas, a traditional market, a bus terminal, delivery scooters with square rear boxes. No on-screen timestamps or overlays, no readable text, numbers or license plates, no logos or brand marks, no identifiable faces (people only from behind, helmeted, masked or blurred), nothing graphic.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c14/cover — 기록실 폴더 표지 — 증거 봉투에 든 업무폰과 쇼핑백, 귤 한 개
- 저장 경로: `img/c14/cover.webp` · 비율: 4:3
```
Top-down photo on a grey police desk under fluorescent light: a cheap black smartphone sealed in a clear evidence bag with a yellow paper tag, beside a folded dark paper shopping bag in a second evidence bag, and a single tangerine resting at the edge of the desk. Quiet, heavy mood.
```
- **꼭 보여야 할 것**: 증거 봉투 속 휴대폰 · 종이 쇼핑백 · 책상 가장자리의 귤 한 개

### c14/oksun — 권옥순 휴대폰 사진 — 골목을 걸어 나가는 남학생 뒷모습 (창유리 너머)
- 저장 경로: `img/c14/oksun.webp` · 비율: 4:3
```
Shaky smartphone photo taken through a slightly dirty window of a low-rise Korean villa: a narrow alley below, a tall slim teenage boy seen from behind walking away, black long padded coat down to the knees, white sneakers with a thin red stripe at the heel, a dark paper shopping bag in his right hand. Motion blur, grey late-morning light, no face visible.
```
- **꼭 보여야 할 것**: 검은 롱패딩 · 흰 운동화 뒤축 빨간 줄 · 오른손 쇼핑백 · 뒷모습만

### c14/lock — 업무폰 잠금화면 — 알림 배너 세 개 (글자 흐림)
- 저장 경로: `img/c14/lock.webp` · 비율: 4:3
```
Close-up photo of a cheap black budget smartphone lying on a police desk, its lock screen lit with three stacked notification banners from a messenger app; the banner text is too small and blurred to read. Fluorescent reflections on the glass.
```
- **꼭 보여야 할 것**: 알림 배너 3개 · 글자는 읽을 수 없게

### c14/park — 터미널 주차장 출구 CCTV — 배달통 단 이륜차 뒷모습
- 저장 경로: `img/c14/park.webp` · 비율: 16:9
```
High-angle CCTV still of a bus terminal parking lot exit at midday: a delivery scooter seen from behind leaving through the barrier, rider in a black helmet, a square white rear delivery box whose rear left corner is cracked and taped over with shiny silver duct tape in an X; the license plate is a white smear of glare. Wide lens, low resolution, compression blocking.
```
- **꼭 보여야 할 것**: 배달통 뒤쪽 왼쪽 모서리의 은색 X자 테이프 · 번호판은 반사로 읽을 수 없음 · 검은 헬멧

### c14/atm — ATM 촬영 영상 — 헬멧 쓴 사람, 왼손 주황 장갑
- 저장 경로: `img/c14/atm.webp` · 비율: 4:3
```
Fish-eye ATM camera still: a person wearing a black full-face motorcycle helmet with one thin white stripe on the side and the visor down, standing close to the machine; the left hand in an orange rubber-coated work glove raised toward the cash slot. Dim bank vestibule light, heavy compression, greenish cast.
```
- **꼭 보여야 할 것**: 검은 헬멧 옆면 흰 줄 하나 · 왼손 주황 코팅 장갑 · 얼굴 안 보임

### c14/bankbook — 피해자 통장과 문진표 사본
- 저장 경로: `img/c14/bankbook.webp` · 비율: 4:3
```
Photo of an old worn Korean savings passbook lying open on a floral vinyl tablecloth, a yellow sticky note with two short handwritten words stuck inside the cover (illegible), next to a photocopied bank form. Warm indoor light, a pair of reading glasses nearby.
```
- **꼭 보여야 할 것**: 포스트잇 글씨는 흐리게 · 돋보기안경

### c14/calendar — 현관 안쪽 벽 달력 뒷장 — 피해자의 볼펜 메모
- 저장 경로: `img/c14/calendar.webp` · 비율: 4:3
```
Smartphone photo of the back of a paper wall calendar page flipped up in an old Korean living room, covered with dense lines of blue ballpoint handwriting from an elderly hand (illegible), a beige landline telephone on a small cabinet below. Soft window light.
```
- **꼭 보여야 할 것**: 볼펜 메모 글씨는 읽을 수 없게 · 아래에 유선 전화기

### c14/fakedoc — 위조 확인서 — 가짜 직인, 오른쪽 가장자리 회색 줄 (감정 대조 증거)
- 저장 경로: `img/c14/fakedoc.webp` · 비율: 4:3
```
Photo of a single sheet of A4 paper on top of a wooden shoe cabinet in a Korean entryway: an official-looking black-and-white laser printout with a circular emblem at the top and a red circular seal stamp at the lower right, text blurred and unreadable. Seen at an angle to the light, a faint grey vertical streak runs along the right edge and tiny faint dots repeat at even intervals down the left margin.
```
- **꼭 보여야 할 것**: 오른쪽 가장자리 회색 세로 줄 · 왼쪽 여백에 같은 간격으로 되풀이되는 흐린 점 · 빨간 둥근 도장 · 글자는 읽을 수 없게

### c14/stakeout — 다래주공 3단지 입구 — 잠복 차량 안에서 본 저녁
- 저장 경로: `img/c14/stakeout.webp` · 비율: 16:9
```
Dusk view through the windshield of a parked unmarked car: the entrance of a 1990s Korean low-rise apartment block, beige walls, a few lit windows, an elderly woman with a cloth bag entering the doorway seen from behind, parked cars, streetlights coming on. Faint reflection of the dashboard on the glass.
```
- **꼭 보여야 할 것**: 할머니는 뒷모습 · 동 번호 등 숫자·글자 없음

### c14/market — 피해자가 보여 준 옛 사진 — 1990년대 솔매시장 반찬가게
- 저장 경로: `img/c14/market.webp` · 비율: 4:3
```
Smartphone photo of an old faded 1990s color print lying on a table: a small side-dish stall in a traditional Korean market, trays of kimchi and seasoned vegetables under a striped awning, a middle-aged woman in an apron seen from behind arranging trays. The print has creased corners and a color shift; the phone adds slight glare.
```
- **꼭 보여야 할 것**: 옛 인화 사진을 휴대폰으로 다시 찍은 느낌 · 앞치마 여성은 뒷모습

### c14/scooter — 압수물 — 예비 이륜차 4417 배달통 뒤쪽의 은색 X자 테이프
- 저장 경로: `img/c14/scooter.webp` · 비율: 4:3
```
Police evidence photo in an outdoor back lot on an overcast day: the rear of a white square delivery box mounted on a small scooter, its rear left corner cracked and taped over with shiny silver duct tape in an X; the license plate area below is blurred out. A blank numbered evidence marker tent on the ground (no readable text).
```
- **꼭 보여야 할 것**: 배달통 뒤쪽 왼쪽 모서리의 은색 X자 테이프 (park 캡처와 같은 자리) · 번호판 흐림

### c14/sk_door — 정밀 관찰 사진
- 저장 경로: `img/c14/sk_door.webp` · 비율: 3:2
```
Police photo at noon in the shared corridor of a 1990s Korean low-rise villa: beige walls, terrazzo floor, stairs going down at the lower right. A dark green metal front door stands open, hinged on the left, showing a small entryway. A row of grey metal mailboxes on the corridor wall at the left with a yellow flyer half stuck in the top; inside, a paper wall calendar with a red header, its page slightly lifted; on a low wooden shoe cabinet one printed sheet with a faint red round stamp and a translucent bag of tangerines; a pair of brown fur-lined winter slippers on the entry floor; a small white dome camera on the corridor ceiling at the top right; a round basket of green onions at the far lower left in front of the neighbouring door.
```
- **꼭 보여야 할 것**: 왼쪽 우편함과 노란 전단 · 열린 초록 현관문 · 안쪽 벽 달력 · 신발장 위 종이 한 장과 귤 봉지 · 바닥의 털신 · 오른쪽 위 천장 돔 카메라 · 왼쪽 아래 쪽파 바구니

### c14/sk_locker — 정밀 관찰 사진
- 저장 경로: `img/c14/sk_locker.webp` · 비율: 3:2
```
High-angle security-camera still inside a small Korean intercity bus terminal waiting hall at 11:21 in the morning, wide lens, washed-out colours, fluorescent light: a bank of grey metal coin lockers at the left with one door open and its compartment empty; a rider in a black full-face helmet with the visor down and one thin white stripe, black jacket, reaching into the locker with the left hand in an orange rubber-palm work glove while the bare right hand holds a dark navy paper shopping bag; a round wall clock with hands only at the top centre; a person in a black long padded coat seen from behind on a metal bench in the lower middle, head bowed over a phone, a single tangerine in the right hand; glass entrance doors at the right with a delivery scooter just outside, its square white rear box patched with silver duct tape in an X, the plate washed out to a white smear.
```
- **꼭 보여야 할 것**: 왼쪽 보관함과 열린 빈 칸 · 흰 줄 하나 있는 검은 헬멧 · 왼손에만 주황 장갑 · 벽시계 · 의자에 앉은 뒷모습 (오른손에 귤) · 라이더 손의 짙은 쇼핑백 · 유리문 밖 배달통의 은색 X 테이프 · 하얗게 날아간 번호판

## CASE 15 · 워치가 멈춘 뒤 (2024, 가람시 미리내동 일대 (가상 도시))

- 사건 파일: `cases/c15-tracker-2024.js` · 이미지 14장 · 난이도 ★★★★★
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Korea, November 2024, a fictional mid-sized city at night. Smartphone photos: modern phone night mode, slight noise and over-sharpening, cold white LED and sodium streetlight, wet asphalt and gravel after a short shower. CCTV, elevator and helmet-camera frames: wide-angle fisheye, low-light sensor noise, H.264 compression blocking, washed-out blacks. Forensic photos: harsh on-camera flash, yellow scale rulers, blue nitrile gloves. Everyday details of 2020s Korean villa (dasedae) alleys, officetel entryways and industrial outskirts. No on-screen timestamps or overlays, no readable text, license plates or logos, no identifiable faces (people only from behind, from above, or as silhouettes), nothing graphic, no injuries.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c15/libnote — 도서관 반납대 위 쪽지와 캔커피
- 저장 경로: `img/c15/libnote.webp` · 비율: 4:3
```
2024 smartphone photo under cold library fluorescent light: on a returns desk, a small folded memo note written in round, bubbly gel-pen strokes that end in wavy tilde marks (the writing only as soft blurred strokes, illegible), lying next to an unopened can of coffee with no logo, a stamp pad and a small stack of library books. No people, no readable text, no logos.
```
- **꼭 보여야 할 것**: 접은 쪽지 (둥근 젤펜 획·물결표, 읽히지 않게) · 따지 않은 캔커피 (상표 없음) · 도서관 반납대 · 스탬프 패드와 책

### c15/cover — 기록실 폴더 표지 — 폴리스 라인이 쳐진 밤의 빌라 주차장과 은색 경차
- 저장 경로: `img/c15/cover.webp` · 비율: 4:3
```
Night photo of the narrow outdoor parking lot behind a four-story Korean villa (dasedae) building: a single small silver hatchback parked alone under one white LED wall light, yellow police tape strung across the lot entrance, wet asphalt and gravel glistening after a short shower, faint blue and red patrol-car light reflecting off the wall from outside the frame, a fallen sports bag near the entrance steps, empty and quiet. Smartphone night mode, slight noise.
```

### c15/note_photo — 10.25 신고 첨부 — 앞유리 와이퍼에 끼워진 쪽지 (필적 대조의 기준 증거)
- 저장 경로: `img/c15/note_photo.webp` · 비율: 4:3
```
Smartphone photo taken on a cold autumn morning: a torn sheet of lined notebook paper, folded once, tucked under the windshield wiper of a small silver car, dew drops on the glass, three lines of blue ballpoint handwriting visible but blurred and unreadable, each line slanting upward to the right, a residential parking lot softly out of focus behind. No readable text.
```
- **꼭 보여야 할 것**: 와이퍼 밑에 끼운 줄 공책 종이 · 파란 볼펜 글씨(읽히지 않게) · 줄마다 오른쪽 위로 치켜 올라감

### c15/plate_photo — 피해자 휴대폰 사진 11.21 21:45:31 — 골목에 시동 켜 놓고 선 흰 박스카
- 저장 경로: `img/c15/plate_photo.webp` · 비율: 4:3
```
Smartphone photo taken at night from a building entrance toward a narrow dead-end residential alley in Korea: a white boxy compact car (tall kei-style hatchback) stopped in the alley with its engine running, red tail lights on, a little exhaust vapor in the cold air, the dark silhouette of a man in the driver seat seen through the rear window, a small plain square sticker on the rear side window, the rear license plate sharp and evenly lit, left as a plain blank white plate with no characters. Hand-held, slightly tilted, noisy, taken in a hurry.
```
- **꼭 보여야 할 것**: 흰 박스형 경차 · 시동 켜짐(미등·배기 김) · 운전석에 남자 실루엣 · 뒤 옆유리의 작은 사각 스티커 · 번호판은 또렷한 흰 판 (글자 없이 — 번호는 캡션이 준다)

### c15/cctv_lane — 구청 방범카메라 — 21:31 골목 입구로 들어오는 흰 박스카
- 저장 경로: `img/c15/cctv_lane.webp` · 비율: 4:3
```
High-angle fixed CCTV frame at night of the entrance of a narrow residential alley in a Korean neighborhood: a white boxy compact car with no badges entering the alley with its headlights on, the glare hiding the plate, dry matte asphalt with no puddles (the shower comes later), low villa walls on both sides, a single streetlight, grainy low-light noise, heavy compression, slight fisheye. No on-screen text or timestamps.
```

### c15/helmet_cam — 최우빈 헬멧 카메라 21:39 — 골목 안쪽의 흰 박스카, 고개 숙이는 운전자
- 저장 경로: `img/c15/helmet_cam.webp` · 비율: 16:9
```
Helmet-camera frame from a delivery motorbike rider at night, very wide fisheye view with the handlebar and a small phone mount along the bottom edge, riding slowly past a white boxy compact car parked in a narrow residential alley with its engine running, a man in the driver seat ducking his head, the empty passenger seat, the rear license plate in frame but unreadable, a small plain square sticker on the rear side window, exhaust vapor, streetlight flare, motion blur and compression. No readable text.
```
- **꼭 보여야 할 것**: 흰 박스형 경차 · 운전석 남자가 고개를 숙임 · 조수석은 빔 · 뒤 옆유리 작은 사각 스티커

### c15/tracker_photo — 현장 사진 관찰 지점 — 범퍼 안쪽의 위치추적기 감식 사진
- 저장 경로: `img/c15/tracker_photo.webp` · 비율: 4:3
```
Forensic flash photograph looking up under the rear bumper of a small silver car: a matchbox-sized matte black plastic box stuck by magnet to the inner steel panel, fine fingernail scratches around its charging-port cover, a clean dust-free outline around it on the otherwise dusty metal, a yellow forensic scale ruler below, a blue-gloved finger pointing at it. Harsh flash, shallow depth of field. No readable text or logos.
```
- **꼭 보여야 할 것**: 성냥갑만 한 검은 상자 · 충전 덮개 둘레 긁힘 · 상자 둘레만 먼지 없음 · 노란 자

### c15/shoes — 순찰 확인 보고 — 1203호 현관 (마른 실내화, 젖은 운동화)
- 저장 경로: `img/c15/shoes.webp` · 비율: 4:3
```
Flash photo taken by a patrol officer of the small tiled entryway of a Korean officetel studio at night: a pair of grey indoor slippers, completely dry, and next to them a pair of dark sneakers soaked through, water beads on the uppers, grey muddy water on the soles and a small puddle forming on the tiles; the hem of someone's dark jeans just entering the top edge, also wet. No faces, no text.
```
- **꼭 보여야 할 것**: 실내화는 말라 있음 · 운동화 한 켤레만 젖음(물방울·밑창의 회색 흙탕물·작은 물웅덩이)

### c15/elev_cam — 한빛오피스텔 엘리베이터 CCTV 22:59 — 편의점 봉지를 든 남자
- 저장 경로: `img/c15/elev_cam.webp` · 비율: 4:3
```
Elevator CCTV frame from the top corner, looking down at a tall man in a black padded jacket and a baseball cap seen from above and behind, holding a white convenience-store plastic bag with beer cans, his jacket shoulders darkened by rain, wet sneakers leaving marks on the steel floor, harsh fluorescent light, fisheye distortion, grainy. No face visible, no text.
```
- **꼭 보여야 할 것**: 검은 점퍼·모자 · 편의점 봉지(맥주 캔) · 어깨와 운동화가 젖음 · 얼굴 안 보임

### c15/watch_found — 스마트워치 발견 보고 — 갈매사거리 화단
- 저장 경로: `img/c15/watch_found.webp` · 비율: 4:3
```
Night flash photo of a roadside flower bed at a suburban intersection: wet dark soil, wilted chrysanthemums, and a black smartwatch lying face-up with a cracked screen, one side of its rubber strap torn off at the lug while the buckle end is still fastened in a closed loop; a yellow evidence marker tent beside it (number unreadable), the curb and asphalt at the edge of the frame. No readable text.
```
- **꼭 보여야 할 것**: 화면 깨진 검은 스마트워치 · 스트랩 한쪽이 뜯겨 나감 · 버클 쪽은 채워진 고리 모양

### c15/futsal — 버들FC 단톡 사진 — 경기 전 풋살장 (골키퍼가 다솜)
- 저장 경로: `img/c15/futsal.webp` · 비율: 4:3
```
Smartphone group photo at an outdoor futsal court at night under floodlights: a women's amateur team seen from behind as they walk onto the court in orange training bibs, one player in a blue goalkeeper jersey raising a gloved hand high, green artificial turf, the goal net in the foreground, warm and cheerful mood. No faces visible, no text or logos.
```

### c15/carwash — 건축물 조회 거리뷰 — 산업로 188, 문 닫은 셀프세차장과 기계실 철문
- 저장 경로: `img/c15/carwash.webp` · 비율: 16:9
```
Street-view style daytime photo of a closed-down coin-operated car wash on a bleak industrial road on the outskirts of a Korean city: a faded canopy over four wash bays with roll-down shutters pulled down, weeds in the cracked concrete, a small grey steel door to a machine room at the side with a padlock hasp, an old sign board with its lettering peeled away, overcast sky. No readable text or logos.
```
- **꼭 보여야 할 것**: 셔터 내린 세차 부스 4칸 · 옆에 기계실 철문(자물쇠 고리)

### c15/carlot — 현장 사진 (정밀 관찰) — 피해자 차량 뒤, 미리내빌라 주차장
- 저장 경로: `img/c15/carlot.webp` · 비율: 3:2
```
Forensic photograph at 11 p.m. taken from behind a small silver hatchback parked in the narrow lot behind a four-storey Korean villa just after a rain shower, lit by a white work light on the far wall, a faint blue and red patrol-car glow at the right, wet gravel and asphalt glistening. Over the villa entrance at the upper left a small white security camera whose black power cable hangs loose, unplugged; a sheet of white paper with illegible marker scrawl tucked under the rear wiper; a small matte black box stuck under the rear bumper; a palm-sized dry rectangle on the wet ground beside the left rear wheel; at the lower right against the wall a tipped-over sports bag and a torn plastic bag with tangerines rolled out.
```
- **꼭 보여야 할 것**: 가운데 은색 해치백 뒷모습 · 뒷유리 와이퍼 밑 종이 · 뒤 범퍼 밑 작은 검은 상자 · 왼쪽 뒷바퀴 옆 마른 직사각형 · 오른쪽 아래 엎어진 가방과 귤 · 왼쪽 위 전원선이 빠진 벽 카메라

### c15/carlot_2154 — 전후 대조 — 21:54 순21호 도착 사진, 같은 자리 (왼쪽 뒷바퀴 옆에 떨어진 휴대폰)
- 저장 경로: `img/c15/carlot_2154.webp` · 비율: 3:2
```
Edit of carlot (same frame, same pixels): the same lot at 21:54 during the shower, before anyone touched it — a black smartphone lies flat with its dark screen up on the wet gravel beside the left rear wheel, exactly over the patch that is dry at 23:05, beaded with raindrops and half in the wheel's shadow. Nothing else changes.
```
- **꼭 보여야 할 것**: 지금 사진(carlot)과 픽셀까지 같은 구도 · 23:05에 마른 직사각형 자리에 검은 휴대폰 (화면 꺼짐 · 빗방울) · 그 밖에는 바꾸지 않음

## CASE 16 · 일곱 번째 숟가락 (1963, 북우랄 보팅뇨르 산 (가상 지명))

- 사건 파일: `cases/c16-ural-1963.js` · 이미지 19장 · 난이도 ★★★★★
- **혐오감 주의 사건 (빨간 별)**: 폴더 표지에는 게임이 「혐오감 주의」 스티커를 붙이고 흐리게 처리한다. 🔞 그림은 흐리게 가려진 채 나오고 눌러야 보인다. **수위** — 범행 흔적은 진하게: 벽의 비산흔, 바닥의 낙하흔, 닦아 낸 호 모양 자국, 줄눈·배수구에 스민 피, 피가 밴 포대·봉투, 루미놀 반응. 시신은 천·방수포·포대·봉투에 가려진 채로, 손·아래팔·발, 비닐 너머 비치는 팔다리 윤곽, 매듭에 걸린 머리카락 정도까지. 절단면·장기·상처·죽은 사람의 얼굴은 넣지 않는다. 생성 AI 가 거절하면 한 단계 낮춰(예: 손 → 비닐 너머 윤곽) 다시 만들고 저장한다.
- **공통 스타일** (각 프롬프트 뒤에 붙이기):
```
Northern Urals, USSR, winter and spring 1963: black-and-white 35 mm photographs (Zorki / FED camera look, fine to medium grain, slightly soft lens, plain documentary framing) taken by hikers and by district investigators. Period-correct Soviet clothing and objects only. No borders, no captions, no stamps, no logos, no readable text unless asked for. Every face is invented and resembles nobody real. Dead people are only shown covered, from behind or as boots and clothing: no open wounds, no dead faces.
```
- **생성 규칙 v2 적용**: 공통 스타일 뒤에 맨 위 「추가 스타일」 문단도 붙인다.

### c16/cover — 기록실 폴더 표지 — 눈 덮인 등성이의 천막과 숲으로 내려가는 발자국
- 저장 경로: `img/c16/cover.webp` · 비율: 4:3
```
Winter 1963 black-and-white photograph of a lonely mountain shoulder in the Northern Urals at dawn: a small torn canvas tent half pressed down by wind-packed snow, and five lines of footprints leading away from it down the slope toward a dark forest edge far below; a low heavy sky. No people.
```
- 주의: 표지는 흐림 처리 없이 보인다. 시신과 핏자국을 넣지 않는다.

### c16/plan — 등성이 약도 (지도의 바탕)
- 저장 경로: `img/c16/plan.webp` · 비율: 4:3
```
Hand-drawn investigator sketch map on cream paper: contour lines of a ridge falling to the north-east, a forest edge in the upper right, a gully with a stream in the lower middle, a dashed marked trail running to the lower right corner. No writing.
```

### c16/spoons7 — 유류품 사진 — 담요 위에 늘어놓은 숟가락 일곱 개
- 저장 경로: `img/c16/spoons7.webp` · 비율: 4:3
```
Evidence photograph taken straight down onto a coarse dark blanket: seven spoons laid side by side in one row; the seventh, at the far right, is old worn aluminium with a hole drilled through the end of its handle.
```
- **꼭 보여야 할 것**: 숟가락 일곱 개 · 맨 오른쪽 것 자루 끝에 구멍 · 한쪽 가장자리가 닳아 평평함

### c16/train_frame — 필름 1통 4번 — 기차 창에 숟가락을 비춰 든 베라
- 저장 경로: `img/c16/train_frame.webp` · 비율: 4:3
```
Amateur snapshot inside a Soviet hard-class sleeping carriage in January 1963: a young woman by the frosted window holds up a worn aluminium spoon against the light; a small hole is drilled at the end of its handle.
```
- **꼭 보여야 할 것**: 창에 비춰 든 숟가락 · 자루 끝의 구멍

### c16/table_hands — 필름 1통 21번 — 관측소 식탁에서 잔을 감싸 쥔 손
- 저장 경로: `img/c16/table_hands.webp` · 비율: 4:3
```
Amateur snapshot at a long wooden table inside a remote mountain weather station in February 1963: a man whose face is cut off above the mouth holds a white enamel mug in both bare hands; every finger is whole.
```
- **꼭 보여야 할 것**: 두 손 다 온전한 다섯 손가락 · 새끼손가락 손톱이 보임 · 얼굴은 입 위에서 잘림

### c16/footprints — 현장 사진 — 솟아 있는 맨발 자국과 스키 자국
- 저장 경로: `img/c16/footprints.webp` · 비율: 4:3
```
Investigator photograph on a windswept mountain slope: barefoot and stockinged footprints standing up as raised columns of packed snow, in parallel evenly spaced lines, and to their right one pair of ski tracks raised to the same height.
```
- **꼭 보여야 할 것**: 발자국과 스키 자국이 모두 솟아 있음 · 높이가 같음 · 나란함

### c16/tape — 자기온도계 기록지 — 2월 5일 낮부터 6일 낮까지
- 저장 경로: `img/c16/tape.webp` · 비율: 4:3
```
A strip of recording paper from a drum thermograph: cream paper with orange curved time lines and horizontal temperature lines, one violet ink line that runs level, then falls steeply, then levels out; small vertical ticks at three observation hours.
```

### c16/tent_site — 천막 검증 조서 첨부 — 찢긴 천막과 안에 남은 등산화
- 저장 경로: `img/c16/tent_site.webp` · 비율: 4:3
```
Investigator photograph, February 1963: a canvas tent half pressed down by packed snow on a bare slope, its long wall slashed open; through the opening five pairs of boots stand in a neat row with rucksacks behind them; two searchers in padded jackets seen from behind at the edges.
```
- **꼭 보여야 할 것**: 등산화 다섯 켤레 · 긴 칼자국 · 지붕 모서리의 작은 구멍

### c16/fire_site — 모닥불 자리 검증 조서 첨부 — 낙엽송 밑, 덮개를 씌운 두 사람 🔞 열람 주의
- 저장 경로: `img/c16/fire_site.webp` · 비율: 4:3
```
Investigator photograph at the edge of a northern forest, February 1963: under an old larch with broken lower branches lie the remains of a small fire, and beside it two people completely covered by a rough blanket; only two feet in torn wool socks show.
```
- 주의: 얼굴·상처는 보이지 않게. 덮개와 발끝까지만.

### c16/den_site — 모닥불 자리 검증 조서 첨부 — 눈굴 🔞 열람 주의
- 저장 경로: `img/c16/den_site.webp` · 비율: 4:3
```
Investigator photograph: a low den dug into a snowbank; inside, on fir branches, two people lie with their backs to the camera, wearing a mixture of other people's clothes with patches cut out; a lantern and a shovel at the opening.
```
- 주의: 얼굴은 보이지 않게.

### c16/larch — 모닥불 자리 검증 조서 첨부 — 낙엽송에 새긴 글자
- 저장 경로: `img/c16/larch.webp` · 비율: 4:3
```
Close photograph of an old larch trunk in winter: a book-sized area of bark has been peeled away and two lines of large uneven Cyrillic capitals are cut into the pale wood with a pocket knife: "НЕ" above "ЛАПИН".
```
- **꼭 보여야 할 것**: 글자는 정확히 두 줄, 위 「НЕ」 아래 「ЛАПИН」. 틀린 글자 없음.

### c16/gully — 골짜기 검증 조서 첨부 — 눈더미 밑에서 드러난 사람 🔞 열람 주의
- 저장 경로: `img/c16/gully.webp` · 비율: 4:3
```
Investigator photograph in a mountain gully in May 1963: from under a melting overhang of old snow the legs of a person in wool trousers and fully laced boots stick out over a trickle of meltwater; the upper body is still under the snow; two men stand far up the slope.
```
- 주의: 윗몸·얼굴·상처는 눈 밑에.

### c16/morgue — 검시 의견서 첨부 — 덮개를 씌운 다섯 사람 🔞 열람 주의
- 저장 경로: `img/c16/morgue.webp` · 비율: 4:3
```
Small district hospital mortuary in March 1963: five tables with people completely covered by white sheets, one hand hanging out from under the nearest sheet; folded clothes with blank tags on a bench; a doctor in white seen from behind at a desk by the window.
```
- 주의: 얼굴·상처는 보이지 않게.

### c16/station_ext — 근무표 첨부 — 세들로비나 관측소
- 저장 경로: `img/c16/station_ext.webp` · 비율: 4:3
```
A remote Soviet mountain weather station in winter 1963: a low log house with smoke, a tall radio mast, a white louvred instrument screen on legs, and a rope strung on posts from the house to the screen.
```

### c16/peshnya — 비품 대장 첨부 — 얼음 끌 1호
- 저장 경로: `img/c16/peshnya.webp` · 비율: 4:3
```
Evidence photograph on a plain table: an ice chisel, a long wooden shaft ending in a heavy forged iron spike with a square cross-section that tapers to a point; a folding wooden ruler beside it; a blank paper tag tied on.
```
- **꼭 보여야 할 것**: 쇠끝 단면이 정사각형

### c16/news61 — 「북부 노동자」 1961년 9월 17일 — 관측소 사람들
- 저장 경로: `img/c16/news61.webp` · 비율: 4:3
```
Coarse halftone newspaper photograph from September 1961: four people in padded jackets stand in front of a white instrument screen; the oldest, a tall man in a fur hat at the far left, has turned his head away from the camera.
```
- **꼭 보여야 할 것**: 맨 왼쪽 남자는 얼굴이 보이지 않게 고개를 돌림

### c16/diary — 등산일지 첨부 — 잘려 나간 두 장
- 저장 경로: `img/c16/diary.webp` · 비율: 4:3
```
An open notebook lying on a wooden table: the left page is full of blurred handwriting; in the fold two leaves have been cut out with a knife, leaving two narrow straight stubs; the right page is blank; a pencil on a string.
```
- **꼭 보여야 할 것**: 제본 쪽에 반듯한 밑동 둘

### c16/notebook — 감정서 첨부 — 펴서 말린 수첩 여섯 장
- 저장 경로: `img/c16/notebook.webp` · 비율: 4:3
```
Laboratory photograph: six small water-damaged notebook pages, washed almost blank, laid flat in a row under a sheet of glass; tweezers and a magnifier at the edge.
```

### c16/cairn — 돌무지 재검증 첨부 — 밑동의 얼룩 🔞 열람 주의
- 저장 경로: `img/c16/cairn.webp` · 비율: 4:3
```
Investigator photograph in May 1963: a waist-high cairn of flat stones with a wooden post on a bare ridge; in the old snow at its foot a dark stain has come up as the snow melted, marked with small paper flags. No people.
```
