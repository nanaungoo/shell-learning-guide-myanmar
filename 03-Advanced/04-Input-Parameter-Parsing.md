# 04 - Input Parameter Parsing

> Input Parameter Parsing - Command-line Options များ စီမံခြင်း

---

## 📖 ရှင်းလင်းချက်

Production-grade shell scripts တွေမှာ command-line arguments တွေကို စနစ်တကျ parse လုပ်ဖို့ လိုပါတယ်။ `getopts` built-in command ကို သုံးပြီး options တွေကို parse လုပ်နိုင်ပါတယ်။

---

## Syntax

```bash
while getopts "optstring" variable; do
    case $variable in
        option) ... ;;
        ?) ... ;;  # invalid option
    esac
done
```

---

## 💻 Code ဥပမာ

### Basic getopts

```bash
#!/bin/bash
while getopts "u:p:" opt; do
    case $opt in
        u) USERNAME=$OPTARG ;;
        p) PASSWORD=$OPTARG ;;
        ?) echo "Usage: $0 -u username -p password"; exit 1 ;;
    esac
done

echo "Username: $USERNAME"
echo "Password: $PASSWORD"
```

**Run:**
```bash
./script.sh -u admin -p secret123
```

### Options with Arguments and Without

```bash
#!/bin/bash
VERBOSE=false
OUTPUT=""

while getopts "vo:" opt; do
    case $opt in
        v) VERBOSE=true ;;
        o) OUTPUT=$OPTARG ;;
        ?) echo "Usage: $0 [-v] [-o output_file]"; exit 1 ;;
    esac
done

shift $((OPTIND - 1))  # Options တွေကို ဖြုတ်ပြီး remaining args ယူခြင်း

echo "Verbose: $VERBOSE"
echo "Output: $OUTPUT"
echo "Remaining args: $@"
```

### Long Options ဖြင့် Parsing

```bash
#!/bin/bash
# Long options အတွက် manual parsing
while [[ $# -gt 0 ]]; do
    case $1 in
        --verbose|-v)
            VERBOSE=true
            shift
            ;;
        --output|-o)
            OUTPUT="$2"
            shift 2
            ;;
        --help|-h)
            echo "Usage: $0 [--verbose] [--output file]"
            exit 0
            ;;
        --)
            shift
            break
            ;;
        *)
            echo "Unknown option: $1"
            exit 1
            ;;
    esac
done
```

---

## 💡 Advanced Patterns

### Default Values

```bash
#!/bin/bash
# Default values သတ်မှတ်ခြင်း
OUTPUT=${OUTPUT:-"/tmp/default.log"}
VERBOSE=${VERBOSE:-false}

while getopts "vo:" opt; do
    case $opt in
        v) VERBOSE=true ;;
        o) OUTPUT=$OPTARG ;;
    esac
done
```

### Required Options စစ်ဆေးခြင်း

```bash
#!/bin/bash
while getopts "u:p:" opt; do
    case $opt in
        u) USERNAME=$OPTARG ;;
        p) PASSWORD=$OPTARG ;;
        ?) exit 1 ;;
    esac
done

# Required options ရှိမရှိ စစ်ဆေးခြင်း
if [ -z "$USERNAME" ] || [ -z "$PASSWORD" ]; then
    echo "Error: -u and -p are required"
    echo "Usage: $0 -u username -p password"
    exit 1
fi
```

### Option String Syntax

| Character | ရှင်းလင်းချက် |
|-----------|-------------|
| `c` | Option `c` (no argument) |
| `c:` | Option `c` (requires argument) |
| `c::` | Option `c` (optional argument) |

---

## 🏋️ လေ့ကျင့်ခန်း

Command-line parser တစ်ခု ရေးပါ:
- `-f` option: input filename
- `-o` option: output filename
- `-v` option: verbose mode
- `-h` option: help message

---

## 📝 အကျဉ်းချုပ်

| Element | ရှင်းလင်းချက် |
|---------|-------------|
| `getopts "opt" var` | Options parse လုပ်ခြင်း |
| `$OPTARG` | Option ရဲ့ argument |
| `$OPTIND` | နောက် argument ရဲ့ index |
| `shift $((OPTIND-1))` | Parsed options ဖြုတ်ခြင်း |
