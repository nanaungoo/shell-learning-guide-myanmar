# 08 - Loops

> Loop များ - for, while, until, break, continue

---

## 📖 ရှင်းလင်းချက်

Loops တွေကို အသုံးပြုပြီး command တွေကို ထပ်ကာထပ်ကာ (repeatedly) run လို့ရပါတယ်။

---

## 1️⃣ For Loop

```bash
# Basic construct
for arg in [list]
do
    command(s)...
done
```

### Array Members ပေါ်မှာ Loop

```bash
NAMES=(Joe Jenny Sara Tony)
for N in ${NAMES[@]}; do
    echo "My name is $N"
done
```

### Command Output ပေါ်မှာ Loop

```bash
for f in $(ls prog.sh /etc/localtime); do
    echo "File is: $f"
done
```

---

## 2️⃣ While Loop

```bash
# Basic construct
while [ condition ]
do
    command(s)...
done
```

Condition မှန်နေသ၍ loop ဆက်ပြီး run ပါတယ်။

```bash
COUNT=4
while [ $COUNT -gt 0 ]; do
    echo "Value of count is: $COUNT"
    COUNT=$(($COUNT - 1))
done
```

**Output:**
```
Value of count is: 4
Value of count is: 3
Value of count is: 2
Value of count is: 1
```

---

## 3️⃣ Until Loop

```bash
# Basic construct
until [ condition ]
do
    command(s)...
done
```

Condition မှားနေသ၍ loop ဆက်ပြီး run ပါတယ် (while ရဲ့ ဆန့်ကျင်ဘက်)။

```bash
COUNT=1
until [ $COUNT -gt 5 ]; do
    echo "Value of count is: $COUNT"
    COUNT=$(($COUNT + 1))
done
```

---

## 4️⃣ Break နှင့် Continue

### break - Loop ကနေ ထွက်ခြင်း

```bash
COUNT=0
while [ $COUNT -ge 0 ]; do
    echo "Value of COUNT is: $COUNT"
    COUNT=$((COUNT+1))
    if [ $COUNT -ge 5 ]; then
        break
    fi
done
```

**Output:**
```
Value of COUNT is: 0
Value of COUNT is: 1
Value of COUNT is: 2
Value of COUNT is: 3
Value of COUNT is: 4
```

### continue - လက်ရှိ iteration ကို ကျော်ခြင်း

```bash
# Odd numbers တွေပဲ print လုပ်ခြင်း
COUNT=0
while [ $COUNT -lt 10 ]; do
    COUNT=$((COUNT+1))
    # Even number ဖြစ်ရင် ကျော်မယ်
    if [ $(($COUNT % 2)) = 0 ]; then
        continue
    fi
    echo $COUNT
done
```

**Output:**
```
1
3
5
7
9
```

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
# for loop - 1 to 5
for i in 1 2 3 4 5; do
    echo "Number: $i"
done

# while loop - countdown
n=5
while [ $n -gt 0 ]; do
    echo "Countdown: $n"
    n=$((n-1))
done
echo "Liftoff!"

# until loop
x=1
until [ $x -gt 3 ]; do
    echo "Until: $x"
    x=$((x+1))
done
```

---

## 🏋️ လေ့ကျင့်ခန်း

Numbers list ထဲက **even numbers** တွေကို ရှာပြီး print လုပ်ပါ။ `237` နောက်ပိုင်းက number တွေကို print မလုပ်ပါနဲ့။

---

## 📝 အကျဉ်းချုပ်

| Loop Type | Syntax |
|-----------|--------|
| for | `for var in list; do ...; done` |
| while | `while [ cond ]; do ...; done` |
| until | `until [ cond ]; do ...; done` |
| break | Loop ကနေ ထွက်ခြင်း |
| continue | လက်ရှိ iteration ကျော်ခြင်း |
