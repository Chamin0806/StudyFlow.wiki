# _Study Flow.Wiki_   

---

#### PDF 요약 웹사이트 프로젝트   

---

### 주요 기능  

* 사용자가 PDF 파일(학습자료)을 업로드   

* PDF를 한 페이지씩 읽어 분석   

* 각 페이지에 대해 핵심 내용을 추출하여 요약   

* 전체 요약본 제공   

* 웹 인터페이스를 통한 결과 출력   

* 옵션에 따라 관련 자료 또는 학습에 도움되는 예제 문제 생성   

---

### 사용 기술  


|  영역    | 기술  |
|----------|----------|
| 백엔드   | FastAPI / PyMuPDF(fitz) / Pydantic    |
| 프론트엔드 | HTML / CSS / JavaScript / Thymeleaf |
| 인공지능 | OpenAI API (gpt-4o-mini, o1-mini) |
|협업 | GitHub |

---

### 설치 및 실행 방법   

1. 프로젝트 클론   

<pre> git clone https://github.com/Chamin0806/StudyFlow.git </pre>   

2. 백엔드(Spring Boot) 설정   

2-1 Java 환경 준비   

* JDK 17 이상 필요   

* Gradle 또는 IDE(IntelliJ, VSCode)에서 Gradle 빌드 지원   

2-2 의존성 설치   

 <pre> ./gradlew build </pre>   

2-3 서버 실행      

<pre>./gradlew bootRun</pre>   

* 기본 포트: 8080   

* 실행되면 index.html이 렌더링됨   

3. Python 서버(FastAPI) 설정    

3-1 Python 환경 준비   

  - Python 3.8 이상   

3-2 패키지 설치   

<pre> pip install -r requirements.txt </pre>   

* requirements.txt에는 아래 패키지가 포함되어 있어야 합니다. *   

 + fastapi   

 + uvicorn   

 + PyMuPDF (fitz)   

 + pydantic   
  
 + openai   

3-3 .env 파일 설정 (OpenAI API 키)   

 * .env 파일 생성 후 다음처럼 입력   

 * OPENAI_API_KEY=xxxx~   

 * .env는 Python 서버에서 API 인증에 사용됩니다.   

3-4 파이썬 서버 실행   

 <pre>python uvicorn python_server:app --host localhost --port 3500 --upload</pre>   

  * 실행 포트: 3500   

 4. 전체 실행 흐름 요약   

| 동작 | 설명 |
| --- |  --- |
| 업로드 |	  웹사이트에서 PDF 파일 업로드 |
| 분석 요청 |	Java 서버 → Python 서버로 요청 전송 (/process) |
| 진행 상황 표시 |	'JS가 /progress?task_id=...' 로 주기적 폴링 |
| 분석 완료 |	 '/result?task_id=...'로 이동, 요약 결과 렌더링 |

 5. 테스트 확인   

 - 웹 브라우저에서 http://localhost:8080 접속   

 - PDF 업로드 후 옵션 선택 → 분석 시작   

 - 요약/추천/문제 결과 확인   

 6. 문제 해결 팁   

| 문제 |	해결 방법 |
| --- |	 --- |
| OpenAI 오류 |	 API 키가 올바른지 .env 확인 |
| Python 서버 응답 없음 |	 포트 3500에서 정상 실행 중인지 확인 |
| CORS 오류 |	 FastAPI 서버에 CORS 허용 설정 추가 필요 |
| 파일 업로드 실패 |	 파일 용량, 확장자(PDF만) 확인 |   

























