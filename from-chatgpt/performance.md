# City Ride India — सस्ते Android के लिए Performance Plan
**Target:** Three.js r128, कम RAM/कमज़ोर GPU वाले Android फोन।  
**लक्ष्य:** पहले गेम को जल्दी playable बनाना, फिर लगातार smooth frame rate बनाए रखना। नीचे के कदम असर के अनुमानित क्रम में हैं; असली लाभ डिवाइस और मौजूदा scene पर मापकर तय होगा।

## सबसे असरदार 5 कदम — पहले इन्हें करें

1. **Real-time shadows को Low पर बंद करें।**  
   - Low: `renderer.shadowMap.enabled = false`; सभी lights पर `castShadow = false`; meshes पर `castShadow/receiveShadow = false` रखें।
   - जहाँ ज़रूरी हो, पैरों/वाहनों के नीचे हल्की transparent blob-shadow या पहले से बनी ground shadow texture लगाएँ। इन्हें simple रखें और बहुत-सी अलग shadow meshes न बनाएँ।
   - High: केवल एक मुख्य directional light की shadow चालू करें; सीमित shadow camera bounds और छोटा shadow map रखें। हर पेड़/लोग/वाहन से shadow न बनवाएँ।
   - ध्यान: shadow बंद करने के बाद scene flat लगे तो ambient/hemi light और baked shading से संतुलन करें।

2. **Draw calls घटाएँ।**  
   - Static props (एक जैसे पेड़, लैम्प, सड़क किनारे की चीज़ें) के लिए `THREE.InstancedMesh` इस्तेमाल करें; एक ही geometry/material वाले दोहराए मॉडल एक batch में रखें।
   - जहाँ वस्तुएँ स्थिर और compatible हों, geometry merge करें; अलग material, transparency या अलग visibility वाले objects को अंधाधुंध merge न करें।
   - Materials की संख्या कम करें, shared materials/geometries reuse करें, अनावश्यक `clone()` और प्रति-object material न बनाएँ।
   - Renderer के `renderer.info.render.calls`, `renderer.info.render.triangles` और `renderer.info.memory` को test scene में रिकॉर्ड करें।

3. **बड़े मॉडल और दूर के assets देर से लोड करें।**  
   - शुरुआती load में केवल जरूरी चीज़ें रखें: player, शुरुआती जमीन/सड़क, पास की इमारतें और शुरू का UI।
   - `THREE.GLTFLoader` से ट्रेन, दूर के इलाके, अतिरिक्त वाहन, भीड़ और बड़े सजावटी मॉडल को जरूरत पड़ने पर अलग-अलग load करें; `LoadingManager`/लोडिंग संकेत से प्रगति दिखाएँ।
   - क्षेत्र में प्रवेश या खिलाड़ी के तय दूरी तक आने पर asset load करें; बहुत दूर जाने पर memory बचाने के लिए अनावश्यक assets हटाएँ, लेकिन बार-बार load/unload होने से बचाने हेतु छोटा cache रखें।
   - लोड होने तक खाली/हल्का placeholder रखें; loading के कारण controls या animation loop block न हों। एक साथ बहुत-सी बड़ी फ़ाइलें न माँगें।

4. **Low / High graphics विकल्प दें।**  
   - Low (डिफ़ॉल्ट): pixel ratio `Math.min(window.devicePixelRatio, 1)`, antialias बंद, shadows बंद, कम particle/effects, कम दृश्य दूरी और हल्की fog।
   - High: pixel ratio अधिकतम 1.5 तक सीमित, antialias सक्षम (यदि device संभाल सके), सीमित shadow और अधिक दृश्य दूरी/effects।
   - विकल्प बदलने पर settings एक ही `applyGraphicsQuality(level)` फ़ंक्शन से लागू हों; resize पर pixel ratio और renderer size फिर से सेट हों।
   - फोन की क्षमता जाने बिना High अपने-आप न चुनें। Low-end Android पर Low से शुरू करें।

