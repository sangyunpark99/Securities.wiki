## 들어가며

[[주문 부하 테스트 결과: 초당 80 → 240건]] 에서 가장 바쁜 자원은 DB 인스턴스였다. 
CPU 사용률이 96%까지 올라간 것이다. 

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/36177358-541e-4176-8c55-2bf459923212" />

## DB 인스턴스 분리하기
증권 서버의 DB와 거래소 서버의 DB는 현재 하나의 인스턴스로 사용중이다. 제일 먼저 DB 인스턴스를 분리했다.  

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/e984db50-3f26-496e-b6d3-614e3cab0253" />  


분리하기 전보다는 사용률이 약 7%정도(증권 서버 DB 기준)로 줄어들긴 했다. 그래도 여전히 높은 수치를 가진다.    
특히 증권 서버의 DB 보다는 거래소 서버의 DB의 사용률이 월등하게 높게 나온다. 

## P99 응답시간
<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/4d841709-4788-4bda-856f-d422c66c9feb" />

주문을 처리하는데 최대 2.6초의 시간이 걸린다.

<img width="500" height="450" alt="image" src="https://github.com/user-attachments/assets/4b56fd58-f05e-4b08-9d0c-f16295903400" />  

증권 서버에서 거래소 서버 호출은 27.5ms 밖에 걸리지 않는다. 나머지 약 1.9초의 시간이 증권 서버에서 처리하는데 걸리는 시간임을 의미한다.
