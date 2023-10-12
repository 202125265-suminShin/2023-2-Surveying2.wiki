# Perform joining

1. 부산광역시 공원 유원지 녹지 목록, 부산의 행정구역시군구 경계 파일을 다운받는다

![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/3ea82bdb-08f6-4448-baf7-386ca9319cf1)

![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/7ba462ac-dd6f-483e-a573-6bd3b436d883)

아래는 shp파일(행정구역시군구 경계)의 속성테이블이다

![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/119d99e3-b8b2-463d-9fdc-97090d42ae89)

2. 구분자로 분리된 텍스트 레이어 추가로 들어가서 파일 선택하고 인코딩을 system으로 설정해야만 한글이 깨지지 않는다

아래는 csv파일(공원 목록)의 속성테이블이다.

![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/035394cb-3fd5-44d6-a28a-8c54d551fc67)

3. 기관 테이블을 조인하였다

![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/956572a6-c919-4cde-81d5-4b2b575f2562)

4. 결과
![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/86cb898a-0191-4d4f-9709-98c8c998fd3b)

# Perform georeferencing

네이버 지도에서 남구 스타벅스를 검색한 지도를 다운받았다
![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/cfab0da9-4bde-4b46-a17d-3d9a08e7ab17)

지도 캔버스는 openstreetmap을 사용하였다

gcp 지정
![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/5b02cb20-fb8a-410b-ade0-1c424a7c85e6)

5~6개 지정 후 변환 설정
![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/378765a4-49d7-4e47-9528-2a7d9d0423ca)

평균 오차가 낮아지도록 잔여픽셀이 높은 gcp를 제거
![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/0ec25c2d-ba59-4e4f-afd8-5b1aedf33677)

결과물
![image](https://github.com/202125265-suminShin/2023-2-Surveying2/assets/112928767/45b76568-a675-47a4-b8b5-63e88ea01efa)
