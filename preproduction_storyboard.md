# 🎬 AI 바이럴 쇼츠/릴스 광고 프리프로덕션 보드

이 문서는 AI를 활용하여 30초 내외의 바이럴 광고(컷당 2~3초, 제품당 3~5컷)를 효율적으로 제작하기 위한 프리프로덕션 통합 관리 보드입니다. 실사 촬영 레퍼런스의 구성과 톤앤매너를 AI 프롬프트에 적합하게 구조화했습니다.

---

## 💡 AI 컨티뉴어티(일관성) 유지 마스터 가이드 (ChatGPT / DALL-E 3 최적화)

ChatGPT(DALL-E 3)를 활용한 이미지 생성은 미드저니와 달리 **자연스러운 영어 문장(Natural Language Description)**을 가장 잘 이해합니다. 또한 `--ar`, `--cref` 같은 특수 파라미터는 인식하지 못하므로, 아래의 DALL-E 3 전용 일관성 규칙을 적용해야 합니다.

### 1. 인물 일관성 (Character Continuity in DALL-E 3)
* **상세 묘사 고정**: DALL-E 3에는 인물 참조 기능(`--cref`)이 없으므로, 모델의 외모(나이, 인종, 헤어스타일, 메이크업 특징, 옷 스타일/색상)를 **모든 프롬프트에 아주 구체적인 문장으로 동일하게 반복**하여 삽입해야 합니다.
  - *예시: `A 24-year-old Korean female model with a sleek black bob haircut, wearing a simple beige satin camisole, natural glowing makeup...`*
* **Gen ID(이미지 고유 ID) 활용 기법**:
  1. ChatGPT에서 첫 번째 마음에 드는 인물 이미지를 뽑은 후, 채팅창에 **"방금 만든 이미지의 Gen ID 알려줘"**라고 물어봅니다. (예: `GenID: aBcDe12345` 형태)
  2. 다음 컷을 만들 때 **"GenID 'aBcDe12345'에 나온 인물의 외모, 옷, 스타일을 그대로 유지하면서, [새로운 동작/배경]을 하는 세로형 9:16 이미지를 만들어줘"**라고 지시합니다.

### 2. 세로형 쇼츠 규격 (9:16 Aspect Ratio) 설정
* DALL-E 3는 텍스트 지시로 크기를 조절합니다. 프롬프트 맨 첫 줄이나 마지막에 **"This must be a vertical 9:16 aspect ratio advertisement photo."** 또는 **"Rendered in a vertical 9:16 mobile format."**를 반드시 포함해야 세로형 이미지로 출력됩니다.

### 3. 카메라, 렌즈 및 조명 설정 (Arriflex Film Camera & Helios 44 매칭)
* DALL-E 3는 아날로그 카메라 기종과 특정 빈티지 렌즈의 특성을 문장으로 자세히 설명할 때 2000년대 필름 고유의 텍스처를 잘 재현합니다.
* **Arriflex & Helios 44 프롬프트 매핑**:
  - `This is a commercial advertisement photo shot on an Arriflex 435 35mm film camera using a [LENS_DESC] with warm analog color science and prominent 35mm film grain for a rich 2000s movie aesthetic.`
  - `The scene is lit with warm natural key light and soft fill light, creating a gentle highlight bloom and organic lens flares matching the vintage film stock.`

---

## 🎨 공통 프롬프트 변수 (Global Variables - ChatGPT 용)

ChatGPT에 입력할 때 아래 변수 상자의 설정 값을 대입하여 프롬프트 문장을 완성하세요.

```text
=========================================
[MODEL_DESC]     : A 24-year-old Korean female model with a sleek black bob haircut, natural glowing makeup, serene expression, showing natural film grain skin texture.
[BG_DESC]        : inside a minimalist modern aesthetic studio room, with warm sunlight softly filtering through a window, creating organic lens flares and soft shadows.
[PRODUCT_DESC]   : a premium frosted glass bottle with a white dropper, filled with pastel pink serum, having a minimalist white label.
[LENS_DESC]      : vintage Helios 44-2 58mm prime lens, capturing iconic swirly bokeh, soft contrast, and warm circular flares
[STYLE_SUFFIX]   : This is a professional commercial advertisement photograph rendered in a vertical 9:16 mobile format. Shot on an Arriflex 435 35mm film camera using a [LENS_DESC], emulated on Kodak Vision2 250D film stock for a rich 2000s analog movie look with prominent 35mm film grain, warm color grading, soft highlight bloom, and a beautiful shallow depth of field. The scene is illuminated by natural soft key light and gentle fill light.
=========================================
```

