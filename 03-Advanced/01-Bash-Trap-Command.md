# 01 - Bash Trap Command

> Signal Handling - Script ရဲ့ ပြတ်တောက်မှုများကို ဖမ်းယူခြင်း

---

## 📖 ရှင်းလင်းချက်

Script တွေ run နေတုန်း special signal, interruption (သို့) user input တွေကို ဖမ်းယူချင်တဲ့အခါ ရှိတတ်ပါတယ်။ ဒီအခါ `trap` command ကို သုံးပါတယ်။

Trap သည် script ရဲ့ **unexpected termination** ကနေ ကာကွယ်ပေးပြီး **cleanup operations** တွေ လုပ်ဆောင်ပေးနိုင်ပါတယ်။

---

## Syntax

```bash
trap "command" SIGNAL [SIGNAL ...]
```

---

## 💻 Code ဥပမာ

### Basic Trap

```bash
#!/bin/bash
# Ctrl+C ကို ဖမ်းယူခြင်း
trap "echo Booh!" SIGINT SIGTERM

echo "it's going to run until you hit Ctrl+Z"
echo "hit Ctrl+C to be blown away!"

while true
do
    sleep 60
done
```

### Function ဖြင့် Trap

```bash
#!/bin/bash
function booh {
    echo "booh!"
}

trap booh SIGINT SIGTERM

while true
do
    sleep 60
done
```

---

## 📊 Common Signal Types

| Signal | Number | ရှင်းလင်းချက် |
|--------|--------|-------------|
| `SIGINT` | 2 | User က interrupt signal ပို့တယ် (Ctrl+C) |
| `SIGQUIT` | 3 | User က quit signal ပို့တယ် (Ctrl+\) |
| `SIGTERM` | 15 | Termination signal |
| `SIGFPE` | 8 | Illegal mathematical operation |
| `SIGHUP` | 1 | Hangup signal |
| `SIGKILL` | 9 | Kill signal (trap မလုပ်နိုင်) |
| `SIGSTOP` | 19 | Stop signal (trap မလုပ်နိုင်) |

> Signal types အားလုံးကို ကြည့်ချင်ရင်:
> ```bash
> kill -l
> ```

### Signal Number သုံးခြင်း

```bash
# Signal name အစား number သုံးလို့ရတယ်
trap booh 2 15  # SIGINT=2, SIGTERM=15
```

---

## 💡 အသုံးဝင်သော Patterns

### Temporary Files Cleanup

```bash
#!/bin/bash
TMPFILE=$(mktemp)

# Script ပြီးသွားရင် (သို့) interrupt ဖြစ်ရင် temp file ဖျက်ပါ
trap "rm -f $TMPFILE; exit" 2

echo "Working with temp file: $TMPFILE"
echo "data" > $TMPFILE
# ... processing ...
```

### Graceful Shutdown

```bash
#!/bin/bash
RUNNING=true

function cleanup {
    echo "Shutting down gracefully..."
    RUNNING=false
}

trap cleanup SIGINT SIGTERM

while $RUNNING; do
    echo "Processing..."
    sleep 1
done

echo "Cleanup complete."
```

### Multiple Signals

```bash
#!/bin/bash
function handle_signal {
    echo "Caught signal: $1"
}

trap "handle_signal INT" INT
trap "handle_signal TERM" TERM
trap "handle_signal HUP" HUP

echo "Running... (PID: $$)"
while true; do sleep 1; done
```

---

## ⚠️ အရေးကြီးသော အချက်များ

- `SIGKILL` (9) နှင့် `SIGSTOP` (19) ကို trap **မလုပ်နိုင်ပါ**
- Trap ကို reset လုပ်ချင်ရင် `trap - SIGNAL` သုံးပါ
- Subshell တွေမှာ parent shell ရဲ့ trap က inherit မလုပ်ပါ

---

## 📝 အကျဉ်းချုပ်

| Syntax | ရှင်းလင်းချက် |
|--------|-------------|
| `trap "cmd" SIG` | Signal ဖမ်းယူခြင်း |
| `trap func SIG` | Function ဖြင့် ဖမ်းယူခြင်း |
| `trap - SIG` | Trap reset လုပ်ခြင်း |
| `kill -l` | Signal types အားလုံး ကြည့်ခြင်း |
