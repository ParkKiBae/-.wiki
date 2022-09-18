![R-1](https://user-images.githubusercontent.com/112919801/190915203-37357ed9-8560-4571-aeee-b21855e127d3.PNG)


![테라 없음](https://user-images.githubusercontent.com/112919801/190915213-37b90964-922b-4571-9223-98577e514424.PNG)

복붙만 하다가 t map 에 terra 가 패키지가 없다는 에러가 남.

구글에 "Rstudio terra package" 등으로 검색해  <  install.packages('terra')   > 라는 명령어를 찾아 terra를 설치해줌.

![시발](https://user-images.githubusercontent.com/112919801/190915284-2064d681-be07-4e2c-9e69-beb54d7933f9.PNG)

shape 지정, 밑에 x - GSS_CODE  ,  y - Row Labels 을 지정할때 아까 mycsv 로 지정한 내 csv 파일에 있는 이름이 동일한지 확인.


![rrrr](https://user-images.githubusercontent.com/112919801/190915452-86251087-39e0-43de-9c30-0bed934ecd71.PNG)


library(tmap)
tmap_mode("plot")
# change the fill to your column name if different
shape %>%
  qtm(.,fill = **"563x"**)

코드 작성시 확인.


![r-6](https://user-images.githubusercontent.com/112919801/190915517-3e248dd7-a284-4823-bc8d-3a92038ea9fa.PNG)


완성.

