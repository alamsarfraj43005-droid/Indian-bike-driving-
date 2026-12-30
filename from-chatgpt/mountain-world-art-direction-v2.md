# City Ride India — मेघधार घाटी: नया पहाड़ी World Art Direction (v2)

**स्थिति:** ChatGPT का नया world-design handoff. यह पुराने world-plan.md का replacement नहीं है; इसे पहले visual direction और standalone world prototype बनाने के लिए पढ़ें।  
**मुख्य नियम:** पहले नई दुनिया को अलग से सुंदर, विश्वसनीय और घूमने लायक बनाओ। मौजूदा City Ride India की गाड़ियाँ, player, UI और missions अभी इसमें migrate मत करो। दुनिया approve होने के बाद migration अलग चरण होगा।

## 1. दुनिया की पहचान — मेघधार घाटी

एक काल्पनिक भारतीय हिमालयी घाटी, जहाँ विशाल पहाड़ पूरे horizon को घेरे हों। दुनिया का पहला impression छोटे low-poly props का समूह नहीं, बल्कि **एक विशाल प्राकृतिक landscape** होना चाहिए: सामने गहरी घाटी, बीच में घना देवदार वन, दूर बर्फीली चोटियाँ, एक ऊँची झील से निकलती नदी और चट्टान से गिरता बड़ा झरना।

Visual target: realistic/stylized-realistic 3D. Toy-like low-poly cones, repeated identical mountain pyramids, flat blue river strips और एक जैसे पेड़ों की कतारों से बचें। पहाड़ों के बड़े terrain masses, कटे हुए rock faces, प्राकृतिक ridges और अलग-अलग vegetation zones बनें।

## 2. Map composition — ऊपर से देखने पर

एक लगभग 1.6 km × 1.6 km का compact first playable world slice रखें। बाद में chunks जोड़कर बढ़ाया जा सकता है। दिशा-निर्देश:

- **उत्तर:** ऊँची बर्फीली पर्वत-दीवार और बादलों में खोती दूर की चोटियाँ। यह skyline पूरे map की पहचान बने।
- **उत्तर-पूर्व:** पहाड़ों के बीच गहरी नीली-हरी **नीलताल झील**, एक किनारे छोटा wooden lakeside rest spot और चट्टानों से आती दो छोटी धाराएँ।
- **मध्य-पूर्व:** झील से निकलती नदी चट्टानी ढलान पर बड़े झरने के रूप में नीचे गिरे; झरने के नीचे प्राकृतिक pool और पत्थरीला किनारा।
- **मध्य:** नदी चौड़ी होकर घाटी के बीच से दक्षिण की ओर बहे। नदी के दोनों किनारों पर अलग-अलग ऊँचाई के जंगल और खुले grass clearings हों।
- **मध्य-पश्चिम:** ढलान पर बसा **मेघधार गाँव**—सीढ़ीनुमा खेतों के बीच घर, लकड़ी/पत्थर के छोटे मकान, रंगीन छतें, संकरी गलियाँ और एक छोटा चौक।
- **दक्षिण:** नदी एक संकरे rock gorge से बाहर निकले। यहाँ घाटी का प्रवेश-द्वार, छोटा roadside café और map viewpoint हो।
- **पश्चिम:** देवदार का घना जंगल, एक शांत meadow, चट्टानों के बीच से गुजरता dirt trail और ऊँचा panoramic lookout।
- **दक्षिण-पूर्व:** नदी के ऊपर मजबूत steel railway bridge और پہाड़ में जाती रेल सुरंग; bridge को दूर से पहचानने योग्य landmark बनाएं। रेल लाइन और road अलग-अलग रहें।

यह layout एक ही नज़र में lake → waterfall → river valley → village → gorge का प्राकृतिक flow दिखाए।

## 3. ऊँचाई और terrain — सपाट नक्शा नहीं

तीन स्पष्ट elevation bands रखें:

1. **Upper alpine zone:** बर्फीली ridges, bare rock, sparse छोटे shrubs और झील।
2. **Mid mountain zone:** देवदार/चीड़ के जंगल, झरना, cliff ledges, winding road और गाँव।
3. **Lower valley zone:** चौड़ी नदी, घास के मैदान, खेत, bridge approach और घाटी का प्रवेश।

Terrain को smooth लेकिन प्राकृतिक ढंग से shape करें। पहाड़ों की एक जैसी ऊँचाई न हो; कुछ sharp peaks, कुछ rounded ridges और कुछ विशाल cliff walls हों। सड़क terrain के साथ चढ़े-उतरे; floating roads, अचानक 90-degree slopes और terrain में धँसे पुल न हों।

## 4. सड़क और रास्तों का अनुभव

- एक मुख्य scenic mountain road दक्षिणी प्रवेश से गाँव, waterfall viewpoint और upper ridge lookout तक जाए।
- गाँव के अंदर छोटी, धीमी और संकरी गलियाँ हों; मुख्य road की तुलना में अलग surface/material।
- झील तक जाने वाला एक संकरा scenic spur road हो, जिसमें सुरक्षित turning/parking bay हो।
- जंगल में एक छोटा dirt loop हो; इसे मुख्य road से अलग रखें।
- नदी के दोनों किनारों को कम-से-कम एक road bridge जोड़े; railway bridge को road bridge की तरह इस्तेमाल न करें।
- hairpin turns पर पर्याप्त turning radius, guardrails और vehicle pull-off areas रखें। road surface पर trees, rocks या props न रखें।

