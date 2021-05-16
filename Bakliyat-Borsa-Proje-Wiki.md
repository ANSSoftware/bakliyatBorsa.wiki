### **Projeye Başlarken**

Bakliyat Borsa uygulamasını oluşturmaya başlarken önce kullanacağım kodlama dilini seçmem gerekiyordu ve android studio üzerinde çalışmak istediğim için 2 seçeneğim vardı. Kotlin veya Java. Bu iki dil arasında kotlin diline daha çok hakim olduğum için kotlin dilini tercih ettim. Şimdi sırada kendime bir yol haritası çizecektim. 

### **Proje Planı**

Uygulama geliştirme yöntemi olarak scrum üzerinden gittim.
Veritabanı olarak Google nin FireBase sitesinden yararlandım.

### **Projeye Başlıyorum**

Öncelikle veritabanımı projeme entegre ettim. Artık tam olarak kodlama aşamasına başlayabilirdim.

### **Proje Aşamaları**

* Main activiy yi bir giriş ekranına çevirdim ve layout unu ona göre oluşturdum. Tabiki uygulama geliştirirken tasarımları genelde en sona bırakırım ve bu uygulamamda da öyle yaptım. Giriş aşamasında bilgiler yanlış girilirse program kullanıcıyı uyarıyor. 
* Kullanıcı kayıtlı değilse main activity den kayıt ol butonuna tıklayabilir ve kayıt ol ekranına yönlendirilip kullanıcı bilgilerini girebilir. Ardından kayıt olmuş olur.
* Her yeni kayıt olan kişi Alıcı ve satıcı olarak kayıt oluyor. Admini sadece veritabanından biz belirleyebiliyoruz.
* Kayıt veya giriş işleminden sonra kullanıcı Ana Menü ye yönlendiriliyor. Ana Menü de bakiyesi yeterli olduğu sürece istediği ürünü satın alabiliyor. 
* Options bölümünden kullanıcı isterse çıkış yapabilir ve isterse Bilgi giriş ekranına geçebilir.
* Bilgi giriş ekranında kullanıcı satmak istediği ürünleri, ürünlerin miktarılarını ve kg başına satış ücretini yazarak admine satış talebini iletebilir. Aynı şekilde hesabına eklemek istediği bakiye talebini de admine iletebilir.
* Admin'in ise Options bölümünde seçebileceği 3 seçenek vardır.
   1. Ürün Onayları
   2. Bakiye Onayları
   3. Çıkış
* Ürün Onayları ve Bakiye Onayları bölümünden admin, kullanıcıların ürünlerini ve bakiyelerini onaylamaktadır.