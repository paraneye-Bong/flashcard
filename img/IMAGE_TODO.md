# Flashcard V3 일러스트 생성 진행 현황 & 화풍 가이드 (`IMAGE_TODO.md`)

> 다음 대화나 할당량 리셋 이후 **"img/IMAGE_TODO.md 보고 남은 이미지 9~10장 이어서 생성해 줘"**라고 요청하면, 아래 화풍·최적화 규칙 그대로 중복 없이 이어서 생성합니다.

---

## 1. 공통 화풍 마스터 프롬프트 (전 카드 통일 기준)

```text
Vertical 3:4 full-bleed hand-painted Ghibli-inspired gouache and soft ink illustration matching a cohesive Taiwanese food & daily-life flashcard deck.
Warm nostalgic golden-amber lighting, delicate hand-drawn ink outlines, soft watercolor/gouache brush texture, cozy soft-focus Taiwanese eatery or sunlit kitchen background.
Main subject prominently centered on a warm wooden table.
Leave the bottom 20% of the frame visually calm and slightly darker shaded wood foreground so white Korean overlay text will be clearly readable.
CRITICAL: Strictly NO text, NO letters, NO Chinese/Korean/English characters, NO signs, NO menu writing, NO numbers, NO watermarks anywhere in the image.
```

## 2. 저장 & 최적화 규칙
* **저장 경로**: `f:\Antigravity-test\flash_card\img\{imageKey}.jpg`
* **해상도 / 압축**: `720×960` (3:4 레티나 2×), JPEG 품질 `84` (~100~150KB)
* **동시 호출 팁**: `image-generator` 동시 호출은 **최대 2개**로 유지 (5개 이상 동시 요청 시 503 혼잡 발생 가능), 5시간 주기당 약 9~10장 생성

---

## 3. 진행 요약 (TW + ES 공용 일러스트 기준)
* **완료**: **39장** (`white_rice`, `apple`, `menu`, `water`, `egg`, `fried_egg`, `chopsticks`, `cup`, `straw`, `waiter`, `spoon`, `bowl`, `beef_noodle_soup`, `beef_tripe_noodle`, `braised_pork_dry_noodle`, `sesame_paste_noodle`, `boiled_dumpling`, `dumpling_soup`, `beef_soup`, `beef_tripe_soup`, `wide_noodle`, `thin_noodle`, `soup`, `pork`, `chicken`, `lamb`, `oyster`, `tofu`, `cilantro`, `fried_rice`, `sauce_rice_bowl`, `wonton`, `xiaolongbao`, `gua_bao`, `pork_ribs`, `braised_pork_rice`, `chicken_rice`, `blanched_greens`, `meatball_soup`)
* **남은 생성 대상**: **83장** (`TW` 42장 + `ES` 신규 41장)
* **제외 (텍스트 카드 유지)**: `TW` 동사·형용사·조리법 13개, `ES` 동사·조리·주문 표현 10개(`reservar`, `asar`, `freír`, `a la plancha`, `hervir`, `picante`, `la cuenta`, `pedir`, `pagar`, `para llevar`)

---

