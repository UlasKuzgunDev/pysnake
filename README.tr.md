![PySnake demo](demo.gif)

[English](README.md) | Türkçe

### Terminalde klasik yılan oyunu

> [!NOTE]
> Tamamen terminalde çalışan, Python ile yazılmış bir yılan oyunu. 6 oyun modu, her mod için ayrı en yüksek skor, değiştirilebilir tuşlar ve karakterler içerir. Tüm çizimler [pytermkit](https://github.com/UlasKuzgunDev/pytermkit) ile ANSI kaçış kodları kullanılarak yapılır.

> Versiyon: 1.0

## Gereksinimler

- Python 3.12 veya daha yeni bir sürüm
- [pynput](https://pypi.org/project/pynput/) (tuş basışlarını okumak için)
- ANSI renklerini destekleyen, en az 71 sütun genişliğinde ve yaklaşık 45 satır yüksekliğinde bir terminal

> [!WARNING]
> Tuş basışları `pynput` ile okunur ve bu kütüphane her sistemde çalışmaz:
> - **Windows:** Sorunsuz çalışır.
> - **macOS:** Çalışır, ancak terminal uygulamasına *Sistem Ayarları → Gizlilik ve Güvenlik → Erişilebilirlik* bölümünden izin vermek gerekebilir.
> - **Linux (X11):** Çalışması beklenir.
> - **Linux (Wayland):** Çalışmaz. Wayland'de denediğimde oyun hiçbir tuş basışını algılamadı, çünkü Wayland uygulamaların klavyeyi sistem genelinde dinlemesine izin vermiyor.
>
> Linux oturumunuzun hangisini kullandığını `echo $XDG_SESSION_TYPE` komutuyla öğrenebilirsiniz.

## İndirme

```bash
git clone https://github.com/UlasKuzgunDev/PySnake
cd PySnake
pip install -r requirements.txt
```

Projeyi GitHub arayüzü üzerinden ZIP olarak da indirebilirsiniz.

## Kullanım

```bash
python main.py
```

### Ana Menü

- `1) Start` — Oyunu başlatır. Yılan ilk tuşa basıldıktan sonra hareket etmeye başlar.
- `2) Change game mode` — Oyun modunu seçer.
- `3) Settings` — Tuşları ve karakterleri değiştirir.
- `0) Exit` — Oyundan çıkar.

### Kontroller

| Tuş | İşlev |
|:---:|-------|
| `w` | Yukarı |
| `a` | Sol |
| `s` | Aşağı |
| `d` | Sağ |
| `q` | Ana menüye dön |

> [!TIP]
> Hareket tuşları ayarlar menüsünden değiştirilebilir. `q` tuşu ayrılmıştır, başka bir işleve atanamaz.

* * *

## Oyun Modları

| # | Mod | Açıklama |
|:-:|-----|----------|
| 0 | Speed up | Normal hızda başlar, her yemde biraz daha hızlanır |
| 1 | Easy | En yavaş hız |
| 2 | Normal | Normal hız |
| 3 | Faster | Normalden hızlı |
| 4 | Hard | Hızlı |
| 5 | Insane | En yüksek hız |

> Her mod kendi en yüksek skorunu tutar. Skorlar `data/data.json` dosyasına kaydedilir.

> [!NOTE]
> Yatay ve dikey hareket için farklı bekleme süreleri kullanılır, çünkü terminal karakterleri enine göre daha uzundur. Bu sayede yılan her yönde aynı hızda gidiyormuş gibi görünür.

* * *

## Ayarlar

Tüm ayarlar `config/settings.json` dosyasında tutulur ve menüden değiştirilebilir:

- Yukarı, aşağı, sağ ve sol tuşları
- Yılanın baş karakteri (varsayılan: `0`)
- Yılanın gövde karakteri (varsayılan: `o`)
- Yem karakteri (varsayılan: `*`)
- Duvar karakteri (varsayılan: `#`)

> [!WARNING]
> Tuşlar ve karakterler tek bir karakter olmalıdır. İki işlev aynı tuşu kullanamaz.

* * *

## Dosya Yapısı

```
PySnake
├── assets
│   └── UI.py
├── config
│   └── settings.json
├── core
│   └── game.py
├── data
│   └── data.json
├── lib
│   └── pytermkit.py
├── main.py
└── requirements.txt
```

- `main.py` — Menüler, oyun döngüsü, çizim ve ayarlar.
- `core/game.py` — `Game` sınıfı: oyun alanı, yılan hareketi, yem ve çarpışma kontrolleri.
- `assets/UI.py` — Menü metinleri.
- `lib/pytermkit.py` — Renk ve imleç kontrolü için terminal araç kiti.
- `config/settings.json` — Tuş, karakter ve oyun modu ayarları.
- `data/data.json` — Her modun en yüksek skorları.
- `requirements.txt` — Gerekli Python paketleri.
