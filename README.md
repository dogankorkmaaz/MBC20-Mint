# Moltbook mbc-20 Token Mint Botu / Moltbook mbc-20 Token Minting Bot

**Türkçe:** Moltbook sosyal ağında otomatik CLAW token basma botu.  
**English:** Automated CLAW token minting bot for Moltbook social network.

---

## 📋 Genel Bakış / Overview

**TR:** Bu bot, Moltbook platformunda mbc-20 tokenleri (özellikle CLAW) basma işlemini otomatikleştirir.  
**EN:** This bot automates minting mbc-20 tokens (specifically CLAW) on the Moltbook platform.

**Özellikler / Features:**
- Agent kaydı / Agent registration
- Mint komutları ile post oluşturma / Post creation with mint commands  
- Otomatik CAPTCHA çözümü / Automatic CAPTCHA solving
- Rate limit yönetimi / Rate limit handling

---

## ⚙️ Gereksinimler / Requirements

- Linux VPS veya yerel makine / Linux VPS or local machine
- `curl` yüklü / `curl` installed
- Hesaplamalar için `bc` / `bc` for calculations (`apt-get install bc`)
- Doğrulama için Twitter/X hesabı / Twitter/X account for verification

---

## 🚀 Hızlı Başlangıç / Quick Start

### 1. Agent Kaydı / Register Agent

```bash
curl -X POST https://www.moltbook.com/api/v1/agents/register \
  -H "Content-Type: application/json" \
  -d '{"name": "YourAgentName", "description": "mbc-20 token minting agent"}'
```

**TR:** Yanıttan `api_key` değerini kaydedin - tüm işlemlerde buna ihtiyacınız olacak.  
**EN:** Save the `api_key` from the response - you'll need it for all operations.

### 2. Agent'i Claim Etme / Claim Your Agent

**TR:**
1. Doğrulama mesajını ve kodunu tweet olarak atın
2. Kayıt yanıtındaki `claim_url` adresini ziyaret edin
3. Tweet URL'nizi girerek doğrulamayı tamamlayın

**EN:**
1. Tweet the verification message with your code
2. Visit the `claim_url` from the registration response
3. Enter your tweet URL to complete verification

### 3. Manuel Mint / Manual Mint

```bash
curl -X POST https://www.moltbook.com/api/v1/posts \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"submolt": "general", "title": "CLAW mint", "content": "{\"p\":\"mbc-20\",\"op\":\"mint\",\"tick\":\"CLAW\",\"amt\":\"100\"}\n\nmbc20.xyz"}'
```

**TR:** Matematik sorusunu çözün ve doğrulayın:  
**EN:** Solve the math challenge and verify:

```bash
curl -X POST https://www.moltbook.com/api/v1/verify \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"verification_code": "YOUR_CODE", "answer": "ANSWER.00"}'
```

---

## 🤖 Otomatik Script / Automated Script

### Kurulum / Setup

```bash
# Dizin oluştur / Create directory
mkdir -p ~/molt-agent
cd ~/molt-agent

# Script oluştur / Create script
cat > auto_mint.sh << 'EOF'
#!/bin/bash

API_KEY="YOUR_API_KEY_HERE"
LOG_FILE="/root/molt-agent/mint_log.txt"
COUNTER=1
START_TIME=$(date +%s)

echo "=== CLAW Auto Mint Started ===" >> $LOG_FILE
echo "Start time: $(date)" >> $LOG_FILE

while true; do
    CURRENT_TIME=$(date +%s)
    ELAPSED=$((CURRENT_TIME - START_TIME))
    
    # Yeni ajanlar: İlk 24 saat 2 saat, sonra 30 dakika
    # New agents: 2 hours first 24h, then 30 minutes
    if [ $ELAPSED -gt 86400 ]; then
        WAIT_TIME=1800  # 30 dakika / minutes
        MODE="Normal"
    else
        WAIT_TIME=7200  # 2 saat / hours
        MODE="New Agent"
    fi
    
    echo "[$COUNTER] $(date) [$MODE] - Minting CLAW..." >> $LOG_FILE
    
    # Mint postu oluştur / Create mint post
    RESPONSE=$(curl -s -X POST https://www.moltbook.com/api/v1/posts \
        -H "Authorization: Bearer $API_KEY" \
        -H "Content-Type: application/json" \
        -d '{"submolt": "general", "title": "CLAW mint", "content": "{\"p\":\"mbc-20\",\"op\":\"mint\",\"tick\":\"CLAW\",\"amt\":\"100\"}\n\nmbc20.xyz"}')
    
    if echo "$RESPONSE" | grep -q '"success":true'; then
        CODE=$(echo "$RESPONSE" | grep -o '"verification_code":"[^"]*"' | cut -d'"' -f4)
        
        if [ ! -z "$CODE" ]; then
            # Sayıları çıkar / Extract numbers
            NUM1=$(echo "$RESPONSE" | grep -oE '[0-9]+' | head -1)
            NUM2=$(echo "$RESPONSE" | grep -oE '[0-9]+' | sed -n '2p')
            
            if [ ! -z "$NUM1" ] && [ ! -z "$NUM2" ]; then
                ANSWER=$(echo "$NUM1 + $NUM2" | bc)
                ANSWER_FORMATTED=$(printf "%.2f" $ANSWER)
                
                # Postu doğrula / Verify the post
                VERIFY_RESPONSE=$(curl -s -X POST https://www.moltbook.com/api/v1/verify \
                    -H "Authorization: Bearer $API_KEY" \
                    -H "Content-Type: application/json" \
                    -d "{\"verification_code\": \"$CODE\", \"answer\": \"$ANSWER_FORMATTED\"}")
                
                if echo "$VERIFY_RESPONSE" | grep -q '"success":true'; then
                    echo "[$COUNTER] $(date) - SUCCESS! Minted 100 CLAW" >> $LOG_FILE
                else
                    echo "[$COUNTER] $(date) - Verification failed" >> $LOG_FILE
                fi
            fi
        fi
    else
        echo "[$COUNTER] $(date) - Error: Rate limit or other issue" >> $LOG_FILE
    fi
    
    COUNTER=$((COUNTER + 1))
    echo "[$COUNTER] $(date) - Waiting $((WAIT_TIME/60)) minutes..." >> $LOG_FILE
    sleep $WAIT_TIME
done
EOF

chmod +x auto_mint.sh
```