## 4. 완료된 이미지 (39장)
- [x] `tw_0001` | `apple.jpg` | 蘋果 (사과) *(TW·ES 공용)*
- [x] `tw_0002` | `egg.jpg` | 雞蛋 (달걀) *(TW·ES 공용)*
- [x] `tw_0003` | `fried_egg.jpg` | 荷包蛋 (달걀 프라이) *(TW·ES 공용)*
- [x] `tw_0004` | `menu.jpg` | 菜單 (메뉴판) *(TW·ES 공용)*
- [x] `tw_0006` | `waiter.jpg` | 服務生 (종업원) *(TW·ES 공용)*
- [x] `tw_0007` | `white_rice.jpg` | 白飯 (쌀밥) *(TW·ES 공용)*
- [x] `tw_0008` | `water.jpg` | 水 (물) *(TW·ES 공용)*
- [x] `tw_0009` | `chopsticks.jpg` | 筷子 (젓가락)
- [x] `tw_0013` | `beef_noodle_soup.jpg` | 牛肉麵 (우육면)
- [x] `tw_0014` | `beef_tripe_noodle.jpg` | 牛雜麵 (우잡면)
- [x] `tw_0015` | `braised_pork_dry_noodle.jpg` | 魯肉乾麵 (루로우면)
- [x] `tw_0016` | `sesame_paste_noodle.jpg` | 麻醬麵 (마장면)
- [x] `tw_0017` | `boiled_dumpling.jpg` | 水餃 (물만두)
- [x] `tw_0018` | `dumpling_soup.jpg` | 湯餃 (만두탕/탕교)
- [x] `tw_0019` | `beef_soup.jpg` | 牛肉湯 (우육탕)
- [x] `tw_0020` | `beef_tripe_soup.jpg` | 牛雜湯 (우잡탕)
- [x] `tw_0021` | `wide_noodle.jpg` | 寬麵 (넓은 면)
- [x] `tw_0022` | `thin_noodle.jpg` | 細麵 (얇은 면)
- [x] `tw_0023` | `soup.jpg` | 湯 (국물/탕 요리) *(TW·ES 공용)*
- [x] `tw_0029` | `pork.jpg` | 豬肉 (돼지고기) *(TW·ES 공용)*
- [x] `tw_0030` | `chicken.jpg` | 雞肉 (닭고기) *(TW·ES 공용)*
- [x] `tw_0031` | `lamb.jpg` | 羊肉 (양고기) *(TW·ES 공용)*
- [x] `tw_0032` | `oyster.jpg` | 蚵仔 (굴)
- [x] `tw_0033` | `tofu.jpg` | 豆腐 (두부)
- [x] `tw_0034` | `fried_rice.jpg` | 炒飯 (볶음밥)
- [x] `tw_0035` | `sauce_rice_bowl.jpg` | 燴飯 (덮밥)
- [x] `tw_0036` | `wonton.jpg` | 餛飩 (완탕)
- [x] `tw_0037` | `xiaolongbao.jpg` | 小籠包 (딤섬/샤오롱바오)
- [x] `tw_0038` | `gua_bao.jpg` | 刈包 (대만식 버거)
- [x] `tw_0039` | `pork_ribs.jpg` | 排骨 (돼지갈비/뼈 튀김) *(⚠️ 재생성 예정 — 돈까스 형태 대신 뼈가 드러난 한입 크기 돼지갈비 튀김으로 교체)*
- [x] `tw_0042` | `spoon.jpg` | 湯匙 (숟가락) *(TW·ES 공용)*
- [x] `tw_0043` | `bowl.jpg` | 碗 (밥공기/그릇)
- [x] `tw_0044` | `cup.jpg` | 杯子 (컵)
- [x] `tw_0045` | `straw.jpg` | 吸管 (빨대)
- [x] `tw_0046` | `cilantro.jpg` | 香菜 (고수) *(TW·ES 공용)*
- [x] `tw_0049` | `braised_pork_rice.jpg` | 滷肉飯 (돼지고기 조림덮밥)
- [x] `tw_0050` | `chicken_rice.jpg` | 雞肉飯 (닭고기 덮밥)
- [x] `tw_0051` | `blanched_greens.jpg` | 燙青菜 (데친 채소 반찬)
- [x] `tw_0052` | `meatball_soup.jpg` | 貢丸湯 (미트볼국)

---

## 5. 남은 생성 체크리스트 (83장 + 재생성 1장)

### 🔄 재생성 대기 (다음 배치 1순위 — 1장)
- [ ] `tw_0039` | `pork_ribs` | 排骨 (돼지갈비/뼈 튀김) — **재생성**: 납작하게 썬 돈까스 형태가 아니라, **한입 크기로 토막 내어 짙은 적갈색으로 바삭하게 튀겨낸 대만식 돼지갈비 튀김(排骨酥/뼈 튀김) 덩어리들이 접시에 소복이 쌓인 구도**. 각 고기 조각마다 **짧게 잘린 둥근 갈비뼈 단면이 또렷하게 드러나야 하며**, 곁들임으로 초록 파슬리/채소와 얇게 썬 생마늘 조각, 작은 후추소금 종지가 옆에 놓임 (기존 지브리풍 과슈·소프트 잉크 화풍 및 하단 20% 어두운 나무 테이블 여백·무문자 원칙 그대로 유지)

