### 12Pi Coreless DC Motor

- 동작 전압 : 7.4 ~ 13V
- 12Pi DC Motor를 사용하는  Mini 급 서보모터의 경우 모터드라이브 DRV8872의 동작 전압 제한으로 인해 7V보다 낮은 전압에서는 Motor가 동작 되지 않는다

### 12Pi Cored DC Motor

- 동작 전압 : 7 ~ 8.9V
- 12Pi Cored Motor의 정격전압은 7.4V이지만 Coreless Motor와 PCB를 공용으로 사용하여 7V 아래의 전압에서는 동작이 되지 않는다.
- 초창기 model에서는 DRV8872를 사용하지 않고 FET를 이용한 H-브릿지 회로를 구현하여 사용해 7V보다 낮은 전압에서도 동작이 되었다.

### 17Pi BLDC