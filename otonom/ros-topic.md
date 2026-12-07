# ROS'ta Topic ve Node Mantığı

## Nerede karşılaştım?
Otonom araç dersinde Ubuntu 18.04 üzerine ROS Melodic kurarak çalışırken karşılaştım. Jetson TX2 ve veri etiketleme çalışmalarında da sensör ve kamera verisinin programlar arasında taşınması için ROS kullanıldığını gördüm. Bir otonom araçta kamera, LiDAR ve karar veren yazılım ayrı programlar olduğu için bunların birbiriyle nasıl konuştuğunu anlamam gerekiyordu.

## Ne öğrendim?
ROS'ta her program küçük bir işi yapan bir node'dur, örneğin kamerayı okuyan bir node veya veriyi sınıflandıran bir node. Node'lar birbirine doğrudan bağlanmaz, topic adı verilen adlı kanallar üzerinden mesaj gönderir. Mesajı gönderen node publisher, dinleyen node subscriber olur. Böylece bir node'u diğerlerine dokunmadan değiştirebilirim. Tüm bu haberleşmeyi `roscore` komutuyla başlayan ROS Master koordine eder; node'lar birbirini Master üzerinden bulur.

Her topic'in bir mesaj tipi vardır. Örneğin `std_msgs/String` düz metin taşır. Kamera görüntüsü için `sensor_msgs/Image` gibi başka tipler kullanılır. Publisher ve subscriber aynı tipi kullanmak zorundadır. Bir topic'e birden fazla subscriber bağlanabilir, bu yüzden aynı kamera verisini hem etiketleme hem sınıflandırma node'u aynı anda dinleyebilir.

Komut satırından işe yarayan araçlar da öğrendim: `rostopic list` mevcut topic'leri gösterir, `rostopic echo` mesajları ekrana yazdırır, `rostopic info` ise topic'in tipini ve kimin yayın yapıp kimin dinlediğini gösterir.

## Örnek
```
# Terminal 1: ROS Master'ı başlat
source /opt/ros/melodic/setup.bash
roscore

# Terminal 2: /deneme topic'ine saniyede bir mesaj yayınla
source /opt/ros/melodic/setup.bash
rostopic pub -r 1 /deneme std_msgs/String "data: 'merhaba'"

# Terminal 3: topic'leri listele, tipine bak ve mesajları dinle
source /opt/ros/melodic/setup.bash
rostopic list
rostopic info /deneme
rostopic echo /deneme
```
`rostopic list` çıktısında `/deneme`, `/rosout` ve `/rosout_agg` görünür. `rostopic info /deneme` topic'in tipinin `std_msgs/String` olduğunu ve bir publisher'ı bulunduğunu gösterir. `rostopic echo /deneme` ise her saniye `data: "merhaba"` satırını yazdırır. Bu, Terminal 3'teki subscriber'ın Terminal 2'deki publisher'dan mesaj aldığını gösterir. Terminal 2'yi `Ctrl+C` ile durdurunca Terminal 3'te mesaj akışı da durur.

## Kaynak
[ROS Wiki - Understanding ROS Topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)