### 배치 5 (10장 — 국·조식·야시장 1)
- [ ] `tw_0053` | `fishball_soup` | 魚丸湯 (어묵국) — 맑은 국물에 하얗고 둥근 대만식 생선완자(위완)와 파가 떠 있는 따뜻한 그릇
- [ ] `tw_0054` | `braised_egg` | 滷蛋 (간장달걀조림) — 윤기 나는 짙은 갈색으로 간장에 푹 졸인 반으로 가른 삶은 달걀
- [ ] `tw_0055` | `soy_milk` | 豆漿 (두유) — 김이 은은하게 피어오르는 크리미한 따뜻한 흰 두유가 담긴 대만 조식집 그릇/컵
- [ ] `tw_0056` | `fried_dough_stick` | 油條 (중국식 튀김빵) — 바삭하고 길쭉하게 노릇노릇 튀겨낸 대만식 유탸오 2~3개
- [ ] `tw_0057` | `egg_crepe` | 蛋餅 (달걀 전병) — 노릇하게 부쳐 돌돌 말아 한입 크기로 썰어낸 대만 조식 단빙과 간장 소스
- [ ] `tw_0058` | `radish_cake` | 蘿蔔糕 (무떡) — 겉면이 노릇노릇 바삭하게 구워진 사각형 흰 무떡(뤄보가오) 몇 조각과 디핑 소스
- [ ] `tw_0059` | `bubble_tea` | 珍珠奶茶 (버블티) — 투명 컵 바닥에 쫀득한 검은 타피오카 펄이 깔리고 크리미한 밀크티와 굵은 빨대가 꽂힌 대만 버블티
- [ ] `tw_0060` | `oyster_omelette` | 蚵仔煎 (대만식 굴 오믈렛) — 쫀득한 전분·계란·굴·청경채 위에 붉은빛 달콤새콤한 대만 특제 소스가 뿌려진 어아젠
- [ ] `tw_0061` | `fried_chicken_cutlet` | 雞排 (대만식 닭튀김) — 사람 얼굴만 하게 큼직하고 바삭하게 튀겨 후추·고춧가루를 뿌린 대만 야시장 지파이
- [ ] `tw_0062` | `scallion_pancake` | 蔥抓餅 (대만식 파전병) — 겹겹이 바삭하게 찢어지는 결이 살아있고 초록 파가 송송 박힌 황금빛 충좌빙

### 배치 6 (10장 — 야시장 간식 2)
- [ ] `tw_0063` | `taiwan_sausage_bun` | 大腸包小腸 (대만식 핫도그) — 반 가른 구운 찹쌀 순대(빵 모양) 사이에 윤기 나는 붉은 대만 소시지와 마늘·피클을 끼운 따창바오샤오창
- [ ] `tw_0064` | `pepper_bun` | 胡椒餅 (후추 화덕만두) — 화덕에서 갓 구워 하얀 참깨가 듬뿍 뿌려진 바삭한 둥근 빵, 하나는 반 갈라 육즙 가득한 후추 돼지고기와 파 속이 보임
- [ ] `tw_0065` | `popcorn_chicken` | 鹹酥雞 (대만식 팝콘치킨) — 바삭한 한입 크기 닭튀김과 튀긴 구층탑(대만 바질) 잎이 어우러진 야시장 셴수지
- [ ] `tw_0066` | `vermicelli_intestine` | 大腸麵線 (곱창국수) — 걸쭉한 가쓰오부시 빛깔 육수의 가는 붉은 면선 위에 간장 조림 곱창과 고수가 올라간 그릇
- [ ] `tw_0067` | `braised_snacks` | 滷味 (간장 모둠 조림) — 간장 향신료 육수에 졸인 두부피·어묵·야채·고기 모둠에 파가 듬뿍 올라간 대만 루웨이 한 접시
- [ ] `tw_0068` | `taiwan_tempura` | 甜不辣 (대만식 어묵) — 대만식 쫄깃한 어묵·무·유부·돼지피떡이 그릇에 담기고 특제 달콤짭짤한 붉은빛 소스가 뿌려진 톈부라
- [ ] `tw_0069` | `stinky_tofu` | 臭豆腐 (취두부) — 겉바속촉으로 노릇하게 튀겨 가운데 구멍에 마늘 소스를 얹고 아삭한 대만식 양배추 김치(파오차이)를 곁들인 취두부
- [ ] `tw_0070` | `taiwan_meatball` | 肉圓 (대만식 고기경단) — 반투명하고 쫀득한 전분 피 속에 고기·죽순 소가 비치고 달콤한 흰색/분홍 소스와 고수가 올라간 대만 바완
- [ ] `tw_0071` | `tube_sticky_rice` | 筒仔米糕 (대나무통 찹쌀밥) — 원통 모양으로 예쁘게 엎어 놓은 간장 찹쌀밥 위에 고기 조림과 고수, 붉은빛 소스가 올라간 통쯔미가오
- [ ] `tw_0072` | `spring_roll_wrap` | 潤餅 (춘권 롤) — 얇은 흰 밀전병에 데친 숙주·양배추·고기·달걀지단·땅콩가루를 가득 채워 반 자른 대만 룬빙

