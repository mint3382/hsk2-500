# HSK 2급 500단어

HSK 3.0(2025년 11월 공식 시험 대강) 2급 시험 범위 단어 500개(1급 300 + 2급 200)를 듀오링고처럼 레슨 단위로 외우는 웹페이지예요.

- 10단어씩 50개 레슨: 단어 카드 → 뜻·한자·듣기·성조 퀴즈, 틀린 단어 복습
- 단어마다 표준어 발음 녹음
- 글자별 한자 풀이: 번체, 한국 한자 훈음, 뜻·소리 구성, 같은 글자가 든 단어
- 단어장 검색(한자·병음·뜻·훈음), HSK 1~2급 손글씨 한자 100자 체크
- 문장 만들기 200문장: 단어 레슨마다 4문장, 단어 조각을 눌러 어순 맞추기와 직접 만들기
- HSK 3.0 2급 형식 모의고사 7세트(듣기 25·읽기 25·쓰기 10문항): 채점, 대본, 한국어 번역 포함. 기출이 아니라 500단어 안에서 새로 만든 문제예요
- 진도는 각자 브라우저(localStorage)에 저장돼요

서버 없이 `index.html`과 녹음 파일들(`audio.json` 단어 발음, `sent_audio.json` 문장, `mock_audio_1~7.json` 모의고사 듣기)로 동작해요.

## 출처

- 단어·한자 목록: 新版HSK考试大纲 (2025년 11월, 中外语言交流合作中心). 대강에서 추출한 [harukicoder/hsk30](https://github.com/harukicoder/hsk30) 데이터 사용
- 글자 구성 참고: [Make Me a Hanzi](https://github.com/skishore/makemeahanzi). 외우기 쉽게 단순화한 풀이라 학계의 어원 설명과 다를 수 있어요
- 한국어 뜻과 한자 풀이 문장은 학습용으로 새로 쓴 것이라 공식 번역이 아니에요
- 발음: Microsoft 중국어 신경망 음성(단어: Xiaoxiao, 모의고사 듣기: Xiaoxiao·Yunxi·Yunyang)으로 미리 만든 녹음, 过·着 두 단어는 [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx) Matcha 중국어 모델

## 라이선스

코드와 한국어 뜻·한자 풀이 글은 [MIT 라이선스](LICENSE)를 따라요. 발음 녹음(`audio.json`, `sent_audio.json`, `mock_audio_*.json`)은 위 음성 서비스·모델로 만든 것이라 이 라이선스에 포함되지 않아요.
