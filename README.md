# HAMBURGER - Çevrimiçi Burger Sipariş Sistemi

![Animasyon](https://github.com/MAKHMUDuz/HAMBURGER/raw/main/Animation.gif)

Bu, **Next.js, TypeScript ve Prisma** ile oluşturulmuş, çevrimiçi bir burger sipariş sistemi için tam donanımlı bir web uygulamasıdır. Müşterilerin menüyü taraması, burgerlerini özelleştirmesi ve sipariş vermesi için sorunsuz bir deneyim sunar. Ayrıca ürünleri, siparişleri ve kampanyaları yönetmek için kapsamlı bir yönetici paneli içerir.

## 🚀 Teknoloji Yığını

| Katman | Teknoloji | Sürüm |
|---|---|---|
| Framework | [Next.js](https://nextjs.org/) | 16 |
| Dil | [TypeScript](https://www.typescriptlang.org/) | 5 |
| Styling | [Tailwind CSS](https://tailwindcss.com/) | 4 |
| UI Bileşenleri | [Headless UI](https://headlessui.com/), [Heroicons](https://heroicons.com/) | 2.x |
| Animasyon | [Framer Motion](https://www.framer.com/motion/), [GSAP](https://gsap.com/) | 12.x / 3.x |
| 3D | [React Three Fiber](https://docs.pmnd.rs/react-three-fiber) + [drei](https://drei.pmnd.rs/) | 9.x / 10.x |
| ORM | [Prisma](https://www.prisma.io/) | 7 |
| HTTP İstemcisi | [Axios](https://axios-http.com/) | 1.x |
| Veritabanı | PostgreSQL | — |

## 📦 Kurulum

### 1. Depoyu klonlayın

```bash
git clone https://github.com/MAKHMUDuz/HAMBURGER.git
cd HAMBURGER
```

### 2. Bağımlılıkları yükleyin

```bash
pnpm install
# veya
npm install
```

### 3. Ortam değişkenlerini ayarlayın

Proje kökünde `.env` dosyası oluşturun:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/hamburger_db"
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

### 4. Veritabanını hazırlayın

Proje kökünde `schema.sql` dosyası bulunmaktadır. PostgreSQL veritabanınızda şu komutu çalıştırın:

```bash
psql -U user -d hamburger_db -f schema.sql
```

İsterseniz Prisma ile de yönetebilirsiniz:

```bash
npx prisma generate
npx prisma db push
```

### 5. Geliştirme sunucusunu başlatın

```bash
pnpm dev
# veya
npm run dev
```

Uygulama `http://localhost:3000` adresinde çalışır.

### 6. Production build

```bash
pnpm build
pnpm start
```

## 🗄️ Veritabanı Şeması

`schema.sql` dosyasında iki ana tablo tanımlanmıştır:

- **`orders`** — Sipariş başlıkları (müşteri adı, telefon, adres, toplam, ödeme yöntemi, durum, oluşturma tarihi)
- **`order_items`** — Sipariş kalemleri (ürün adı, miktar, fiyat, ekstralar JSONB, kalem toplamı)

Dizinler: `orders(phone)`, `orders(status)` üzerinde sorguları hızlandırır.

## ✨ Özellikler

### Müşteri Arayüzü

*   **Menüyü Gözden Geçirme:** Tüm mevcut ürünleri ayrıntıları ve fiyatları ile görüntüleyin.
*   **Ürün Özelleştirme:** Burgerleri ekstra malzemeler ve soslarla özelleştirin.
*   **Alışveriş Sepeti:** Ürünleri sepete ekleyin ve kolayca yönetin.
*   **Ödeme:** Basit ve sezgisel bir ödeme süreci ile sipariş verin.
*   **Sipariş Takibi:** Siparişin durumunu gerçek zamanlı olarak takip edin.
*   **Duyarlı Tasarım:** Tüm cihazlarda çalışan tam duyarlı tasarım.

### Yönetici Paneli

*   **Gösterge Paneli:** Satışlara, siparişlere ve diğer önemli metriklere genel bir bakış.
*   **Sipariş Yönetimi:** Siparişlerin durumunu görüntüleyin, yönetin ve güncelleyin.
*   **Ürün Yönetimi:** Ürünleri, kategorileri ve varyasyonları ekleyin, düzenleyin ve silin.
*   **Kampanya Yönetimi:** Promosyon kampanyaları oluşturun ve yönetin.
*   **Kullanıcı Yönetimi:** Yönetici kullanıcıları yönetin.

## 🔌 API Uç Noktaları

| Yöntem | Yol | Açıklama | Yetki |
|---|---|---|---|
| `POST` | `/api/auth/login` | Müşteri girişi | Herkes |
| `POST` | `/api/admin/login` | Yönetici girişi | Herkes |
| `GET` | `/api/products` | Tüm ürünleri listeler | Herkes |
| `PUT` | `/api/products` | Tüm ürünleri günceller | Yönetici |
| `GET` | `/api/orders` | Tüm siparişleri listeler | Yönetici |
| `POST` | `/api/orders` | Yeni sipariş oluşturur | Herkes |
| `GET` | `/api/campaigns` | Tüm kampanyaları listeler | Yönetici |
| `POST` | `/api/campaigns` | Kampanya oluşturur/günceller | Yönetici |
| `POST` | `/api/campaigns/verify` | Kupon kodunu doğrular | Herkes |

### Örnek istek — Yeni sipariş

```http
POST /api/orders
Content-Type: application/json

{
  "name": "Ahmet Yılmaz",
  "phone": "+90 555 123 45 67",
  "fullAddress": "İstanbul, Kadıköy, Moda Cad. No:12",
  "note": "Extra salatı az olsun",
  "items": [
    { "product_id": "b1", "product_name": "Classic Burger", "quantity": 2, "price": 120.00, "extras": ["peynir"], "total_price": 240.00 }
  ],
  "total": 240.00,
  "paymentMethod": "cod"
}
```

### Örnek yanıt

```json
{ "success": true }
```

## 👨‍💻 Geliştirici Notları

- `app/` klasörü Next.js App Router yapısını içerir.
- `lib/` klasörü veritabanı ve yardımcı işlevleri barındırır.
- `middleware.ts` yetkilendirme ve rota koruması için kullanılır.
- `prisma/` klasörü Prisma şema ve geçiş dosyalarını içerir.
- ESLint (Flat Config) ile kod kalitesi kontrol edilir (`pnpm lint`).

## 🤝 Katkıda Bulunma

Katkılarınızı bekleriz! Bir hata bulduysanız veya yeni bir özellik öneriniz varsa lütfen bir **Issue** açın veya **Pull Request** gönderin.

## 📄 Lisans

Bu proje özel bir projedir. İzin verilmeden dağıtılmaz.

---

Geliştiren: **Mahmudjon Murodov** · [github.com/MAKHMUDuz](https://github.com/MAKHMUDuz)
