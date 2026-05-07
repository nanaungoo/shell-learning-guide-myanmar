# 06 - Basic String Operations

> String လုပ်ဆောင်ချက်များ - Length, Index, Extraction, Replacement

---

## 📖 ရှင်းလင်းချက်

Shell မှာ string operations တွေ အများကြီး လုပ်လို့ရပါတယ်။ Script writing အတွက် အလွန် အသုံးဝင်ပါတယ်။

---

## 1️⃣ String Length (အရှည်)

`${#STRING}` ဖြင့် string ရဲ့ အရှည်ကို သိနိုင်ပါတယ်။

```bash
# 1234567890123456
STRING="this is a string"
echo ${#STRING}  # 16
```

---

## 2️⃣ Index (နေရာပြ)

`expr index` ဖြင့် substring ထဲက character တစ်ခုခု ရဲ့ position ကို ရှာပေးပါတယ်။

```bash
STRING="this is a string"
SUBSTRING="hat"
expr index "$STRING" "$SUBSTRING"  # 1 (ပထမဆုံး 't' ရဲ့ နေရာ)
```

---

## 3️⃣ Substring Extraction (ထုတ်ယူခြင်း)

`${STRING:$POS:$LEN}` ဖြင့် substring ကို ထုတ်ယူနိုင်ပါတယ်။

```bash
STRING="this is a string"
POS=1
LEN=3
echo ${STRING:$POS:$LEN}  # his
```

`:$LEN` ကို ချန်ထားရင် `$POS` မှ string ရဲ့ အဆုံးအထိ ထုတ်ပေးပါတယ်။

```bash
STRING="this is a string"
echo ${STRING:1}   # his is a string (ပထမ character ဖြုတ်ပြီး)
echo ${STRING:12}  # ring
```

### Data Extraction ဥပမာ

```bash
DATARECORD="last=Clifford,first=Johnny Boy,state=CA"
COMMA1=`expr index "$DATARECORD" ','`  # 14
CHOP1FIELD=${DATARECORD:$COMMA1}
COMMA2=`expr index "$CHOP1FIELD" ','`
LENGTH=`expr $COMMA2 - 6 - 1`
FIRSTNAME=${CHOP1FIELD:6:$LENGTH}  # Johnny Boy
echo $FIRSTNAME
```

---

## 4️⃣ Substring Replacement (အစားထိုးခြင်း)

```bash
STRING="to be or not to be"
```

| Syntax | ရှင်းလင်းချက် | ဥပမာ |
|--------|-------------|------|
| `${STRING[@]/old/new}` | ပထမဆုံး occurrence ကို အစားထိုး | `to eat or not to be` |
| `${STRING[@]//old/new}` | Occurrences အားလုံး အစားထိုး | `to eat or not to eat` |
| `${STRING[@]// old/}` | Occurrences အားလုံး ဖျက်ခြင်း | `to be or to be` |
| `${STRING[@]/#old/new}` | အစမှာ ရှိမှ အစားထိုး | `eat now or not to be` |
| `${STRING[@]/%old/new}` | အဆုံးမှာ ရှိမှ အစားထိုး | `to be or not to eat` |

### Command Output ဖြင့် အစားထိုးခြင်း

```bash
STRING="to be or not to be"
echo ${STRING[@]/%be/be on $(date +%Y-%m-%d)}
# Output: to be or not to be on 2012-06-14
```

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
STRING="this is a string"

# Length
echo "Length: ${#STRING}"

# Substring extraction
echo "Substring: ${STRING:5:4}"

# Replacement
echo "Replace first: ${STRING[@]/is/IS}"
echo "Replace all: ${STRING[@]//is/IS}"
```

---

## 🏋️ လေ့ကျင့်ခန်း

Warren Buffett ရဲ့ စကားကို string operations ဖြင့် ပြောင်းလဲပါ:

1. `ISAY` variable ထဲမှာ မူရင်းစကား ထည့်ပါ
2. `'snow'` ရဲ့ ပထမဆုံး occurrence ကို `'foot'` နဲ့ အစားထိုးပါ
3. `'snow'` ရဲ့ ဒုတိယ occurrence ကို ဖျက်ပါ
4. `'finding'` ကို `'getting'` နဲ့ အစားထိုးပါ
5. `'wet'` နောက်ပိုင်း character အားလုံးကို ဖျက်ပါ

---

## 📝 အကျဉ်းချုပ်

| Operation | Syntax |
|-----------|--------|
| Length | `${#str}` |
| Index | `expr index "$str" "$sub"` |
| Extract | `${str:pos:len}` |
| Replace first | `${str/old/new}` |
| Replace all | `${str//old/new}` |
| Delete | `${str//old/}` |