---

## 📂 카테고리별 템플릿 (레퍼런스 분석 기반)

실사 촬영 레퍼런스 영상 4개의 연출과 컷 분할을 바탕으로 재구성한 AI 이미지/비디오용 템플릿입니다. 
각 템플릿은 **30초 쇼츠(총 4~5컷, 각 2~3초 내외)에 최적화된 시퀀스**로 기획되었습니다.

---

### Presets 1. FASHION (패션 카테고리)
*레퍼런스 `02_fashion` 분석 기반: 차분하고 모던한 시크 톤. 원단과 핏의 매끄러운 드레이핑과 모델의 스타일리시한 무드를 강조합니다.*

#### 🎬 컷 시퀀스 및 프롬프트
* **Cut 1: 오프닝 제품 디테일 (2~3s)**
  - **구도**: 원단의 재질과 디테일 클로즈업.
  - **Image Prompt (영문)**: `Close-up shot of luxurious [원단종류, 예: beige silk fabric] gently rippling in a soft breeze, showcasing soft texture and elegant folds, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `부드러운 바람에 가볍게 흔들리는 고급스러운 [원단종류]의 클로즈업 샷, 부드러운 질감과 우아한 주름을 강조함, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow macro movement, gentle breeze blowing, fabric rippling slowly, 4k`
    - *한글 번역*: `천천히 거시적으로 움직임, 부드러운 바람이 불어와 원단이 천천히 흔들림, 4k`

* **Cut 2: 모델 착장 & 공간 분위기 (3s)**
  - **구도**: 모델이 옷을 입고 스튜디오 중앙에 서 있는 바스트 샷.
  - **Image Prompt (영문)**: `A medium bust shot of [MODEL_DESC] wearing elegant [의상 설명, 예: beige silk dress], standing elegantly, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `우아한 [의상 설명]을 입고 단아하게 서 있는 [MODEL_DESC]의 미디엄 바스트 샷, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow zoom in, subtle head tilt, look towards the camera, cinematic draft`
    - *한글 번역*: `천천히 줌인, 머리를 미묘하게 기울이며 카메라를 정면으로 바라봄, 시네마틱 기법`

* **Cut 3: 모델 움직임/포즈 (3s)**
  - **구도**: 모델의 턴(Turn) 동작 또는 핏을 보여주는 풀샷.
  - **Image Prompt (영문)**: `A full body shot of [MODEL_DESC] walking gracefully, showcasing the flow and silhouette of the elegant [의상 설명], [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `우아한 [의상 설명]의 흐름과 실루엣을 돋보이게 하며 품위 있게 걷는 [MODEL_DESC]의 전신 샷, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Dolly shot tracking the model walking forward, elegant rotation, slow motion`
    - *한글 번역*: `앞으로 걸어오는 모델을 따라가는 달리 샷, 우아한 턴, 슬로우 모션`

* **Cut 4: 제품/소재 핵심 클로즈업 (2~3s)**
  - **구도**: 의상 칼라, 소매 또는 디테일 포인트 줌인.
  - **Image Prompt (영문)**: `Extreme close-up shot of [의상 디테일 포인트, 예: golden buttons and neat stitching on the collar of the beige silk dress], [MODEL_DESC] hands gently adjusting the collar, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `[의상 디테일 포인트]의 초밀착 클로즈업 샷, [MODEL_DESC]의 손이 깃을 정돈하는 디테일, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow camera pan down, focusing on the detail and hands texture`
    - *한글 번역*: `카메라를 아래로 서서히 패닝하며 디테일과 손의 정교한 질감에 초점을 맞춤`

