### ANN (Artifical Neural Network) 

- 가장 넓은 범주의 개념

- 굳이 설명 안해도 어차피 아래에 있는 것들이 다 포함된다.

## DNN (Deep Neural Network) 
- 우리가 하던거 

- 여러 **비선형 변환기법**의 조합을 통해 높은 수준의 추상화  
  (다량의 복잡한 자료들에서 핵심적인 내용만 추려내는 작업)을 시도하는 기계학습 알고리즘의 집합

## CNN (Convolution Neural Network) 합성곱신경망

- Convolution Layer와 Pooling Layer의 복합적인 구성


  ``Convolution : 회선, 얽힘, 데이터를 추출하고 압축하는 과정, 파라미터의 갯수를 줄임``
  
  ``Pooling : 데이터의 사이즈 축소 및 노이즈 상쇄``


- 이미지를 통째로 처리하는 대신에 타일로 나눠서 처리
- 데이터 손실은 일어나지만 어차피 모든 데이터가 아닌 feature 데이터를 뽑아내는데 주안점

- 정보추출 문장분류 얼굴인식 등에 쓰임

- 선생님 말로는 CNN으로도 시계열 데이터 분석도 가능하다 한다.   

## RNN (**Recursive** Neural Network) 재귀신경망

모른다. 하기 싫다

## RNN (**Recurrent** Neural Network) 순환신경망

- 순차적인 데이터 처리 (=시퀀스 데이터 = 시계열 데이터)에 적합,
기존 네트워크는 가변적인 데이터에 적합하지 않음 

- 현재의 학습과 과거의 학습의 연결을 가능- 과거의 데이터가 미래에 영향을 줌
Hidden state 에서 기억 및 메모리 수정

- 단점은 입력과 출력 사이의 거리가 멀수록 
그 관계성이 약해짐. 가장 최근의 데이터가 가장 강한 비중을 차지함 

- 왜냐하면 RNN을 거치면서 데이터가 변환되므로 일부 정보는 매 훈련 스텝 후 사라지기 때문에
  시간이 지나면 첫번째 데이터의 흔적을 가지고 있지 않다.   

- 갭이 크면 클수록 역전파시 gradient가 떨어져 정확도 낮아짐 -> 장기 의존성 문제 

- 이런 문제를 보완한 변형 모델들이   
  SimpleRNN(그냥 RNN), GRU(게이트 순환 유닛) 등이 있는데 그 중 하나가  바로...

## LSTM (Long Short Term Memory Networks) 

![LSTM](https://lh3.googleusercontent.com/proxy/_H0EcLIYzz2sWX8F9wVx9ihaxSQqt_SoqJmQNSCJ_szmQg9Z85rRV2Ru0EIY9rLBa9VGSIjxnzcxtt46w8PzWLaDJYUUlpLhJyXHoN8v4qDdMx0hJpBKseLvxldScZzz)  

1. LSTM은 RNN의 셀 스테이트 안에 3가지 게이트를 둔다. 
2. Sigmoid 함수를 이용한 forget gate layer - 정보를 보존할건지 버릴건지 선택
3. Input gate layer - 앞으로 들어오는 새로운 정보 중 어떤 것을 저장할 지 결정
4. 그 다음 tanh layer를 통해 셀 스테이트 안에 저장될 새로운 후보값 업데이트
5. 마지막으로 output gate 를 지나서 cell state의 hyperbolic tangent를 곱한 값이 LSTM의 최종결과가 된다. 

6. LSTM의 parameter에 관하여  
   
       오로지 다음 레이어의 노드들 하고 연결되는 FFNN과 다르게 LSTM은 같은 층의 노드들끼리도 서로 연결되어 연산이 일어난다. 
       그래서 각 단계마다 다른 노드 뿐만 아니라 자기 자신에게도 순환되는 
       새로운 순환 input이 생겨나서 (노드의 갯수 * 노드의 갯수) 만큼 params이 추가된다.  
       거기에 기존의 FFNN과 똑같이 ((input_dim + 1 ) * 노드의 갯수 )만큼 연결되어 있는데 여기서 하나의 LSTM 노드 안에는
       3개의 sigmoid 1개의 tanh 활성화 함수 층을 가지고 있다. 즉 노드가 인풋을 받으면 내부적으로 4번의 연산이 일어나는 것이다. 
       따라서 총 parameter의 수에 *4를 해줘야 최종 parameter 값이 나오게 된다. 단 이 연산은 LSTM 노드만 해당된다. 
       공식은 이렇다 : params = 4 * ((size_of_input + 1) * size_of_output + size_of_output^2)
 

- 그래도 구현 방법은 쉽다 -> model.add(Dense)를 model.add(LSTM)으로 바꾸면 된다.  

- 역시 CNN 처럼 LSTM도 이미지 분석이 가능하다고 한다. 

변칙 패턴들도 워낙 많아서 여기저기 설명이 다 다르다. 

`reference`
- https://ebbnflow.tistory.com/119
- https://dreamgonfly.github.io/rnn/2017/09/04/understanding-rnn.html
- https://brunch.co.kr/@chris-song/9

