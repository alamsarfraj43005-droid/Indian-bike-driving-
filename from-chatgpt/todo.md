# City Ride India — बाकी कामों की प्राथमिकता सूची

**Live build:** https://tpm3e2nkukms.ample.run  
**जाँच की तारीख:** 2026-12-28

यह सूची live-page निरीक्षण, repository के task/review दस्तावेज़ और उपलब्ध प्रमाण पर आधारित है। जहाँ समस्या साबित नहीं हुई, वहाँ उसे bug नहीं कहा गया है; उसे अनिवार्य लेकिन अभी अप्रमाणित gameplay test कहा गया है।

## प्राथमिकता
- **P0 — खेलने में रुकावट:** स्क्रीन, लोडिंग, पैदल movement और touch controls।
- **P1 — मुख्य gameplay:** बाइक/वाहन interaction, driving और phone/dial।
- **P2 — दुनिया और quality:** NPC, train, traffic, animations, environment।
- **P3 — performance और release:** device testing, preview image और final regression।

## P0 — सबसे पहले

### 1. Canvas का असामान्य आकार
- [ ] Live HTML scrape में canvas के attributes/styles 100000 px width × 360 px height रिपोर्ट हुए। मोबाइल viewport के लिए यह असामान्य है।
- [ ] असली browser screenshot में visible canvas, CSS size और drawing-buffer size जाँचें।
- [ ] Renderer को viewport के अनुसार resize करें; orientation बदलने पर भी resize हो।
- [ ] Horizontal page overflow न हो और HUD canvas के ऊपर सही रहे।
- [ ] यदि 100000 px scrape/serialization artifact है तो false alarm दर्ज करें; बिना वास्तविक screenshot इसे पक्का visual bug न मानें।

**स्थिति:** HTML में असामान्य मान मिला; स्क्रीन पर उसका असर अभी सत्यापित नहीं।

### 2. खिलाड़ी और पैदल movement
- [ ] पूरा 3D player model दिखाई दे।
- [ ] Joystick से आगे, पीछे, बाएँ, दाएँ चलना जाँचें।
- [ ] Walk/Run, रुकना और दिशा बदलना जाँचें।
- [ ] दीवार, दरवाज़े, सीढ़ियों या जमीन में फँसने/गिरने की जाँचें।
- [ ] Camera player को सही तरह follow करे।

**स्थिति:** पिछली live review में player visibility और movement सफलतापूर्वक test नहीं हुए। इसे confirmed failure नहीं, release-blocking verification मानें।

### 3. मोबाइल HUD और touch controls
- [ ] 390×844 portrait viewport पर joystick, action buttons और health bar का पूरा layout देखें।
- [ ] दोनों .pad controls के visible labels/icons, position और tap area सत्यापित करें।
- [ ] Buttons किनारे, safe-area या एक-दूसरे के नीचे न छिपें।
- [ ] हर touch सही action चलाए; joystick और buttons एक-दूसरे का input न रोकें।
- [ ] Accidental page scroll/zoom न हो; orientation बदलने पर HUD fit रहे।

**स्थिति:** HTML में joystick और दो .pad elements मिले, पर markup से उनका दिखाई देना या काम करना प्रमाणित नहीं होता।

### 4. Game start और basic stability
- [ ] Fresh load पर game बिना runtime error के शुरू हो।
- [ ] Loading के बाद blank/black screen या stuck state न रहे।
- [ ] Reload/restart के बाद input दोबारा काम करे।
- [ ] Interaction prompt सही समय पर आए और हटे।
- [ ] कम-से-कम 5 मिनट खेलने पर freeze/crash या input lock न हो।

**स्थिति:** Live URL ने HTTP 200 और title “City Ride India” लौटाया; यह playable होने का प्रमाण नहीं है।

## P1 — मुख्य gameplay

### 5. बाइक Enter/Exit और driving
- [ ] खिलाड़ी बाइक तक पहुँचे और सही जगह से Enter कर सके।
- [ ] Entry/exit animation, seat position और camera transition सही हों।
- [ ] Accelerator, brake, steering और camera controls touch पर काम करें।
- [ ] बाइक चलाते समय player और vehicle inputs conflict न करें।
- [ ] उतरने पर खिलाड़ी सही जमीन पर आए और पैदल controls वापस मिलें।
- [ ] मौजूदा bike controller/physics सुरक्षित रहें।

**स्थिति:** फोन checklist में यह test बाकी है; इस review में live driving session नहीं किया गया।

### 6. Phone/dial से वाहन बुलाना
- [ ] Phone UI, number input और call/close flow जाँचें।
- [ ] केवल source/approved mapping में मौजूद vehicle codes test करें; अनुमान से codes न जोड़ें।
- [ ] सही वाहन spawn/delivery हो, player से न टकराए और usable जगह पर रुके।
- [ ] Unknown code पर स्पष्ट संदेश आए; game lock न हो।
- [ ] लगातार दो calls, पहले से मौजूद vehicle और reload के बाद state जाँचें।

**स्थिति:** car-test.md में सुझाए गए checks हैं, लेकिन हर code के live success का प्रमाण उपलब्ध नहीं।

