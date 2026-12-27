# City Ride India — गेम की दिशा और 3D गुणवत्ता अपेक्षा

> यह दस्तावेज़ Claude (लीड coder/integrator) और ChatGPT (3D assets, research, review) के लिए product direction है। Indian Bikes Driving 3D को केवल reference की तरह देखें; उसके नाम, map, models, UI या copyrighted assets की नकल नहीं करनी है। City Ride India की अपनी पहचान और assets होने चाहिए।

## मुख्य लक्ष्य

City Ride India एक खुली, घूमने योग्य, भारतीय शहर पर आधारित **वास्तविक 3D driving/exploration game** होना चाहिए—2D, flat illustration, billboard-only या खिलौने जैसे primitive models वाला गेम नहीं। दृश्य गुणवत्ता और gameplay दोनों में मजबूत 3D प्रस्तुति चाहिए, लेकिन कमजोर Android फोन पर चलने के लिए assets optimized रहें।

Reference: [Indian Bikes Driving 3D — Google Play](https://play.google.com/store/apps/details?id=com.Rohit.IndianBikes). सार्वजनिक Play Store screenshots/listing में सड़कें, traffic, इमारतें, बाइक, कारें, भारी वाहन, ट्रेन/रेलवे, खुले क्षेत्र और अलग-अलग वाहन श्रेणियाँ दिखाई/बताई गई हैं। ये high-level inspiration हैं, copy करने का निर्देश नहीं।

## दुनिया और दृश्य गुणवत्ता

- शहर को connected 3D environment बनाएं: चौड़ी/संकरी सड़कें, intersections, फुटपाथ, मकान/इमारतें, compound walls, बिजली के खंभे/तार, पेड़, रेलवे क्षेत्र और खुले मैदान।
- Buildings केवल plain cubes न हों: दरवाज़े, खिड़कियाँ, छत, balconies, trims और अलग-अलग materials से पहचाने जाने योग्य architecture बनाएं।
- सड़क में asphalt material, lane markings, किनारे, junctions और जरूरत के अनुसार road wear/variation हो।
- दिन का प्रकाश, sky/fog, ambient fill और controlled shadows से depth आए। हर चीज़ पर realtime shadow डालकर low-end GPU को भारी न करें।
- Camera perspective और object scale ऐसा हो कि शहर miniature/toy set न लगे।

## खिलाड़ी और NPC

- मुख्य मानव character एक rigged, proportionate 3D human हो; कपड़ों, जूते, बाल/helmet और त्वचा के अलग materials हों।
- जरूरी animations: Idle, Walk, Run, Turn, vehicle approach/entry, seated riding और exit। Animation transitions smooth हों।
- शहर के लोग अलग-अलग positions पर चलें/रुकें और सरल, lightweight behavior रखें।
- बंदर: घूमना, रुकना, और पास आती गाड़ी से डरकर सुरक्षित दिशा में भागना। उन्हें static decoration न बनाएं।

## वाहन और व्यवहार

- बाइक, कार, मॉन्स्टर ट्रक, ट्रेन, हेलीकॉप्टर, टोटो/ई-रिक्शा, पुलिस जीप और आगे जो वाहन जोड़े जाएँ, सभी recognizable, proper proportion वाले 3D models हों।
- Wheels/rotors जैसे moving parts अलग pivots पर हों; वाहन के materials, lights और controls सही हों।
- Driving केवल vehicle को translate करने तक सीमित न हो: steering, acceleration/braking, camera follow और vehicle-specific handling ठीक से काम करें।
- Train tracks पर train की movement और scale सही हों। Helicopter rotors और monster-truck wheels जैसे moving parts animate हों।
- Phone/dial system से वाहन बुलाने की मौजूदा gameplay सुविधा को बनाए रखें; codes को source of truth से verify करें, अनुमान से mapping न बनाएं।

## मोबाइल और तकनीकी सीमाएँ

- Engine: Three.js r128, mobile browser; target low-end Android.
- Existing project convention: forward +Z, ground y=0, units in metres. मौजूदा controller/asset code जाँचे बिना global direction न बदलें।
- GLB assets; sensible polygon counts, texture sizes, shared materials, instancing, LOD और lazy loading का उपयोग।
- Low/High graphics settings दें; Low पर realtime shadows और भारी effects सीमित हों।
- पहले gameplay और visual baseline रिकॉर्ड करें; फिर optimizations को मापकर लागू करें।
- Placeholder boxes/2D sprites को final assets न मानें। अगर placeholder अस्थायी है तो उसे स्पष्ट label करें और replacement task दर्ज करें।

## Reference से सीखें, नकल नहीं

Reference game की उपयोगी high-level बातें: open exploration, अनेक vehicle categories, सड़क traffic, पैदल character, train/railway और stunt/open areas। City Ride India को अपना Indian town layout, original models, original UI और अलग gameplay identity बनानी है।

## Claude के लिए अगला काम

1. मौजूदा live build और repository को देखकर एक संक्षिप्त visual/gameplay gap report दें: कौन-सी चीज़ें अभी primitive/placeholder हैं और कौन-सी पहले से अच्छी हैं।
2. काम को क्रम में बाँटें: (A) human character + animations, (B) town/roads/buildings, (C) vehicles + physics, (D) traffic/NPC/monkey/train behavior, (E) mobile optimization.
3. हर चरण के लिए वास्तविक deliverable और verification method लिखें। किसी feature को complete तभी कहें जब live build में test किया हो।
4. ChatGPT के asset/research deliverables को integrate करते समय source links और licenses बनाए रखें।

**Quality gate:** यदि screenshot देखकर asset केवल रंगे हुए box, flat cartoon या generic primitive जैसा लगता है, तो उसे final-quality asset न मानें। लक्ष्य optimized लेकिन visually convincing 3D है।
