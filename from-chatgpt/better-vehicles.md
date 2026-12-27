# City Ride India — बेहतर कार और बाइक GLB संसाधन

जाँच की तारीख: 2026-12-27

## चयन के नियम

- केवल GitHub पर मौजूद सीधे डाउनलोड होने वाले `.glb`।
- लाइसेंस स्पष्ट और मुफ़्त हो; प्राथमिकता CC0 को।
- गेम की दिशा के अनुसार वास्तविक वाहन ब्रांड/लोगो वाले मॉडल शामिल नहीं किए गए।
- मौजूदा गेम का coordinate convention: Three.js r128, forward +Z, ground y=0, units metres। हर GLB को import करके scale/orientation और wheel pivots जाँचना बाकी है।
- नीचे दिए गए आकार GitHub API में दर्ज file size से लिए गए हैं (decimal MB, लगभग)।

## 1. कारें — बेहतर दिखने वाले concept models (CC BY 4.0)

स्रोत Repository: https://github.com/drcollect/collect-cars

ये पाँच बिना वास्तविक निर्माता-लोगो वाले concept cars हैं। README के अनुसार body, glass, wheels और lights अलग nodes हैं; चार मॉडल (Hypercar, 80s Wedge, Rally-Raid, Endurance) viewer में paint/finish/wheel style के अनुसार configure किए जा सकते हैं। GLB metre units और Y-up में हैं, nose +Z की ओर है।

| मॉडल | Triangles | छोटा Draco GLB | सामान्य GLB |
|---|---:|---:|---:|
| 80s Wedge | 71,240 | [डाउनलोड — 0.20 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/wedge.glb) | [डाउनलोड — 1.82 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/full/wedge.glb) |
| Rally-Raid | 127,812 | [डाउनलोड — 0.76 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/rally.glb) | [डाउनलोड — 4.45 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/full/rally.glb) |
| Hypercar | 196,500 | [डाउनलोड — 0.33 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/hypercar.glb) | [डाउनलोड — 3.76 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/full/hypercar.glb) |
| Endurance | 247,752 | [डाउनलोड — 0.41 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/endurance.glb) | [डाउनलोड — 5.03 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/full/endurance.glb) |
| Streamliner | 389,520 | [डाउनलोड — 0.35 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/streamliner.glb) | [डाउनलोड — 9.00 MB](https://raw.githubusercontent.com/drcollect/collect-cars/main/models/full/streamliner.glb) |

**लाइसेंस:** 3D models और images CC BY 4.0 हैं; viewer code MIT है। गेम में इस्तेमाल/बदलाव/वितरण करते समय लेखक drcollect का श्रेय और CC BY 4.0 लिंक देना होगा। श्रेय उदाहरण: `Concept car models by drcollect, CC BY 4.0 — https://github.com/drcollect/collect-cars`.

**तकनीकी नोट:** छोटे GLB Draco-compressed हैं; इन्हें लोड करने के लिए GLTFLoader के साथ DRACOLoader/decoder चाहिए। सामान्य GLB decoder की अतिरिक्त निर्भरता नहीं जोड़ते, पर बड़े हैं। Low-end Android के लिए पहले 80s Wedge या Rally-Raid जाँचें; Streamliner को बिना performance test के मुख्य वाहन न बनाएँ।

- [मॉडल README और previews](https://github.com/drcollect/collect-cars)
- [मॉडल लाइसेंस](https://github.com/drcollect/collect-cars/blob/main/LICENSE)

## 2. कारें — बहुत हल्के CC0 traffic/prototype models

स्रोत Repository: https://github.com/sarang-cmd/crosstown

यह repository दस Kenney Car Kit derivatives को CC0 बताती है। ये फ़ाइलें बहुत छोटी हैं और traffic/background या शुरुआती integration परीक्षण के लिए उपयोगी हो सकती हैं। लेकिन Kenney Car Kit शैली low-poly/stylized है; इन्हें City Ride India के मुख्य realistic hero cars का अंतिम विकल्प न मानें।

| मॉडल | उपयोग/प्रकार | GitHub से सीधा GLB | आकार |
|---|---|---|---:|
| Pip | Compact hatchback | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/pip.glb) | 86,676 B (0.087 MB) |
| Milo | Van | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/milo.glb) | 78,768 B (0.079 MB) |
| Harbor Roster | Sedan | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/harbor-roster.glb) | 76,812 B (0.077 MB) |
| Meridian | Sedan-sports | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/meridian.glb) | 80,808 B (0.081 MB) |
| Brim | Taxi derivative | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/brim.glb) | 68,664 B (0.069 MB) |
| Cinder | Police-car derivative | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/cinder.glb) | 79,452 B (0.079 MB) |
| Aerox | Race-car derivative | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/aerox.glb) | 72,044 B (0.072 MB) |
| Zenith | Future race-car derivative | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/zenith.glb) | 75,316 B (0.075 MB) |
| Mesa | SUV | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/mesa.glb) | 94,300 B (0.094 MB) |
| Summit | Luxury SUV | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/summit.glb) | 78,568 B (0.079 MB) |

