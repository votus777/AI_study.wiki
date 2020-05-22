새로운 배게가 생겼다! ~~선생님은 배게가 아니라 냄비받침이라 하신다~~

# Standard scaler 

- Standard scaler를 통해 데이터를 정규분포 형태로 변환 

- 평균 = 0, 표준편차 = 1이 되도록 하는 방법, Standardization (표준화)라고도 부른다. 

- 많은 데이터가 있는 경우 이는 각각 적용이 된다 ( each column of data, column, feature, variable) 

- 수식   
![img](https://i.stack.imgur.com/obywE.png)





# MinMax Scaler 

- MinMax scaler를 통해 데이터 변환 

- 최대값 = 1, 최소값 = 0 ( -1 ~ 1도 가능)으로 하여 그 사이에 값들이 위치할 수 있도록 하는 방법 

- feature간 데이터 차이가 달라지면 각 데이터에 영향을 미치는 비중도 달라지게 되어 결과값이 부정확하게 나올 수 있기 때문 


- 수식  
![img2](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FkGvdN%2FbtqxcMKEvdr%2FUWpkfju9sgUqZOdHD2RnSk%2Fimg.png)  