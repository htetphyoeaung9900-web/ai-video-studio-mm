# AI Video Studio MM

ဗီဒီယို Upload လုပ်ပြီး Gemini ဖြင့် Scene-by-scene ခွဲခြမ်းစိတ်ဖြာကာ Image Prompt, Google Flow Image-to-Video Prompt နှင့် မြန်မာ Dialogue ထုတ်ပေးသည့် Website starter project ဖြစ်သည်။

## လိုအပ်ချက်
- Node.js 20 သို့မဟုတ် ပိုသစ်သော version
- Gemini API Key
- Online တင်ရန် Node.js app ကို run နိုင်သော hosting (ဥပမာ Render သို့မဟုတ် Railway)

## ကိုယ့်ကွန်ပျူတာမှာ စမ်းသပ်ရန်
1. ZIP ကို ဖြည်ပါ။
2. Terminal ဖွင့်ပြီး project folder ထဲဝင်ပါ။
3. `npm install` လုပ်ပါ။
4. `.env.example` ကို `.env` အမည်ပြောင်းပါ။
5. `.env` ထဲက `GEMINI_API_KEY` နေရာမှာ ကိုယ့် API Key ထည့်ပါ။
6. `npm start` လုပ်ပါ။
7. Browser မှာ `http://localhost:3000` ဖွင့်ပါ။

## Online တင်ရန် (Render ဥပမာ)
1. Project ကို ကိုယ့် private GitHub repository ထဲတင်ပါ။
2. Render မှာ New > Web Service ကိုရွေးပြီး repository ချိတ်ပါ။
3. Build Command: `npm install`
4. Start Command: `npm start`
5. Environment Variables မှာ `GEMINI_API_KEY` နဲ့ `GEMINI_MODEL` ထည့်ပါ။
6. Deploy ပြီးရင် Render ကပေးတဲ့ HTTPS URL ကို ဖွင့်သုံးပါ။

Hosting provider ရဲ့ upload/request size ကန့်သတ်ချက်ရှိနိုင်သည်။ ကြီးမားသော ဗီဒီယိုများအတွက် request body ကို လက်ခံနိုင်သော Node server hosting ကိုရွေးပါ။ `MAX_VIDEO_MB` ကို server ပေါ်မှာ သင့်တော်သလို သတ်မှတ်ပါ။

## လုံခြုံရေး
- `.env` ကို GitHub သို့ မတင်ပါနှင့်။ `.gitignore` ထဲမှာ ထည့်ထားသည်။
- API Key ကို browser-side JavaScript ထဲ မထည့်ထားပါ။ Server environment variable မှသာ ဖတ်သည်။
- Public သုံးမည့်အခါ authentication, rate limit, usage quota နှင့် upload abuse protection ထပ်ထည့်ပါ။
- ဒီ starter က uploaded video ကို Gemini Files API သို့ ပို့ပြီး စစ်ဆေးပြီးနောက် Gemini file ကို ဖျက်ရန် best-effort လုပ်ထားသည်။ Gemini API usage ကုန်ကျစရိတ် ရှိနိုင်သည်။

## Scene coverage အကြောင်း
Gemini က ဗီဒီယိုကို အချိန်အလိုက် စစ်ဆေးပြီး scene များကို ခွဲပေးသည်။ သို့သော် အလွန်တိုတောင်းသော shot/cut များ၊ မရှင်းလင်းသော အသံ သို့မဟုတ် အရည်အသွေးနိမ့်သောဗီဒီယိုများတွင် Scene တစ်ခုခု လွတ်သွားနိုင်သည်။ အရေးကြီးသော အလုပ်အတွက် မူရင်းဗီဒီယိုနှင့် timestamps ကို ပြန်စစ်ပါ။ အလွန်ရှည်သော ဗီဒီယိုများကို အပိုင်းခွဲတင်ခြင်းက ပိုကောင်းနိုင်သည်။

## Model
Default: `gemini-3.8-flash`။ သင့် API key/project တွင် မရရှိပါက `.env` ထဲရှိ `GEMINI_MODEL` ကို သင့်အကောင့်တွင် ရရှိနိုင်သော video-capable Gemini model သို့ ပြောင်းပါ။
