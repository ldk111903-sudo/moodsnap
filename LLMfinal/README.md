-  이동규 (학번: 20243831)
-  LLM 기말고사 프로젝트
-  https://github.com/ldk111903-sudo/moodsnap

 # 1. 프로젝트 개요

 1.1 기획 배경 및 목표
SNS에 사진을 게시할 때 사진의 분위기에 어울리는 문구(캡션), 해시태그, 배경음악을 매번 직접 고민하고 선곡하는 과정은 많은 시간과 노력을 요구합니다. MoodSnap은 사용자가 업로드한 사진 한 장만으로 시각적 분위기와 감성을 분석하고, 이에 맞는 배경음악 추천과 SNS 채널 맞춤형 게시글 초안을 자동으로 생성하는 엔드투엔드(End-to-End) 멀티모달 AI 파이프라인입니다.

 1.2 핵심 설계 목표
- **정량적 감성 매칭:** VLM이 추출한 시각적 정서 지표(`valence`, `energy`)와 무드 키워드를 기반으로 내부 음원 카탈로그에서 객관적 점수를 산출해 선곡합니다.
- **환각(Hallucination) 방지:** RAG(검색 증강 생성) 구조와 후보 검증 로직을 결합하여 카탈로그에 실제로 존재하는 곡만 추천하도록 제한합니다.
- **서비스 안정성 및 정책 준수:** 금칙어 필터링, SNS 채널별 글자 수 제한, 예외 발생 시 폴백(Fallback) 메커니즘을 통해 일관된 응답 포맷을 보장합니다.

# 2. 시스템 아키텍처 (4단계 파이프라인)

```text
[입력 이미지 + 톤/채널 설정]
        │
        ▼
[1단계: VLM 시각 무드 분석] ──► VisualMoodSchema (키워드, 공간, 조명, valence, energy)
        │
        ▼
[2단계: RAG 음원 검색]      ──► retrieve_songs_with_scores() (태그 매칭 + 정서 유사도 점수화)
        │
        ▼
[3단계: LLM 큐레이션]       ──► CurationResultSchema (캡션, 해시태그, 후보 내 최대 3곡 선곡)
        │
        ▼
[4단계: 가드레일 및 폴백]    ──► 금칙어 제거, 채널 글자 수 제한, YouTube 검색 링크 생성, 예외 폴백

```

# 2.1 1단계: 이미지 전처리 및 VLM 시각 무드 분석

* **전처리 (`preprocess_image`):** 입력 이미지를 RGB 포맷으로 변환하고 최대 해상도(`1024px`)로 리사이징한 뒤 JPEG Base64 문자열로 인코딩하여 API 전송 효율을 높입니다.
* **VLM 분석 (`analyze_image_mood`):** `qwen3-vl-32b-instruct` 모델을 호출하여 사진의 분위기 키워드(3~5개), 공간/피사체(`setting`), 조명과 시간대(`lighting_and_time`), 정서 밝기(`target_valence`, $0.0 \sim 1.0$), 에너지(`target_energy`, $0.0 \sim 1.0$)를 추출합니다.
* **스키마 검증:** Pydantic 기반 `VisualMoodSchema`를 통해 모델 응답의 데이터 타입과 수치 범위를 엄격하게 검증합니다.

# 2.2 2단계: RAG 기반 음원 점수 계산 및 검색

* **내부 카탈로그 (`SONG_CATALOG`):** 곡명, 아티스트, 무드 태그, 정서 밝기(`valence`), 에너지(`energy`) 메타데이터가 구조화된 음원 데이터베이스를 활용합니다.
* **하이브리드 유사도 점수 (`retrieve_songs_with_scores`):** VLM이 추출한 시각 정보와 각 음원의 메타데이터를 결합해 총점을 계산합니다.

$$\text{Score} = (1.5 \times N_{\text{matched\_tags}}) + 0.6 \times \bigl(1 - |V_{\text{target}} - V_{\text{song}}|\bigr) + 0.4 \times \bigl(1 - |E_{\text{target}} - E_{\text{song}}|\bigr)$$

* 상위 `top_k`(기본 5곡) 후보를 추출하며, 이미 추천된 곡을 제외(`exclude_titles`)하는 확장성을 지원합니다.

# 2.3 3단계: LLM 캡션·해시태그·선곡 큐레이션

* **큐레이션 생성 (`curate_with_llm`):** `qwen3.5-plus` 모델에 시각 분석 결과, 사용자 지정 톤(`tone`), 타깃 채널(`channel`), 2단계에서 검색된 후보 곡 목록(`candidates`)을 전달해 JSON 포맷으로 결과를 생성합니다.
* **후보 내 선곡 강제:** 시스템 프롬프트 지시와 더불어 코드 레벨에서 `allowed_map` 대조 검증을 수행해 후보 목록 외 임의의 곡 생성을 차단하고 최대 3곡을 확정합니다.