* **Cut 5: 아웃로 피날레 (3s)**
  - **구도**: 카메라를 바라보며 밝게 미소 짓는 에필로그 컷.
  - **Image Prompt (영문)**: `A close-up portrait of [MODEL_DESC] smiling warmly at the camera, showing a natural and confident vibe, soft volumetric light, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `카메라를 향해 따뜻하게 미소 짓는 [MODEL_DESC]의 클로즈업 포트레이트, 자연스럽고 자신감 넘치는 분위기, 부드러운 입체 광원, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Subtle camera roll, model smiling and winking, high quality cinematic lighting`
    - *한글 번역*: `미세한 카메라 회전, 모델이 미소를 지으며 카메라에 윙크함, 고해상도 시네마틱 라이팅`

---

### Presets 2. SNACK (식품/스낵 카테고리)
*레퍼런스 `03_snack` 분석 기반: 따뜻한 골드/어스 톤. 먹음직스러운 바삭한 질감과 인물의 맛에 대한 직관적인 감정 리액션을 빠르게 전환합니다.*

#### 🎬 컷 시퀀스 및 프롬프트
* **Cut 1: 제품 언박싱/텍스처 오픈 (2s)**
  - **구도**: 패키지가 열리며 바삭한 스낵의 텍스처가 드러나는 클로즈업.
  - **Image Prompt (영문)**: `Close-up shot of [스낵 묘사, 예: golden crispy potato chips] piled inside [PRODUCT_DESC], showcasing crunchy texture with details of salt crystals, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `[PRODUCT_DESC] 내부에 쌓여 있는 [스낵 묘사]의 클로즈업 샷, 소금 알갱이가 보이는 바삭한 텍스처를 강조함, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Macro zoom in, steam rising, chips slowly rotating, appetizing commercial lighting`
    - *한글 번역*: `매크로 줌인, 모락모락 김이 피어오름, 칩이 천천히 회전함, 식욕을 돋우는 광고용 조명`

* **Cut 2: 인물 리액션 - 한 입 깨물기 (3s)**
  - **구도**: 인물이 스낵을 입으로 가져가 한 입 베어 무는 클로즈업.
  - **Image Prompt (영문)**: `A close-up shot of [MODEL_DESC] bringing a crispy [스낵 묘사] to their lips, smiling with anticipation, soft studio light, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `바삭한 [스낵 묘사]를 입가로 가져가며 설렘 가득한 미소를 짓는 [MODEL_DESC]의 클로즈업 샷, 부드러운 스튜디오 조명, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Extreme slow motion, model taking a small bite, crumbs falling, expression of delicious surprise`
    - *한글 번역*: `초슬로우 모션, 모델이 가볍게 바삭 베어 묾, 부스러기가 살짝 흩날림, 한 입 먹고 맛있어 놀라는 표정`

* **Cut 3: 제품 제형/디테일 샷 (2s)**
  - **구도**: 스낵이 소스에 찍히거나 가루가 흩날리는 역동적인 컷.
  - **Image Prompt (영문)**: `Close-up shot of a single [스낵 묘사] being dipped into [소스 종류, 예: creamy cheese dip], with drips of sauce, clean product shot, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `[소스 종류]에 푹 찍히는 단일 [스낵 묘사]의 클로즈업 샷, 크리미하게 묻어나는 소스, 깔끔한 제품 촬영 구도, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow motion dipping effect, creamy sauce splashing slightly, professional food commercial`
    - *한글 번역*: `슬로우 모션 디핑 연출, 크림 소스가 은은하게 튀는 모습, 전문적인 식음료 광고 촬영`

* **Cut 4: 감정의 극대화 - 만족하는 얼굴 (3s)**
  - **구도**: 모델이 스낵을 맛본 후 만족스러운 미소를 짓는 바스트 샷.
  - **Image Prompt (영문)**: `A medium shot of [MODEL_DESC] closing eyes in pure satisfaction, chewing happily, holding the snack packet, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `과자 봉지를 들고서 눈을 지그시 감은 채 순수한 만족감으로 맛있게 씹어 넘기는 [MODEL_DESC]의 미디엄 샷, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Smooth dolly out, model looking at the camera with a bright smile and nodding`
    - *한글 번역*: `부드럽게 카메라가 뒤로 물러남(달리 아웃), 모델이 카메라를 보며 환하게 웃고 만족스레 고개를 끄덕임`

---

### Presets 3. BODY INNERCARE (바디 & 이너뷰티 카테고리)
*레퍼런스 `05_bodyInnercare` 분석 기반: 깨끗한 파스텔 연보라/핑크 톤. 가볍고 맑은 피부 톤과 생기 넘치는 건강한 루틴을 감각적으로 표현합니다.*

#### 🎬 컷 시퀀스 및 프롬프트
* **Cut 1: 일상의 시작 - 생기 있는 루틴 (3s)**
  - **구도**: 모델이 맑은 공간에서 기지개를 켜거나 물을 마시며 기분 좋게 하루를 시작하는 모습.
  - **Image Prompt (영문)**: `A medium shot of [MODEL_DESC] stretching gently by a sunny window, wearing comfortable lavender sportswear, vibrant health, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `햇살이 비치는 창가 옆에서 가볍게 기지개를 켜는 [MODEL_DESC]의 미디엄 샷, 편안한 연보라색 스포츠웨어를 착용함, 활력과 건강미, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow tilt up, warm sun flares crossing the screen, peaceful morning vibe`
    - *한글 번역*: `카메라를 서서히 위로 틸트, 화면을 가로지르는 따스한 햇살 조각(렌즈 플레어), 평화로운 아침의 분위기`

