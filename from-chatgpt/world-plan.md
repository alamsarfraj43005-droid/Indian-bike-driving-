# City Ride India — पहाड़ी ओपन-वर्ल्ड का नया World Plan

> **डिजाइन लक्ष्य:** यह खाली पहाड़ों पर बनी सड़क नहीं, बल्कि एक याद रहने वाली भारतीय हिमालयी घाटी हो — दूर बर्फीली चोटियाँ, देवदार के जंगल, चट्टानों से गिरते झरने, नदी, रंगीन पहाड़ी बस्ती, पुराना रेल पुल, सुरंगें, छोटे ढाबे, बाजार, बादलों के बीच सड़क और अलग-अलग ऊँचाई पर बसे landmark। खिलाड़ी मिशन न भी करे तो घूमने, खोजने और तस्वीरें लेने के लिए जगहें हों।

यह एक काल्पनिक भारतीय पहाड़ी क्षेत्र है। इसे मौजूदा City Ride India शहर से एक tunnel/घाटी road द्वारा जोड़ा जाए। नीचे दिए निर्देशांक प्रस्तावित हैं; मौजूदा world origin और scale के अनुसार remap करें।

## 1. दुनिया का आकार और पहचान

- **Playable footprint:** लगभग 2.4 km × 2.0 km का लक्ष्य; पहले छोटा playable core बनाकर विस्तार करें।
- **ऊँचाई:** घाटी नदी से ऊपरी viewpoint तक स्पष्ट elevation change। सड़क धीरे-धीरे चढ़े, अचानक सपाट नक्शे पर पहाड़ न रखे जाएँ।
- **दृश्य पहचान:** foreground में सड़क/गाँव, middle distance में जंगल और पुल, background में layered ऊँचे पहाड़। दूर की चोटियाँ हल्की नीली धुंध में fade हों।
- **रंग और मौसम:** सुबह की सुनहरी धूप, ठंडी पहाड़ी छाया, नदी का नीला-हरा पानी, देवदार के गहरे हरे पेड़, घरों की लाल/नीली/हरी छतें। बादल/हल्की धुंध चुनिंदा जगहों पर; हर जगह सफेद fog न भरें।
- **रास्ते:** मुख्य घाटी road, नदी किनारे road, ऊपरी ridge road, गाँव की गलियाँ और एक छोटा forest loop — हर रास्ते का अलग दृश्य और उपयोग हो।
- **माप:** सड़क की चौड़ाई player vehicle के अनुपात में हो; guardrail, पुल, घर और NPC का scale वास्तविक लगे। सड़क पर props न रखें और मोड़ों पर पर्याप्त turning radius हो।

## 2. दुनिया के सात यादगार इलाके

### A. देवदार घाटी का प्रवेश (दक्षिण, लगभग x: 0, z: 850)
शहर से निकलती सड़क दो चट्टानी पहाड़ियों के बीच से घाटी में प्रवेश करे। प्रवेश पर पत्थर का स्वागत-द्वार, पहाड़ी क्षेत्र का नाम, छोटा roadside ढाबा, बस-स्टॉप और नदी की पहली झलक हो। पीछे मुड़कर देखने पर शहर दूर घाटी में दिखाई दे।

### B. झरना मोड़ और नदी घाट (x: -420, z: 480)
ऊँची चट्टान से गिरता चौड़ा झरना, नीचे साफ़ pool, नदी के ऊपर छोटा pedestrian suspension bridge और किनारे पत्थर की सीढ़ियाँ। सड़क झरने के सामने से गुज़रे और एक सुरक्षित viewpoint/parking bay दे। पानी की आवाज़ और हल्का mist केवल झरने के पास हो। पास में चाय-मैगी ढाबा, कुछ बेंच और स्थानीय NPC हों।

