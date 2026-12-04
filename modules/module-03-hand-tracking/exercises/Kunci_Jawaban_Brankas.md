# Kunci Jawaban - Study Case Modul 3: Brankas Profesor Wira

Berlaku untuk versi **Lokal** dan **Colab** (soalnya identik). Khusus pengajar/asisten.

## Ringkasan

| Soal | Topik | Isian (berurutan) | Poin |
|---|---|---|---|
| 1 | Warna yang tertukar | `COLOR_BGR2RGB` | 5 |
| 2 | Dari rasio ke piksel | `w` ; `h` ; `21` | 7 |
| 3 | Empat jari panjang | `<` ; `2` | 8 |
| 4 | Si jempol yang berbeda | `<` ; `>` | 8 |
| 5 | Menghitung jari | `sum` | 5 |
| 6 | Menerjemahkan pesan profesor | `0, 1, 1, 0, 0` ; `0, 1, 0, 0, 0` ; `tuple` | 8 |
| 7 | Tahan dulu, baru percaya | `1` ; `nilai` ; `==` | 10 |
| 8 | Mencocokkan sandi | `"DAMAI", "KEPAL", "TUNJUK"` ; `append` ; `len(self.masukan)` ; `SANDI` | 10 |
| 9 | Mengukur cubitan | `dist` ; `b` | 7 |
| 10 | Dekat atau jauh, harus sama | `0` ; `9` ; `4` ; `8` | 8 |
| 11 | Rasio menjadi angka | `interp` ; `0` ; `9` | 7 |
| 12 | Dial yang gemetar | `0.3` ; `target - lama` | 7 |
| 13 | Merakit brankas | `status_jari` ; `"DIAL"` ; `7` ; `(0, 255, 0)` ; `(0, 0, 255)` | 10 |
| 14 (bonus) | Alarm penyusup | `Brankas` ; `>=` ; `return` | 10 |
| 15 (bonus) | Kunci darurat dua tangan | `2` ; `all` ; `5` | 10 |

Total wajib: **100** poin. Bonus: **+20** poin.
Poin per soal dapat dibagi rata per isian. Jawaban lain yang setara (lolos sel uji dan benar logikanya) diterima, misalnya urutan `0, 9` atau `9, 0` di soal 10 sama saja.

## Pembahasan

### Soal 1 - Warna yang tertukar

```python
def ke_rgb(frame):
    return cv2.cvtColor(frame, cv2.COLOR_BGR2RGB)


def deteksi(detektor, frame):
    """Return list [(lm, label), ...]. lm = 21 titik (x, y, z) ternormalisasi."""
    gambar = mp.Image(image_format=mp.ImageFormat.SRGB, data=np.ascontiguousarray(ke_rgb(frame)))
    hasil = detektor.detect(gambar)
    return [([(p.x, p.y, p.z) for p in titik_tangan], sisi[0].category_name)
            for titik_tangan, sisi in zip(hasil.hand_landmarks, hasil.handedness)]
```

`COLOR_BGR2RGB` menukar kanal biru dan merah.

### Soal 2 - Dari rasio ke piksel

```python
def titik(lm, i, frame):
    h, w = frame.shape[:2]
    cx = int(lm[i][0] * w)
    cy = int(lm[i][1] * h)
    return cx, cy


def gambar_tangan(frame, lm):
    for a, b in SAMBUNGAN:
        cv2.line(frame, titik(lm, a, frame), titik(lm, b, frame), (0, 200, 255), 2)
    for i in range(21):                      # semua landmark tangan
        cv2.circle(frame, titik(lm, i, frame), 4, (255, 255, 255), -1)
```

`x` dikali lebar, `y` dikali tinggi. Tangan punya 21 landmark (indeks 0-20).

### Soal 3 - Empat jari panjang

```python
def empat_jari(lm):
    return [lm[ujung][1] < lm[ujung - 2][1] for ujung in (8, 12, 16, 20)]
```

Posisi lebih tinggi berarti `y` lebih kecil. PIP berada 2 indeks sebelum ujung jari.

### Soal 4 - Si jempol yang berbeda

```python
def status_jari(lm, label):
    if label == "Right":
        jempol = lm[4][0] < lm[3][0]
    else:
        jempol = lm[4][0] > lm[3][0]
    return [jempol] + empat_jari(lm)
```

Tangan kanan: ujung jempol di kiri sendi (`x` lebih kecil). Tangan kiri kebalikannya.

### Soal 5 - Menghitung jari

```python
def hitung_jari(jari):
    return sum(jari)
```

`sum()` menjumlahkan `True` sebagai 1.

### Soal 6 - Menerjemahkan pesan profesor

```python
def nama_gestur(jari):
    pola = {
        (1, 1, 1, 1, 1): "BUKA",
        (0, 1, 1, 0, 0): "DAMAI",
        (0, 0, 0, 0, 0): "KEPAL",
        (0, 1, 0, 0, 0): "TUNJUK",
    }
    return pola.get(tuple(int(j) for j in jari), None)
```

Kunci dictionary harus `tuple` (list tidak bisa dipakai sebagai kunci).

### Soal 7 - Tahan dulu, baru percaya

