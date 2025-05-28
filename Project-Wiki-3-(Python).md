### 3. Python 서버(FastAPI) 설정    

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

[⬅ 이전 페이지](https://github.com/Chamin0806/StudyFlow/wiki/Project-Wiki-2-(Java)) | [➡ 다음 페이지](https://github.com/Chamin0806/StudyFlow/wiki/Project-Wiki-4-(OverallFlow))
