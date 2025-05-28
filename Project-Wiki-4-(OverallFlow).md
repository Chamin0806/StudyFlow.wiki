### 4. 전체 실행 흐름 요약   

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

[⬅ 이전 페이지](https://github.com/Chamin0806/StudyFlow/wiki/Project-Wiki-3-(Python)) 