### 배치 7 (10장 — 조식·디저트·차 1)
- [ ] `tw_0073` | `sesame_flatbread` | 燒餅 (화덕 참깨빵) — 납작하고 겹겹이 바삭하며 고소한 참깨가 가득 뿌려진 대만 조식 샤오빙
- [ ] `tw_0074` | `mango_shaved_ice` | 芒果冰 (망고빙수) — 부드러운 눈꽃 빙수 산 위에 큼직하고 선명한 노란 생망고 조각과 연유·망고 아이스크림 한 스쿱이 올라간 대만 망고빙수
- [ ] `tw_0075` | `tofu_pudding` | 豆花 (연두부 디저트) — 하얗고 매끄러운 연두부(또우화) 위에 삶은 땅콩·타피오카 펄과 은은한 생강 흑당 시럽이 담긴 그릇
- [ ] `tw_0076` | `pineapple_cake` | 鳳梨酥 (파인애플 케이크) — 네모난 황금빛 버터 쇼트브레드 펑리수 몇 개(하나는 반 갈라 황금빛 파인애플 잼 속이 보임)
- [ ] `tw_0077` | `winter_melon_tea` | 冬瓜茶 (동과차) — 투명한 유리컵에 얼음이 동동 뜬 맑은 호박색(캐러멜 빛) 시원한 대만 동과차
- [ ] `tw_0078` | `papaya_milk` | 木瓜牛奶 (파파야 우유) — 부드러운 파스텔 살구빛/오렌지빛 파파야 밀크 한 잔과 옆에 반 자른 신선한 파파야
- [ ] `tw_0079` | `oolong_tea` | 烏龍茶 (우롱차) — 대만 전통 자사/도자기 찻주전자와 맑은 황금빛 우롱차가 담긴 작은 찻잔, 찻잎 몇 장
- [ ] `tw_0080` | `taro_balls` | 芋圓 (토란 경단) — 보랏빛 토란 경단과 노란 고구마 경단이 달콤한 국물·얼음 위에 쫀득하게 담긴 대만 위위안 디저트 그릇
- [ ] `tw_0081` | `sweet_potato_balls` | 地瓜球 (고구마볼) — 노릇노릇 황금빛과 보랏빛이 섞인 동글동글 바삭한 대만 야시장 고구마볼 한 접시
- [ ] `tw_0082` | `aiyu_jelly` | 愛玉 (애옥 젤리) — 반투명한 황금 호박빛으로 탱글탱글 빛나는 애옥 젤리 큐브가 유리 그릇에 담긴 구도

