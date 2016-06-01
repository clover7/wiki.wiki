Dimension
DIP (Device Independent Pixels) or DP
안드로이드에서 사용하는 독립적 단위 수치. 어떠한 해상도에서도 같은 크기를 보여주는 것이 핵심.   
px = dp x (dpi/160)
Android | View > image2016-5-25 14:58:28.png
SP(Scale Independent Pixels)
스케일에 따른 독립 픽셀 단위. 기본적으로 치환 방식은 dp와 동일한 값.
다만 sp수치는 기기에서 크기를 변경하면 함께 하는 유동적인 값이다. 그렇기 때문에 sp는 글꼴 크기를 지정할 때 사용한다.
Density & Screen Size
구글은 해상도 및 화면크기가 다른 디바이스들을 범용으로 지원하기 위해 밀도(Density)와 화면크기(Screen size)로 분류하여 기준을 제시하고 있다.
Android | View > image2016-5-25 15:2:24.png

스크린 사이즈 분류
small (least 426dp x 320dp)
normal (least 470dp x 320dp)
large (least 640dp x 480dp)
xlarge (least 960dp x 720dp)
밀도(dpi) 분류
ldpi (120dpi)
mdpi (160dpi)
hdpi (240dpi)
xhdpi (320dpi)
xxdpi (480dpi)
xxxhdpi (640dpi)

Android | View > image2016-5-25 15:4:51.png
https://design.google.com/devices/
픽셀 해상도는 동일하지만 dp 해상도는 달라지는 경우가 있다.  이것은 같은 픽셀 해상도지만 스크린의 차이 때문에 밀도 분류가 다르게 적용되면서 1dp가 갖는 픽셀 수가 달라지기 때문이다.
포토샵으로 동일한 px 도큐멘트에서 디자인 작업을 했다 하더라도 스크린/밀도에 따라 가이드에 적히는 dp는 변할 수 있다. 
모든 레이아웃 구성요소들의 간격은 기본 dp단위로 기재한다.

디자인 제작 시 영역의 가변성 고려
위의 비교표처럼 각기 다른 크기의 디스플레이를 다 만족시킬 수 있는 UI가 되려면 디자이너가 그래픽 작업을 시작하기 전에 가변성을 고려한 유연한 화면 설계를 미리하고 진행해야 한다.
위의 모든 디스플레이를 고려한다는 전제로,
width : 최소 320dp ~ 최대 400dp (차이 값 80dp)
height : 최소 480dp ~ 최대 640dp (차이 값 160dp)

drawable 폴더를 읽는 순서
자신에게 맞는 dpi 폴더를 먼저 읽고 해당 리소스가 없으면 가장 큰 dpi폴더에서부터 작은 폴더 순으로, 가장 마지막에 nodpi로 읽는다.


 Related
http://leipiel.tistory.com/7
http://solarisailab.com/?p=179 


sketch : 디자인 시 사용 https://www.sketchapp.com 
zeplin : sketch로 작성한 디자인(웹/앱 디자인) 을  zaplin을 사용하여 공유  https://zeplin.io