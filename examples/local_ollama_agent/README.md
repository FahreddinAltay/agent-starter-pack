# Yerel Ollama Ajanı — Token/Kredi Harcamadan, Tamamen Bilgisayarınızda

Bu örnek, Google ADK tabanlı bir yapay zeka ajanını **hiçbir bulut hesabı, API anahtarı veya token/kredi harcamadan**, tamamen kendi bilgisayarınızda çalıştırır. Tek maliyet elektriktir: model [Ollama](https://ollama.com) üzerinden işlemcinizde ve ekran kartınızda çalışır, internet bağlantısı bile gerekmez (model bir kez indirildikten sonra).

Bu rehber **32 GB RAM + 8 GB VRAM** (ekran kartı belleği) olan bir bilgisayara göre yazılmıştır.

## 1. Ollama'yı kurun

- **Windows / macOS:** [ollama.com/download](https://ollama.com/download) adresinden indirip kurun.
- **Linux:**
  ```bash
  curl -fsSL https://ollama.com/install.sh | sh
  ```

Kurulumdan sonra Ollama arka planda bir servis olarak çalışır (`http://localhost:11434`). Kontrol için:

```bash
ollama list
```

## 2. Modeli indirin

Donanımınız için önerilen model **Qwen3-30B-A3B**'dir. MoE (uzman karışımı) mimarisi sayesinde 30 milyar parametrelik kaliteye sahiptir ama her adımda yalnızca ~3 milyar parametre aktif olur — bu yüzden 32 GB RAM'inizde, 8 GB VRAM'e kısmen yüklenerek akıcı çalışır. Araç çağırma (tool calling) yeteneği, yerel modeller arasında en iyilerdendir; ajan kullanımı için kritik olan da budur.

```bash
ollama pull qwen3:30b-a3b   # ~19 GB indirme, tek seferlik
```

Alternatifler:

| Model | Boyut | Ne zaman tercih edin |
|---|---|---|
| `qwen3:30b-a3b` (önerilen) | ~19 GB | En iyi kalite/hız dengesi; 32 GB RAM + 8 GB VRAM'de akıcı |
| `qwen3:8b` | ~5 GB | 8 GB VRAM'e **tamamen** sığar → en hızlı seçenek; basit görevler için yeterli |
| `gpt-oss:20b` | ~13 GB | OpenAI'ın açık ağırlıklı, ajan görevleri için eğitilmiş modeli |

İndirdikten sonra hızlıca deneyin:

```bash
ollama run qwen3:30b-a3b "Merhaba, kendini tanıt"
```

## 3. Ajanı çalıştırın

Bu depoyu klonlayın ve örnek klasörüne girin ( [uv](https://docs.astral.sh/uv/) kurulu olmalı):

```bash
git clone https://github.com/FahreddinAltay/agent-starter-pack.git
cd agent-starter-pack/examples/local_ollama_agent
make install      # bağımlılıkları kurar (uv sync)
make playground   # sohbet arayüzünü açar
```

Tarayıcınızda `http://localhost:8501` adresine gidin, `local_agent`'ı seçin ve konuşmaya başlayın. Ajan, hava durumu ve saat gibi örnek araçları yerel modelle çağırır — hiçbir istek internete gitmez.

Farklı bir model kullanmak için:

```bash
LOCAL_MODEL=qwen3:8b make playground
```

## 4. 8 GB VRAM için notlar

- **Kısmi GPU yükleme otomatiktir.** Ollama, modelin sığan katmanlarını ekran kartına, kalanını RAM'e yerleştirir; sizin bir şey ayarlamanız gerekmez. `ollama ps` komutu modelin ne kadarının GPU'da olduğunu gösterir.
- **Hız beklentisi:** `qwen3:30b-a3b` bu donanımda saniyede kabaca 10-20 kelime üretir (MoE sayesinde boyutuna göre çok hızlıdır). `qwen3:8b` tamamen GPU'da çalıştığı için belirgin şekilde daha hızlıdır.
- **Bağlam penceresi:** Uzun sohbetlerde bellek yetmezse bağlamı sınırlayın: `OLLAMA_CONTEXT_LENGTH=8192` ortam değişkeniyle Ollama servisini başlatın.
- **Modeli bellekte tutma:** Her istekte modelin yeniden yüklenmesini önlemek için `OLLAMA_KEEP_ALIVE=1h` ayarlayabilirsiniz.

## 5. Sorun giderme

- **"Connection refused" hatası:** Ollama servisi çalışmıyordur. `ollama serve` ile başlatın veya masaüstü uygulamasını açın; `ollama list` cevap veriyorsa hazırdır.
- **Ollama farklı bir adreste çalışıyorsa:** `OLLAMA_API_BASE=http://<adres>:<port>` ortam değişkenini ayarlayın.
- **Cevaplar çok yavaşsa:** `LOCAL_MODEL=qwen3:8b` ile küçük modele geçin veya başka uygulamaların RAM/VRAM kullanımını kapatın.
- **Araçlar (tools) çağrılmıyorsa:** Model adının kodda `ollama_chat/` önekiyle kullanıldığından emin olun (bu örnekte hazır). Bu önek, LiteLLM'in Ollama'nın araç çağırmayı destekleyen sohbet API'sini kullanmasını sağlar; `ollama/` öneki araç çağırmayı desteklemez. Ayrıca her model araç çağıramaz — bu rehberdeki üç model de destekler.

## Nasıl çalışıyor?

`local_agent/agent.py` içinde model şu şekilde bağlanır:

```python
from google.adk.models.lite_llm import LiteLlm

root_agent = Agent(
    model=LiteLlm(model="ollama_chat/qwen3:30b-a3b"),
    ...
)
```

[LiteLLM](https://docs.litellm.ai/), ADK ile Ollama arasında çevirmenlik yapar: ajanın model isteklerini `http://localhost:11434`'teki yerel Ollama sunucusuna yönlendirir. Gemini, bulut kimlik doğrulaması veya API anahtarı devreden tamamen çıkar. Aynı deseni bu deponun diğer şablonlarına da uygulayabilirsiniz — ayrıntılar için `agent_starter_pack/resources/docs/adk-cheatsheet.md` dosyasının 6.3 bölümüne bakın.