### C. देवदार वन और घुमावदार घाट road (x: 300, z: 300)
ऊँचे pine/deodar पेड़ों के बीच S-curve और hairpin turns। पेड़ों के बीच कभी-कभी घाटी का खुला दृश्य मिले। दो सुरक्षित pull-off bays, लकड़ी का छोटा forest rest hut, direction boards और wildlife दूर से दिखे। जंगल एक ही जैसे पेड़ों की कतार न हो: पेड़ों के समूह, खुली घास, चट्टानें और ऊँचाई के अनुसार vegetation बदलें।

### D. पुराना लोहे का रेल पुल और सुरंग (x: 80, z: -100)
नदी की गहरी घाटी के ऊपर विशाल steel railway bridge दुनिया का मुख्य landmark हो। पुल के नीचे बहती नदी और किनारे बड़े boulders हों। रेल लाइन एक तरफ पहाड़ की सुरंग से निकले, पुल पार करे और दूसरी तरफ दूसरी सुरंग में जाए। पुल के दोनों सिरों पर छोटा station/rail halt, signal cabin, लाल signal lights और सुरक्षित viewing platform हों। सड़क पुल के नीचे से या पास के अलग road bridge से गुज़रे; road और railway track को न मिलाएँ। ट्रेन पुल पार करती दिखे तो दूर से भी साफ़ silhouette दिखे।

### E. रंगीन पहाड़ी कस्बा — बादलपुर (x: 500, z: -420)
घाटी की ढलान पर बना छोटा मगर जीवंत कस्बा। एक मुख्य बाजार सड़क, 12–18 छोटे घर/दुकानें, रंगीन balconies, slate/metal roofs, मंदिर/स्थानीय चौक, स्कूल, पानी की टंकी, बस अड्डा और छोटा petrol/service point। दुकानों के बाहर crates, signboards, benches और parked scooters हों। गलियों में सीमित पैदल NPC और बाजार के पास धीमा traffic। घर पहाड़ की contour के साथ अलग-अलग ऊँचाई पर हों, एक flat grid में नहीं।

### F. बादलों वाला ridge और हिम-शिखर viewpoint (x: -520, z: -560)
सबसे ऊँची scenic road चट्टान के किनारे से घूमती हुई viewpoint तक पहुँचे। वहाँ पत्थर का viewing deck, दूर बर्फीली चोटियों का panorama, binocular stand, छोटा café और फोटो marker हो। नीचे बादल घाटी में बहते दिखें। सड़क के किनारे मजबूत guardrails और वाहन रोकने की चौड़ी जगह हो।

### G. पुराना पत्थर quarry और stunt meadow (x: 650, z: 250)
मुख्य scenic क्षेत्र से अलग एक abandoned stone quarry, घास का खुला मैदान और नियंत्रित stunt practice area हो। यहाँ छोटे ramps और dirt loop हों; इसे प्राकृतिक घाटी/गाँव के बीच न रखें। खिलाड़ी चाहे तो यहाँ vehicle handling अभ्यास करे। पास में repair shed और mission board हो।

## 3. पुलिस, ट्रेन और दुनिया का जीवंत व्यवहार

### पहाड़ी पुलिस
- बादलपुर के बाहर सड़क पर छोटा traffic police post और ridge road पर एक patrol lookout हो।
- पुलिस jeep/ बाइक नियमित waypoint loop पर चले; कभी ढाबे या चौक पर park हो।
- mission chase केवल scripted road-following challenge हो: पुलिस vehicle सुरक्षित दूरी रखे, traffic से न टकराए और player से collision न करे।
- मिशन के बाहर पुलिस सामान्य traffic/ambient behavior करे; हर समय खिलाड़ी का पीछा न करे।
- पुलिस की लाल-नीली light दूर से दिखे, पर अनावश्यक flashing पूरे map में न हो।

### ट्रेन और रेल पुल
- ट्रेन बादलपुर rail halt → सुरंग → लोहे का पुल → दूसरी सुरंग वाले loop पर चले।
- timetable के अनुसार कभी-कभी ट्रेन दिखे; हर समय पुल पर ट्रेन खड़ी न रहे।
- signal, barrier और warning bell ट्रेन के आने से पहले state बदलें।
- खिलाड़ी को train track पर जाने की आवश्यकता न हो; सुरक्षित viewing platform और road route उपलब्ध हो।
- ट्रेन के डिब्बे, locomotive और पुल modular reusable assets हों; track collision layer अलग हो।

