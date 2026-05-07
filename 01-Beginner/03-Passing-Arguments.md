# 03 - Passing Arguments to the Script

> Script ထံ Argument များ ပေးပို့ခြင်း

---

## 📖 ရှင်းလင်းချက်

Script ကို run တဲ့အခါ script name ရဲ့ နောက်မှာ space-delimited arguments တွေ ထည့်ပေးလို့ရပါတယ်။ Script အတွင်းမှာ:

- `$1` - ပထမဆုံး argument
- `$2` - ဒုတိယ argument
- `$0` - လက်ရှိ script name
- `$#` - Arguments အရေအတွက်
- `$@` - Arguments အားလုံး (space-delimited string)

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
echo "File name is $0"
echo $3
Data=$5
echo "A $Data costs just $6."
echo $#
```

**Run:**
```bash
bash my_shopping.sh apple 5 banana 8 "Fruit Basket" 15
```

**Output:**
```
File name is my_shopping.sh
banana
A Fruit Basket costs just 15
6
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

> `$*` သည် arguments အားလုံးကို **တစ်ခုတည်း string** အဖြစ် သတ်မှတ်ပြီး၊
> `$@` သည် argument **တစ်ခုချင်းစီ** ကို သီးခြား entity အဖြစ် သတ်မှတ်ပါတယ်။

---

## 🏋️ လေ့ကျင့်ခန်း

`"Shell is fun"` (arguments ၃ ခု) ကို script ထံ arguments အဖြစ် ပေးပို့ပြီး arguments ရဲ့ အရေအတွက်ကို print လုပ်ပါ။

**မျှော်မှန်းထားသော Output:**
```
3
```

**ဖြေရှင်းချက်:**
```bash
#!/bin/bash
function File {
    echo $#
}
if [ ! $# -lt 1 ]; then
    File $*
    exit 0
fi
bash prog.sh Shell is fun
```

---

## 📝 အကျဉ်းချုပ်

| Variable | ရှင်းလင်းချက် |
|----------|-------------|
| `$0` | Script ရဲ့ filename |
| `$1, $2, ...` | Nth argument |
| `$#` | Arguments အရေအတွက် |
| `$@` | Arguments အားလုံး (space-delimited) |
| `$*` | Arguments အားလုံး (single string) |
