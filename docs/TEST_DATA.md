# Test Verileri Dokümantasyonu

## Veritabanı Test Verileri

Bu döküman, sistemde kullanılan test verilerini içermektedir.

## Kullanıcılar Tablosu

```sql
-- Test kullanıcıları
INSERT INTO users (id, username, email, password, created_at) VALUES
(1, 'admin', 'admin@test.com', 'hashed_password_123', '2024-01-01 10:00:00'),
(2, 'test_user', 'user@test.com', 'hashed_password_456', '2024-01-02 11:00:00'),
(3, 'demo_user', 'demo@test.com', 'hashed_password_789', '2024-01-03 12:00:00');
```

## Ürünler Tablosu

```sql
-- Test ürünleri
INSERT INTO products (id, name, description, price, stock, category) VALUES
(1, 'Laptop', 'Test laptop ürünü', 15000.00, 10, 'Elektronik'),
(2, 'Mouse', 'Kablosuz mouse', 250.00, 50, 'Aksesuar'),
(3, 'Klavye', 'Mekanik klavye', 1200.00, 25, 'Aksesuar'),
(4, 'Monitor', '27 inch LED monitör', 8000.00, 15, 'Elektronik'),
(5, 'Kulaklık', 'Bluetooth kulaklık', 800.00, 30, 'Aksesuar');
```

## Siparişler Tablosu

```sql
-- Test siparişleri
INSERT INTO orders (id, user_id, product_id, quantity, total_price, order_date, status) VALUES
(1, 1, 1, 1, 15000.00, '2024-01-15', 'completed'),
(2, 2, 2, 2, 500.00, '2024-01-16', 'pending'),
(3, 2, 3, 1, 1200.00, '2024-01-17', 'shipped'),
(4, 3, 4, 1, 8000.00, '2024-01-18', 'completed'),
(5, 1, 5, 3, 2400.00, '2024-01-19', 'processing');
```

## API Test Verileri (JSON)

### Kullanıcı Kayıt Test Verisi
```json
{
  "username": "test_api_user",
  "email": "api@test.com",
  "password": "Test123!",
  "confirmPassword": "Test123!"
}
```

### Ürün Ekleme Test Verisi
```json
{
  "name": "Test Ürün",
  "description": "API ile eklenen test ürünü",
  "price": 999.99,
  "stock": 100,
  "category": "Test",
  "images": ["image1.jpg", "image2.jpg"]
}
```

### Sipariş Test Verisi
```json
{
  "userId": 1,
  "items": [
    {
      "productId": 1,
      "quantity": 2,
      "price": 15000.00
    },
    {
      "productId": 3,
      "quantity": 1,
      "price": 1200.00
    }
  ],
  "totalAmount": 31200.00,
  "shippingAddress": {
    "street": "Test Sokak No:1",
    "city": "Istanbul",
    "postalCode": "34000",
    "country": "Turkey"
  }
}
```

## Test Senaryoları

### 1. Kullanıcı Girişi Testi
- Kullanıcı adı: `test_user`
- Şifre: `test123`
- Beklenen sonuç: Başarılı giriş

### 2. Ürün Arama Testi
- Arama terimi: `Laptop`
- Beklenen sonuç: 1 sonuç

### 3. Sepet İşlemleri Testi
- Ürün ID: 2
- Miktar: 3
- Beklenen toplam: 750.00

## Notlar

- Tüm şifreler bcrypt ile hashlenmelidir
- Test verileri sadece development ve test ortamlarında kullanılmalıdır
- Production ortamına geçmeden önce tüm test verileri temizlenmelidir
- ID değerleri auto-increment olarak ayarlanmışsa, INSERT sorgularından ID'leri çıkarın

## Güncelleme Geçmişi

- 2024-10-24: İlk versiyon oluşturuldu