* **Cut 2: 제품 제형 또는 섭취 준비 (2s)**
  - **구도**: 이너뷰티 젤리/알약/액상을 손에 덜어내거나 물에 타는 클로즈업.
  - **Image Prompt (영문)**: `Close-up shot of [MODEL_DESC]'s hands holding a [PRODUCT_DESC] and squeezing out [제형 묘사, 예: a shiny pink collagen jelly stick], glossy and reflective texture, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `[PRODUCT_DESC]을 쥔 채 촉촉하고 빛나는 [제형 묘사]를 부드럽게 밀어 올리는 [MODEL_DESC]의 손 클로즈업, 글로시하고 투명한 텍스처, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow motion squeeze, jelly sliding out smoothly, sparkling lighting`
    - *한글 번역*: `슬로우 모션으로 쥐어짜는 씬, 젤리가 부드럽게 흘러나옴, 투명하게 반짝이는 빛 반사`

* **Cut 3: 건강한 섭취/음용 씬 (3s)**
  - **구도**: 모델이 제품을 맛있게 섭취하는 순간의 측면 바스트 샷.
  - **Image Prompt (영문)**: `A side profile shot of [MODEL_DESC] eating [제형 묘사], looking refreshed and energized, glowing dewy skin, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `[제형 묘사]를 상쾌하고 활기찬 모습으로 가볍게 먹고 있는 [MODEL_DESC]의 측면 바스트 프로필 샷, 맑게 빛나는 촉촉한 피부결, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Smooth zoom in, model swallowing and smiling, fresh facial muscles movement`
    - *한글 번역*: `부드럽게 줌인, 삼킨 뒤 기분 좋게 미소 지음, 생기 있는 얼굴 표정의 움직임`

* **Cut 4: 생기 가득한 엔딩 (3s)**
  - **구도**: 건강한 피부와 탄탄한 바디라인을 강조하며 정면을 보고 밝게 웃는 컷.
  - **Image Prompt (영문)**: `A half-body portrait of [MODEL_DESC] looking directly at the camera, showcasing vibrant radiant skin and a healthy positive aura, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `카메라를 정면으로 바라보는 [MODEL_DESC]의 반신 포트레이트 샷, 생기 있고 빛나는 투명한 피부, 건강하고 긍정적인 에너지, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Camera dollying in slowly, model waving hand with a refreshing smile`
    - *한글 번역*: `카메라가 천천히 앞으로 진입(달리 인), 싱그러운 미소와 함께 가볍게 손을 흔드는 모델`

---

### Presets 4. SKINCARE (스킨케어 카테고리)
*레퍼런스 `08_skincare` 분석 기반: 화사한 고휘도 라벤더/핑크/화이트 톤. 촉촉한 수분감과 유리병 패키지의 투명함, 맑게 빛나는 모델의 피부 텍스처를 극대화합니다.*

#### 🎬 컷 시퀀스 및 프롬프트
* **Cut 1: 프리미엄 제품 패키지 오픈 (2~3s)**
  - **구도**: 유리 병에 빛이 굴절되며 고급스럽게 비치는 제품 단독 클로즈업.
  - **Image Prompt (영문)**: `A premium product shot of [PRODUCT_DESC] standing on a wet reflective marble surface, soft water ripples and bubbles around, beautiful light refraction through the glass, elegant pastel color grading, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `물기가 젖어 반사되는 대리석 바닥 위에 서 있는 [PRODUCT_DESC]의 프리미엄 연출 샷, 주변의 미세한 투명한 물방울과 기포, 유리를 투과하는 빛의 굴절, 우아한 파스텔 톤 보정, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow orbital camera panning around the bottle, light glares catching the glass, water ripples moving`
    - *한글 번역*: `병 주변을 천천히 공전하는 카메라 패닝, 유리 표면에 반사되는 은은한 빛 무리, 잔잔하게 움직이는 물결`

