항상 켜져 있는 컴퓨터(예: Raspberry Pi)가 있다면, USB 온습도계를 꽂아서 온도와 습도를 기록하게 할 수 있다. 다음 2가지를 써봤다.

 - PCSensor TEMPer (온도만 됨) https://www.amazon.com/gp/product/B009YRP906/
 - TEMPerHUM (온도+습도) https://www.amazon.com/dp/B00HWP8U44

TEMPer는 있는 파이썬 모듈로 바로 온도를 가져올 수 있지만, TEMPerHUM은 설정이 좀 귀찮다. 위의 2개 말고 [TEMPerX232](https://www.amazon.com/dp/B076MZVDVK/)가 어쩌면 온도 습도 둘 다 지원하면서도 설정이 쉬울 수도 있다.

## TEMPer - https://www.amazon.com/gp/product/B009YRP906/

Python [temperusb](https://pypi.org/project/temperusb/1.5.3/)를 설치하면 바로 된다.

```
$ sudo apt install virtualenvwrapper
...
$ mkvirtualenv temper
...
$ pip install temperusb
...
$ sudo .virtualenvs/temper/bin/temper-poll
Found 1 devices
Device #0: 28.3°C 83.0°F
$
```

## TEMPerHUM https://www.amazon.com/dp/B00HWP8U44

이 제품은 불행히도 temperusb가 인식을 못한다. (다른 제품인 [TEMPerX232](https://www.amazon.com/dp/B076MZVDVK/)는 어쩌면 인식을 할지도 모른다.) 다행히 [workaround](https://github.com/hughesr/TEMPered/tree/hack-413d-2107)가 있다.

```
$ sudo apt install cmake gcc libhidapi-dev
...
$ git clone https://github.com/hughesr/TEMPered
...
$ cd TEMPered
$ git checkout hack-413d-2107
...
$ cmake .
...
$ make
...
$
```

잘 컴파일되었다면 다음과 같이 해볼 수 있다.

```
$ sudo utils/hid-query -e
/dev/hidraw0 : 413d:2107 interface 0 : (null) (null)
/dev/hidraw1 : 413d:2107 interface 1 : (null) (null)
$ sudo utils/hid-query /dev/hidraw1 0x01 0x80 0x33 0x01 0x00 0x00 0x00 0x00
Device /dev/hidraw1 : 413d:2107 interface 1 : (null) (null)

Writing data (9 bytes):
         00 01 80 33   01 00 00 00   00

Response from device (8 bytes):
         80 40 0a 52   13 01 00 00
$
```

위의 출력값은 다음과 같이 섭씨온도와 상대습도로 변환할 수 있다.

```python
>>> int('0a52', 16) / 100.
26.42
>>> int('1301', 16) / 100.
48.65
```


## munin

서버 모니터링 툴을 써서 컴퓨터의 각종 수치를 그래프 등으로 남길 수 있으니, 이를 써서 방의 온도와 습도를 기록해놓으면 편리하다. 이런 툴로는 munin이 있다.

```
$ sudo apt install munin munin-node
```

온도와 습도를 기록하기 위해서는 플러그인을 만들어야 한다. 다른 사람이 만들어놓은 플러그인을 가져다 쓸 수도 있고, 다른 플러그인의 출력 형식을 잘 보고 직접 만들어도 된다.

 - temperusb를 쓰는 플러그인의 예: https://github.com/padelt/temper-python/blob/master/etc/munin-temperature
 - TEMPered를 쓰는 플러그인의 예: https://github.com/mreymann/temperx/blob/master/temperx

플러그인은 `/etc/munin/plugins/` 밑에 실행가능한 권한으로 있어야 한다. USB에 접근하는 것이기 때문에 root 권한이 필요할 수 있으므로, `/etc/munin/plugin-conf.d/`에 파일을 하나 만들어 준다.

```
$ wget https://raw.githubusercontent.com/mreymann/temperx/ddc201051e9d27ba90611e7b774ff7b8ab30f033/temperx
...
$ sudo cp temperx /etc/munin/plugins/
$ sudo chmod +x /etc/munin/plugins/temperx
$ printf "[temperx]" | sudo tee --append /etc/munin/plugin-conf.d/myconf
$ printf "user root" | sudo tee --append /etc/munin/plugin-conf.d/myconf
$ cat /etc/munin/plugin-conf.d/myconf
[temperx]
user root
$ sudo /etc/init.d/munin-node restart
```

플러그인이 제대로 실행된다면 똑같지는 않겠지만 이런 게 나와야 한다.

```
$ sudo munin-run temperx config
graph_title TEMPerX
graph_vlabel Values
graph_category sensors
hidraw1_tmp.label Temperature (C)
hidraw1_tmp.draw LINE1
hidraw1_hum.label Humidity (%)
hidraw1_hum.draw LINE1
$ sudo munin-run temperx
hidraw1_tmp.value 26.42
hidraw1_hum.value 47.68
```

설정을 잘 한다면 munin 그래프를 웹서버로 볼 수 있다. ([nginx configuration](http://guide.munin-monitoring.org/en/stable-2.0/example/webserver/nginx.html)) [구글 이미지 검색](https://www.google.com/search?tbm=isch&q=humidity+munin)을 해 보면 어떤 그래프가 그려지는지 감이 잡힐 것이다.