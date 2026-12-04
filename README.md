# R ile Veri Görselleştirme

Büyük Veri dersi kapsamında geliştirilen bu Spring Boot uygulaması, MongoDB’deki sayısal verileri R ile görselleştirir. Uygulama, GraalVM ve FastR üzerinden R kodunu çalıştırır ve üretilen SVG grafiği `/plot` adresinde sunar.

## Örnek Grafik

![MongoDB verilerinden R ile üretilen SVG grafik](docs/images/plot.png)

## Nasıl Çalışır?

1. Spring Boot, MongoDB’deki `pro1` koleksiyonundan verileri okur.
2. Uygulama, verileri GraalVM üzerinden çalışan R koduna aktarır.
3. R, `lattice` paketini kullanarak verilerden bir SVG grafik üretir.
4. Grafik, `/plot` adresinden tarayıcıda görüntülenir.

## Kullanılan Teknolojiler

| Teknoloji | Projedeki görevi |
| --- | --- |
| Java 17 ve Spring Boot | Web uygulamasını çalıştırır ve `/plot` adresini sunar. |
| MongoDB | Görselleştirilecek verileri saklar. |
| GraalVM 22.3.0 ve FastR | Java uygulaması içinden R kodunun çalışmasını sağlar. |
| R ve `lattice` | SVG grafiği üretir. |
| Maven Wrapper | Projeyi derlemek ve çalıştırmak için kullanılır. |

## Veri Seti

Örnek veri seti 100 sayısal kayıttan oluşur. CSV verilerini MongoDB’de `Big_Data` veritabanındaki `pro1` koleksiyonuna aktarın.

| Alan | Veri tipi |
| --- | --- |
| `id` | Tam sayı (`int`) |
| `value` | Ondalıklı sayı (`double`) |

## Kurulum ve Çalıştırma

Aşağıdaki adımlar Ubuntu veya Windows üzerinde Ubuntu/WSL terminali için hazırlanmıştır.

1. MongoDB’yi başlatın ve CSV verilerini `Big_Data.pro1` koleksiyonuna aktarın.
2. Java 17 tabanlı GraalVM 22.3.0 kurulumunda FastR bileşeninin ve R `lattice` paketinin hazır olduğundan emin olun.
3. Repoyu klonlayın ve proje dizinine geçin.

   ```bash
   git clone https://github.com/Burak-Ozyurt/DataVisualizationWithR.git
   cd DataVisualizationWithR
   ```

4. `JAVA_HOME` değişkenini kendi GraalVM kurulum dizininize göre ayarlayın. Ardından MongoDB bağlantı adresini tanımlayıp uygulamayı başlatın.

   ```bash
   export JAVA_HOME="$HOME/GraalVM/graalvm-ce-java17-22.3.0"
   export PATH="$JAVA_HOME/bin:$PATH"
   export MONGODB_URI='mongodb://localhost:27017/Big_Data'

   bash ./mvnw spring-boot:run
   ```

   MongoDB farklı bir makinede veya portta çalışıyorsa `MONGODB_URI` değerini buna göre güncelleyin.

5. Grafiği görmek için tarayıcıda [http://localhost:8080/plot](http://localhost:8080/plot) adresini açın.