**लाइसेंस:** Kenney Car Kit स्रोत CC0 1.0 है; Crosstown की credits file इन derivatives को CC0 बताती है। [Crosstown credits](https://github.com/sarang-cmd/crosstown/blob/main/CREDITS.md) और [Kenney Car Kit source/license](https://opengameart.org/content/car-kit) देखें।

## 3. बाइक — मूल, बिना ब्रांड वाले CC0 models

स्रोत Repository: https://github.com/sarang-cmd/crosstown

Crosstown की credits file के अनुसार ये दोनों fictional motorcycles उसी project द्वारा मूल रूप से बनाई गई हैं, CC0 1.0 के तहत जारी हैं, ground-centred और +Z-forward हैं। Geometry बहुत हल्की है; इसलिए इन्हें अभी prototype/traffic/fit परीक्षण के लिए रखें। केवल file size देखकर इन्हें realistic final bike न मानें।

| मॉडल | Triangles | सीधा GLB डाउनलोड | आकार |
|---|---:|---|---:|
| Wren Single | 988 | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/wren.glb) | 48,596 B (0.049 MB) |
| Kestrel Twin | 1,232 | [डाउनलोड](https://raw.githubusercontent.com/sarang-cmd/crosstown/main/public/models/kestrel.glb) | 56,228 B (0.056 MB) |

**लाइसेंस:** CC0 1.0 — [Wren और Kestrel के credits/asset विवरण](https://github.com/sarang-cmd/crosstown/blob/main/CREDITS.md)। इन models में fork, tank, engine, axles, exhaust, controls और lamp जैसे मूल parts बताए गए हैं; वास्तविक wheel animation/pivot व्यवहार को import के बाद जाँचना होगा।

**महत्वपूर्ण compatibility जाँच:** Crosstown README/credits Meshopt geometry compression बताती है। मौजूदा Three.js r128 build में Meshopt decoder support पहले verify करें; बिना decoder के ये GLB सीधे load न भी हों। वैकल्पिक रूप से uncompressed GLB export/convert करें।

## 4. जिन्हें जानबूझकर शामिल नहीं किया

- कुछ repositories में Honda/Harley/Suzuki नाम वाले CC-BY bikes मिले, लेकिन City Ride India की मौजूदा दिशा “original content, no real brands” है। इसलिए उन्हें मुख्य shortlist में नहीं रखा।
- mcfletch/blender-vehicles के README में CC0 drivable cars, separate wheels/doors/steering और LOD बताए गए हैं, लेकिन वर्तमान GitHub tree में तैयार exported `.glb` files उपलब्ध नहीं दिखीं; वहाँ build scripts हैं। इसलिए उन्हें direct-download सूची में नहीं गिना।
- किसी भी model को अभी गेम में integrate या device पर test नहीं किया गया है। यह verified source/license/file-size shortlist है, integration approval नहीं।

## 5. सुझाया गया अगला परीक्षण

1. पहले 80s Wedge (Draco) और Wren/Kestrel (Meshopt) को अलग test scene में load करके decoder compatibility जाँचें।
2. Car body, glass, wheel, light nodes और bike fork/wheel pivots की वास्तविक node hierarchy देखें।
3. Game convention के अनुसार +Z forward, Y-up, ground contact और metre scale verify करें।
4. Android पर load time, memory और frame-rate मापें।
5. जो model visual quality gate पास करे, उसी को integration के लिए Claude को दें; बाकी को traffic/prototype तक सीमित रखें।

**स्थिति:** GitHub direct links, source licenses और listed file sizes जाँचे गए। Visual acceptance, Three.js r128 compatibility और Vivo/Android performance अभी परीक्षण बाकी हैं।
