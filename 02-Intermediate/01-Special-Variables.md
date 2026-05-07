# 01 - Special Variables

> Special Variables များ - Shell ရဲ့ Built-in Variables

---

## 📖 ရှင်းလင်းချက်

Shell မှာ special variables တွေ ရှိပါတယ်။ ဒီ variables တွေကို shell က ကိုယ်တိုင် manage လုပ်ပြီး script ရဲ့ state အကြောင်း ပြောပြပေးပါတယ်။

---

## 📊 Special Variables များ

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `$0` | လက်ရှိ script ရဲ့ filename |
| `$n` | Script/Function ကို pass လုပ်ထားတဲ့ Nth argument |
| `$#` | Script/Function ကို pass လုပ်ထားတဲ့ arguments အရေအတွက် |
| `$@` | Arguments အားလုံး |
| `$*` | Arguments အားလုံး |
| `$?` | နောက်ဆုံး execute လုပ်ထားတဲ့ command ရဲ့ exit status |
| `$$` | လက်ရှိ shell ရဲ့ process ID |
| `$!` | နောက်ဆုံး background command ရဲ့ process number |

---

## 💻 Code ဥပမာ

### Basic Usage

```bash
#!/bin/bash
echo "Script Name: $0"

function func {
    for var in $*
    do
        let i=i+1
        echo "The \$${i} argument is: ${var}"
    done
    echo "Total count of arguments: $#"
}

func We are argument
```

**Output:**
```
Script Name: test.sh
The $1 argument is: We
The $2 argument is: are
The $3 argument is: argument
Total count of arguments: 3
```

### `$@` vs `$*` ကွဲပြားမှု

Double quotes ထဲမှာ `$@` နှင့် `$*` ရဲ့ behavior ကွဲပြားပါတယ်:

```bash
#!/bin/bash
function func {
    echo "--- \"\$*\""
    for ARG in "$*"; do
        echo $ARG
    done

    echo "--- \"\$@\""
    for ARG in "$@"; do
        echo $ARG
    done
}
func We are argument
```

**Output:**
```
--- "$*"
We are argument
--- "$@"
We
are
argument
```

> **ရှင်းလင်းချက်:**
> - `"$*"` သည် arguments အားလုံးကို **တစ်ခုတည်း** string အဖြစ် သတ်မှတ်ပါတယ်
> - `"$@"` သည် argument **တစ်ခုချင်းစီ** ကို သီးခြား quoted string အဖြစ် သတ်မှတ်ပါတယ်

### Exit Status စစ်ဆေးခြင်း

```bash
#!/bin/bash
ls /nonexistent-directory
echo "Exit status: $?"  # 0 မဟုတ်ရင် error ဖြစ်တယ်

ls /tmp
echo "Exit status: $?"  # 0 ဖြစ်ရင် success
```

### Process ID သုံးခြင်း

```bash
#!/bin/bash
echo "Current process ID: $$"

# Temporary file ဖန်တီးရာမှာ unique name အတွက် သုံးနိုင်တယ်
TEMPFILE="/tmp/myapp_$$.tmp"
echo "data" > $TEMPFILE
```

---

## 💡 အသုံးဝင်သော Patterns

### Error Handling

```bash
#!/bin/bash
some_command
if [ $? -ne 0 ]; then
    echo "Error: command failed!"
    exit 1
fi
```

### Temporary Files ဖန်တီးခြင်း

```bash
#!/bin/bash
TMPFILE="/tmp/script_$$.tmp"
trap "rm -f $TMPFILE" EXIT

echo "Processing..." > $TMPFILE
# ... work with $TMPFILE ...
```

---

## 📝 အကျဉ်းချုပ်

- `$0` မှ `$n` အထိ → arguments
- `$#` → argument count
- `$@` vs `$*` → quoting behavior ကွဲပြားတယ်
- `$?` → exit status
- `$$` → process ID
- `$!` → last background PID
