# 모바일 개발자를 위한 TensorFlow Lite 소개

> AI : 사물을 스마트하게 만드는 과학
> * Artificial Intelligence
> * Machine Learning
> * Neural Network

- 신경망은 함수와 비슷
- Google Photo, Inbox, Gmail 등등에 사용되고 있음
- 스마트폰으로 사진을 찍으면 내부에 있는 알고리즘을 통해 핵심을 찾을 수 있다.
- Benefits of On-device ML

## What is TensorFlow

- 휴대 가능, 확장성이 있음, 다양한 언어 가능
- 가장 인기 있는 딥러닝 플랫폼이 되었음
- 모바일을 위해서 개발된 것이 아니다.

- 데이터가 많다보니 이를 줄이는 다양한 방법들이 있다.
- 변수를 상수로 변경 한다거나
- 압축을 한다거나.

> 그래서 구글이 TensorFlow Lite를 만들었다. 얘가 위에 문제들을 다 해결한다.

- lightweight machine learning

- Trained TensorFlow Model -> Converter -> Android App, iOS, Linux
- Android Neural Network API 제공

## Architecture
- ThesorFlow Lite Interpreter -> Android NN API & Runtime ->Android NN HAL

## Designed for faster andsmaller ML

- Converter(to TensorFlow Lite Format)
- Interpreter Core
- Operation Kernels/Hardware acceleration delegates

> 3x inference speedup  
> Relative model size 4x smaller

## TF Lite and ML Kit

- ML Kit : by Firebase
- TF Lite : ML Kit이 지원하지 않는 것. 모션 인식은 여기서 하면 된다. ML Kit의 Custom

## How Do I Use TF Lite?

- Get a model -> Convert -> Write ops -> Write app