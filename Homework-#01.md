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

1. 부산시 구군별의 GDP를 알고자 부산공공데이포털의 통계자료실에 2020년 구군단위 지역내총생산을 찾아보았고 'III.통계표. xls'파일을 다운받았다. 
![image](https://github.com/hyeon9025/Introduction/assets/144086829/97e13b79-fad8-4936-aed8-bc140b273758)