### Ambient life
- बाजार में दुकानदार, यात्री, बच्चे/परिवार जैसे सामान्य NPC समूह (उचित दूरी पर), ढाबे पर बैठे लोग और बस का इंतज़ार करते यात्री।
- नदी किनारे पक्षी, जंगल में दूर से हिरण/बंदर जैसे wildlife; इन्हें सड़क पर अचानक spawn न करें।
- सुबह/शाम lighting बदलाव, हल्की हवा में पेड़ों की गति, नदी का प्रवाह और कुछ chimney smoke।
- हर landmark पर छोटा visual/audio cue हो, लेकिन mobile performance के लिए एक साथ कम active NPC और effects रखें।

## 4. छह मिशन — दुनिया को खोजने की वजह

### मिशन 1: घाटी का रास्ता
- **शुरुआत:** प्रवेश द्वार के पास ढाबा।
- **रूट:** प्रवेश द्वार → झरना viewpoint → देवदार वन rest hut → बादलपुर bus stand।
- **उद्देश्य:** route markers पहचानकर पहली बार घाटी और कस्बे तक पहुँचना।
- **मज़ा:** रास्ते में झरना और जंगल के खुलते-बंद होते views; समय सीमा बहुत सख्त न हो।
- **इनाम:** बादलपुर map board और free-roam route खुलता है।

### मिशन 2: झरने तक राहत-सामान
- **शुरुआत:** बादलपुर बाजार का community hall।
- **रूट:** बाजार → नदी किनारे road → झरना parking bay।
- **उद्देश्य:** सामान की गाड़ी को सुरक्षित drop point तक पहुँचाना।
- **मज़ा:** संकरी village lane से खुली नदी घाटी तक बदलता environment; रास्ते में एक optional scenic stop।
- **इनाम:** झरना ढाबे पर नया ambient activity और mission replay।

### मिशन 3: पुल से गुजरती ट्रेन
- **शुरुआत:** पुराना rail halt।
- **रूट:** station platform viewpoint → signal cabin viewpoint → road-side bridge overlook।
- **उद्देश्य:** सही signal sequence देखना, ट्रेन को पुल पार करते देखना और फिर road checkpoints तक पहुँचना।
- **मज़ा:** locomotive की आवाज़, पुल की विशाल संरचना और घाटी का दृश्य; खिलाड़ी track पर नहीं जाएगा।
- **इनाम:** ट्रेन का ambient timetable और पुल का photo point map पर दिखे।

### मिशन 4: जंगल patrol route
- **शुरुआत:** देवदार वन का forest rest hut।
- **रूट:** rest hut → दो forest checkpoints → ridge police lookout → बादलपुर।
- **उद्देश्य:** patrol jeep के साथ तय route पूरा करना और रास्ते के sign markers ढूँढना।
- **मज़ा:** घने जंगल, hairpin turns और खुलते valley views; पुलिस वाहन non-contact और waypoint-based रहे।
- **इनाम:** forest loop free-roam में खुलता है और patrol jeep ambient route पर चलने लगती है।

### मिशन 5: बादलपुर की सप्लाई
- **शुरुआत:** रेल halt का सामान platform।
- **रूट:** station → बाजार → ऊपरी पानी टंकी → service point।
- **उद्देश्य:** तीन अलग drop points पर crates पहुँचाना; बाइक या कार चुनने की छूट।
- **मज़ा:** बाजार की गलियाँ, ढलान वाली सड़क और ऊँचाई पर बसे घर।
- **इनाम:** बाजार में NPC activity बढ़े और service point पर vehicle interaction खुले।