5. **दूरी के अनुसार detail घटाएँ (LOD) और दृश्य से बाहर की चीज़ें न render करें।**  
   - पेड़, इमारतें और वाहन के लिए `THREE.LOD` या सरल distance-based model swap रखें: पास में पूरा मॉडल, दूर में कम polygons वाला मॉडल, बहुत दूर में छिपा दें।
   - Frustum culling चालू रखें; `frustumCulled = false` केवल वास्तविक जरूरत पर लगाएँ।
   - दूर के छोटे लोगों/वाहनों की animation और AI update धीमी करें या रोकें; पास आने पर सामान्य update बहाल करें।

## लागू करने का क्रम

- पहले वर्तमान baseline लें: एक ही फोन/ब्राउज़र, एक ही जगह और एक ही camera route पर FPS/frame time, load time, draw calls, triangles और memory दर्ज करें।
- एक बार में एक बदलाव करें और उसी route पर दोबारा मापें; इससे पता चलेगा कि असल लाभ कहाँ से आया।
- Low preset पहले लागू करें; फिर High preset और UI toggle जोड़ें।
- दृश्य गुणवत्ता की जाँच करें: player और वाहन साफ दिखें, सड़क/पटरी पहचानी जाए, ट्रेन/लोग/बंदर सही दूरी पर दिखें और pop-in बहुत अचानक न हो।

## सरल graphics preset का उदाहरण (Three.js r128)

```js
function applyGraphicsQuality(level) {
  const low = level !== "high";

  renderer.setPixelRatio(
    Math.min(window.devicePixelRatio || 1, low ? 1 : 1.5)
  );

  renderer.shadowMap.enabled = !low;
  renderer.shadowMap.type = THREE.PCFSoftShadowMap;

  // Antialiasing renderer बनाते समय तय होता है:
  // Low: new THREE.WebGLRenderer({ antialias: false })
  // High: new THREE.WebGLRenderer({ antialias: true })
  // Existing renderer पर antialias toggle नहीं किया जा सकता।
  scene.traverse((obj) => {
    if (obj.isLight && obj.isDirectionalLight) {
      obj.castShadow = !low && obj.userData.allowQualityShadow === true;
    }
    if (obj.isMesh) {
      obj.castShadow = !low && obj.userData.allowQualityShadow === true;
      obj.receiveShadow = !low && obj.userData.allowQualityShadow === true;
    }
  });

  // इन मानों को अपने game systems से जोड़ें:
  gameSettings.viewDistance = low ? 70 : 140;
  gameSettings.particleLimit = low ? 20 : 100;
}
```

> उदाहरण में `gameSettings` गेम का अपना settings object है; उसे मौजूदा code के अनुसार जोड़ना होगा। Renderer पहले से बन चुका हो तो antialias बदलने के लिए नया WebGLRenderer बनाना पड़ेगा—आम तौर पर इसे startup पर quality चुनते समय तय करें।

## जाँच और सफलता के मानदंड

- कम-से-कम एक कमजोर Android और एक बेहतर Android पर Chrome में वही gameplay route चलाएँ।
- पहले/बाद में औसत FPS के साथ frame-time spikes, initial playable time, draw calls, triangles और memory तुलना करें।
- Low mode में startup के समय बड़े दूरस्थ assets डाउनलोड न हों; player controls loading के दौरान responsive रहें।
- कम-से-कम 10 मिनट खेलकर देखें कि memory लगातार न बढ़े, tab reload/crash न हो और फोन असामान्य रूप से गर्म न हो।
- कोई निश्चित FPS लाभ पहले से दावा न करें; मापे गए device, browser और scene के साथ परिणाम दर्ज करें।

## सावधानियाँ

- `renderer.info` के आँकड़े उपयोगी संकेत हैं, पूर्ण GPU-time profiler नहीं।
- एक draw call में बहुत अधिक geometry जोड़ने से culling खराब हो सकती है; batching को scene chunks/क्षेत्रों में रखें।
- Instancing तभी उपयोगी है जब objects की geometry और material साझा हों; अलग-अलग रंगों के लिए instance attributes या सीमित material groups की योजना चाहिए।
- बड़े GLB को lazy-load करने के साथ file size, texture dimensions और decoded memory भी सीमित रखें; compressed download का अर्थ यह नहीं कि GPU memory भी उतनी ही कम होगी।
- मौजूदा बाइक controller, physics, +Z/-Z दिशा, animation और gameplay व्यवहार को performance बदलाव के दौरान न बदलें।
