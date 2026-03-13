Linux Syslog Parser with Linked ListBu proje, Linux tabanlı işletim sistemlerindeki sistem günlüklerini (syslog) okumak, bu verileri Bağlı Liste (Linked List) veri yapısında depolamak ve yönetmek amacıyla geliştirilmiş bir C uygulamasıdır.

📌 Proje HakkındaSistem günlükleri (logs), bir işletim sisteminin sağlık durumunu ve arka plan aktivitelerini takip etmek için kritik öneme sahiptir. Bu projede, sürekli akan ve boyutu belirsiz olan bu verileri en verimli şekilde işleyebilmek için Dinamik Bellek Yönetimi prensibiyle Bağlı Liste yapısı tercih edilmiştir.

🛠️ Teknik ÖzelliklerVeri Yapısı: Tek Yönlü Bağlı Liste (Singly Linked List)Bellek Yönetimi: malloc ve free fonksiyonları ile dinamik bellek tahsisi.Dosya İşleme: Linux syslog standart dosya okuma prosedürleri.


Dil: C🚀 Neden Bağlı Liste?Log dosyaları statik değildir; sistem çalıştığı sürece sürekli yeni satırlar eklenir. Statik diziler (Arrays) kullanmak bellek israfına veya yetersizliğine yol açabilir. Bağlı liste kullanımı sayesinde:Sadece yeni bir log satırı geldiğinde bellekten yer ayrılır.Bellekteki veriler ardışık olmak zorunda değildir, bu da sistem kaynaklarının daha esnek kullanılmasını sağlar.Veri ekleme işlemleri $O(1)$ karmaşıklığı ile hızlıca gerçekleştirilir.

📋 Kurulum ve ÇalıştırmaGereksinimlerGCC DerleyicisiLinux Ortamı (veya WSL/Simülasyon dosyası)DerlemeTerminali açın ve proje klasöründe şu komutu çalıştırın:Bashgcc main.c -o syslog_parser
ÇalıştırmaSistem loglarına erişim genellikle yönetici izni gerektirdiği için sudo ile çalıştırılmalıdır:Bashsudo ./syslog_parser
📂 Dosya Yapısımain.c: Uygulamanın kaynak kodu.syslog.txt: (Simülasyon için) Örnek log verilerini içeren dosya.README.md: Proje dökümantasyonu.
