<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Özel Veri Tabanı</title>
<style>
  body {
    background: #0d0614;
    color: #fff;
    font-family: 'Segoe UI', sans-serif;
    margin: 0;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
  }

  /* Giriş Ekranı */
  #giris-ekrani {
    background: #1a0b2e;
    border: 2px solid #9d4edd;
    box-shadow: 0 0 25px #7b2cbf;
    padding: 30px;
    border-radius: 20px;
    text-align: center;
    width: 85%;
    max-width: 340px;
  }
  #giris-ekrani input {
    width: 80%;
    padding: 12px;
    margin: 15px 0;
    border-radius: 10px;
    border: 1px solid #c77dff;
    background: #10002b;
    color: white;
    text-align: center;
    font-size: 18px;
  }
  .btn-mor {
    background: linear-gradient(45deg, #7b2cbf, #c77dff);
    border: none;
    padding: 12px 25px;
    color: white;
    font-weight: bold;
    border-radius: 10px;
    cursor: pointer;
    box-shadow: 0 0 15px #9d4edd;
  }

  /* Ana Tablet Arayüzü */
  #tablet-ekrani {
    display: none;
    width: 95%;
    max-width: 430px;
    background: #160926;
    border: 2px solid #7b2cbf;
    border-radius: 20px;
    padding: 15px;
    box-shadow: 0 0 30px rgba(157, 78, 221, 0.4);
  }

  .baslik {
    text-align: center;
    color: #e0aaff;
    letter-spacing: 2px;
    font-size: 14px;
    margin-bottom: 15px;
    text-transform: uppercase;
  }

  /* Çevirmeli / Kaydırmalı Sembol Kutusu */
  .sembol-kutusu {
    display: flex;
    overflow-x: auto;
    gap: 12px;
    padding: 12px;
    background: #0f051d;
    border-radius: 15px;
    border: 1px solid #5a189a;
    scroll-snap-type: x mandatory;
  }
  .sembol {
    min-width: 85px;
    height: 75px;
    border-radius: 15px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 24px;
    cursor: pointer;
    scroll-snap-align: center;
    transition: 0.3s;
    border: 2px solid transparent;
    padding: 5px;
    text-align: center;
  }
  .sembol span {
    font-size: 11px;
    font-weight: bold;
    margin-top: 4px;
    color: #fff;
  }
  .sembol.aktif {
    transform: scale(1.08);
    border-color: #fff;
  }

  /* Detay Dosya Kartı */
  .dosya-karti {
    margin-top: 20px;
    background: #240b36;
    border: 1px solid #9d4edd;
    border-radius: 15px;
    padding: 15px;
    display: flex;
    gap: 15px;
    align-items: flex-start;
  }
  .profil-foto {
    width: 95px;
    height: 130px;
    background: #10002b;
    border: 2px dashed #c77dff;
    border-radius: 10px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    font-size: 12px;
    color: #e0aaff;
    flex-shrink: 0;
    cursor: pointer;
    overflow: hidden;
    text-align: center;
  }
  .profil-foto img {
    width: 100%;
    height: 100%;
    object-fit: cover;
  }
  .bilgi-listesi {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .bilgi-satiri {
    background: #120422;
    padding: 6px 10px;
    border-radius: 8px;
    border-left: 3px solid #c77dff;
  }
  .etiket { color: #b185db; font-size: 10px; display: block; margin-bottom: 2px; }
  .bilgi-input {
    width: 100%;
    background: transparent;
    border: none;
    color: #fff;
    font-weight: bold;
    font-size: 13px;
    outline: none;
  }

  .alt-butonlar {
    display: flex;
    gap: 10px;
    margin-top: 15px;
  }
  .btn-kaydet {
    flex: 1;
    background: #2dc653;
    border: none;
    padding: 10px;
    border-radius: 8px;
    color: #000;
    font-weight: bold;
    cursor: pointer;
  }
  .btn-sifirla {
    background: #e63946;
    border: none;
    padding: 10px 15px;
    border-radius: 8px;
    color: #fff;
    font-weight: bold;
    cursor: pointer;
  }
</style>
</head>
<body>

  <!-- 1. GİRİŞ EKRANI (Şifre: 1234) -->
  <div id="giris-ekrani">
    <h2 style="color:#e0aaff;">🔒 SİSTEM KİLİTLİ</h2>
    <p style="font-size:13px; color:#b185db;">Veri tabanına erişmek için kodu girin (Kod: 1234)</p>
    <input type="password" id="sifre" placeholder="••••">
    <br>
    <button class="btn-mor" onclick="girisYap()">ERİŞİM SAĞLA</button>
  </div>

  <!-- 2. TABLET VERİ TABANI EKRANI -->
  <div id="tablet-ekrani">
    <div class="baslik">✦ KURUM & KAYIT VERİ TABANI ✦</div>

    <!-- Kaydırmalı Kutu -->
    <div class="sembol-kutusu" id="semboller">
      <div class="sembol aktif" style="background:#1b4332; box-shadow:0 0 12px #2dc653;" onclick="dosyaAc(0, this)">
        🏫<span>Fevzi Çakmak</span>
      </div>
      <div class="sembol" style="background:#003566; box-shadow:0 0 12px #00b4d8;" onclick="dosyaAc(1, this)">
        🎓<span>Anadolu</span>
      </div>
      <div class="sembol" style="background:#590d22; box-shadow:0 0 12px #ff4d6d;" onclick="dosyaAc(2, this)">
        🏛️<span>Naim Atakaş</span>
      </div>
      <div class="sembol" style="background:#7f4f24; box-shadow:0 0 12px #ff9e00;" onclick="dosyaAc(3, this)">
        🩺<span>Sağlık</span>
      </div>
    </div>

    <!-- Dosya Detay Alanı -->
    <div class="dosya-karti">
      <div class="profil-foto" id="foto-alani" onclick="document.getElementById('foto-sec').click()">
        📷<br>+ Fotoğraf
      </div>
      <input type="file" id="foto-sec" accept="image/*" style="display:none;" onchange="fotoYukle(event)">

      <div class="bilgi-listesi">
        <div class="bilgi-satiri">
          <span class="etiket">KURUM / DOSYA ADI</span>
          <input type="text" class="bilgi-input" id="alan1">
        </div>
        <div class="bilgi-satiri">
          <span class="etiket">İSİM / YETKİLİ</span>
          <input type="text" class="bilgi-input" id="alan2" placeholder="İsim yazın...">
        </div>
        <div class="bilgi-satiri">
          <span class="etiket">KOD / SINIF / BÖLÜM</span>
          <input type="text" class="bilgi-input" id="alan3" placeholder="Bilgi yazın...">
        </div>
        <div class="bilgi-satiri">
          <span class="etiket">NOTLAR / DURUM</span>
          <input type="text" class="bilgi-input" id="alan4" placeholder="Not ekleyin...">
        </div>
      </div>
    </div>

    <div class="alt-butonlar">
      <button class="btn-kaydet" onclick="veriyiKaydet()">✔ Bilgileri Kaydet</button>
      <button class="btn-sifirla" onclick="sifirla()">Sıfırla</button>
    </div>
  </div>

<script>
  const varsayilanVeriler = [
    { foto: "", alan1: "Fevzi Çakmak", alan2: "", alan3: "", alan4: "" },
    { foto: "", alan1: "Anadolu", alan2: "", alan3: "", alan4: "" },
    { foto: "", alan1: "Naim Atakaş", alan2: "", alan3: "", alan4: "" },
    { foto: "", alan1: "Sağlık", alan2: "", alan3: "", alan4: "" }
  ];

  let veriler = JSON.parse(localStorage.getItem('ozelVeriTabani')) || varsayilanVeriler;
  let aktifIndex = 0;

  function girisYap() {
    if (document.getElementById('sifre').value === "1234") {
      document.getElementById('giris-ekrani').style.display = 'none';
      document.getElementById('tablet-ekrani').style.display = 'block';
      ekraniGuncelle();
    } else {
      alert("Hatalı erişim kodu!");
    }
  }

  function dosyaAc(index, eleman) {
    aktifIndex = index;
    document.querySelectorAll('.sembol').forEach(s => s.classList.remove('aktif'));
    eleman.classList.add('aktif');
    ekraniGuncelle();
  }

  function ekraniGuncelle() {
    const veri = veriler[aktifIndex];
    document.getElementById('alan1').value = veri.alan1;
    document.getElementById('alan2').value = veri.alan2;
    document.getElementById('alan3').value = veri.alan3;
    document.getElementById('alan4').value = veri.alan4;

    const fotoAlani = document.getElementById('foto-alani');
    if (veri.foto) {
      fotoAlani.innerHTML = `<img src="${veri.foto}">`;
    } else {
      fotoAlani.innerHTML = `📷<br>+ Fotoğraf`;
    }
  }

  function fotoYukle(event) {
    const dosya = event.target.files[0];
    if (!dosya) return;
    const okuyucu = new FileReader();
    okuyucu.onload = function(e) {
      veriler[aktifIndex].foto = e.target.result;
      ekraniGuncelle();
    };
    okuyucu.readAsDataURL(dosya);
  }

  function veriyiKaydet() {
    veriler[aktifIndex].alan1 = document.getElementById('alan1').value;
    veriler[aktifIndex].alan2 = document.getElementById('alan2').value;
    veriler[aktifIndex].alan3 = document.getElementById('alan3').value;
    veriler[aktifIndex].alan4 = document.getElementById('alan4').value;
    localStorage.setItem('ozelVeriTabani', JSON.stringify(veriler));
    alert("Kayıt başarıyla güncellendi!");
  }

  function sifirla() {
    if (confirm("Tüm kayıtları sıfırlamak istediğine emin misin?")) {
      localStorage.removeItem('ozelVeriTabani');
      veriler = JSON.parse(JSON.stringify(varsayilanVeriler));
      ekraniGuncelle();
    }
  }
</script>

</body>
</html>

