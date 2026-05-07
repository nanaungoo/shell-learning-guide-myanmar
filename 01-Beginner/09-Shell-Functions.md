# 09 - Shell Functions

> Functions - Subroutine များ ဖန်တီးခြင်း

---

## 📖 ရှင်းလင်းချက်

အခြား programming languages တွေလိုပဲ shell မှာလည်း functions ရှိပါတယ်။ Function ဆိုတာ commands နှင့် operations တွေကို အုပ်စုဖွဲ့ထားတဲ့ subroutine ဖြစ်ပါတယ်။ **ထပ်ကာထပ်ကာ လုပ်ရတဲ့ tasks** တွေအတွက် အလွန် အသုံးဝင်ပါတယ်။

---

## Function ဖန်တီးခြင်း

```bash
function function_name {
    command...
}
```

## Function ခေါ်ခြင်း

Function ကို ခေါ်ချင်ရင် name ကို ရေးရုံပါပဲ။ Function call သည် command တစ်ခုနဲ့ တူပါတယ်။ Parameters တွေကို function name ရဲ့ နောက်မှာ ထည့်ပေးနိုင်ပါတယ်။

- ပထမ parameter → `$1`
- ဒုတိယ parameter → `$2`

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
function function_B {
    echo "Function B."
}

function function_A {
    echo "$1"
}

function adder {
    echo "$(($1 + $2))"
}

# Function calls
function_A "Function A."  # Function A.
function_B                # Function B.
adder 12 56               # 68
```

### Return Values

Function တွေကနေ `return` statement သုံးပြီး integer return value ပေးနိုင်ပါတယ်။

```bash
function add {
    return $(($1 + $2))
}
add 3 4
echo "Result: $?"  # $? သည် နောက်ဆုံး command ရဲ့ exit status ကို ကိုင်ထားတယ်
```

### Local Variables

Function အတွင်းမှာ `local` keyword သုံးပြီး local variable ဖန်တီးနိုင်ပါတယ်။

```bash
function greet {
    local name=$1
    echo "Hello, $name!"
}
greet "World"
```

---

## 🏋️ လေ့ကျင့်ခန်း

`ENGLISH_CALC` function ကို ရေးပါ။ ဒီ function က အောက်ပါ sentences တွေကို process လုပ်ပြီး result ပြပေးရပါမယ်:

- `'3 plus 5'` → `'3 + 5 = 8'`
- `'5 minus 1'` → `'5 - 1 = 4'`
- `'4 times 6'` → `'4 * 6 = 24'`

---

## 📝 အကျဉ်းချုပ်

| Syntax | ရှင်းလင်းချက် |
|--------|-------------|
| `function name { ... }` | Function ဖန်တီးခြင်း |
| `name args` | Function ခေါ်ခြင်း |
| `$1, $2, ...` | Function parameters |
| `$#` | Parameters အရေအတွက် |
| `return val` | Integer return value |
| `local var=val` | Local variable |
