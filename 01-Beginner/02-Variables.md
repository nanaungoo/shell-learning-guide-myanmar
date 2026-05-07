# 02 - Variables

> Shell Variables များ - တန်ဖိုးများ သိမ်းဆည်းခြင်း နှင့် ကိုးကားခြင်း

---

## 📖 ရှင်းလင်းချက်

Shell variables တွေကို တန်ဖိုးတစ်ခု assign လုပ်လိုက်တာနဲ့ ဖန်တီးပြီးသား ဖြစ်သွားပါတယ်။ Variable ထဲမှာ number, character (သို့) string of characters တွေ ထည့်လို့ရပါတယ်။

### Variable အမည်ပေးခြင်း

- Variable name သည် **case sensitive** ဖြစ်ပါတယ်
- Letters နှင့် underscore `_` ဖြင့်သာ ပေးနိုင်ပါတယ်
- `=` ရဲ့ ဘယ်ဘက်/ညာဘက်မှာ **space မထားရ**

### တန်ဖိုး Assign လုပ်ခြင်း

```bash
PRICE_PER_APPLE=5
MyFirstLetters=ABC
greeting='Hello world!'
```

### Variable ကိုးကားခြင်း (Referencing)

Variable ကို ကိုးကားချင်ရင် `$` သင်္ကေတ သုံးပါတယ်။

```bash
PRICE_PER_APPLE=5
echo "The price of an Apple today is: \$HK $PRICE_PER_APPLE"
# Output: The price of an Apple today is: $HK 5
```

### Ambiguity ရှောင်ရန် `${}` သုံးခြင်း

Variable name ကို `${}` နဲ့ ပတ်ပေးရင် variable name ရဲ့ အဆုံးကို ရှင်းရှင်းလင်းလင်း သတ်မှတ်ပေးနိုင်ပါတယ်။

```bash
MyFirstLetters=ABC
echo "The first 10 letters in the alphabet are: ${MyFirstLetters}DEFGHIJ"
# Output: The first 10 letters in the alphabet are: ABCDEFGHIJ
```

### White Space ထိန်းသိမ်းခြင်း

Double quotes `" "` ထဲမှာ variable ကိုးကားရင် white space တွေ ထိန်းထားပေးပါတယ်။

```bash
greeting='Hello world!'
echo "$greeting now with spaces: $greeting"
# Output: Hello world! now with spaces: Hello world!
```

### Command Substitution

Variable ထဲမှာ command output ကို သိမ်းလို့ရပါတယ်။ Backticks `` ` ` `` (သို့) `$()` သုံးပါတယ်။

```bash
FILELIST=`ls`
FileWithTimeStamp=/tmp/my-dir/file_$(/bin/date +%Y-%m-%d).txt
```

> **မှတ်ချက်:** `$()` ထဲက command ကို script run တဲ့အခါ execute လုပ်ပြီး output ကို ဖမ်းယူပါတယ်။

---

## 💻 Code ဥပမာ

```bash
#!/bin/bash
PRICE_PER_APPLE=5
echo "The price of an Apple today is: \$HK $PRICE_PER_APPLE"

MyFirstLetters=ABC
echo "The first 10 letters are: ${MyFirstLetters}DEFGHIJ"

greeting='Hello world!'
echo "$greeting"

FILELIST=`ls`
echo "Files: $FILELIST"
```

---

## 🏋️ လေ့ကျင့်ခန်း

String, Integer နှင့် Command Substitution variable တွေ ဖန်တီးပါ:

1. `BIRTHDATE` variable ထဲမှာ `"Jan 1, 2000"` ထည့်ပါ
2. `Presents` variable ထဲမှာ `10` ထည့်ပါ
3. `BIRTHDAY` variable ထဲမှာ `BIRTHDATE` ရဲ့ day of the week ကို ထည့်ပါ

**Hint:**
```bash
date -d "$date1" +%A
```

---

## 📝 အကျဉ်းချုပ်

| အချက် | Syntax | ဥပမာ |
|--------|--------|------|
| Variable assign | `VAR=value` | `NAME=John` |
| Variable ကိုးကား | `$VAR` | `echo $NAME` |
| Curly bracket | `${VAR}` | `echo ${NAME}Smith` |
| Command substitution | `$(command)` | `echo $(date)` |
| Backtick substitution | `` `command` `` | `` echo `date` `` |