```python
class Penahan:
    def __init__(self, butuh=8):
        self.butuh = butuh
        self.kandidat = None
        self.hitung = 0

    def perbarui(self, nilai):
        if nilai == self.kandidat:
            self.hitung += 1
        else:
            self.kandidat = nilai
            self.hitung = 1
        if self.hitung == self.butuh and nilai is not None:
            return nilai
        return None
```

Hitungan naik 1 jika sama, di-reset jika berubah. `==` membuat nilai hanya keluar sekali; `>=` akan mengirim berulang.

### Soal 8 - Mencocokkan sandi

```python
SANDI = ["BUKA", "DAMAI", "KEPAL", "TUNJUK"]


class PembacaSandi:
    def __init__(self):
        self.masukan = []
        self.salah = 0

    def tambah(self, gestur):
        """Return True jika seluruh sandi sudah benar."""
        self.masukan.append(gestur)
        if self.masukan != SANDI[:len(self.masukan)]:
            self.masukan = []
            self.salah += 1
            return False
        return self.masukan == SANDI
```

Catatan sementara harus sama dengan potongan awal `SANDI` yang sepanjang catatan tersebut.

### Soal 9 - Mengukur cubitan

```python
def jarak(lm, a, b, frame):
    return math.dist(titik(lm, a, frame), titik(lm, b, frame))
```

`math.dist` menghitung jarak Euclidean antara dua titik.

### Soal 10 - Dekat atau jauh, harus sama

```python
def rasio_cubit(lm, frame):
    telapak = jarak(lm, 0, 9, frame)
    if telapak == 0:
        return 0.0
    return jarak(lm, 4, 8, frame) / telapak
```

Pergelangan 0, pangkal jari tengah 9, ujung jempol 4, ujung telunjuk 8.

### Soal 11 - Rasio menjadi angka

```python
def angka_dial(rasio):
    return float(np.interp(rasio, [0.3, 1.5], [0, 9]))
```

`np.interp` memetakan linear dan membatasi nilai di luar rentang.

### Soal 12 - Dial yang gemetar

```python
def haluskan(lama, target, alpha=0.3):
    return lama + (target - lama) * alpha
```

Rumus EMA: `baru = lama + (target - lama) * alpha`.

### Soal 13 - Merakit brankas

```python
class Brankas:
    def __init__(self):
        self.tahap = "SANDI"
        self.sandi = PembacaSandi()
        self.tahan_gestur = Penahan(8)
        self.tahan_angka = Penahan(15)
        self.dial = 0.0

    def proses(self, frame, tangan):
        """tangan = hasil deteksi(): list [(lm, label), ...]"""
        if tangan:
            lm, label = tangan[0]
            gambar_tangan(frame, lm)
            if self.tahap == "SANDI":
                gestur = self.tahan_gestur.perbarui(nama_gestur(status_jari(lm, label)))
                if gestur and self.sandi.tambah(gestur):
                    self.tahap = "DIAL"
            elif self.tahap == "DIAL":
                self.dial = haluskan(self.dial, angka_dial(rasio_cubit(lm, frame)))
                if self.tahan_angka.perbarui(round(self.dial)) == 7:
                    self.tahap = "TERBUKA"
        else:
            self.tahan_gestur.perbarui(None)
            self.tahan_angka.perbarui(None)

        warna = (0, 255, 0) if self.tahap == "TERBUKA" else (0, 0, 255)
        info = f"Tahap: {self.tahap}"
        if self.tahap == "SANDI":
            info += f" | {len(self.sandi.masukan)}/{len(SANDI)}"
        elif self.tahap == "DIAL":
            info += f" | angka: {round(self.dial)}"
        cv2.putText(frame, info, (10, 35), cv2.FONT_HERSHEY_SIMPLEX, 0.8, warna, 2)


def skenario():
    """Simulasi tangan profesor, frame demi frame."""
    for pose in (BUKA, DUA, KEPAL, TUNJUK):
        for _ in range(10):
            yield [(tangan_buatan(pose), "Right")]
    for _ in range(35):
        yield [(tangan_buatan(cubit=0.3 + 7 * 1.2 / 9), "Right")]
```

Gestur dibaca dari status jari; setelah sandi benar pindah ke DIAL; angka target 7. BGR: hijau `(0,255,0)`, merah `(0,0,255)`.

### Soal 14 - Alarm penyusup

```python
class BrankasAlarm(Brankas):
    def proses(self, frame, tangan):
        if self.sandi.salah >= 3:
            self.tahap = "ALARM"
            cv2.putText(frame, "ALARM! PENYUSUP", (130, 240),
                        cv2.FONT_HERSHEY_SIMPLEX, 1.2, (0, 0, 255), 3)
            return
        super().proses(frame, tangan)
```

Subclass dari `Brankas`; `return` mencegah tangan diproses setelah alarm.

### Soal 15 - Kunci darurat dua tangan

```python
def kunci_darurat(tangan):
    if len(tangan) != 2:
        return False
    return all(hitung_jari(status_jari(lm, label)) == 5 for lm, label in tangan)
```

Harus tepat 2 tangan, `all` memastikan keduanya membuka 5 jari. Detektor live perlu `jumlah_tangan=2`.
