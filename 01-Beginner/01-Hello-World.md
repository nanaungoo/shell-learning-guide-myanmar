# 01 - Hello, World!

> Shell Programming ၏ ပထမဆုံး အဆင့် - ပထမဆုံး Script ရေးခြင်း

---

## 📖 ရှင်းလင်းချက်

Shell programming ဆိုတာ shell prompt မှာ command တွေ တိုက်ရိုက် run ခြင်း (သို့) text file ထဲမှာ command တွေကို အစဉ်လိုက် သိမ်းထားပြီး run ခြင်း ဖြစ်ပါတယ်။ ထို text file ကို **shell script** လို့ ခေါ်ပါတယ်။

Shell script ကို run ချင်ရင် file ကို execute permission ပေးပြီး file name ကို type လုပ်ရုံပါပဲ:

```bash
chmod +x filename.sh
./filename.sh
```

### Shebang (#!)

Shell script ရဲ့ ပထမဆုံး line မှာ **shebang** (`#!`) ရေးရပါတယ်။ ဒါက OS ကို ဘယ် shell interpreter ကို သုံးရမလဲ ပြောပြတာ ဖြစ်ပါတယ်။

```bash
#!/bin/bash
```

> **မှတ်ချက်:** Shebang line မှာ path မှားရင် "Command not found" error တက်နိုင်ပါတယ်။

### Comment ရေးခြင်း

`#` နောက်ပိုင်း ရေးသမျှကို comment အဖြစ် မှတ်ယူပါတယ်။

```bash
#!/bin/bash
# ဒါက comment တစ်ခု ဖြစ်ပါတယ်
echo "Hello, World!"
```

---

## 💻 Code ဥပမာ

### ပထမဆုံး Script

```bash
#!/bin/bash
echo "Hello, World!"
```

**Output:**
```
Hello, World!
```

### လက်ရှိ Shell စစ်ဆေးခြင်း

```bash
# ဘယ် shell သုံးနေလဲ သိရန်
ps | grep $$

# shell interpreter ရဲ့ full path သိရန်
which bash
# Output: /bin/bash
```

---

## 🏋️ လေ့ကျင့်ခန်း

`echo` command ကို သုံးပြီး `"Hello, World!"` ကို print လုပ်ပါ။

**မျှော်မှန်းထားသော Output:**
```
Hello, World!
```

---

## 📝 အရေးကြီးသော အချက်များ

| အချက် | ရှင်းလင်းချက် |
|--------|-------------|
| `#!/bin/bash` | Shell script ရဲ့ ပထမဆုံး line, shebang လို့ခေါ်တယ် |
| `echo` | Output print လုပ်တဲ့ command |
| `#` | Comment ရေးဖို့ သုံးတယ် |
| `chmod +x` | Script ကို executable ဖြစ်အောင် permission ပေးတယ် |
