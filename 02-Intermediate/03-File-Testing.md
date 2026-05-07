# 03 - File Testing

> File စစ်ဆေးခြင်း - File နှင့် Directory အခြေအနေများ စစ်ဆေးခြင်း

---

## 📖 ရှင်းလင်းချက်

Script တွေ run တဲ့အခါ file system ပေါ်မှာ file tests တွေ လုပ်လိုတဲ့အခါ ရှိတတ်ပါတယ်။ Shell မှာ ဒီအတွက် useful commands တွေ ရှိပါတယ်။

---

## Syntax

```bash
# File test
[ -operator "filename" ]

# File comparison
[ "filename1" -operator "filename2" ]
```

---

## 📊 File Test Operators များ

| Operator | ရှင်းလင်းချက် |
|----------|-------------|
| `-e` | File/directory ရှိမရှိ စစ်ဆေးခြင်း |
| `-f` | Regular file ဖြစ်မဖြစ် စစ်ဆေးခြင်း |
| `-d` | Directory ဖြစ်မဖြစ် စစ်ဆေးခြင်း |
| `-r` | Read permission ရှိမရှိ စစ်ဆေးခြင်း |
| `-w` | Write permission ရှိမရှိ စစ်ဆေးခြင်း |
| `-x` | Execute permission ရှိမရှိ စစ်ဆေးခြင်း |
| `-s` | File size > 0 ဖြစ်မဖြစ် စစ်ဆေးခြင်း |
| `-L` | Symbolic link ဖြစ်မဖြစ် စစ်ဆေးခြင်း |

---

## 💻 Code ဥပမာ

### File ရှိမရှိ စစ်ဆေးခြင်း

```bash
#!/bin/bash
filename="sample.md"
if [ -e "$filename" ]; then
    echo "$filename exists as a file"
fi
```

### Directory ရှိမရှိ စစ်ဆေးခြင်း

```bash
#!/bin/bash
directory_name="test_directory"
if [ -d "$directory_name" ]; then
    echo "$directory_name exists as a directory"
fi
```

### Read Permission စစ်ဆေးခြင်း

```bash
#!/bin/bash
filename="sample.md"

# File မရှိရင် ဖန်တီးပါ
if [ ! -f "$filename" ]; then
    touch "$filename"
fi

if [ -r "$filename" ]; then
    echo "you are allowed to read $filename"
else
    echo "you are not allowed to read $filename"
fi
```

---

## 💡 အသုံးဝင်သော Patterns

### File ရှိမရှိ စစ်ပြီး ဖန်တီးခြင်း

```bash
#!/bin/bash
CONFIG_FILE="/etc/myapp.conf"

if [ ! -f "$CONFIG_FILE" ]; then
    echo "Config file not found. Creating default..."
    echo "# Default config" > "$CONFIG_FILE"
fi
```

### Directory ရှိမရှိ စစ်ပြီး ဖန်တီးခြင်း

```bash
#!/bin/bash
LOG_DIR="/var/log/myapp"

if [ ! -d "$LOG_DIR" ]; then
    mkdir -p "$LOG_DIR"
    echo "Created log directory: $LOG_DIR"
fi
```

### Multiple Conditions စစ်ဆေးခြင်း

```bash
#!/bin/bash
file="/etc/passwd"

if [ -f "$file" ] && [ -r "$file" ]; then
    echo "$file exists and is readable"
    wc -l < "$file"
fi
```

### File Size စစ်ဆေးခြင်း

```bash
#!/bin/bash
logfile="/var/log/syslog"

if [ -s "$logfile" ]; then
    echo "Log file has content"
else
    echo "Log file is empty"
fi
```

---

## 📝 အကျဉ်းချုပ်

| Check | Operator |
|-------|----------|
| File/directory exists | `[ -e "file" ]` |
| Is regular file | `[ -f "file" ]` |
| Is directory | `[ -d "dir" ]` |
| Is readable | `[ -r "file" ]` |
| Is writable | `[ -w "file" ]` |
| Is executable | `[ -x "file" ]` |
| Is non-empty | `[ -s "file" ]` |
| Is symlink | `[ -L "file" ]` |
