1) Get a shapefile for any area in Korea
      - Display it and report the CRS (coordinate system)
      - Set up a correct CRS. Make sure that it's matched with your background map
      - Report the attribution table. (what fields it has, how many data entries it has, etc.)

1.shp파일 다운

국가공간정보포탈에서 행정구역군구_경계 제목을찾아 'LARD_ADM_SECT_SGG_부산.zip'파일을 다운받는다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/0f6a8328-a670-4e86-8046-da22b1f5841b)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/d5408e39-646c-4a07-85c3-a26ac53ed6fb)

zip파일의 압축을 해제한 후  'LARD_ADM_SECT_SGG_26.shp'파일을 Google Maps를 배경으로한 QGIS프로그램에 레이어한다. 

![image](https://github.com/hyeon9025/Introduction/assets/144086829/e0240628-2263-46fb-9539-ce0cefce5774)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/79181f20-9cdf-4a78-bc35-e936cb7cb1cd)

2.shp파일 속성확인

불러온 부산행정구역경계파일의 속성값을 확인하니 좌표계는 'EPSG:5179  Korea 2000 / Unified CS'임을 확인 할 수 있다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/a0e34f33-ccfe-4de1-9fe0-b03df8b65055)

속성 테이블을 확인해보니 필드는 총 5개이며 총 객체 수는 16개임을 알 수 있고 SSG_NM필드는 구군의 이름임을 확인 할 수 있다. 

![image](https://github.com/hyeon9025/Introduction/assets/144086829/82dcca70-4874-4e41-836c-63da91697331)


(2) Get a spreadsheet (csv or xls) for the area
      - Report about the spreadsheet (name, fields, size, number of entries, extent, etc.)
      - Specify which fields you're going to join to the shape file above
      -  Show all processes required for the "join" process. (Attach all relevent screeen capture images)

부산시 구군별의 GDP를 알고자 부산공공데이포털의 통계자료실에 2020년 구군단위 지역내총생산을 찾아보았고 'III.통계표. xls'파일을 다운받았다.
 
![image](https://github.com/hyeon9025/Introduction/assets/144086829/97e13b79-fad8-4936-aed8-bc140b273758)

다운로드한 파일을 열어보니 qgis에서 읽히기에 오류가 있었다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/8dc76275-4e72-4992-9fe4-1b1af9588478)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/02ef4fb5-45ad-477a-a005-2c489d757e4d)

따라서 필요한 데이터(구군이름, 각 년도별 GDP)를 편집하여 새로 엑셀 파일을 만들었다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/76ea04e3-eb26-4568-9166-649195c2e5b8)

편집된 엑셀파일을 qgis에 레이어하였고, 속성테이블을 확인하였다. 필드는 지역과 2016년부터 2020년까지의 GDP로 총 6개이고 총 객체수는 17개이다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/3ebac650-49cf-4e4a-a437-02d53d16f414)

부산행정구역경계파일의 SSG_NM필드와 편집된 엑셀파일의 지역필드가 같으므로 조인을 해주었다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/f198cdb7-0985-4e60-96cc-ed2bd1af9578)

그런데 문제가 생겼다. 필드값이 같다고 생각해서 조인을 하였지만 부산진구와 해운대구만 조인되고 나머지는 조인이 되지 않았다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/f9f6be3a-7915-45b1-b028-0707f7ec9bf7)

차후 문제를 살펴보니 'III.통계표. xls'파일의 지역명이 띄어쓰기가 포함되어 QGIS가 인식하기로는 서로 다른 글자였던 것이다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/26931b24-a02c-43a5-9a5d-df59e515561b)

다시 글자의 띄어쓰기를 제거하여 부산행정구역경계파일의 SSG_NM필드와 새로 편집한 엑셀파일의 지역필드를 같게 해주었다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/b702cb1b-cebb-4675-aa18-8617af95ddf5)

속성테이블을 다시 확인하여 보니 띄어쓰기가 사라지고 부산행정구역경계파일의 SSG_NM필드와 새로 편집한 엑셀파일의 지역필드가 똑같이 된 것을 볼 수 있다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/25a53da1-e0c9-4b68-bb97-7e3f3388b744)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/ae5460d7-3960-4957-9008-f17113d54abb)

부산행정구역경계파일의 SSG_NM필드와 새로 편집한 엑셀파일의 지역필드를 조인하였다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/a0fe0a62-2b6c-48b5-ac54-159f5f363d71)

성공적으로 조인된것을 확인 할 수 있다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/661b22b7-aee4-44b2-a459-4573c69f250e)

3) Perform georeferencing

     - Get some image file that are not georeferenced yet.
     - Identify more than 10 GCP's
     - Perform georeferencing
     - Compare with the other GIS data

1.http://icuration.co.kr/curation/w/52 에서 부산관광지도를 다운받다.

![부산관광지도](https://github.com/hyeon9025/Introduction/assets/144086829/a5193af9-5252-4372-9ab7-8bcb4b0c4a4d)

2.부산관광지도를 지오레퍼런서한다.
![image](https://github.com/hyeon9025/Introduction/assets/144086829/38b7d4f6-12e2-4752-882d-6c72c3035f66)

3.구 경계를 기준으로하여 지도에 GCP를 한다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/0368a4db-8142-4f9c-a6d7-37280c704f23)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/9665083e-a3f4-4f4c-8a76-6356743c0f65)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/1c19663f-0492-48b3-9b82-ed128a81514a)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/5f265e6c-0df0-45a9-8e6d-b72455744d9e)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/e1d1e9a0-12be-4faf-8f5d-acce4ace08ad)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/69cc62a5-a8d3-4d54-85de-f4de3745212d)

4.총 10개를 GCP한다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/17075369-bf24-4bb3-9d1b-258813bcb7cd)

5.변환을 실행한다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/ace6f55a-97f2-4919-91a7-53c65ede408d)

6.잔여 픽셀을 확인하니. 오차값이 크게는 5픽셀정도로 나왔다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/80ebd5c1-7a58-4f0b-9e96-e15c7c498a03)

7.지오레퍼런싱을 실행하였다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/cff92c39-4b7c-4870-88d5-75ba7113df89)

8.구군경계면과 google maps와 비교하니 경계면이 맞지않는 오차가 발생하였다.

![image](https://github.com/hyeon9025/Introduction/assets/144086829/51ced99b-816f-45c3-8516-ca91cdd84924)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/7d547041-5c83-41ec-9e21-1a09bffd6eab)

![image](https://github.com/hyeon9025/Introduction/assets/144086829/d4528199-d130-40e8-9ec1-43be12447428)






