### मिशन 6: हिम-शिखर यात्रा
- **शुरुआत:** बादलपुर का central square।
- **रूट:** बादलपुर → लोहे का पुल viewpoint → forest ridge → हिम-शिखर viewpoint।
- **उद्देश्य:** छह scenic checkpoints पार करना, ट्रेन crossing के लिए सुरक्षित signal का इंतज़ार करना और अंतिम viewpoint तक पहुँचना।
- **मज़ा:** कस्बे से जंगल, फिर विशाल पुल और अंत में बादलों के ऊपर panorama — यह पूरे पहाड़ी map का showcase mission हो।
- **इनाम:** mountain region completion emblem, सभी mission replay और viewpoint पर free photo mode।

## 5. दृश्य गुणवत्ता — दुनिया खिलौने जैसी न लगे

- पहाड़ बड़े terrain masses हों; छोटे-छोटे cone या एक जैसी त्रिकोण चट्टानों से पूरा पर्वत न बनाएं।
- terrain में वास्तविक ढलान, ridges, valley cuts, rock faces और अलग-अलग ऊँचाई के shelves हों।
- सड़क terrain में बैठी हुई लगे; हवा में तैरती road या पहाड़ को काटती हुई अस्वाभाविक सीधी पट्टी न हो।
- पुल के girders, support trusses, rail sleepers और pillars की स्पष्ट संरचना हो।
- घरों में roof thickness, balconies, windows, doors और अलग-अलग silhouettes हों।
- पानी के लिए नदी का चौड़ा path, किनारे rocks और foam/हल्का animated surface; केवल नीली सपाट पट्टी नहीं।
- पेड़, चट्टान और घरों के आकार में variation; एक ही asset को पास-पास बार-बार copy न करें।
- foreground props high detail, दूर की चीज़ें simplified; camera से दिखाई देने वाले landmarks को प्राथमिकता दें।
- skybox में पहाड़ी horizon और बादलों की layers हों; सूरज की दिशा और terrain lighting एक-दूसरे से मेल खाएँ।

## 6. कमजोर Android पर निर्माण नियम

- पहले छोटा playable slice बनाएं: प्रवेश → झरना → forest road → रेल पुल → बादलपुर। पूरा 2.4 km map एक साथ न बनाएं।
- terrain को chunks में बाँटें; camera से दूर chunks में LOD/low-detail meshes और distance culling।
- पेड़ों/rocks के लिए shared geometry/materials और InstancedMesh; हर पेड़ अलग draw call न बने।
- static buildings/terrain पर real-time shadows बंद या बहुत सीमित; baked/vertex shading और simple fog उपयोग करें।
- पानी, धुंध, particles और NPCs की संख्या low graphics mode में घटे।
- road, railway, pedestrian path और mission triggers अलग groups/layers में रहें।
- पहले collision और navigation सही करें; visual polish उसके बाद।
- हर slice को कमजोर फोन पर जाँचें: camera movement, vehicle turning, loading, draw calls, memory और sustained FPS। केवल desktop पर अच्छा दिखना पर्याप्त नहीं।

## 7. निर्माण की प्राथमिकता

1. **पहचान वाला landscape:** terrain silhouette, घाटी, नदी, दूर के पहाड़ और मुख्य road।
2. **पहला scenic loop:** प्रवेश, झरना, forest road और viewpoint।
3. **मुख्य landmark:** लोहे का रेल पुल, सुरंग और station।
4. **जीवंत बस्ती:** बादलपुर बाजार, घर, NPC और service point।
5. **पुलिस और ट्रेन ambient systems।**
6. **छह मिशन और rewards।**
7. **lighting, audio, vegetation variation और low-end optimization।**

**स्वीकृति जाँच:** खिलाड़ी प्रवेश से viewpoint तक बिना टूटे drive कर सके; हर इलाके की visual पहचान अलग हो; ट्रेन पुल पर सही track से गुज़रे; पुलिस सुरक्षित route follow करे; छह मिशन शुरू/पूरा हों; और low graphics पर कमजोर Android में playable रहे। सिर्फ landmark के नाम या खाली markers जोड़ना इस योजना को पूरा करना नहीं माना जाएगा।
