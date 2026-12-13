# Winsock ile TCP Hesap Makinesi

Windows için C++ ve Winsock 2.2 ile geliştirilmiş bir istemci-sunucu örneği. İstemci TCP üzerinden iki sayı ve bir işleç gönderir. Sunucu toplama veya çıkarma sonucunu aynı bağlantı üzerinden döndürür.

## Derleme

GCC ve Winsock kitaplığı içeren bir MinGW-w64 ortamında, proje kökünde şu komutları çalıştırın.

```powershell
g++ -std=c++17 server.cpp -o server.exe -lws2_32
g++ -std=c++17 client.cpp -o client.exe -lws2_32
```

## Kullanım

1. İlk terminalde `.\server.exe` komutunu çalıştırın. Sunucu TCP 8080 portunda tek istemci bekler.
2. İkinci terminalde `.\client.exe` komutunu çalıştırın. İstemci `127.0.0.1:8080` adresine bağlanır.
3. Örneğin `12`, `+` ve `5` girin. Program sonucu `17.000000` olarak gösterir.
4. Çıkmak için devam sorusuna `h` girin. İstemci `EXIT` mesajı gönderir ve sunucu oturumu kapatır.
