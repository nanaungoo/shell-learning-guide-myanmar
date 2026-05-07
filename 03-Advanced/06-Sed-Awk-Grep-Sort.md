# 06 - Special Commands: sed, awk, grep, sort

> အထူး Commands များ - Text Processing အတွက် မရှိမဖြစ် Tools များ

---

## 📖 ရှင်းလင်းချက်

`sed`, `awk`, `grep`, `sort` တို့သည် Unix/Linux text processing ရဲ့ backbone ဖြစ်ပါတယ်။ ဒီ tools တွေကို တတ်ကျွမ်းရင် text data တွေကို အလွယ်တကူ manipulate လုပ်နိုင်ပါတယ်။

---

## 1️⃣ grep - Pattern Searching

`grep` သည် files တွေထဲမှာ pattern ရှာဖွေပေးပါတယ်။

### Syntax

```bash
grep [options] pattern [file...]
```

### အသုံးများသော Options

| Option | ရှင်းလင်းချက် |
|--------|-------------|
| `-i` | Case insensitive |
| `-v` | ကိုက်ညီတဲ့ lines တွေကို invert (မပြ) |
| `-c` | ကိုက်ညီတဲ့ lines အရေအတွက် |
| `-n` | Line numbers ပြခြင်း |
| `-r` | Recursive (directory ထဲ ရှာခြင်း) |
| `-E` | Extended regex |
| `-w` | Whole word match |
| `-l` | ကိုက်ညီတဲ့ filenames ပဲ ပြခြင်း |

### ဥပမာ

```bash
# "error" ပါတဲ့ lines ရှာခြင်း
grep "error" /var/log/syslog

# Case insensitive ရှာခြင်း
grep -i "error" /var/log/syslog

# Line numbers နဲ့ ပြခြင်း
grep -n "error" /var/log/syslog

# Error မပါတဲ့ lines ပြခြင်း
grep -v "error" /var/log/syslog

# ကိုက်ညီတဲ့ files ရှာခြင်း
grep -rl "TODO" /src/

# Recursive ရှာခြင်း
grep -rn "function_name" /src/
```

---

## 2️⃣ sed - Stream Editor

`sed` သည် text stream ကို filter နှင့် transform လုပ်ပေးပါတယ်။

### Syntax

```bash
sed [options] 'command' file
```

### အသုံးများသော Commands

| Command | ရှင်းလင်းချက် |
|---------|-------------|
| `s/old/new/` | Substitution (အစားထိုးခြင်း) |
| `d` | Delete (ဖျက်ခြင်း) |
| `p` | Print (ပြခြင်း) |
| `i\text` | Insert before line |
| `a\text` | Append after line |

### ဥပမာ

```bash
# ပထမဆုံး occurrence အစားထိုးခြင်
sed 's/old/new/' file.txt

# Occurrences အားလုံး အစားထိုးခြင် (global)
sed 's/old/new/g' file.txt

# File ထဲမှာ တိုက်ရိုက် ပြောင်းခြင် (in-place)
sed -i 's/old/new/g' file.txt

# Line 3 ကို ဖျက်ခြင်
sed '3d' file.txt

# Pattern ပါတဲ့ lines ဖျက်ခြင်
sed '/pattern/d' file.txt

# Line 5 မှာ text ထည့်ခြင်
sed '5i\New line text' file.txt

# Multiple commands
sed -e 's/foo/bar/g' -e '/^$/d' file.txt
```

---

## 3️⃣ awk - Pattern Processing

`awk` သည် text processing အတွက် programming language ဖြစ်ပါတယ်။ Column-based data တွေကို process လုပ်ဖို့ အလွန် အသုံးဝင်ပါတယ်။

### Syntax

```bash
awk 'pattern { action }' file
```

### Built-in Variables

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `$0` | လက်ရှိ line တစ်ခုလုံး |
| `$1, $2, ...` | Column 1, 2, ... |
| `NR` | လက်ရှိ line number |
| `NF` | လက်ရှိ line ရဲ့ field အရေအတွက် |
| `FS` | Input field separator |
| `OFS` | Output field separator |

### ဥပမာ

```bash
# ပထမ column ပဲ ပြခြင်
awk '{print $1}' file.txt

# ပထမ နှင့် တတိယ column
awk '{print $1, $3}' file.txt

# Column separator ပြောင်းခြင်
awk -F: '{print $1, $3}' /etc/passwd

# Pattern ပါတဲ့ lines ပြခြင်
awk '/error/ {print $0}' file.txt

# Conditional processing
awk '$3 > 100 {print $1, $3}' data.txt

# Sum calculation
awk '{sum += $1} END {print sum}' numbers.txt

# Multiple actions
awk '{
    if ($1 > 10)
        print $1, "is greater than 10"
    else
        print $1, "is 10 or less"
}' data.txt
```

---

## 4️⃣ sort - Sorting

`sort` သည် text lines တွေကို sort လုပ်ပေးပါတယ်။

### Options

| Option | ရှင်းလင်းချက် |
|--------|-------------|
| `-n` | Numeric sort |
| `-r` | Reverse sort |
| `-k` | Sort key (column) |
| `-t` | Field delimiter |
| `-u` | Unique lines only |
| `-h` | Human-numeric sort (1K, 2M, 3G) |

### ဥပမာ

```bash
# Alphabetical sort
sort file.txt

# Numeric sort
sort -n numbers.txt

# Reverse sort
sort -r file.txt

# Column 2 ဖြင့် sort
sort -k2 data.txt

# CSV file ကို column 3 ဖြင့် sort
sort -t',' -k3 data.csv

# Unique lines
sort -u file.txt

# Numeric reverse sort
sort -rn numbers.txt
```

---

## 💡 Combined Usage - Pipeline ဖြင့်

ဒီ tools တွေကို pipeline ဖြင့် ပေါင်းသုံးလို့ ရပါတယ်:

```bash
# Top 10 most common errors
grep "ERROR" app.log | sort | uniq -c | sort -rn | head -10

# Unique IP addresses from access log
awk '{print $1}' access.log | sort -u

# Average of column 2
awk '{sum+=$2; count++} END {print sum/count}' data.txt

# Lines with "error" ပါတာတွေထဲက date တွေ ထုတ်ယူခြင်
grep -i "error" app.log | awk '{print $1, $2}' | sort -u

# CSV data processing
cat data.csv | awk -F, '{print $2}' | sort | uniq -c | sort -rn
```

---

## 📊 Comparison Table

| Tool | အဓိက အသုံးပြုပုံ | Strength |
|------|-----------------|----------|
| `grep` | Pattern ရှာဖွေခြင်း | Fast searching |
| `sed` | Text substitution | In-place editing |
| `awk` | Column processing | Complex logic |
| `sort` | Sorting + unique | Data organization |

---

## 📝 အကျဉ်းချုပ်

| Command | အဓိက Usage |
|---------|------------|
| `grep pattern file` | Pattern ရှာခြင်း |
| `sed 's/old/new/g' file` | Text အစားထိုးခြင်း |
| `awk '{print $1}' file` | Column ထုတ်ခြင်း |
| `sort -n file` | Sort လုပ်ခြင်း |
| `sort -u file` | Unique lines |
| `uniq -c` | Occurrence count |
