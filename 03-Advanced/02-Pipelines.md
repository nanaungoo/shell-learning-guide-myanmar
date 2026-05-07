# 02 - Pipelines

> Pipes - Commands များကို ဆက်သွယ်ခြင်း

---

## 📖 ရှင်းလင်းချက်

Pipelines (pipes) ဆိုတာ commands တွေကို ဆက်ပြီး command တစ်ခုရဲ့ output ကို နောက် command ရဲ့ input အဖြစ် ပို့ပေးတဲ့ နည်းလမ်း ဖြစ်ပါတယ်။

Pipe character `|` ဖြင့် ကိုယ်စားပြုပါတယ်။ ရှုပ်ထွေးတဲ့ (သို့) ရှည်လျားတဲ့ input တွေကို command တစ်ခုထံ ပို့ချင်တဲ့အခါ အလွန် အသုံးဝင်ပါတယ်။

---

## Syntax

```bash
command1 | command2
```

> Default အားဖြင့် pipeline သည် **standard output** ကိုသာ redirect လုပ်ပါတယ်။ Standard error ကို ပါထည့်ချင်ရင် `|&` သုံးပါ (ဒါက `2>&1 |` ရဲ့ shorthand ဖြစ်ပါတယ်)။

---

## 💻 Code ဥပမာ

### Directory Entry အရေအတွက် သိခြင်း

```bash
# / ထဲမှာ entries ဘယ်နှစ်ခု ရှိလဲ
ls / | wc -l
```

### ပထမဆုံး 10 Results ကြည့်ခြင်း

```bash
ls / | head
```

> **မှတ်ချက်:** `head` သည် default အားဖြင့် ပထမဆုံး 10 lines ကို output ပေးပါတယ်။ `-n` option ဖြင့် ပြောင်းလဲနိုင်ပါတယ်။

### Pattern ရှာခြင်း

```bash
ls / | grep 'pattern'
```

`grep` သည် pattern နဲ့ ကိုက်ညီတဲ့ line တိုင်းကို print ပေးပါတယ်။

---

## 💡 Pipeline အဆင့်ဆင့်

Chain commands တွေကို နှစ်ခုထက်ပိုပြီး ဆက်လို့ရပါတယ်:

```bash
# /var/log ထဲက .log files ရဲ့ စုစုပေါင်း line အရေအတွက်
find /var/log -name "*.log" | xargs wc -l | tail -1

# Process list ထဲက specific process ရှာခြင်း
ps aux | grep nginx | grep -v grep

# Log file ထဲက error count
cat /var/log/syslog | grep "error" | wc -l
```

### CPU Info မှ Processor အရေအတွက်

```bash
# /proc/cpuinfo ထဲက processor အရေအတွက် သိခြင်း
grep -c "processor" /proc/cpuinfo

# Pipeline ဖြင့်
cat /proc/cpuinfo | grep "processor" | wc -l
```

---

## 🔧 Common Pipeline Patterns

### Sort နှင့် Unique

```bash
# Duplicate lines ဖျက်ပြီး sort လုပ်ခြင်း
cat file.txt | sort | uniq
```

### Count Occurrences

```bash
# တစ်ခုချင်းစီရဲ့ occurrence အရေအတွက်
cat file.txt | sort | uniq -c | sort -rn
```

### Filter and Transform

```bash
# Error lines တွေကို ရှာပြီး timestamp ပဲ ထုတ်ယူခြင်း
cat app.log | grep "ERROR" | cut -d' ' -f1-2
```

---

## ⚠️ အရေးကြီးသော အချက်များ

- Pipeline ရဲ့ **နောက်ဆုံး command** ရဲ့ exit status ကိုပဲ `$?` မှာ ဖမ်းယူနိုင်ပါတယ်
- `set -o pipefail` သုံးရင် pipeline ထဲက **မည်သည့် command** မဆို fail ရင် pipeline တစ်ခုလုံး fail ဖြစ်ပါတယ်
- Pipe ထဲမှာ process တစ်ခုချင်းစီကို **subshell** မှာ run ပါတယ်

---

## 📝 အကျဉ်းချုပ်

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| `cmd1 \| cmd2` | stdout → stdin |
| `cmd1 \|& cmd2` | stdout + stderr → stdin |
| `cmd \| wc -l` | Line အရေအတွက် |
| `cmd \| head` | ပထမ 10 lines |
| `cmd \| grep pattern` | Pattern ရှာခြင်း |
| `cmd \| sort \| uniq` | Sort + unique |
