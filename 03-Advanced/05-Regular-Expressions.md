# 05 - Regular Expressions

> Regular Expressions (Regex) - Pattern Matching အဆင့်မြင့် နည်းလမ်း

---

## 📖 ရှင်းလင်းချက်

Regular Expressions (regex) ဆိုတာ text ထဲမှာ pattern တွေ ရှာဖွေဖို့ သုံးတဲ့ စွမ်းရည်မြင့် ဘာသာစကား ဖြစ်ပါတယ်။ Shell scripting မှာ `grep`, `sed`, `awk` တို့နဲ့ အတူ အသုံးပြုပါတယ်။

---

## 📊 Basic Regex Syntax

### Characters

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| `.` | Character တစ်ခုခုနဲ့ ကိုက်ညီတယ် |
| `^` | Line ရဲ့ အစနဲ့ ကိုက်ညီတယ် |
| `$` | Line ရဲ့ အဆုံးနဲ့ ကိုက်ညီတယ် |
| `*` | ရှေ့က character 0 ကြိမ် (သို့) ထပ်ကာထပ်ကာ |
| `+` | ရှေ့က character 1 ကြိမ် (သို့) ထပ်ကာထပ်ကာ |
| `?` | ရှေ့က character 0 (သို့) 1 ကြိမ် |
| `[abc]` | a, b, (သို့) c ထဲက တစ်ခုခု |
| `[^abc]` | a, b, c မဟုတ်တဲ့ character |
| `[a-z]` | a မှ z အထိ character တစ်ခုခု |

### Quantifiers

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| `{n}` | Exactly n ကြိမ် |
| `{n,}` | n ကြိမ် (သို့) ထပ်ပို |
| `{n,m}` | n မှ m ကြိမ် အတွင်း |

### Character Classes

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| `\d` | Digit [0-9] |
| `\D` | Non-digit |
| `\w` | Word character [a-zA-Z0-9_] |
| `\W` | Non-word character |
| `\s` | Whitespace |
| `\S` | Non-whitespace |

---

## 💻 Code ဥပမာ

### grep ဖြင့် Regex

```bash
# Email addresses ရှာခြင်း
grep -E "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" file.txt

# IP addresses ရှာခြင်း
grep -E "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" file.txt

# Empty lines ရှာခြင်း
grep -E "^$" file.txt

# Lines စတာနဲ့ ဆုံးတာ စစ်ဆေးခြင်း
grep -E "^start" file.txt    # အစမှာ "start"
grep -E "end$" file.txt      # အဆုံးမှာ "end"
```

### Character Classes

```bash
# Digits ပါတဲ့ lines ရှာခြင်း
grep -E "[0-9]+" file.txt

# Uppercase letters ပါတဲ့ lines
grep -E "[A-Z]+" file.txt

# Special characters ပါတဲ့ lines
grep -E "[!@#$%^&*()]+" file.txt
```

### Extended Regex (-E)

```bash
# Basic regex (default)
grep "pattern" file.txt

# Extended regex (more features)
grep -E "pattern" file.txt

# Perl-compatible regex
grep -P "pattern" file.txt
```

---

## 💡 Practical Examples

### Log File Analysis

```bash
# Error patterns ရှာခြင်း
grep -E "(ERROR|WARN|FATAL)" /var/log/app.log

# Timestamp pattern
grep -E "[0-9]{4}-[0-9]{2}-[0-9]{2} [0-9]{2}:[0-9]{2}:[0-9]{2}" app.log

# HTTP status codes
grep -E "HTTP/[0-9.]+\" [0-9]{3}" access.log
```

### Data Validation

```bash
# Phone number validation
echo "123-456-7890" | grep -E "^[0-9]{3}-[0-9]{3}-[0-9]{4}$"

# Date format validation
echo "2024-01-15" | grep -E "^[0-9]{4}-(0[1-9]|1[0-2])-(0[1-9]|[12][0-9]|3[01])$"
```

### sed ဖြင့် Regex

```bash
# HTML tags ဖျက်ခြင်း
sed -E 's/<[^>]*>//g' file.html

# Multiple spaces ကို single space ပြောင်းခြင်း
sed -E 's/ +/ /g' file.txt
```

---

## 📊 Regex vs Globbing

| Feature | Regex | Globbing |
|---------|-------|----------|
| သုံးတဲ့ tool | `grep`, `sed`, `awk` | Shell filename matching |
| `*` | 0 or more | Any characters |
| `?` | 0 or 1 | Single character |
| `.` | Any character | Literal dot |
| `[abc]` | Character class | Character class |

---

## 📝 အကျဉ်းချုပ်

| Pattern | ရှင်းလင်းချက် |
|---------|-------------|
| `.` | Any single character |
| `*` | 0 or more |
| `+` | 1 or more |
| `?` | 0 or 1 |
| `^` | Start of line |
| `$` | End of line |
| `[abc]` | Character class |
| `[^abc]` | Negated class |
| `\d` | Digit |
| `\w` | Word character |
| `\s` | Whitespace |
