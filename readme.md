# တရားမှတ် တာလီ (Digital Meditation Tally Counter)

**Live Demo:** [https://tallycounter-eight.vercel.app](https://tallycounter-eight.vercel.app)

![Tally Counter Preview](./asserts/preview.png)

A minimalist meditation & 108-bead tally counter web app in HTML, CSS, Bootstrap 5 & JavaScript with LocalStorage persistence. No backend, no database — just open `index.html` and count.

HTML, CSS, Bootstrap 5 နဲ့ Vanilla JavaScript တို့ကို အသုံးပြုပြီး တည်ဆောက်ထားသော **Database မလို၊ `index.html` တစ်ဖိုင်တည်းဖြင့် အသုံးပြုနိုင်သည့်** တရားမှတ်/ပုတီးစိပ် တာလီ ဝဘ်အပလီကေးရှင်း ဖြစ်ပါသည်။

## ✨ အဓိက လုပ်ဆောင်ချက်များ (Features)

- **+1 Counter (`မှတ်မည်`):** ခလုတ်တစ်ချက် နှိပ်တိုင်း အရေအတွက် `1` တိုးပါသည်။
- **108-Bead Round Tracker (`ပုတီးပတ်ရေ`):** ၁၀၈ လုံး ပြည့်တိုင်း ပုတီးပတ်ရေ (၁ ပတ်၊ ၂ ပတ်...) ကို အလိုအလျောက် တွက်ချက်ပြသပေးပါသည်။
- **Auto Save (`LocalStorage`):** Browser ကို ပိတ်လိုက်လျှင် (သို့မဟုတ်) Page ကို Refresh လုပ်လိုက်လျှင်ပင် မှတ်ထားသော အရေအတွက် ပျောက်မသွားဘဲ သိမ်းဆည်းထားပေးပါသည်။
- **Safe Restart (`ပြန်စမည်`):** မတော်တဆ နှိပ်မိ၍ အရေအတွက်များ ချက်ချင်းပျက်မသွားစေရန် Confirmation Dialogue ဖြင့် ပြန်လည်အတည်ပြုခိုင်းပါသည်။
- **Mobile Vibration & Keyboard Shortcut:** ဖုန်းဖြင့် နှိပ်သည့်အခါ Haptic Vibration အနည်းငယ် ပေးပြီး ကွန်ပျူတာဖြင့် အသုံးပြုပါက `Spacebar` ကို နှိပ်၍လည်း ရေတွက်နိုင်ပါသည်။
- **No Backend / No Database:** Static ဖိုင်သီးသန့်ဖြစ်သောကြောင့် Server သို့မဟုတ် Database ထည့်သွင်းစရာ မလိုပါ။

## 🛠️ အသုံးပြုထားသော နည်းပညာများ (Tech Stack)

- **HTML5** (`index.html`)
- **CSS3** (Custom styling & responsive layout)
- **Bootstrap 5** (UI components & spacing)
- **JavaScript** (Counter logic, 108-round calculation, `localStorage`, keyboard & vibration support)

## 🚀 Run Locally

Just open `index.html` in a browser — no build step, no server needed.

```bash
git clone https://github.com/aungKphyo/Tally-Counter.git
cd Tally-Counter
# open index.html
```

Or use the live demo: https://tallycounter-eight.vercel.app

## 📁 ဖိုင်ဖွဲ့စည်းပုံ (Project Structure)

```text
Tally-Counter/
├── asserts/
│   └── preview.png
├── index.html
└── readme.md
```

## Author

**Aung Khant Phyo** — Computer Science applicant, Fall 2027

- Portfolio: https://aungKphyo.github.io
- GitHub: https://github.com/aungKphyo
