# Poy AI — Kurulum ve Yayınlama Rehberi

Bu paket, **Poy AI** web uygulamasının hem ön yüzünü (`index.html`) hem de API anahtarını gizleyen güvenli arka ucunu (`api/chat.js`) içerir.

## 3 Adımda Yayınlama

1. **API Anahtarı Al:**
   - [Google AI Studio](https://aistudio.google.com/) adresine girip ücretsiz bir **Gemini API Key** oluşturun.

2. **Vercel'e Yükle:**
   - [Vercel](https://vercel.com/) üzerinde ücretsiz bir hesap açın.
   - Bu klasörü GitHub'a yükleyip Vercel'e bağlayın (veya Vercel CLI ile `npx vercel` komutunu çalıştırın).

3. **API Anahtarını Gizli Olarak Tanımla:**
   - Vercel projenizde **Settings -> Environment Variables** sekmesine girin.
   - **Name:** `GEMINI_API_KEY`
   - **Value:** Aldığınız API anahtarını yapıştırıp kaydedin ve projeyi **Redeploy** yapın.