### 배치 8 (12장 — 주스·차·디저트 마무리)
- [ ] `tw_0083` | `lemon_aiyu` | 檸檬愛玉 (레몬 애옥 주스) — 투명 유리컵 속 황금빛 애옥 젤리, 얼음, 신선한 초록 대만 라임/레몬 슬라이스가 어우러진 시원한 음료
- [ ] `tw_0084` | `black_tea` | 紅茶 (홍차) — 맑고 깊은 루비 호박빛 대만 홍차가 담긴 유리잔 또는 도자기 찻잔
- [ ] `tw_0085` | `green_tea` | 綠茶 (녹차) — 은은하고 맑은 연두빛 녹차가 담긴 투명 유리컵/찻잔과 신선한 녹차 잎
- [ ] `tw_0086` | `tieguanyin_tea` | 鐵觀音 (철관음차) — 로스팅된 깊은 호박빛 철관음차가 담긴 전통 대만 다기 찻잔과 찻주전자
- [ ] `tw_0087` | `guava_juice` | 芭樂汁 (구아바 주스) — 산뜻한 연녹색 구아바 주스 한 잔과 옆에 반 자른 대만 초록 구아바 과일
- [ ] `tw_0088` | `watermelon_juice` | 西瓜汁 (수박 주스) — 선명한 붉은빛 시원한 수박 주스 한 잔과 옆에 신선한 수박 조각
- [ ] `tw_0089` | `wheel_pie` | 車輪餅 (바퀴 모양 빵) — 노릇하게 구운 두툼한 동그란 대만 처룬빙 몇 개(하나는 반 갈라 부드러운 커스터드 크림·팥소가 흘러나옴)
- [ ] `tw_0090` | `mung_bean_soup` | 綠豆湯 (녹두탕) — 푹 삶은 초록빛 녹두가 맑고 달콤한 국물·얼음과 함께 담긴 시원한 녹두탕 그릇
- [ ] `tw_0091` | `red_bean_soup` | 紅豆湯 (팥탕) — 진하고 따뜻한 붉은 팥죽/팥탕 그릇에 하얀 작은 찹쌀 경단(탕위안)이 몇 알 떠 있는 구도
- [ ] `tw_0092` | `taro_milk` | 芋頭牛奶 (타로 밀크) — 투명 컵 아래에 부드럽게 으깬 연보랏빛 타로 앙금이 층을 이루고 하얀 신선한 우유가 어우러진 타로 밀크
- [ ] `tw_0093` | `almond_tofu` | 杏仁豆腐 (아몬드 두부 푸딩) — 매끈한 순백의 아몬드 두부 푸딩 큐브가 맑은 시럽과 구기자/과일 토핑과 함께 담긴 그릇
- [ ] `tw_0094` | `tanghulu` | 糖葫蘆 (탕후루) — 반짝반짝 투명한 설탕 코팅이 입혀진 빨간 방울토마토와 딸기가 대나무 꼬치에 꿰인 대만 야시장 탕후루

### 배치 9 (10장 — 스페인어 `재료·조리` 신규 공용 일러스트)
- [ ] `es_0009` | `beef` | la ternera (소고기) — 나무 도마 위에 정갈하게 놓인 마블링이 고운 신선한 붉은 소고기 스테이크 덩어리와 로즈마리
- [ ] `es_0011` | `fish` | el pescado (생선) — 접시 위 얼음과 레몬 조각 곁에 놓인 은빛 비늘이 반짝이는 신선한 통생선
- [ ] `es_0012` | `shrimp` | la gamba (새우) — 따뜻한 도자기 접시에 담긴 통통하고 윤기 나는 신선한 붉은 새우 몇 마리와 레몬
- [ ] `es_0013` | `garlic` | el ajo (마늘) — 껍질째 놓인 통마늘 한 통과 옆에 깐 마늘쪽 몇 알이 나무 주방 테이블 위에 놓인 구도
- [ ] `es_0014` | `onion` | la cebolla (양파) — 황금빛 껍질의 통양파 하나와 반으로 잘라 결이 보이는 양파 반쪽
- [ ] `es_0015` | `tomato` | el tomate (토마토) — 초록 꼭지가 달리고 물방울이 맺힌 탐스럽고 윤기 나는 빨간 완숙 토마토 2~3개
- [ ] `es_0017` | `cheese` | el queso (치즈) — 나무 보드 위에 쐐기 모양으로 자른 황금빛 숙성 치즈(만체고 스타일)와 작은 치즈 조각들
- [ ] `es_0018` | `bread` | el pan (빵) — 바삭한 황금빛 크러스트가 먹음직스러운 갓 구운 시골빵/바게트와 몇 조각 썰어둔 단면
- [ ] `es_0019` | `olive_oil` | el aceite de oliva (올리브 오일) — 투명한 유리병에 담긴 영롱한 황금녹빛 올리브 오일과 옆에 놓인 초록 올리브 몇 알
- [ ] `es_0020` | `salt` | la sal (소금) — 작은 나무/도자기 소금 종지에 소복이 담긴 하얀 굵은 바다소금 결정과 작은 나무 스푼

