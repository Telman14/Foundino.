# Foundino

9–17 yaşlı məktəblilər üçün sahibkarlıq və tədqiqat akademiyası. Next.js (App Router) + TypeScript. Real giriş sistemi yoxdur: irəliləyiş brauzerin yaddaşında saxlanılır, istifadəçi qeydiyyatsız sınaqdan keçirə bilər.

## İşə salmaq

```bash
npm install
npm run dev        # http://localhost:3000
npm run build && npm start
npm run typecheck
```

Node 20+ lazımdır.

## Vercel-də yerləşdirmək

1. Bu qovluğun məzmununu GitHub repozitoriyasına yükləyin (köhnə faylları əvəz edin).
2. Vercel → layihə → **Settings → General → Framework Preset** dəyərini **Next.js** seçin (əvvəl "Other" idisə).
3. Push edin. Vercel özü build edir. Heç bir mühit dəyişəni lazım deyil.
4. Domen: **Settings → Domains**.

## Quruluş

```
src/
  app/            Səhifələr (panel, yol, tapshiriqlar, nailiyyetler, simulyator, profil, mexfilik)
  components/     Header, Footer, ActivityForm, LessonView, TrainingViews, ProjectViews, ProgressView, MentorView ...
  data/           Məzmun: learn/ (15 mövzu, quizlər, tapşırıqlar, nailiyyətlər), competition.ts, site.ts
  lib/            types.ts, storage.ts (adapter), store.ts (vəziyyət), progress.ts (qaydalar), week.ts, date.ts
  styles/         tokens.css (rənglər, şriftlər), base.css, components.css, pages.css
docs/supabase-schema.sql   Gələcək backend üçün hazırlanmış sxem (sınaqdan keçməyib)
public/logo.png            Loqo
```

## Necə işləyir

- **Dərs:** hər dərs 3 ardıcıl addımdır: Video dərs → Praktiki tapşırıq → Tədqiqat fəaliyyəti. Hər addım əvvəlkini göndərəndən sonra açılır. Modul əvvəlki modulun bütün addımları göndəriləndən sonra açılır.
- **XP:** göndəriş "təsdiq gözləyir" statusu alır. XP yalnız mentor/admin təsdiqləyəndən sonra hesablanır. Düzəliş istənilib təkmilləşdirilən göndəriş təsdiqlənəndə əlavə +20 XP verilir.
- **Mentor (demo):** *Mentorluq → Mentor paneli (demo)* rejimi təsdiq/düzəliş axınını brauzerdə sınamağa imkan verir. Real mentor sistemi yoxdur və demo rejimi təhlükəsizlik qorunması deyil.
- **Saxlama:** `localStorage` (`foundino:state:v1`). `src/lib/storage.ts` içindəki `StorageAdapter` interfeysi backend adapteri üçün hazırdır.

## Məzmunu doldurmaq

| Nə | Harada |
|---|---|
| Video | `src/data/curriculum.ts` → dərsin `video.url` (YouTube/Vimeo embed ünvanı). Doldurulana qədər "Video tezliklə əlavə olunacaq" göstərilir. |
| Müsabiqə məlumatı | `src/data/competition.ts` (`null` olan hər sahə placeholder göstərir) |
| Əlaqə e-poçtu | `src/data/site.ts` → `contactEmail` |
| Mentor profilləri | `src/components/MentorView.tsx` (placeholder) |
| Məxfilik siyasəti | `src/app/mexfilik/page.tsx` |
| Loqo | `public/logo.png` (hazırkı fayl yalnız 107×35 pikseldir, mümkünsə yüksək ölçülü və ya SVG ilə əvəz edin) |

Rənglər loqodan götürülüb və `src/styles/tokens.css`-də cəmlənib.

## Məlum məhdudiyyətlər

- Məlumat yalnız bir brauzerdə saxlanılır. Brauzer yaddaşını silən istifadəçi irəliləyişini itirir.
- Autentifikasiya, real mentor hesabları və komanda fəaliyyətləri ("Team Player" nişanı) hələ yoxdur.
- Uşaqlara yönəlik platforma olduğu üçün məxfilik siyasəti və valideyn razılığı qaydaları real istifadədən əvvəl hüquqi yoxlamadan keçməlidir.
