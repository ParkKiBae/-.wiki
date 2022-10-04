### 학습목표 
Chapter 3에서  3.5 Part 1 projections 부분 따라하기

- gadm36_AUS.gpkg 다운 받고, 내용 보기

- 이 자료의 투영 정보 확인하기

- EPSG 코드로 CRS 설정하기

- 다른 CRS로 재투영하기

- WorldClim data 다운받기

- 1월부터 12월까지의 평균 온도 자료 R로 불러들이기

- raster stack하기

- 호주의 주요도시 위치 및 이름 설정하기

- raster::extract() 함수로 주요도시의 매월 평균온도 추출하기





## gadm36_AUS.gpkg 다운 받기

## 이 자료의 투영 정보 확인하기.

![pro 설정 1](https://user-images.githubusercontent.com/112919801/193771413-a2bd38e1-0411-4798-9b48-50861626f910.PNG)


## EPSG 코드로 CRS 설정하기

![aus을 ausprojected으로](https://user-images.githubusercontent.com/112919801/193771517-99e1bc8b-2134-47aa-a595-45ec0b6c7eaf.jpg)

## 다른 CRS로 재투영하기

![pro 완성](https://user-images.githubusercontent.com/112919801/193771589-9f80f2e1-f431-4ab8-b299-284d100e9456.PNG)

완성.


 
## WorldClim data 다운받기  - 경로설정이 중요함. 기본적인 오류는 여기서 발생했음.
## 내 경로는 "C:/Users/KiBae/Documents/R/wk4/prac3_data/wc2.1_5m_tavg" 이곳에 세계 tif파일들을 저장함. 여기서 here 지정과 dir_base 지정을 확실하게 파악한 상태로 진행해야함.

그리고 rigidal 이 없다고 오류나서 패키지 다운받아줌.

![인스톨 패키지 리지드](https://user-images.githubusercontent.com/112919801/193772520-517617e7-c8c5-44c0-84b3-2045b344b70f.PNG)


## 1월부터 12월까지의 평균 온도 자료 R로 불러들이기

![월크 1](https://user-images.githubusercontent.com/112919801/193772563-645b2a1d-2317-4bc5-8100-5a6a7cf334a4.PNG)

![월크3 dir 경로지정 오류](https://user-images.githubusercontent.com/112919801/193772639-21014358-c490-44e2-9c61-
ff47db754f78.PNG)

오류남.

![월크3 dir 경로지정 해결](https://user-images.githubusercontent.com/112919801/193772653-ff2d3c13-1392-4926-a570-2b77c9742b13.PNG)

경로 지정 오류였음;; 계속 확인해봐야 함.


## raster stack하기

![월크4 tif파일들을 리스트파일](https://user-images.githubusercontent.com/112919801/193772862-82178be4-4f76-41a5-9c5d-b78c7dfd3409.PNG)


![월크5 rasterstack](https://user-images.githubusercontent.com/112919801/193772884-5207e8c8-96f5-40de-aa78-be0336bafaa1.PNG)


![월크6 aucitytemp 1,2 지정](https://user-images.githubusercontent.com/112919801/193773106-a1126759-59d0-41db-8f5a-96a9cf1d61a5.PNG)


![월크7 aucitytemp2](https://user-images.githubusercontent.com/112919801/193773211-b581bf6a-d3ff-479b-a127-1091592254cb.PNG)


이거 정확하게 뭐하는 건지 잘 모르겠음;;

## 호주의 주요도시 위치 및 이름 설정하기 <- "Sydney" 로 설정함.

![월크8 호주의 시드니만 필터리](https://user-images.githubusercontent.com/112919801/193773250-a5b34de2-7207-47bf-9cd5-fab046ef4bb1.PNG)

시드니만 필터링 해줌. 따오기


## raster::extract() 함수로 주요도시의 매월 평균온도 추출하기


![월크9 ausoutline](https://user-images.githubusercontent.com/112919801/193773331-cf085a68-e4e0-41ae-af53-482c2e32b03a.PNG)


![월크10 월별 지정](https://user-images.githubusercontent.com/112919801/193773354-870263db-5057-4fc5-978e-095e77af894f.PNG)

## 시드니의 매월 평균온도 완성.