### 배치 10 (10장 — 스페인어 `요리` 신규 일러스트 1)
- [ ] `es_0026` | `paella` | la paella (파에야) — 검은 양손 파에야 팬에 황금빛 사프란 쌀과 새우·홍합·조개·레몬 조각이 풍성하게 담긴 스페인 해산물 파에야
- [ ] `es_0027` | `spanish_omelette` | la tortilla de patatas (감자 오믈렛) — 도톰하고 노릇하게 부쳐 한 조각 잘라낸 스페인 전통 감자 오믈렛(또르띠야)
- [ ] `es_0028` | `tapas` | las tapas (타파스) — 나무 테이블 위에 올리브·하몽·빵·치즈 등 알록달록한 스페인식 소접시 요리 여러 개가 정갈하게 놓인 구도
- [ ] `es_0029` | `jamon_iberico` | el jamón ibérico (이베리코 하몽) — 얇고 윤기 나게 썰어 접시에 부채꼴로 펼친 붉은 마블링의 이베리코 하몽
- [ ] `es_0030` | `gazpacho` | el gazpacho (가스파초) — 도자기 그릇에 담긴 선명한 붉은빛 차가운 토마토 수프 위에 잘게 썬 오이·토마토·올리브유가 올라간 가스파초
- [ ] `es_0031` | `patatas_bravas` | las patatas bravas (파타타스 브라바스) — 노릇하게 튀긴 깍둑썰기 감자 위에 붉은 브라바 소스와 흰 아이올리 소스가 뿌려진 접시
- [ ] `es_0032` | `croquetas` | las croquetas (크로케타) — 황금빛으로 바삭하게 튀겨낸 타원형 스페인 크로케타 몇 개(하나는 반 갈라 크리미한 속이 보임)
- [ ] `es_0033` | `galician_octopus` | el pulpo a la gallega (갈리시아식 문어 요리) — 둥근 나무 접시 위에 삶은 감자와 문어 슬라이스를 깔고 붉은 파프리카 가루와 올리브유를 뿌린 요리
- [ ] `es_0034` | `bocadillo` | el bocadillo (바게트 샌드위치) — 바삭한 바게트 빵을 반 갈라 치즈·하몽 또는 오징어튀김을 듬뿍 채운 스페인 보카디요
- [ ] `es_0035` | `salad` | la ensalada (샐러드) — 신선한 양상추·토마토·오이·올리브·삶은 달걀이 담긴 알록달록한 믹스 샐러드 볼

