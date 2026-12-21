# Polea bidezko transmisioa

Uhal batez lotutako bi poleen animazio interaktiboa, DBH eta Batxilergoko Teknologia ikasgaietarako. HTML fitxategi bakarra da, dependentziarik gabea.

## Oinarria

Uhalak irristatzen ez badu, bi poleen periferiako abiadura bera da:

$$n_1 \cdot d_1 = n_2 \cdot d_2$$

$$i = \frac{n_2}{n_1} = \frac{d_1}{d_2}$$

- **n1, n2**: polea eragilearen eta eragindakoaren abiadura (bira/min)
- **d1, d2**: diametroak (mm)
- **i**: transmisio-erlazioa

| Erlazioa | Diametroak | Sistema |
|---|---|---|
| i > 1 | d1 > d2 | Biderkatzailea |
| i = 1 | d1 = d2 | Abiadura mantentzen du |
| i < 1 | d1 < d2 | Murriztailea |

### Adibidea

d1 = 200 mm, d2 = 100 mm eta n1 = 150 bira/min izanik: i = 2 eta n2 = **300 bira/min**.

## Erabilera

Ireki `index.html` nabigatzailean.

### GitHub Pages bidez argitaratu

```bash
git init
git add .
git commit -m "Polea bidezko transmisioaren animazioa"
git branch -M main
git remote add origin https://github.com/ERABILTZAILEA/polea-transmisioa.git
git push -u origin main
```

Aurretik sortu biltegi huts bat GitHuben. Gero: **Settings → Pages → Deploy from a branch → main / (root)**.

## Lizentzia

MIT
