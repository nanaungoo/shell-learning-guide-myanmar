# 05 - Basic Operators

> အခြေခံ သင်္ကေတများ - Arithmetic Operators

---

## 📖 ရှင်းလင်းချက်

Variable တွေပေါ်မှာ ရိုးရှင်းတဲ့ သင်္ချာတွက်ချက်မှုတွေကို arithmetic expression `$((expression))` ဖြင့် လုပ်ဆောင်နိုင်ပါတယ်။

---

## 💻 Code ဥပမာ

```bash
A=3
B=$((100 * $A + 5))  # 305
echo $B
```

### Arithmetic Operators များ

| Operator | ရှင်းလင်းချက် | ဥပမာ |
|----------|-------------|------|
| `+` | ပေါင်းခြင်း (Addition) | `$((a + b))` |
| `-` | နုတ်ခြင်း (Subtraction) | `$((a - b))` |
| `*` | မြှောက်ခြင်း (Multiplication) | `$((a * b))` |
| `/` | စားခြင်း - Integer (Division) | `$((a / b))` |
| `%` | Modulo (ကျန်ဂဏန်း) | `$((a % b))` |
| `**` | ထပ်ကိန်း (Exponentiation) | `$((a ** b))` |

---

## 💻 နောက်ထပ် ဥပမာ

```bash
#!/bin/bash
# သင်္ချာတွက်ချက်မှုများ
a=10
b=3

echo "a + b = $((a + b))"   # 13
echo "a - b = $((a - b))"   # 7
echo "a * b = $((a * b))"   # 30
echo "a / b = $((a / b))"   # 3 (integer division)
echo "a % b = $((a % b))"   # 1
echo "a ** b = $((a ** b))"  # 1000

# Variable သုံးပြီးတွက်ခြင်း
PRICE_PER_PINEAPPLE=5
PRICE_PER_BANANA=2
PRICE_PER_WATERMELON=3
BASKET_COST=2

TOTAL=$((PRICE_PER_PINEAPPLE + 2 * PRICE_PER_BANANA + 3 * PRICE_PER_WATERMELON + BASKET_COST))
echo "Total cost: $TOTAL"
```

---

## 🏋️ လေ့ကျင့်ခန်း

Fruit basket ရဲ့ စုစုပေါင်းကုန်ကျစရိတ် (`TOTAL`) ကို တွက်ပါ:

- Pineapple: ၁ လုံး, Banana: ၂ လုံး, Watermelon: ၃ လုံး
- Basket ရဲ့ ကုန်ကျစရိတ်ကိုလည်း ထည့်တွက်ပါ

---

## 📝 မှတ်ချက်

- `$(( ))` ထဲမှာ variable ရဲ့ `$` ကို ထည့်လည်းရ၊ မထည့်လည်း ရပါတယ်
- Division သည် **integer division** ဖြစ်ပြီး decimal ကျန်ဂဏန်းကို ပယ်ပါတယ်
- `$(( ))` သည် arithmetic context ဖြစ်တဲ့အတွက် variable ရဲ့ `$` sign မလိုပါ