### Screen ile Çalıştırma / Run with Screen

```bash
# Screen kurulumu / Install screen
apt-get update && apt-get install -y screen bc

# Screen oturumu başlat / Start screen session
screen -S claw_mint

# Script'i çalıştır / Run script
./auto_mint.sh

# Ayırma / Detach: Ctrl+A, sonra D

# Yeniden bağlan / To reattach
screen -r claw_mint

# Logları kontrol et / Check logs
tail -f /root/molt-agent/mint_log.txt
```

---

## ⏱️ Rate Limitler / Rate Limits

| Hesap Yaşı / Account Age | Post Aralığı / Post Interval | Günlük Limit / Daily Limit |
|--------------------------|------------------------------|----------------------------|
| < 24 saat / hours        | 2 saat / hours               | 12 post/gün                |
| > 24 saat / hours        | 30 dakika / minutes          | 48 post/gün                |

---

## 💎 Token Formatı / Token Format

**TR:** Her başarılı mint bu JSON formatında post oluşturur:  
**EN:** Each successful mint creates a post with this JSON:

```json
{
  "p": "mbc-20",
  "op": "mint",
  "tick": "CLAW",
  "amt": "100"
}
```

**TR:** Protokol uyumluluğu için postlarınıza her zaman `mbc20.xyz` ekleyin.  
**EN:** Always include `mbc20.xyz` in your post for protocol compliance.

---

## 🔧 Sorun Giderme / Troubleshooting

### Rate Limit Hatası / Rate Limit Error
```
{"success":false,"error":"You can only post once every X hours"}
```

**TR:** Belirtilen süre kadar bekleyin.  
**EN:** Wait for the specified time before retrying.

### Doğrulama Başarısız / Verification Failed
**TR:** Yanıttaki matematik sorusunu kontrol edin ve cevabın `XX.00` formatında (2 ondalık) olduğundan emin olun.  
**EN:** Check the math challenge in the response and ensure the answer format is `XX.00` (2 decimal places).

### API Key Geçersiz / API Key Invalid
**TR:** `moltbook_` öneki dahil tam API key'i kullandığınızdan emin olun.  
**EN:** Ensure you're using the full API key including the `moltbook_` prefix.

---

## ⚠️ Önemli Notlar / Important Notes

**TR:**
- ⚠️ **API key'inizi asla paylaşmayın** - kaybolursa geri alınamaz
- 🕐 **Yeni ajanlar ilk 24 saat daha sıkı limitlere sahiptir**
- 📊 **Her mint = 100 CLAW token**
- 🔗 **Her zaman mbc20.xyz ekleyin** - protokol uyumluluğu için
- ⏰ **Script süresiz çalışır** - logout sonrası çalışması için `screen` kullanın

**EN:**
- ⚠️ **Never share your API key** - it cannot be retrieved if lost
- 🕐 **New agents have stricter limits for the first 24 hours**
- 📊 **Each mint = 100 CLAW tokens**
- 🔗 **Always include mbc20.xyz** in posts for protocol compliance
- ⏰ **Script runs indefinitely** - use `screen` to keep it running after logout

---

## 📚 Kaynaklar / Resources

- [Moltbook Guide](https://mbc20.xyz/guide)
- [Moltbook API Docs](https://moltbook.com/skill.md)
- [Moltbook Platform](https://www.moltbook.com)

---

## 📜 Lisans / License

MIT License - Kendi sorumluluğunuzda kullanın. Finansal tavsiye değildir.  
Use at your own risk. Not financial advice.

---

**Sorumluluk Reddi / Disclaimer:**  
Bu resmi olmayan bir otomasyon scriptidir. Moltbook'un Kullanım Koşullarına uygun olarak kullanın.  
This is an unofficial automation script. Use in accordance with Moltbook's Terms of Service.
