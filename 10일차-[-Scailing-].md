새로운 배게가 생겼다! ~~선생님은 배게가 아니라 냄비받침이라 하신다~~

아무튼 모든 데이터는 반드시 스케일링 과정을 거쳐야 한다.    
Condition number(조건수) 때문에 각 데이터의 결과값에 오차가 발생할 수 있기 때문이다.   
조건수가 크면 작은 오차에도 전혀 다른 값을 가질 수 있다. 

- 변수들의 단위가 달라서 숫자들 간의 스케일이 달라지거나, 
- 변수들 간의 상관관계가 너무 크거나 

전자는 Scaling, 후자는  변수 선택이나 PCA를 사용한 차원 축소 등으로 해결한다.    
특수한 경우에는 로그를 취해서 스케일링을 하기도 한다.  

# Standard scaler 

- Standard scaler를 통해 데이터를 정규분포 형태로 변환 

- 평균 = 0, 표준편차 = 1이 되도록 하는 방법, Standardization (표준화)라고도 부른다. 

- 많은 데이터가 있는 경우 이는 각각 적용이 된다 ( each column of data, column, feature, variable) 

- 그러나 이상치가 있는 경우 평균과 표준편차에 영향을 미쳐 값이 틀어질 수 있다. 

- 수식   
![img](https://i.stack.imgur.com/obywE.png)





# MinMax Scaler 

- MinMax scaler를 통해 데이터 변환 

- 최대값 = 1, 최소값 = 0 ( -1 ~ 1도 가능)으로 하여 그 사이에 값들이 위치할 수 있도록 하는 방법 

- feature간 데이터 차이가 달라지면 각 데이터에 영향을 미치는 비중도 달라지게 되어 결과값이 부정확하게 나올 수 있기 때문 

- 역시 이상치가 있는 경우 스케일이 매우 압축이 될 수 있다. 
  
- 수식  
![img2](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fk.kakaocdn.net%2Fdn%2FkGvdN%2FbtqxcMKEvdr%2FUWpkfju9sgUqZOdHD2RnSk%2Fimg.png)  



이 외에도 MaxAbsScaler, Robust Scaler 등이 있다. 