# 07 - Decision Making

> ဆုံးဖြတ်ချက်ချခြင်း - if, elif, else, case

---

## 📖 ရှင်းလင်းချက်

အခြား programming languages တွေလိုပဲ shell မှာလည်း logical decision making ရှိပါတယ်။

---

## 1️⃣ if Statement

```bash
if [ expression ]; then
    # expression မှန်ရင် run မယ့် code
fi
```

```bash
NAME="John"
if [ "$NAME" = "John" ]; then
    echo "True - my name is indeed John"
fi
```

---

## 2️⃣ if-else Statement

```bash
NAME="Bill"
if [ "$NAME" = "John" ]; then
    echo "True - my name is indeed John"
else
    echo "False"
    echo "You must mistaken me for $NAME"
fi
```

---

## 3️⃣ if-elif-else Statement

```bash
NAME="George"
if [ "$NAME" = "John" ]; then
    echo "John Lennon"
elif [ "$NAME" = "George" ]; then
    echo "George Harrison"
else
    echo "This leaves us with Paul and Ringo"
fi
```

---

## 📊 Numeric Comparisons

| Comparison | ရှင်းလင်းချက် |
|-----------|-------------|
| `$a -lt $b` | $a < $b |
| `$a -gt $b` | $a > $b |
| `$a -le $b` | $a <= $b |
| `$a -ge $b` | $a >= $b |
| `$a -eq $b` | $a နှင့် $b တူတယ် |
| `$a -ne $b` | $a နှင့် $b မတူဘူး |

## 📊 String Comparisons

| Comparison | ရှင်းလင်းချက် |
|-----------|-------------|
| `"$a" = "$b"` | $a နှင့် $b တူတယ် |
| `"$a" == "$b"` | $a နှင့် $b တူတယ် |
| `"$a" != "$b"` | $a နှင့် $b မတူဘူး |
| `-z "$a"` | $a ဗလာဖြစ်တယ် |

> **မှတ်ချက်:** `=` ရဲ့ ဘယ်/ညာမှာ **space ထားရပါမယ်**။ String variables တွေကို `" "` နဲ့ ပတ်ပေးပါ။

---

## 4️⃣ Logical Combinations

| Operator | ရှင်းလင်းချက် |
|----------|-------------|
| `!` | Negation (NOT) |
| `&&` | Logical AND |
| `\|\|` | Logical OR |

```bash
if [[ $VAR_A -eq 1 && ($VAR_B = "bee" || $VAR_T = "tee") ]]; then
    command...
fi
```

---

## 5️⃣ Case Statement

```bash
case "$variable" in
    "$condition1" )
        command...
        ;;
    "$condition2" )
        command...
        ;;
esac
```

```bash
mycase=1
case $mycase in
    1) echo "You selected bash";;
    2) echo "You selected perl";;
    3) echo "You selected python";;
    4) echo "You selected c++";;
    5) exit
esac
```

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
AGE=25

if [ $AGE -lt 13 ]; then
    echo "Child"
elif [ $AGE -lt 18 ]; then
    echo "Teenager"
elif [ $AGE -lt 65 ]; then
    echo "Adult"
else
    echo "Senior"
fi
```

---

## 🏋️ လေ့ကျင့်ခန်း

Variables တွေကို ပြောင်းလဲပြီး if statement တစ်ခုချင်းစီ True ဖြစ်အောင် လုပ်ပါ။

---

## 📝 အကျဉ်းချုပ်

- `[ expression ]` - test expression
- `[[ expression ]]` - enhanced test (logical combinations)
- `if/elif/else/fi` - conditional branching
- `case/in/esac` - multiple condition matching