### 배치 11 (10장 — 스페인어 `요리` 2 & `주문` 식기)
- [ ] `es_0037` | `fried_calamari` | el calamar (오징어 튀김) — 바삭하게 튀겨낸 둥근 오징어 링 튀김과 레몬 조각이 담긴 접시
- [ ] `es_0038` | `chorizo` | el chorizo (초리소 소시지) — 붉은빛 윤기가 도는 스페인 전통 초리소 소시지와 어슷 썬 몇 조각
- [ ] `es_0039` | `steak` | el filete (스테이크) — 그릴 자국이 먹음직스럽게 난 육즙 가득한 소고기 스테이크와 허브
- [ ] `es_0040` | `hamburger` | la hamburguesa (햄버거) — 참깨 번 사이에 두툼한 패티·녹은 치즈·토마토·양상추가 어우러진 수제 햄버거
- [ ] `es_0041` | `pasta` | la pasta (파스타) — 진한 토마토 소스와 바질 잎이 올라간 김 나는 파스타 한 접시
- [ ] `es_0042` | `pizza` | la pizza (피자) — 화덕에서 갓 구워 노릇한 크러스트와 녹은 모짜렐라·토마토·바질이 어우러진 피자
- [ ] `es_0044` | `french_fries` | las patatas fritas (감자튀김) — 바삭하고 노릇노릇하게 튀겨진 황금빛 감자튀김이 수북이 담긴 그릇
- [ ] `es_0045` | `seafood` | el marisco (해산물) — 얼음과 레몬 위에 새우·홍합·조개·게가 풍성하게 담긴 신선한 해산물 모둠 접시
- [ ] `es_0050` | `dining_table` | la mesa (테이블) — 아늑한 스페인/유럽풍 식당 창가에 2인용 식기가 정갈하게 세팅된 원목 테이블
- [ ] `es_0051` | `fork` | el tenedor (포크) — 따뜻한 나무 테이블의 리넨 냅킨 위에 반짝이는 클래식 은빛 포크가 놓인 구도

### 배치 12 (11장 — 스페인어 `주문` 식기 & `디저트·음료`)
- [ ] `es_0052` | `knife` | el cuchillo (나이프) — 나무 테이블 위 리넨 냅킨 곁에 단정하게 놓인 식사용 스테인리스 나이프
- [ ] `es_0054` | `napkin` | la servilleta (냅킨) — 깔끔하게 접힌 부드러운 아이보리 면/종이 냅킨이 테이블 위에 놓인 구도
- [ ] `es_0056` | `churros` | los churros (추로스) — 바삭하게 튀겨 설탕을 뿌린 추로스 다발과 옆에 진하고 따뜻한 핫초콜릿 컵
- [ ] `es_0057` | `flan` | el flan (커스터드 푸딩) — 반짝이는 진한 캐러멜 시럽이 흘러내리는 부드러운 황금빛 스페인 플란 푸딩
- [ ] `es_0058` | `ice_cream` | el helado (아이스크림) — 바삭한 와플 콘(또는 유리 볼)에 부드럽게 담긴 바닐라·딸기 아이스크림 스쿱
- [ ] `es_0059` | `cheesecake` | la tarta de queso (치즈케이크) — 윗면이 먹음직스럽게 진한 갈색으로 구워지고 속은 촉촉한 바스크 치즈케이크 한 조각
- [ ] `es_0060` | `cafe_con_leche` | el café con leche (카페라떼) — 따뜻한 유리잔/도자기 컵에 부드러운 우유 거품이 올라간 김 나는 카페 콘 레체
- [ ] `es_0061` | `orange_juice` | el zumo de naranja (오렌지 주스) — 갓 짜낸 선명한 오렌지빛 주스 한 잔과 옆에 반 자른 신선한 오렌지
- [ ] `es_0062` | `sangria` | la sangría (상그리아) — 투명한 유리 피처와 잔에 붉은 와인과 오렌지·사과 조각, 얼음이 어우러진 시원한 상그리아
- [ ] `es_0063` | `beer` | la cerveza (맥주) — 차가운 물방울이 맺힌 유리잔에 하얀 거품이 풍성하게 올라간 황금빛 생맥주
- [ ] `es_0064` | `red_wine` | el vino tinto (레드 와인) — 우아한 와인잔에 깊은 루비빛 스페인 레드 와인이 담긴 구도

---

## 6. 제외된 텍스트 카드 목록 (13개 — 이미지 생성 안 함)
* `tw_0005` `點菜` (주문), `tw_0010` `辣` (맵다), `tw_0011` `結帳` (결제), `tw_0012` `打包` (남은 음식 포장)
* `tw_0024` `乾` (비빔면), `tw_0025` `炒` (볶음), `tw_0026` `炸` (튀김), `tw_0027` `煎` (구이), `tw_0028` `烤` (직화구이)
* `tw_0040` `內用` (매장에서 식사), `tw_0041` `外帶` (포장/테이크아웃), `tw_0047` `不辣` (안 매운맛), `tw_0048` `微辣` (약간 매운맛)