* **Cut 2: 제형(Texture) 클로즈업 (2s)**
  - **구도**: 스포이트에서 세럼 한 방울이 떨어지거나, 손등에 롤링되는 제형 디테일.
  - **Image Prompt (영문)**: `Extreme close-up shot of a single crystal-clear serum drop slowly dripping from the tip of [PRODUCT_DESC]'s glass dropper, suspended in the air, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `[PRODUCT_DESC]의 유리 스포이트 끝에서 한 방울 맺혀 떨어지기 직전인 맑고 깨끗한 세럼의 초근접 클로즈업 샷, 공중에 맺힌 상태, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Ultra slow motion, drop falling, macro lens magnification, pristine detail`
    - *한글 번역*: `초슬로우 모션, 방울이 천천히 낙하하는 연출, 매크로 렌즈로 확대한 무결점의 깨끗한 디테일`

* **Cut 3: 피부 도포 및 롤링 (3s)**
  - **구도**: 모델이 볼에 세럼을 바르고 손끝으로 부드럽게 펴 바르는 씬.
  - **Image Prompt (영문)**: `A close-up shot of [MODEL_DESC] gently massaging their cheek with soft fingers, showing a wet glossy skincare texture on the skin, ultra-hydrated dewy complexion, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `손가락 끝으로 뺨을 부드럽게 마사지하여 문지르는 [MODEL_DESC]의 클로즈업 샷, 피부 위에 맺히는 수분감 가득한 투명한 제형의 광택, 극도로 촉촉한 물광 피부 표현, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Slow motion finger glide over the cheek, highlighting the glowing skin barrier reflection`
    - *한글 번역*: `뺨 위를 미끄러지는 손가락의 슬로우 모션 연출, 광채가 도는 맑은 피부 장벽의 반사감을 강조`

* **Cut 4: 투명하고 맑은 피부 엔딩 (3s)**
  - **구도**: 촉촉해진 피부를 만지며 만족스러워하는 모델의 화사한 정면 샷.
  - **Image Prompt (영문)**: `A close-up beauty portrait of [MODEL_DESC] with glowing glass skin, resting their chin on their hand, looking serene and confident, soft clean lighting, [BG_DESC], [STYLE_SUFFIX]`
    - *한글 번역*: `빛나는 맑은 물광 피부를 드러내며 턱을 괸 채 평온하고 자신감 있는 표정으로 카메라를 바라보는 [MODEL_DESC]의 클로즈업 뷰티 포트레이트, 부드럽고 깨끗한 조명 톤, [BG_DESC], [STYLE_SUFFIX]`
  - **Video AI Motion (영문)**: `Subtle push-in, model turning their head slightly, soft lens defocusing in the background`
    - *한글 번역*: `미세한 카메라 푸시 인, 모델이 머리를 아주 살짝 움직임, 배경은 부드럽게 아웃포커싱 처리`

---

## 📝 나만의 액티브 프로젝트 스토리보드 (Playground)

실제 광고 제작 시 아래 양식을 복사하여 새로운 마크다운 파일이나 메모장에 붙여넣고 편집하여 사용하세요.

### 📌 프로젝트 설정 정보 (Arriflex & 조명 & 렌즈 최적화 적용 예시 - ChatGPT용)
* **제품명**: (예: 콜라겐 수분 세럼)
* **메인 타겟 톤앤매너**: (예: Skincare Preset 적용 - 맑고 촉촉한 라벤더 톤)
* **인물 설정**: `A 20-year-old Korean female model, neat pony-tail, clean glowing skin, showing natural film grain skin texture`
* **배경 및 조명 설정**: `inside a clean bathroom with white marble tiles, lit by warm natural key light and soft fill light, creating organic lens flares and a gentle highlight bloom`
* **제품 설정**: `a cylindrical frosted glass bottle with a white cap, having metallic silver text label`
* **렌즈 설정 (컷의 성격에 따라 LENS_DESC에 적용)**:
  - 인물 바스트/정면 (회오리 보케 강조): `vintage Helios 44-2 58mm prime lens, capturing iconic swirly bokeh and warm circular flares`
  - 제품/제형 클로즈업 (아날로그 매크로): `vintage 100mm macro film lens, ultra shallow depth of field`
  - 시네마틱 감성 극대화: `Helios 44 prime lens with organic light leaks and soft vintage contrast`