# 2.4 4단계: 가드레일, 외부 링크 도구 및 폴백 처리

* **가드레일 (`apply_guardrails_and_tools`):**
* 금칙어(`광고`, `협찬`, `스팸`)가 캡션 및 해시태그에 포함된 경우 자동 제거합니다.
* 채널별 글자 수 제한(`인스타그램 피드` 220자, `릴스/쇼츠` 100자, `X/트위터` 140자)을 초과하면 말줄임표(`…`)로 안전하게 절단합니다.
* 해시태그는 `#` 접두사를 정규화하고 최대 5개까지 반환합니다.


* **검색 링크 생성:** 확정된 추천 곡마다 `urllib.parse.quote`를 이용해 YouTube 검색 URL(`youtube_search_url`)을 자동 부착합니다.
* **예외 폴백 (`run_moodsnap_pipeline`):** API 키 미설정, 네트워크 오류, JSON 파싱 실패 등 예외 발생 시 시스템이 중단되지 않고 기본 감성 키워드 기반 추천 결과(`fallback_used: True`)를 반환합니다.

# 3. 실행 환경 및 방법

# 3.1 기술 스택 및 필요 패키지

* **Language:** Python 3.10+
* **Libraries:** `openai`, `pillow`, `pydantic`
* **Models:** `qwen3-vl-32b-instruct` (VLM), `qwen3.5-plus` (LLM)

```bash
pip install openai pillow pydantic

```

# 3.2 환경변수 설정

보안을 위해 API 키는 코드에 직접 포함하지 않고 환경변수로 관리합니다.

```powershell
# Windows PowerShell 기준
$env:DASHSCOPE_API_KEY="발급받은_API_키"

```

# 3.3 노트북 실행

`moodsnap.ipynb` 파일을 Jupyter Notebook, VS Code 또는 Google Colab에서 엽니다.
1번 셀(설정)부터 4번 셀(테스트 실행)까지 순서대로 실행합니다.

# 4. 실행 결과 요약

테스트용 이미지(`600x400` RGB 샘플 이미지)와 `tone="감성"`, `channel="인스타그램 피드"` 조건으로 파이프라인을 실행한 출력 구조는 다음과 같습니다.

```json
{
  "caption": "따스한 오후의 빛이 머무는 순간, 차분하게 흐르는 선율과 함께 오늘의 여백을 기록합니다.",
  "hashtags": [
    "#무드스냅",
    "#감성기록",
    "#오후의여유",
    "#플레이리스트"
  ],
  "songs": [
    {
      "title": "Sunday Morning",
      "artist": "Maroon 5",
      "reason": "따뜻한 색감과 여유로운 공간 분위기에 어울리는 경쾌하고 부드러운 선곡입니다.",
      "youtube_search_url": "[https://www.youtube.com/results?search_query=Maroon%205%20Sunday%20Morning](https://www.youtube.com/results?search_query=Maroon%205%20Sunday%20Morning)"
    }
  ],
  "mood": {
    "mood_keywords": ["따뜻한", "여유로운", "감성"],
    "setting": "일상 공간",
    "lighting_and_time": "자연광",
    "target_valence": 0.75,
    "target_energy": 0.55
  },
  "fallback_used": false
}

```

참고: API 키가 설정되지 않은 오프라인 테스트 환경에서도 폴백 로직이 작동하여 동일한 JSON 스키마로 기본 추천 결과를 정상 반환함을 검증했습니다.

# 5. 한계점 및 향후 개선 방향

* **음원 카탈로그 확장 및 벡터 DB 도입:** 현재 메모리 내 리스트(`SONG_CATALOG`) 기반 검색을 수천 곡 이상의 대규모 음원 메타데이터 및 임베딩 기반 벡터 검색(Faiss, Chroma 등)으로 확장할 수 있습니다.
* **스트리밍 플랫폼 API 연동:** 현재 YouTube 검색 쿼리 URL 생성 방식에서 나아가 Spotify 또는 YouTube Data API를 연동해 실제 트랙 ID, 앨범 아트, 미리듣기 링크를 직접 제공할 수 있습니다.
* **웹 인터페이스(UI) 배포:** Streamlit 또는 Gradio 기반의 웹 애플리케이션을 연결해 사용자가 브라우저에서 직접 사진을 드래그 앤 드롭하고 결과를 원클릭 복사할 수 있도록 사용자 경험을 개선할 수 있습니다.

* ### 음원 카탈로그(SONG_CATALOG)와 테스트 입력이 전부 moodsnap.ipynb 코드 셀 안에 직접 작성되어 있고, 별도 외부 파일이나 이미지 파일을 읽지 않는 구조라면 추가 데이터 파일이 없어도 노트북만으로 실행·재현이 됩니다.

```

```
