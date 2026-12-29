# P0 Test 2 — Punch, ऊँची इमारतें और पैदल controls

**जाँच की तारीख:** 29 दिसंबर 2026  
**लक्षित build:** https://tpm3e2nkukms.ample.run  
**स्थिति:** 3 में से 3 जाँच नहीं हो सकीं; कोई Pass या Fail घोषित नहीं।

## परिणाम

| जाँच | अपेक्षित व्यवहार | नतीजा |
|---|---|---|
| Punch button | पैदल mode में Punch/action button दिखाई दे, सही reference placement पर हो और दबाने पर character का punch action वास्तव में चले। | **जाँच नहीं हो सकी** |
| ऊँची इमारतें | शहर में स्पष्ट रूप से ऊँची, दूर से दिखने वाली कई buildings/skyscrapers हों; केवल छोटे/कम ऊँचाई वाले blocks न हों। | **जाँच नहीं हो सकी** |
| पैदल वाले buttons की जगह | पैदल mode में joystick बाईं नीचे; Jump दाईं ऊपर; Phone दाईं middle; Run/Sprint और Punch/action दाईं ओर reference के अनुसार अलग-अलग, बिना overlap; Camera/Sound ऊपर बाईं ओर और Day/Night/Settings ऊपर दाईं ओर हों। Visible button और touch hitbox का स्थान मेल खाए। | **जाँच नहीं हो सकी** |

## जाँच क्यों नहीं हो सकी

इस जाँच के दौरान उपलब्ध web access से live URL नहीं खुल पाया (Internal Error / URL not accessible)। उपलब्ध साधनों में ऐसा interactive browser session नहीं मिला जिसमें गेम को चलाकर Punch दबाया जा सके, शहर में जाकर buildings देखी जा सकें या touch controls की वास्तविक placement जाँची जा सके।

इसलिए:
- Punch के अस्तित्व या functionality पर कोई निष्कर्ष नहीं निकाला गया।
- ऊँची इमारतें मौजूद हैं या नहीं, इसकी पुष्टि नहीं हुई।
- पैदल buttons की live placement, overlap और touch response सत्यापित नहीं हुए।

**महत्वपूर्ण:** “जाँच नहीं हो सकी” का अर्थ Fail नहीं है। इसका अर्थ है कि इस test run में पर्याप्त प्रत्यक्ष प्रमाण उपलब्ध नहीं था। पहले दिए गए screenshots पुराने दृश्य संदर्भ हैं; वे वर्तमान deployed build की स्थिति साबित नहीं करते।

## अगली वास्तविक जाँच के लिए checklist

1. Current deployed build को interactive browser या वास्तविक Android device पर खोलें।
2. पैदल mode में Punch button की visibility, location और action test करें।
3. शहर में घूमकर कई high-rise/skyscrapers की मौजूदगी और उनकी ऊँचाई/दृश्यता जाँचें।
4. Landscape viewport में सभी on-foot controls की positions, size, overlap और touch hitboxes जाँचें।
5. परिणाम के साथ current-build screenshots और प्रत्येक action का प्रत्यक्ष test evidence जोड़ें। Vivo device पर परीक्षण न हुआ हो तो उसे अलग से **Untested** लिखें।

## Summary

- **Pass:** 0
- **Fail:** 0
- **जाँच नहीं हो सकी:** 3

यह रिपोर्ट केवल 29 दिसंबर 2026 के इस परीक्षण प्रयास का रिकॉर्ड है; यह गेम में इन सुविधाओं की मौजूदगी या अनुपस्थिति का फैसला नहीं करती।