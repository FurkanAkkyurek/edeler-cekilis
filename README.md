# Edeler Butik Çekiliş

Edeler Butik Pastaneleri (Karaman) için Instagram yorum çekilişi aracı.

**Kullan:** https://furkanakkyurek.github.io/edeler-cekilis/

## Nasıl çalışır

1. Gönderinin yorumlarını bilgisayardan kopyalayıp kutuya yapıştırın (ya da .txt / .csv dosyası yükleyin).
2. Kuralı seçin: kaç etiket gerekli, kaç kazanan ve yedek, her yorum ayrı şans mı.
3. Katılımcı listesini kontrol edin. Liste parmak izini (SHA-256) çekilişten önce paylaşabilirsiniz.
4. **Sahneyi aç** ile tam ekran çekiliş ekranına geçin; boşluk tuşuyla sıradaki kazananı çekin.
5. Duyuru metnini kopyalayın ve **şeffaflık kaydını** indirin.

## Adillik

- Kazananlar tarayıcının güvenli rastgele sayı üreteciyle (`crypto.getRandomValues`) ve modulo sapması olmadan seçilir.
- Şeffaflık kaydında kurallar, katılımcı listesi, listenin SHA-256 parmak izi ve her çekimde çıkan sayı bulunur. Kayıttaki listeyi kendiniz özetleyip (`sha256sum`) parmak iziyle karşılaştırabilirsiniz.
- Hiçbir veri sunucuya gönderilmez; her şey tarayıcıda çalışır ve tarayıcıda saklanır.

Tek bir `index.html` dosyasıdır; kurulum gerekmez.