* **카메라 및 스타일 설정**: `This is a professional commercial advertisement photograph rendered in a vertical 9:16 mobile format. Shot on an Arriflex 435 35mm film camera using a [LENS_DESC], emulated on Kodak Vision2 250D film stock for a rich 2000s analog movie look with prominent 35mm film grain, warm color grading, soft highlight bloom, and a beautiful shallow depth of field.`

### 🎞️ 테스트 모델 컷 프롬프트 생성 시트 (ChatGPT용 바로 복사하기)
*(아래 프롬프트들을 순서대로 ChatGPT에 입력하여 인물 테스트 샷을 생성하세요)*

1. **Cut 1 (정면 전신 - Front Full-Body)**
   * **이미지 프롬프트 (영문)**: `A front full-body shot of a 20-year-old Korean female model with a neat pony-tail, clean glowing skin, showing natural film grain skin texture. She is wearing a simple white t-shirt and classic light blue denim jeans, standing straight and looking towards the camera with a serene expression, inside a minimalist modern aesthetic studio room, with warm sunlight softly filtering through a window, creating organic lens flares and soft shadows. This is a professional commercial advertisement photograph rendered in a vertical 9:16 mobile format. Shot on an Arriflex 435 35mm film camera using a vintage Helios 44-2 58mm prime lens, capturing iconic swirly bokeh and warm circular flares, emulated on Kodak Vision2 250D film stock for a rich 2000s analog movie look with prominent 35mm film grain, warm color grading, soft highlight bloom, and a beautiful shallow depth of field.`
     - *한글 번역*: `깔끔한 포니테일 머리와 맑고 윤기 나는 피부, 자연스러운 필름 그레인 피부 질감을 가진 20세 한국인 여성 모델의 정면 전신 샷. 그녀는 단순한 흰 티셔츠와 클래식한 연청 청바지를 입고, 미니멀하고 모던한 감성의 스튜디오 룸 안에서 카메라를 바라보며 평온한 표정으로 똑바로 서 있습니다. 따뜻한 햇살이 창가를 통해 부드럽게 스며들어 유기적인 렌즈 플레어와 부드러운 그림자를 만듭니다. 이것은 세로형 9:16 모바일 포맷으로 렌더링된 전문 상업 광고 사진입니다. 회오리 보케와 따뜻한 원형 플레어를 포착하는 빈티지 헬리오스 44-2 58mm 단렌즈를 사용하여 Arriflex 435 35mm 필름 카메라로 촬영되었으며, 풍부한 2000년대 아날로그 영화 룩을 위해 코닥 비전2 250D 필름 스톡으로 에뮬레이션되어 뚜렷한 35mm 필름 그레인, 따뜻한 색 보정, 부드러운 하이라이트 번짐, 그리고 아름답고 얕은 심도를 보여줍니다.`
   * **비디오 연출 가이드 (I2V)**: `Dolly in slowly towards the model, keeping her centered, 2000s film texture, 4k`
     - *한글 번역*: `모델을 향해 천천히 정면으로 진입(달리 인), 인물을 중앙에 고정함, 2000년대 필름 텍스처, 4k`
   
