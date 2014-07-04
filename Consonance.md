"두 개의 음의 주파수가 간단한 정수비일 경우 어울리게 들리는 이유는 무엇인가?"

## 배경

* 서양음악의 음계와 조율법은 3:2 비율을 기초로 한 [피타고라스 음률](https://ko.wikipedia.org/wiki/%ED%94%BC%ED%83%80%EA%B3%A0%EB%9D%BC%EC%8A%A4_%EC%9D%8C%EB%A5%A0)을 기반으로 하고 있다.
* 그런데, 동양음악의 음계와 조율법도 3:2 비율을 기초로 한 [삼분손익법](https://ko.wikipedia.org/wiki/%EC%8B%AD%EC%9D%B4%EC%9C%A8)(三分損益法)을 기반으로 하고 있다. 서양 음계와 마찬가지로 한 옥타브를 12음으로 나누고 있다.
* 음의 어울림/안어울림에는 어떤 보편성이 존재하고 있을지도 모르며, 문화권과 별개로 사람이 인지하는 화음의 '협화성'이 있을지도 모른다.
 * (중세 서양음악에서 완전5도 화음만을 '협화'로 규정하는 등 사조에 따라 협화/불협화를 구분했던 것은 별도로 논의해야)

## Helmholtz, 19C

On the Sensations of Tone as a Physiological Basis for the Theory of Music

* 악기음은 일정한 주파수 구성을 가지고 있다. 악기음의 기본 주파수(base frequency)를 f0라 했을 때, k*f0(k는 자연수)에 해당하는 부분음(partial)들로 주로 구성되어 있다.
* 두 개의 음이 정수비라면 이 부분음들끼리 서로 겹치는 갯수가 많을 것이며, 높은 음의 부분음 중 일부는 낮은 음의 부분음과 어울려 들릴 것이다.
 * (이걸 시각화한 것이 "[An Atlas of Consonance](http://normsohl.com/mt/maptone.html)")
* 문제: Helmholtz에 따르면 더 간단한 정수비일 수록 어울리게 들려야 하는데, 예외가 몇 가지 있다. (예: 15:8인 장7도 화음보다 16:9인 단7도 화음이 더 협화로 들리며, 역사적으로도 그렇게 간주되어 왔다.)

## Sethares 2005

[Tuning, Timbre, Spectrum, Scale](http://www.amazon.com/dp/1849969221/) ([웹사이트](http://sethares.engr.wisc.edu/ttss.html))

* [Paul Erlich](https://en.wikipedia.org/wiki/Paul_Erlich)의 이론을 발전시킨 것
* 우선 두 개의 사인파를 들려주고 불협화도를 사람들에게 적게 해서 측정한다. ([Plomp & Levelt 1965](http://wwwnew.mpi.nl/world/materials/publications/levelt/Plomp_Levelt_Tonal_1965.pdf))

![Plomp-Levelt dissonance curve](http://sethares.engr.wisc.edu/images/image3.gif)

* 악기음의 부분음이 모두 사인파라고 가정하면, 위의 자료를 이용해서 임의의 주파수 비를 가진 두 악기음을 들려줬을 때 얼마나 불협화가 일어나는지를 계산할 수 있다.
 * 주목할 점은 이게 악기음의 구성에 따라 달라진다는 것이다. 아래는 배음(harmonics)으로만 구성된 이상적인 악기음, 그리고 빔(beam)의 진동이라서 부분음 주파수가 정수배로 딱 떨어지지 않는 실로폰 음의 불협화도를 보여주고 있다.

![](http://sethares.engr.wisc.edu/images/image1.gif)
![](http://sethares.engr.wisc.edu/images/image7.gif)

* 다시 말해 부분음의 구성(=악기의 음색)에 따라 상대적인 불협화도가 달라지며, 조율도 달라져야 한다는 것이다. 실제로 악기의 음색에 따라 조율을 다르게 하는 사례가 있다.
 * [가믈란](https://ko.wikipedia.org/wiki/%EA%B0%80%EB%AF%88%EB%9E%80) 악기의 조율은 옥타브가 2:1보다 더 크게 되어 있는데, 이것을 악기의 부분음 구성을 이용해서 설명할 수 있다.
 * 피아노의 낮은 음역과 높은 음역은 제2배음의 주파수가 기본 주파수의 2배를 약간 넘어가기 때문에, 이걸 귀로 직접 들으면서 옥타브를 2:1보다 약간씩 더 넓혀서 조율한다.(이것을 [Railsback curve](https://en.wikipedia.org/wiki/Piano_acoustics#The_Railsback_curve)라고 부름)

![Railsback curve](https://upload.wikimedia.org/wikipedia/commons/a/ae/Railsback2.png)

* 이 이론은 7-TET, 10-TET 등 12음으로 나누지 않는 조율법에도 확장해서 적용시킬 수 있다. 해당 책에는 10-TET을 위한 화성법을 제시하고 있다.
* 문제: 이 이론 역시 모든 화음을 정량적으로 완벽하게 분석할 수는 없다.