# React Ürün Yönetim Sistemi
Modern bir React uygulaması ile ürün ekleme, güncelleme, silme ve arama işlemlerini gerçekleştirebileceğiniz bir web uygulaması.,

## 🚀 Özellikler
- ✅ Ürün ekleme ve güncelleme
- ✅ Ürün silme işlemi
- ✅ Fiyat bazlı sıralama (Artan/Azalan)
- ✅ Ürün arama özelliği
- ✅ Resim yükleme desteği
- ✅ Modal ile form yönetimi

## 🛠️ Kullanılan Teknolojiler
- **React** - Kullanıcı arayüzü
- **Redux Toolkit** - State yönetimi
- **React Router DOM** - Sayfa yönlendirme
- **Tailwind CSS** - Stil ve tasarım
- **React Icons** - İkon kütüphanesi

## 📦 Kurulum
Projeyi yerel makinenizde çalıştırmak için aşağıdaki adımları takip edin:

### Ön Gereksinimler
- Node.js (v16 veya üzeri)
- npm veya yarn

### Kurulum Adımları
1. **Repoyu klonlayın:**
```bash
git clone https://github.com/YusufYesilyurt/React-Redux-Toolkit-Modal-Crud.git
cd React-Redux-Toolkit-Modal-Crud.git
```
2. **Bağımlılıkları yükleyin:**
```bash
npm install
```
3. **Uygulamayı başlatın:**
```bash
npm run dev
```
4. **Tarayıcınızda açın:**
```
http://localhost:5173
```

## 📁 Proje Yapısı


```bash
src/
├── components/          # Yeniden kullanılabilir bileşenler
│   ├── Button.jsx
│   ├── Header.jsx
│   ├── Input.jsx
│   ├── Modal.jsx
│   └── ProductCard.jsx
├── pages/               # Sayfa bileşenleri
│   ├── Product.jsx
│   └── Test.jsx
├── redux/               # Redux state yönetimi
│   ├── dataSlice.js
│   ├── modalSlice.js
│   └── store.js
├── App.jsx             # Ana uygulama bileşeni
├── main.jsx           # Uygulama giriş noktası
└── style.css          # Stil dosyası
```
## 🎯 Kullanım

### Ürün Ekleme
1. Sağ üst köşedeki "+" butonuna tıklayın
2. Ürün adı, fiyat ve resim bilgilerini girin
3. "Ürün Oluştur" butonuna tıklayın
### Ürün Güncelleme
1. Ürün kartının sağ üst köşesindeki üç nokta menüsüne tıklayın
2. "Güncelle" seçeneğini seçin
3. Bilgileri düzenleyin ve "Ürün Güncelle" butonuna tıklayın
### Ürün Silme
1. Ürün kartının sağ üst köşesindeki üç nokta menüsüne tıklayın
2. "Sil" seçeneğini seçin
### Arama ve Sıralama
- Üst başlıktaki arama kutusunu kullanarak ürünleri filtreleyin
- Dropdown menüden fiyat sıralaması yapın (Artan/Azalan)


⭐ Bu projeye yıldız vermeyi unutmayın!