## 5. मुख्य दृश्य — पाँच यादगार स्थान

### A. नीलताल झील
गहरे turquoise/blue-green पानी की कटोरी जैसी alpine lake, किनारे बड़े पत्थर, एक छोटा wooden jetty और दूर बर्फीली चोटियों का reflection। पानी केवल सपाट चमकीला नीला plane न लगे।

### B. मेघधार जलप्रपात
ऊँची चट्टान से गिरता चौड़ा waterfall, नीचे natural pool, wet rocks और आसपास हल्की mist। Mist केवल waterfall के पास रहे। पास में छोटा viewpoint और सुरक्षित parking bay हो।

### C. मेघधार गाँव
ढलान पर अलग-अलग ऊँचाई में बने घर, slate/metal roofs, balconies, retaining walls, सीढ़ीनुमा खेत, छोटा मंदिर/ग्राम चौक, पानी का टैंक और चाय की दुकान। घरों को flat grid में न रखें; terrain contour के अनुसार रखें।

### D. देवदार वन का lookout
ऊँचे pine/deodar पेड़ों के बीच खुलता हुआ cliff-edge panorama। लकड़ी का छोटा viewing deck, direction sign और नीचे बहती नदी दिखे। पेड़ों की density में variation हो।

### E. लोहे का रेल पुल
गहरी नदी घाटी के ऊपर steel truss railway bridge, स्पष्ट support piers, sleepers, rails और दोनों सिरों पर सुरंग। इसे map का दूर से दिखने वाला landmark बनाएं। नीचे से नदी और चट्टानें दिखें।

## 6. वातावरण और art direction

- आसमान में साफ़ नीला gradient, दूर की चोटियों पर हल्की atmospheric haze और ऊँचाई पर टूटे-फूटे बादल।
- धूप की एक स्पष्ट दिशा हो; पहाड़ों की छाया terrain की आकृति दिखाए।
- नदी में shallow किनारे, गहरे हिस्से और rocks के आसपास हल्की foam variation हो।
- जंगल में पेड़ों के 3–4 silhouettes, अलग आकार/ऊँचाई और irregular clusters हों।
- गाँव में अलग roof colors, balconies, retaining walls, छोटे खेत और प्राकृतिक clutter हो।
- दूर के पहाड़ों को कम detail वाले layered silhouettes से दिखाएँ, लेकिन foreground cliffs और landmarks को स्पष्ट geometry दें।
- कोई वास्तविक brand/logo या दूसरे गेम का copied map/asset नहीं।

## 7. पहला standalone build — क्या बनाना है

पहले केवल environment prototype बनाएं:
1. terrain और mountain skyline;
2. lake → waterfall → river water path;
3. village blockout और houses;
4. main road + village roads + one road bridge;
5. forest, rocks, grass और scenic viewpoints;
6. railway bridge और tunnel as landmark.

**इस चरण में शामिल न करें:** existing player, existing cars/bikes/trains, phone codes, UI, missions, police chase या traffic. पहले environment की visual quality और scale approve हो। इसके बाद अलग migration task में मौजूदा game entities को नए world coordinates/terrain के अनुसार place किया जाएगा।

## 8. Low-end Android constraints

- पहले 1.6 km world का छोटा playable slice बनाएं; दूर की पर्वत-परतें simplified meshes/skyline हों।
- terrain और vegetation को chunks में बाँटें; camera से दूर chunks के लिए LOD/distance culling।
- repeated trees/rocks के लिए shared geometry/materials और InstancedMesh।
- real-time shadows और heavy post-processing सीमित रखें; पानी/धुंध/particles low graphics पर कम हों।
- textures का आकार और material count नियंत्रित रखें; unnecessary 4K textures नहीं।
- हर major region को अलग group/chunk में रखें ताकि बाद में streaming या visibility control आसान हो।
- mobile browser में actual test के बिना FPS या performance pass claim न करें।

## 9. Acceptance checklist

- [ ] पहली नज़र में एक बड़ा, सुंदर mountain valley silhouette दिखता है।
- [ ] झील से निकलती नदी waterfall बनाकर valley से गुजरती है; पानी का flow भूगोल में coherent है।
- [ ] गाँव पहाड़ी ढलान पर naturally terraced है, flat grid नहीं।
- [ ] forest, alpine zone और lower valley अलग-अलग दिखते हैं।
- [ ] main road terrain के साथ naturally जुड़ी है; floating/cut-through roads नहीं।
- [ ] railway bridge एक स्पष्ट landmark है और road से अलग है।
- [ ] foreground assets toy-like low-poly नहीं लगते; mountain masses और rock forms में scale है।
- [ ] कोई existing vehicle/player अभी migrate नहीं किया गया।
- [ ] browser preview/screenshots और asset/source files दिए गए हैं।
- [ ] low-end Android performance को tested या untested के रूप में साफ़ report किया गया है।

**Handoff note:** यह world design proposal है, implemented world नहीं। Vibe को standalone environment prototype बनाने का काम दें। Claude limit reset होने पर वह इस design को पढ़कर existing Three.js r128 project के साथ integration/migration architecture की समीक्षा करे।