### 7. अन्य वाहनों का व्यवहार
- [ ] Steering, acceleration, braking, reversing और camera follow जाँचें।
- [ ] Wheels/rotors सही pivots पर घूमते हों।
- [ ] Collision, road contact और vehicle reset/recovery काम करे।
- [ ] बाइक के अलावा कार, टोटो, पुलिस जीप और भारी वाहनों को अलग-अलग test करें; tested होने पर ही playable mark करें।

**स्थिति:** सभी vehicle types की live functionality सत्यापित नहीं हुई।

## P2 — दुनिया, AI और दृश्य गुणवत्ता

### 8. Player/NPC animation
- [ ] Idle, Walk, Run, Turn और stop transitions smooth हों।
- [ ] Leg animation movement speed से मेल खाए; foot sliding न हो।
- [ ] Enter/Exit और seated riding pose सही हो।
- [ ] NPC दिखाई दें, चलें/रुकें और walls/vehicles में न फँसें।

**स्थिति:** पिछली review में leg animation सत्यापित नहीं हुई थी।

### 9. Train, monkeys और traffic
- [ ] Train पटरी पर सही दिशा/गति से चले।
- [ ] Track/crossing पर collision और player safety जाँचें।
- [ ] Monkeys घूमने, रुकने और पास आती गाड़ी से सुरक्षित दिशा में हटने का व्यवहार करें।
- [ ] Traffic सड़क पर रहे और खिलाड़ी/वाहनों का रास्ता अनावश्यक रूप से block न करे।

**स्थिति:** इन behaviors की checklist है, पर वर्तमान live build पर pass evidence नहीं।

### 10. शहर की 3D गुणवत्ता
- [ ] Roads, footpaths, intersections और buildings स्पष्ट 3D geometry/materials के साथ दिखें।
- [ ] Buildings केवल plain boxes/flat billboards न लगें; doors, windows, roofs और architectural variation हों।
- [ ] Lighting/fog में सड़क और gameplay targets साफ दिखें।
- [ ] Missing GLB, broken texture, गलत scale/orientation या floating object न हों।
- [ ] Town layout और landmarks के collision areas सही हों।

**स्थिति:** rendering review code snippet/document पर आधारित था; पूरे live शहर का visual audit प्रमाणित नहीं।

## P3 — Performance और release

### 11. Low-end Android performance
- [ ] वास्तविक Android फोन पर cold load, frame pacing, touch latency और 5–10 मिनट की stability जाँचें।
- [ ] renderer.info.render.calls, triangles और memory को fixed camera route पर रिकॉर्ड करें।
- [ ] Low preset में real-time shadows/heavy effects बंद या सीमित रखें।
- [ ] Repeated static props/buildings के लिए instancing/batching और chunk culling मापकर लागू करें।
- [ ] FPS improvement तभी कहें जब before/after measurement हो।

**स्थिति:** Recommendations लिखी गई हैं; target phone पर measured FPS/memory numbers उपलब्ध नहीं।

### 12. preview.jpg — अभी बाकी
- [ ] Repository root में preview.jpg नहीं मिला। मौजूदा root listing में केवल TASKS.md और from-chatgpt/ directory दिखी।
- [ ] तैयार 1200×630 preview image को repository root में preview.jpg नाम से upload करें।
- [ ] Upload के बाद GitHub से file fetch करके verify करें और image size/link जाँचें।
- [ ] बाद में README/social preview metadata में इसका उपयोग किया जा सकता है।

**स्थिति:** लंबित। पहले बनाई गई local preview image को GitHub पर upload हुआ नहीं मानें—इस जाँच में repo में file नहीं मिली।

### 13. Final release test
- [ ] Desktop और Android portrait/landscape पर load/layout जाँचें।
- [ ] सभी P0/P1 items पास हों।
- [ ] Console errors, missing assets और network failures जाँचें।
- [ ] Fresh reload के बाद पूरी main gameplay loop फिर test करें।
- [ ] केवल tested features को complete mark करें; बाकी pending रहें।

## इस जाँच में उपलब्ध प्रत्यक्ष प्रमाण
- Live page fetch ने HTTP 200 और title City Ride India लौटाया।
- Live HTML scrape में HUD text “Door ahead. Stairs lead to the roof”, health bar, 130×130 px joystick और दो .pad elements मिले।
- उसी scrape में canvas width 100000 px और height 360 px रिपोर्ट हुई; इसका वास्तविक rendered effect जाँचना बाकी है।
- पिछली review में player visibility, leg animation और buttons की full visibility Not verified थीं।
- GitHub repository root listing में preview.jpg नहीं मिला।
- Repository root में game source files उपलब्ध नहीं दिखीं; इसलिए इस task में source-level fix या gameplay behavior का प्रमाण नहीं दिया जा सकता।

## Claude के लिए अगला क्रम
1. **P0:** असली mobile screenshot/interactive test से canvas sizing, player visibility और touch controls जाँचें; जो टूटे उसे ठीक करें।
2. **P0/P1:** पैदल movement, फिर बाइक Enter/Exit/driving का पूरा loop पास करें।
3. **P1:** Phone/dial और बाकी वाहन test करें।
4. **P2:** NPC, train, monkey, traffic और environment quality सुधारें।
5. **P3:** Low-end Android performance मापें, preview.jpg root में upload/verify करें और final regression test करें।

**ईमानदार स्थिति:** यह priority list है, completed bug-fix report नहीं। “Not verified” items को test evidence मिलने तक confirmed bug या completed feature न मानें।
