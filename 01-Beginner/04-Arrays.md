# 04 - Arrays

> Arrays - တန်ဖိုးများစွာကို တစ်နေရာတည်းမှာ သိမ်းဆည်းခြင်း

---

## 📖 ရှင်းလင်းချက်

Array ဆိုတာ variable တစ်ခုထဲမှာ တန်ဖိုးများစွာကို သိမ်းထားနိုင်တဲ့ နည်းလမ်း ဖြစ်ပါတယ်။ Array naming သည် variable naming နဲ့ တူပါတယ်။

### Array ဖန်တီးခြင်း

Space-delimited values တွေကို `()` ထဲမှာ ထည့်ပြီး initialize လုပ်ပါတယ်။

```bash
my_array=(apple banana "Fruit Basket" orange)
new_array[2]=apricot
```

> Array members တွေကို consecutive (ဆက်တိုက်) ဖြစ်စရာ မလိုပါ။ တစ်ချို့ index တွေကို ချန်ထားလို့ ရပါတယ်။

### Array အရွယ်အစား သိခြင်း

`${#arrayname[@]}` ဖြင့် elements အရေအတွက်ကို သိနိုင်ပါတယ်။

```bash
my_array=(apple banana "Fruit Basket" orange)
echo ${#my_array[@]}  # 4
```

### Element များ ကိုးကားခြင်း

Numeric index ဖြင့် element တွေကို ကိုးကားနိုင်ပါတယ်။ **ပထမဆုံး element ရဲ့ index သည် 0** ဖြစ်ပါတယ်။

```bash
my_array=(apple banana "Fruit Basket" orange)
echo ${my_array[3]}  # orange

# Element အသစ် ထည့်ခြင်း
my_array[4]="carrot"
echo ${#my_array[@]}  # 5
echo ${my_array[${#my_array[@]}-1]}  # carrot
```

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
# Array ဖန်တီးခြင်း
fruits=(apple banana cherry)

# Element အားလုံး ပြခြင်း
echo "All fruits: ${fruits[@]}"

# အရေအတွက်
echo "Count: ${#fruits[@]}"

# တစ်ခုချင်းစီ ကိုးကားခြင်း
echo "First: ${fruits[0]}"
echo "Second: ${fruits[1]}"

# Element အသစ် ထည့်ခြင်း
fruits[3]="date"
echo "After adding: ${fruits[@]}"
echo "New count: ${#fruits[@]}"
```

---

## 🏋️ လေ့ကျင့်ခန်း

Numbers နှင့် strings များကို သက်ဆိုင်ရာ arrays ထဲ ထည့်ပါ:

1. `1, 2, 3` ကို `numbers` array ထဲ ထည့်ပါ
2. `'hello'` နှင့် `'world'` ကို `strings` array ထဲ ထည့်ပါ
3. `NAMES` array ရဲ့ elements အရေအတွက်ကို `NumberOfNames` variable ထဲ ထည့်ပါ
4. `NAMES` array ရဲ့ ဒုတိယ element ကို `second_name` variable ထဲ ထည့်ပါ

> **မှတ်ချက်:** Index သည် zero-based ဖြစ်ပါတယ်။ ဒုတိယ item ရဲ့ index သည် `1` ဖြစ်ပါတယ်။

---

## 📝 အကျဉ်းချုပ်

| Syntax | ရှင်းလင်းချက် |
|--------|-------------|
| `arr=(a b c)` | Array ဖန်တီးခြင်း |
| `arr[2]=val` | Index ဖြင့် assign ခြင်း |
| `${arr[0]}` | Index ဖြင့် element ကိုးကားခြင်း |
| `${arr[@]}` | Element အားလုံး ကိုးကားခြင်း |
| `${#arr[@]}` | Elements အရေအတွက် |
