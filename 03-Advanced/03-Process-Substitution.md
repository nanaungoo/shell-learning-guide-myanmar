# 03 - Process Substitution

> Process Substitution - Command Output ကို Filename အဖြစ် သုံးခြင်း

---

## 📖 ရှင်းလင်းချက်

Pipe တွေသည် command တစ်ခုရဲ့ output ကို နောက် command တစ်ခုထံ ပို့ပေးပါတယ်။ ဒါပေမယ့် commands နှစ်ခု (သို့) နှစ်ခုထက်ပိုတဲ့ output တွေကို နောက် command တစ်ခုထံ ပို့ချင်ရင် ဘယ်လိုလုပ်မလဲ?

**Process substitution** သည် command ရဲ့ input (သို့) output ကို filename တစ်ခုအဖြစ် reference လုပ်ပေးပါတယ်။

---

## Syntax

| Form | ရှင်းလင်းချက် |
|------|-------------|
| `<(cmd)` | Output - command output ကို filename အဖြစ် ပေးတယ် |
| `>(cmd)` | Input - command input ကို filename အဖြစ် ပေးတယ် |

---

## 💻 Code ဥပမာ

### Output Substitution - Files နှိုင်းယှဉ်ခြင်း

ရိုးရိုးနည်းလမ်း (၃ ကြောင်း):
```bash
sort file1 > sorted_file1
sort file2 > sorted_file2
diff sorted_file1 sorted_file2
```

Process substitution ဖြင့် (၁ ကြောင်းတည်း):
```bash
diff <(sort file1) <(sort file2)
```

ဒီနည်းလမ်းက sorted temporary files တွေ ဖန်တီးစရာ မလိုပဲ တိုက်ရိုက် နှိုင်းယှဉ်ပေးပါတယ်။

### Input Substitution - tee ဖြင့် Logging

```bash
echo "Hello, world!" | tee /tmp/hello.txt
```

### Case Conversion ဖြင့် Logging

```bash
# Console မှာ ပုံမှန် case ပြပြီး file ထဲမှာ lowercase သိမ်းခြင်း
echo "Hello, world!" | tee >(tr '[:upper:]' '[:lower:]' > /tmp/hello.txt)
```

---

## 💡 အသုံးဝင်သော Patterns

### Multiple Files နှိုင်းယှဉ်ခြင်း

```bash
# Log files နှစ်ခုထဲက common errors ရှာခြင်း
comm -12 <(sort errors_day1.log) <(sort errors_day2.log)
```

### Command Output ကို while loop ထဲ ထည့်ခြင်း

```bash
# ရိုးရိုးနည်း - subshell issue ရှိတယ်
cat file.txt | while read line; do
    echo "$line"
done

# Process substitution ဖြင့် - subshell issue မရှိ
while read line; do
    echo "$line"
done < <(cat file.txt)
```

### Combined Output

```bash
# Commands နှစ်ခုရဲ့ output ကို တစ်ပြိုင်နက် compare လုပ်ခြင်း
diff <(curl -s https://example.com/file1) <(curl -s https://example.com/file2)
```

### Sort Multiple Sources

```bash
# Sources နှစ်ခုကနေ data ယူပြီး merge sort လုပ်ခြင်း
sort -m <(sort file1.txt) <(sort file2.txt)
```

---

## 🔍 Process Substitution vs Pipe

| Feature | Pipe | Process Substitution |
|---------|------|---------------------|
| Commands အရေအတွက် | 2 commands ဆက်ခြင်း | Multiple commands ပေါင်းခြင်း |
| Temporary files | လိုအပ်နိုင်တယ် | မလိုပါ |
| Subshell | Yes | No (for `<()`) |
| Readability | ရိုးရှင်းတယ် | ပိုရှုပ်ထွေးနိုင်တယ် |

---

## ⚠️ အရေးကြီးသော အချက်များ

- Process substitution သည် **Bash** မှာပဲ အလုပ်လုပ်ပါတယ် (`sh` မှာ မရပါ)
- `<()` သည် `/dev/fd/` ကို သုံးပြီး temporary file descriptor ဖန်တီးပေးပါတယ်
- `>()` သည် command ရဲ့ input ကို redirect လုပ်ပေးပါတယ်

---

## 📝 အကျဉ်းချုပ်

| Form | ရှင်းလင်းချက် | ဥပမာ |
|------|-------------|------|
| `<(cmd)` | Output ကို file အဖြစ် | `diff <(sort a) <(sort b)` |
| `>(cmd)` | Input ကို file အဖြစ် | `tee >(gzip > out.gz)` |
