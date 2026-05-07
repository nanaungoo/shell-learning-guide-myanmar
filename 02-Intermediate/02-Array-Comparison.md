# 02 - Array Comparison

> Array များ နှိုင်းယှဉ်ခြင်း

---

## 📖 ရှင်းလင်းချက်

Shell မှာ arrays တွေကို handle လုပ်လို့ရပါတယ်။ Array ဆိုတာ တန်ဖိုးများစွာကို ကိုင်ထားနိုင်တဲ့ variable ဖြစ်ပါတယ်။ Variable တိုင်းကို array အဖြစ် သုံးလို့ရပါတယ်။ Array ရဲ့ အရွယ်အစား ကန့်သတ်ချက် မရှိပါ။

Arrays တွေသည် **zero-based** ဖြစ်ပါတယ် - ပထမဆုံး element ရဲ့ index သည် `0` ဖြစ်ပါတယ်။

---

## 💻 Code ဥပမာ

### Array အခြေခံ

```bash
# Array ဖန်တီးခြင်း
array=(23 45 34 1 2 3)

# တတိယ element ကို ကိုးကားခြင်း
echo ${array[2]}  # 34

# Element အားလုံး ကိုးကားခြင်း
echo ${array[@]}  # 23 45 34 1 2 3

# Element အရေအတွက်
echo ${#array[@]}  # 6
```

### Array နှိုင်းယှဉ်ခြင်း

Arrays နှစ်ခု (သို့) နှစ်ခုထပ်ပိုတဲ့ arrays တွေထဲက **common elements** တွေကို ရှာနိုင်ပါတယ်။

```bash
#!/bin/bash
a=(3 5 8 10 6)
b=(6 5 4 12)
c=(14 7 5 7)

# Common element ရှာခြင်း
for val_a in "${a[@]}"; do
    for val_b in "${b[@]}"; do
        for val_c in "${c[@]}"; do
            if [ "$val_a" = "$val_b" ] && [ "$val_a" = "$val_c" ]; then
                echo "Common element: $val_a"
            fi
        done
    done
done
```

**Output:**
```
Common element: 5
```

---

## 💡 Array Operations များ

### Element ထည့်ခြင်း

```bash
arr=()
arr+=("item1")
arr+=("item2")
arr+=("item3")
echo ${arr[@]}  # item1 item2 item3
```

### Element ဖျက်ခြင်း

```bash
arr=(a b c d e)
unset arr[2]  # Index 2 ကို ဖျက်ခြင်း
echo ${arr[@]}  # a b d e
```

### Array Slice

```bash
arr=(a b c d e f)
echo ${arr[@]:1:3}  # b c d (index 1 မှ 3 elements)
```

---

## 🏋️ လေ့ကျင့်ခန်း

Arrays သုံးခုရဲ့ common elements တွေကို ရှာပါ:

```
a=(3 5 8 10 6)
b=(6 5 4 12)
c=(14 7 5 7)
```

**မျှော်မှန်းထားသော Output:** `5`

---

## 📝 အကျဉ်းချုပ်

| Operation | Syntax |
|-----------|--------|
| Array ဖန်တီး | `arr=(val1 val2 ...)` |
| Element ကိုးကား | `${arr[index]}` |
| Element အားလုံး | `${arr[@]}` |
| Element အရေအတွက် | `${#arr[@]}` |
| Element ထည့် | `arr+=(val)` |
| Element ဖျက် | `unset arr[index]` |
| Slice | `${arr[@]:pos:len}` |
