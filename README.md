# Vlieland-haven mini-proxy (Vercel)

Deze proxy geeft een simpel JSON-antwoord terug met de **actuele waterstand** voor Vlieland-haven.

## Supersnelle stappen

1. Ga naar https://vercel.com → **New Project** → **Import** je GitHub repo.
2. Upload deze map (alle bestanden) naar een nieuwe GitHub repo, of gebruik de Vercel CLI:
   ```bash
   npm i -g vercel
   vercel
   vercel --prod
   ```
3. Klaar! Je endpoint staat op:
   `https://<jouw-projectnaam>.vercel.app/api/vlieland-haven`

Test:
```bash
curl https://<jouw-projectnaam>.vercel.app/api/vlieland-haven
```

Voor je ESP32 zet je in je sketch:
```cpp
const char* DATA_URL = "https://<jouw-projectnaam>.vercel.app/api/vlieland-haven";
```

**Let op:** Poll niet vaker dan 1× per 60–120 s.