2. **Cut 2 (후면 전신 - Back Full-Body)**
   * **이미지 프롬프트 (영문)**: `A back full-body shot of the same 20-year-old Korean female model with a neat pony-tail, showing natural film grain skin texture. She is wearing the same simple white t-shirt and classic light blue denim jeans, standing straight and looking away from the camera towards the window. Her posture and neat pony-tail are visible from the back, inside a minimalist modern aesthetic studio room, with warm sunlight softly filtering through a window, creating organic lens flares and soft shadows. This is a professional commercial advertisement photograph rendered in a vertical 9:16 mobile format. Shot on an Arriflex 435 35mm film camera using a vintage Helios 44-2 58mm prime lens, capturing iconic swirly bokeh and warm circular flares, emulated on Kodak Vision2 250D film stock for a rich 2000s analog movie look with prominent 35mm film grain, warm color grading, soft highlight bloom, and a beautiful shallow depth of field.`
     - *한글 번역*: `깔끔한 포니테일 머리를 하고 자연스러운 필름 그레인 피부 질감을 보여주는 동일한 20세 한국인 여성 모델의 후면 전신 샷. 그녀는 동일한 단순한 흰 티셔츠와 클래식한 연청 청바지를 입고 똑바로 서서 카메라를 등진 채 창문을 바라보고 있습니다. 뒷모습에서 그녀의 자세와 깔끔한 포니테일이 선명하게 보이며, 미니멀하고 모던한 감성의 스튜디오 룸 안에서 따뜻한 햇살이 창가를 통해 부드럽게 스며들어 유기적인 렌즈 플레어와 부드러운 그림자를 만듭니다. 이것은 세로형 9:16 모바일 포맷으로 렌더링된 전문 상업 광고 사진입니다. 회오리 보케와 따뜻한 원형 플레어를 포착하는 빈티지 헬리오스 44-2 58mm 단렌즈를 사용하여 Arriflex 435 35mm 필름 카메라로 촬영되었으며, 풍부한 2000년대 아날로그 영화 룩을 위해 코닥 비전2 250D 필름 스톡으로 에뮬레이션되어 뚜렷한 35mm 필름 그레인, 따뜻한 색 보정, 부드러운 하이라이트 번짐, 그리고 아름답고 얕은 심도를 보여줍니다.`
   * **비디오 연출 가이드 (I2V)**: `Slow camera pan from left to right, model standing still, soft vintage wind blowing her hair slightly`
     - *한글 번역*: `왼쪽에서 오른쪽으로 천천히 패닝하는 카메라, 모델은 가만히 서 있고, 부드러운 빈티지 바람이 그녀의 머리카락을 살짝 흔듦`
   
3. **Cut 3 (얼굴 클로즈업 - Face Close-up)**
   * **이미지 프롬프트 (영문)**: `An extreme close-up beauty portrait focusing on the face of the same 20-year-old Korean female model with a neat pony-tail, showing detailed clean glowing skin with natural film grain skin texture, serene expression looking directly into the camera, inside a minimalist modern aesthetic studio room, with warm sunlight softly filtering through a window, creating organic lens flares and soft shadows. This is a professional commercial advertisement photograph rendered in a vertical 9:16 mobile format. Shot on an Arriflex 435 35mm film camera using a vintage Helios 44-2 58mm prime lens, capturing iconic swirly bokeh and soft vintage contrast, emulated on Kodak Vision2 250D film stock for a rich 2000s analog movie look with prominent 35mm film grain, warm color grading, soft highlight bloom, and a beautiful shallow depth of field.`
     - *한글 번역*: `깔끔한 포니테일 머리를 하고 자연스러운 필름 그레인 피부 질감과 함께 정밀하고 맑은 피부를 보여주며 카메라를 정면으로 평온하게 바라보고 있는 동일한 20세 한국인 여성 모델의 얼굴에 초점을 맞춘 익스트림 클로즈업 뷰티 포트레이트. 미니멀하고 모던한 감성의 스튜디오 룸 안에서 따뜻한 햇살이 창가를 통해 부드럽게 스며들어 유기적인 렌즈 플레어와 부드러운 그림자를 만듭니다. 이것은 세로형 9:16 모바일 포맷으로 렌더링된 전문 상업 광고 사진입니다. 회오리 보케와 부드러운 빈티지 대비를 포착하는 빈티지 헬리오스 44-2 58mm 단렌즈를 사용하여 Arriflex 435 35mm 필름 카메라로 촬영되었으며, 풍부한 2000년대 아날로그 영화 룩을 위해 코닥 비전2 250D 필름 스톡으로 에뮬레이션되어 뚜렷한 35mm 필름 그레인, 따뜻한 색 보정, 부드러운 하이라이트 번짐, 그리고 아름답고 얕은 심도를 보여줍니다.`
   * **비디오 연출 가이드 (I2V)**: `Extreme slow motion, model blinks and smiles subtly, soft lens flare catching her eyes`
     - *한글 번역*: `초슬로우 모션, 모델이 눈을 깜빡이고 미세하게 웃음, 부드러운 렌즈 플레어가 그녀의 눈가에 스침`
