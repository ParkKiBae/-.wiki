# OSM 결과

![osm_id로 추출완료](https://user-images.githubusercontent.com/112919801/198870543-88579a4e-470b-4437-9d9c-aeda6e9e49d2.PNG)

# anbnb 조판 결과

![어버버어버버](https://user-images.githubusercontent.com/112919801/198870566-93a1ffad-4ab0-4398-afe8-9d43056465b1.png)


###  (참고) 몇 번의 튕김과 재시작으로 레이어 이름이 몇 번 씩 바뀜 

## 다운 받을 거 전부 다운 받아놓기

# OSM 추출

## London Borough Excluding MHW.shp , gis_osm_pois_a_free_1.shp 파일 불러오기

## 두 파일 각각 레이어 재투영을 이용해 British National Grid 로 좌표계 변환 (앞으로 모든 .shp 파일은 재투영을 거쳐서 좌표계 통일해줌.


![qgis5-3](https://user-images.githubusercontent.com/112919801/198870849-23007536-4530-4d9c-97a9-607f45ae5c30.PNG)


![qgis5-4](https://user-images.githubusercontent.com/112919801/198870855-76bb0a77-d9f7-4937-8862-b0545b555c40.PNG)


## (속성으로 추출) gis_osm_pois_a_free_1.shp 의 호텔들을 전부 추출  ( 선택속성 -> fclass , 연산자 -> = , 값 -> hotel )


![fclass](https://user-images.githubusercontent.com/112919801/198874536-4ffd24c3-b4bc-4874-866b-424af2a338b8.PNG)



## (위치로 추출) 런던 바운더리 내에 있는 호텔들만 표시 ( 객체 위치 -> 내부 / within )


![속성추출 후 위치로 추출](https://user-images.githubusercontent.com/112919801/198872986-51d51bda-ddae-497c-98e8-030374d46e94.PNG)


## ( 위치를 이용하여 속성을 결합 (요악) ) 런던지도와 런던 바운더리 내 호텔과 결합 [ 결합할 필드 -> id (사실 뭘 기준으로 해도 상관x -> 나중에 심볼에서 선택가능), 계산할 결합 -> count 


![위치로 추출 후 속성결합](https://user-images.githubusercontent.com/112919801/198873020-94406e46-a24c-43be-9f1f-8709f866d539.PNG)

## OSM 추출 완료. (데이터베이스에서 제대로 추출 되었는지 확인)


![osm_id로 추출완료](https://user-images.githubusercontent.com/112919801/198873300-64e0efb8-f9ac-454e-9581-7c16f7539ef3.PNG)



# airbnb


## listing.csv 파일 불러오기 & 재투영 - British National Grid


![속성결합 후 listing 파일 불러오기](https://user-images.githubusercontent.com/112919801/198873386-26d82fbd-ab41-4439-b2dd-def2f616088c.PNG)


## room_type 중 Entire home/apt (잘 모르겠으면 데이터베이스 테이블에서 확인가능) 인 숙소를 추출 ( 속성으로 추출 "contain" 연산자로 room_type 중 entire 을 포함한 숙소(Entire home/apt)를 가져옴.


![리스팅파일 속성으로 추출 entire](https://user-images.githubusercontent.com/112919801/198873471-3945e5d0-0587-45d8-8f0a-aac5f64feaf3.PNG)

## 추출된 Entire home/apt인 숙소들 중 365_availity 중 365 인 숙소를 추출 ( 속성으로 추출 "=" 연산자 사용 )


![365](https://user-images.githubusercontent.com/112919801/198874548-ff6eb49a-4825-4a11-8a73-c0db797faa57.PNG)


## 추출된 Entire home/apt 이고 365 일 사용가능 한 숙소 중 런던 바운더리 내부에 있는 숙소만 추출 ( 위치로 추출 아까 추출한  Entire_365 에서  런던 내부 호텔인 것을 추출 스샷 못 찍음ㅠ)


## 추출된 런던자치구 내부의 Entire home/apt 이며 365일 이용가능한 숙소 카운트와 London Borough Excluding MHW를 결합 ( 위치를 이용하여 속성을 결합 (요약)



![런던 결합](https://user-images.githubusercontent.com/112919801/198873834-166b994b-f7a4-4054-b8ec-da06639559cf.PNG)


## 결과값으로 그냥 런던 바운더리가 뜬다 > 정상임. 이를 단계별로 색상을 구분짓기 위해 레이어 속성 - 심볼에서 단계구분 > 분류5 > 스타일 저장

![final_](https://user-images.githubusercontent.com/112919801/198873888-bec8bb20-b41a-47df-91a4-f35c7d4538e7.PNG)


![호텔스타일지정](https://user-images.githubusercontent.com/112919801/198873907-0dda74a2-0121-4a52-bd6a-67af13970353.PNG)


## 지도 두 개가 필요함 , 처음 listing_Reproj 도 런던 자치구랑 결합해 심볼, 분류 , 스타일 저장

## 파일 - 새 인쇄 조판에서 지도 불러오기
### 지도 하나씩 전부 레이어 잠금 해주기
### 범례 불러오기 - 연결된 객체만 사용


![final_조판](https://user-images.githubusercontent.com/112919801/198874058-efe2543d-be15-444a-a75c-b7d94f189855.PNG)


### 축척막대 처음 불러오면 난감한 모양으로 나옴 -> 단위 지도단위로 바꿔주고 배율 조정


![몰랑](https://user-images.githubusercontent.com/112919801/198874088-644be38e-5c3f-489a-aeed-4ced47e96af9.PNG)


![축척막대](https://user-images.githubusercontent.com/112919801/198874108-47281847-a123-4161-b035-f38d397c4b1b.PNG)


## United Kingdom.shp 불러오기 & 재투영 레이어속성 - 라벨 , 색상 등으로 원하는 스타일로 만들어준 뒤 조판에 불러오기


![last](https://user-images.githubusercontent.com/112919801/198874194-53411d2a-e60f-4571-ad94-107bf6c9d573.PNG)


## 위치 조정 후 이미지로 내보내기 > 완



![어버버어버버](https://user-images.githubusercontent.com/112919801/198874232-931f6be1-3d40-4139-8ea3-67664e29fbf1.png)

