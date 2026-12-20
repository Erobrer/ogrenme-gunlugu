# ROS (Robot Operating System) Topic ve Publisher/Subscriber Mantığı

## Nerede karşılaştım?
Otonom araç projelerinde kamera, LiDAR ve kontrol birimleri gibi farklı modüllerin Linux ortamında eşzamanlı olarak birbirleriyle nasıl veri alışverişi yaptığını araştırırken karşılaştım.

## Ne öğrendim?
ROS'ta düğümler (node) birbirine doğrudan bağlanmak yerine "topic" adı verilen isimlendirilmiş veri kanalları üzerinden asenkron haberleşir. Veri üreten düğüm (Publisher) ilgili topic'e mesaj yayınlar, o veriye ihtiyaç duyan düğüm (Subscriber) ise aynı topic'e abone olarak mesajları alır. Bu yapı sayesinde sensör ve karar algoritmaları birbirinden bağımsız geliştirilebilir.

## Örnek
```python
import rospy
from std_msgs.msg import String

# Publisher ornegi: Serit tespit bilgisini yayinlama
rospy.init_node('serit_tespit_dugumu')
pub = rospy.Publisher('/serit_durumu', String, queue_size=10)
pub.publish('Serit ortalandi')
```

## Kaynak
[ROS Wiki - Understanding ROS Topics](https://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)
