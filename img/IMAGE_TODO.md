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
* **저장 경로**: `img/{imageKey}.jpg`
* **해상도 / 압축**: `720×960` (3:4 레티나 2×), JPEG 품질 `84` (~70~150KB)
* **생성 방식**:
  * 내장 `image-generator` 사용 시: 동시 호출 **최대 2개** 유지, 5시간 주기당 약 9~10장 생성
  * 로컬 ComfyUI 사용 시: `FLUX.1-dev-Q5_K_S.gguf` + 전용 화풍 LoRA(`flashcard_gouache_v1.safetensors`, 트리거 `fc_gouache_style`, 강도 `0.90`)로 무료·무제한 배치 생성 (생성 후 전수 육안 검수 필수)

---

## 3. 진행 요약 (TW + ES 공용 일러스트 기준)
* **완료**: **146장 / 146장 (100% 완료 🎉)** — `TW`·공용 85장 + `ES` 61장
* **남은 생성 대상**: **0장** (`TW` 0장 / `ES` 0장)
* **제외 (텍스트 카드 유지)**: `TW` 동사·형용사·추상 표현 9개, `ES` 동사·형용사·주문 표현 6개(`reservar`, `picante`, `la cuenta`, `pedir`, `pagar`, `para llevar`)

---

## 4. 완료된 이미지 (127장)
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
- [x] `tw_0039` | `pork_ribs.jpg` | 排骨 (돼지갈비/뼈 튀김) *(재생성 완료)*
- [x] `tw_0042` | `spoon.jpg` | 湯匙 (숟가락) *(TW·ES 공용)*
- [x] `tw_0043` | `bowl.jpg` | 碗 (밥공기/그릇)
- [x] `tw_0044` | `cup.jpg` | 杯子 (컵)
- [x] `tw_0045` | `straw.jpg` | 吸管 (빨대)
- [x] `tw_0046` | `cilantro.jpg` | 香菜 (고수) *(TW·ES 공용)*
- [x] `tw_0049` | `braised_pork_rice.jpg` | 滷肉飯 (돼지고기 조림덮밥)
- [x] `tw_0050` | `chicken_rice.jpg` | 雞肉飯 (닭고기 덮밥)
- [x] `tw_0051` | `blanched_greens.jpg` | 燙青菜 (데친 채소 반찬)
- [x] `tw_0052` | `meatball_soup.jpg` | 貢丸湯 (미트볼국)
- [x] `tw_0053` | `fishball_soup.jpg` | 魚丸湯 (어묵국)
- [x] `tw_0054` | `braised_egg.jpg` | 滷蛋 (간장달걀조림)
- [x] `tw_0055` | `soy_milk.jpg` | 豆漿 (두유)
- [x] `tw_0056` | `fried_dough_stick.jpg` | 油條 (중국식 튀김빵)
- [x] `tw_0057` | `egg_crepe.jpg` | 蛋餅 (달걀 전병)
- [x] `tw_0058` | `radish_cake.jpg` | 蘿蔔糕 (무떡)
- [x] `tw_0059` | `bubble_tea.jpg` | 珍珠奶茶 (버블티)
- [x] `tw_0060` | `oyster_omelette.jpg` | 蚵仔煎 (대만식 굴 오믈렛)
- [x] `tw_0061` | `fried_chicken_cutlet.jpg` | 雞排 (대만식 닭튀김)
- [x] `tw_0062` | `scallion_pancake.jpg` | 蔥抓餅 (대만식 파전병)
- [x] `tw_0063` | `taiwan_sausage_bun.jpg` | 大腸包小腸 (대만식 핫도그)
- [x] `tw_0064` | `pepper_bun.jpg` | 胡椒餅 (후추 화덕만두)
- [x] `tw_0065` | `popcorn_chicken.jpg` | 鹹酥雞 (대만식 팝콘치킨)
- [x] `tw_0066` | `vermicelli_intestine.jpg` | 大腸麵線 (곱창국수)
- [x] `tw_0067` | `braised_snacks.jpg` | 滷味 (간장 모둠 조림)
- [x] `tw_0068` | `taiwan_tempura.jpg` | 甜不辣 (대만식 어묵)
- [x] `tw_0069` | `stinky_tofu.jpg` | 臭豆腐 (취두부)
- [x] `tw_0070` | `taiwan_meatball.jpg` | 肉圓 (대만식 고기경단)
- [x] `tw_0071` | `tube_sticky_rice.jpg` | 筒仔米糕 (대나무통 찹쌀밥)
- [x] `tw_0072` | `spring_roll_wrap.jpg` | 潤餅 (춘권 롤)
- [x] `tw_0073` | `sesame_flatbread.jpg` | 燒餅 (화덕 참깨빵)
- [x] `tw_0074` | `mango_shaved_ice.jpg` | 芒果冰 (망고빙수)
- [x] `tw_0075` | `tofu_pudding.jpg` | 豆花 (연두부 디저트)
- [x] `tw_0076` | `pineapple_cake.jpg` | 鳳梨酥 (파인애플 케이크)
- [x] `tw_0077` | `winter_melon_tea.jpg` | 冬瓜茶 (동과차)
- [x] `tw_0078` | `papaya_milk.jpg` | 木瓜牛奶 (파파야 우유)
- [x] `tw_0079` | `oolong_tea.jpg` | 烏龍茶 (우롱차)
- [x] `tw_0080` | `taro_balls.jpg` | 芋圓 (토란 경단)
- [x] `tw_0081` | `sweet_potato_balls.jpg` | 地瓜球 (고구마볼)
- [x] `tw_0082` | `aiyu_jelly.jpg` | 愛玉 (애옥 젤리)
- [x] `tw_0083` | `lemon_aiyu.jpg` | 檸檬愛玉 (레몬 애옥 주스)
- [x] `tw_0084` | `black_tea.jpg` | 紅茶 (홍차)
- [x] `tw_0085` | `green_tea.jpg` | 綠茶 (녹차)
- [x] `tw_0086` | `tieguanyin_tea.jpg` | 鐵觀音 (철관음차)
- [x] `tw_0087` | `guava_juice.jpg` | 芭樂汁 (구아바 주스)
- [x] `tw_0088` | `watermelon_juice.jpg` | 西瓜汁 (수박 주스)
- [x] `tw_0089` | `wheel_pie.jpg` | 車輪餅 (바퀴 모양 빵)
- [x] `tw_0090` | `mung_bean_soup.jpg` | 綠豆湯 (녹두탕)
- [x] `tw_0091` | `red_bean_soup.jpg` | 紅豆湯 (팥탕)
- [x] `tw_0092` | `taro_milk.jpg` | 芋頭牛奶 (타로 밀크)
- [x] `tw_0093` | `almond_tofu.jpg` | 杏仁豆腐 (아몬드 두부 푸딩)
- [x] `tw_0094` | `tanghulu.jpg` | 糖葫蘆 (탕후루)
- [x] `es_0009` | `beef.jpg` | la ternera (소고기)
- [x] `es_0011` | `fish.jpg` | el pescado (생선)
- [x] `es_0012` | `shrimp.jpg` | la gamba (새우)
- [x] `es_0013` | `garlic.jpg` | el ajo (마늘)
- [x] `es_0014` | `onion.jpg` | la cebolla (양파)
- [x] `es_0015` | `tomato.jpg` | el tomate (토마토)
- [x] `es_0017` | `cheese.jpg` | el queso (치즈)
- [x] `es_0018` | `bread.jpg` | el pan (빵)
- [x] `es_0019` | `olive_oil.jpg` | el aceite de oliva (올리브 오일)
- [x] `es_0020` | `salt.jpg` | la sal (소금)
- [x] `es_0026` | `paella.jpg` | la paella (파에야)
- [x] `es_0027` | `spanish_omelette.jpg` | la tortilla de patatas (감자 오믈렛)
- [x] `es_0028` | `tapas.jpg` | las tapas (타파스)
- [x] `es_0029` | `jamon_iberico.jpg` | el jamón ibérico (이베리코 하몽)
- [x] `es_0030` | `gazpacho.jpg` | el gazpacho (가스파초)
- [x] `es_0031` | `patatas_bravas.jpg` | las patatas bravas (파타타스 브라바스)
- [x] `es_0032` | `croquetas.jpg` | las croquetas (크로케타)
- [x] `es_0033` | `galician_octopus.jpg` | el pulpo a la gallega (갈리시아식 문어 요리)
- [x] `es_0034` | `bocadillo.jpg` | el bocadillo (바게트 샌드위치)
- [x] `es_0035` | `salad.jpg` | la ensalada (샐러드)
- [x] `es_0037` | `fried_calamari.jpg` | el calamar (오징어 튀김)
- [x] `es_0038` | `chorizo.jpg` | el chorizo (초리소 소시지)
- [x] `es_0039` | `steak.jpg` | el filete (스테이크)
- [x] `es_0040` | `hamburger.jpg` | la hamburguesa (햄버거)
- [x] `es_0041` | `pasta.jpg` | la pasta (파스타)
- [x] `es_0042` | `pizza.jpg` | la pizza (피자)
- [x] `es_0044` | `french_fries.jpg` | las patatas fritas (감자튀김)
- [x] `es_0045` | `seafood.jpg` | el marisco (해산물)
- [x] `es_0050` | `dining_table.jpg` | la mesa (테이블)
- [x] `es_0051` | `fork.jpg` | el tenedor (포크)
- [x] `es_0052` | `knife.jpg` | el cuchillo (나이프)
- [x] `es_0054` | `napkin.jpg` | la servilleta (냅킨)
- [x] `es_0056` | `churros.jpg` | los churros (추로스)
- [x] `es_0057` | `flan.jpg` | el flan (커스터드 푸딩)
- [x] `es_0058` | `ice_cream.jpg` | el helado (아이스크림)
- [x] `es_0059` | `cheesecake.jpg` | la tarta de queso (치즈케이크)
- [x] `es_0060` | `cafe_con_leche.jpg` | el café con leche (카페라떼)
- [x] `es_0061` | `orange_juice.jpg` | el zumo de naranja (오렌지 주스)
- [x] `es_0062` | `sangria.jpg` | la sangría (상그리아)
- [x] `es_0063` | `beer.jpg` | la cerveza (맥주)
- [x] `es_0064` | `red_wine.jpg` | el vino tinto (레드 와인)
- [x] `tw_0025` | `stir_fry.jpg` | 炒 (볶음) *(ComfyUI)*
- [x] `tw_0026` | `deep_fry.jpg` | 炸 (튀김) *(TW·ES `freír` 공용 · ComfyUI)*
- [x] `tw_0027` | `pan_grill.jpg` | 煎 (구이) *(TW·ES `a la plancha` 공용 · ComfyUI)*
- [x] `tw_0028` | `charcoal_grill.jpg` | 烤 (직화구이) *(TW·ES `asar` 공용 · ComfyUI)*
- [x] `es_boil` | `boil.jpg` | hervir (삶다/끓이다) *(ES 전용 · ComfyUI)*
- [x] `es_0066` | `gambas_al_ajillo.jpg` | las gambas al ajillo (감바스 알 아히요) *(ComfyUI)*
- [x] `es_0067` | `fideua.jpg` | la fideuà (피데우아) *(ComfyUI)*
- [x] `es_0068` | `salmorejo.jpg` | el salmorejo (살모레호) *(ComfyUI)*
- [x] `es_0069` | `albondigas.jpg` | las albóndigas (미트볼) *(ComfyUI)*
- [x] `es_0070` | `rabo_de_toro.jpg` | el rabo de toro (소꼬리 스튜) *(ComfyUI)*
- [x] `es_0071` | `cochinillo_asado.jpg` | el cochinillo asado (새끼돼지 통구이) *(ComfyUI)*
- [x] `es_0072` | `pimientos_de_padron.jpg` | los pimientos de Padrón (파드론 고추 튀김) *(ComfyUI)*
- [x] `es_0073` | `pollo_asado.jpg` | el pollo asado (로스트 치킨·통닭 구이) *(ComfyUI)*
- [x] `es_0074` | `chicken_wings.jpg` | las alitas de pollo (닭날개 구이·튀김) *(ComfyUI)*
- [x] `es_0076` | `bacalao.jpg` | el bacalao (대구 요리) *(ComfyUI)*
- [x] `es_0077` | `mussels.jpg` | los mejillones (홍합 요리) *(ComfyUI)*
- [x] `es_0078` | `empanadas.jpg` | las empanadas (엠파나다) *(ComfyUI)*
- [x] `es_0079` | `huevos_rotos.jpg` | los huevos rotos (우에보스 로토스) *(ComfyUI)*
- [x] `es_0080` | `pisto.jpg` | el pisto (피스토) *(ComfyUI)*
- [x] `es_0081` | `fabada.jpg` | la fabada asturiana (파바다) *(ComfyUI)*
- [x] `es_0082` | `arroz_negro.jpg` | el arroz negro (먹물 파에야) *(ComfyUI)*
- [x] `es_0083` | `pan_con_tomate.jpg` | la tostada con tomate (토마토 토스트) *(ComfyUI)*
- [x] `es_0084` | `sandwich.jpg` | el sándwich (식빵 샌드위치) *(ComfyUI)*
- [x] `es_0085` | `boquerones.jpg` | los boquerones (보케로네스) *(ComfyUI)*

---

## 5. 남은 생성 체크리스트 (0장 — 전체 완료)
*(현재 등록된 `TW`·`ES` 단어의 이미지 생성 대상 146장 모두 완료. 신규 단어 추가 시 아래에 이어서 누적 기록합니다. 참고: `es_0075` `las costillas de cerdo`는 기존 `pork_ribs.jpg` 재사용)*

---

## 6. 제외된 텍스트 카드 목록 (TW 9개 · ES 6개 — 이미지 생성 안 함)
* `tw_0005` `點菜` (주문), `tw_0010` `辣` (맵다), `tw_0011` `結帳` (결제), `tw_0012` `打包` (남은 음식 포장)
* `tw_0024` `乾` (비빔면), `tw_0040` `內用` (매장에서 식사), `tw_0041` `外帶` (포장/테이크아웃), `tw_0047` `不辣` (안 매운맛), `tw_0048` `微辣` (약간 매운맛)
* `ES`: `reservar`, `picante`, `la cuenta`, `pedir`, `pagar`, `para llevar`
