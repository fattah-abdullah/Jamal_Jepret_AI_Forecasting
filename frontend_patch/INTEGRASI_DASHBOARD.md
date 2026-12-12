# Integrasi Forecasting ke Dashboard Admin

## 1. Salin file
Salin:
- `src/services/forecastService.ts` ke `src/services/forecastService.ts`
- `src/components/organisms/AdminForecastCard.tsx` ke `src/components/organisms/AdminForecastCard.tsx`

## 2. Tambahkan environment Expo
Tambahkan ke `.env` aplikasi:
```env
EXPO_PUBLIC_FORECAST_API_URL=http://ALAMAT_SERVER:8000
```
Untuk Android fisik, jangan gunakan `localhost`; gunakan IP LAN komputer yang menjalankan FastAPI. Untuk deployment, gunakan URL HTTPS publik.

## 3. Tambahkan komponen pada `src/app/admin/index.tsx`
Tambahkan import:
```tsx
import AdminForecastCard from '../../components/organisms/AdminForecastCard';
```
Lalu letakkan `<AdminForecastCard />` di dalam `AdminPageLayout`, disarankan setelah bagian welcome dan sebelum Ringkasan Inventaris:
```tsx
<AdminForecastCard />
```

Komponen mengurus pemanggilan API saat halaman mendapat fokus, menampilkan loading, error, tombol refresh, dan tujuh prediksi harian.

## 4. Jalankan ulang Expo
Setelah mengubah `.env`, restart Metro dengan cache bersih:
```bash
npx expo start -c
```

Jangan pernah memasukkan `SUPABASE_SERVICE_ROLE_KEY` ke `.env` Expo atau variabel `EXPO_PUBLIC_*`.
